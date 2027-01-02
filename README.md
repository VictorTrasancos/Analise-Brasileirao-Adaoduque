# Análise do Brasileirão Série A com Power BI

Projeto em Power BI para analisar o desempenho dos clubes, o comportamento das partidas e as finanças da bilheteria no Campeonato Brasileiro.

## Fase 1: Escopo e perguntas

| Pergunta | Arquivos |
|---|---|
| Quantos pontos costumam bastar para ser campeão, ir ao G4 ou escapar do rebaixamento? | full |
| Quais clubes são mais regulares ao longo das temporadas, e quais mais oscilam? | full |
| A campanha no primeiro turno antecipa a posição final? | full |
| O mando de campo perdeu força nos jogos sem público? | full |
| Em que momento da partida os gols e os cartões se concentram? | gols, cartoes |
| Ter mais posse de bola está associado a vencer mais? | full, estatisticas-full |
| Como o público e o ticket médio mudaram de antes para depois da pandemia? | boletins |
| A fase do time está associada ao público que ele leva como mandante? | full, boletins |
| Quais clubes mais têm prejuízo como mandantes, e que despesas pesam nisso? | boletins |

## Fase 2: ETL no Power Query

Limpeza dos cinco arquivos usados no projeto.

| Arquivo | Uma linha por | Tratamentos |
|---|---|---|
| full | partida | Remoção de duplicatas e de colunas sem uso; substituição de `-` por `Empate` em `vencedor`; criação da coluna de temporada; padronização dos nomes |
| gols | gol | Tradução e preenchimento do tipo de gol; separação de minuto e acréscimo; criação de faixas de minutos |
| cartoes | cartão | Separação de minuto e acréscimo; criação de faixas de minutos, com categoria própria para cartões sem minuto |
| estatisticas-full | clube em cada partida | Conversão da posse de bola para porcentagem, mantendo vazios como nulos |
| boletins | partida | Conversão dos valores monetários com a localidade correta (ponto como separador decimal) |

Decisões principais:

- Os jogos de janeiro e fevereiro de 2021 pertencem à temporada 2020.
- Valores ausentes de acréscimo e de posse de bola permanecem nulos, para não distorcer médias.

## Fase 3: Modelagem

| Tabela | Papel | Uma linha por |
|---|---|---|
| fClubePartida | fato | clube em cada partida |
| gols | fato | gol |
| cartoes | fato | cartão |
| estatisticas-full | fato | clube em cada partida |
| boletins | fato | partida |
| full | dimensão de partidas | partida |
| dClube | dimensão | clube |
| dCalendario | dimensão | data |

- `fClubePartida` foi criada a partir de `full`, empilhando a visão do mandante e a do visitante, com pontos, gols marcados, gols sofridos e indicador de mando.
- `dClube` reúne os 47 clubes sem repetição.
- `dCalendario` foi criada em DAX, com ano, mês, nome do mês e ano-mês ordenável.

### Relacionamentos

Todos com filtro em direção única.

- `dCalendario[Date]` para `full[data]`
- `dClube[clube]` para `fClubePartida`, `gols`, `cartoes`, `estatisticas-full` e `boletins[mandante]`
- `full[id]` para `fClubePartida`, `gols`, `cartoes`, `estatisticas-full` e `boletins`

Os filtros foram testados comparando gols por temporada e pontos dos campeões com os valores calculados a partir da base.

## Fase 4: DAX essencial

Medidas reunidas na tabela `_Medidas`.

```dax
Jogos = COUNTROWS(fClubePartida)
Pontos = SUM(fClubePartida[pontos])
Vitórias = CALCULATE([Jogos], fClubePartida[pontos] = 3)
Empates = CALCULATE([Jogos], fClubePartida[pontos] = 1)
Derrotas = CALCULATE([Jogos], fClubePartida[pontos] = 0)
Gols Pró = SUM(fClubePartida[gols_marcados])
Gols Sofridos = SUM(fClubePartida[gols_sofridos])
Saldo de Gols = [Gols Pró] - [Gols Sofridos]
Aproveitamento = DIVIDE([Pontos], [Jogos] * 3)
```

Sem filtro de temporada, o aproveitamento é o acumulado desde 2003, considerando apenas os jogos da Série A.

## Fase 5: DAX intermediário

### Comparação com a temporada anterior

```dax
Temporada Selecionada = SELECTEDVALUE(full[temporada])

Pontos Temporada Anterior =
VAR anterior = [Temporada Selecionada] - 1
RETURN
    CALCULATE([Pontos], full[temporada] = anterior)

Variacao de Pontos =
IF(
    ISBLANK([Pontos Temporada Anterior]) || ISBLANK([Pontos]),
    BLANK(),
    [Pontos] - [Pontos Temporada Anterior]
)
```

A variação fica em branco quando o clube não disputou a Série A em uma das duas temporadas. Sem esse tratamento, o vazio seria contado como zero, e um clube ausente apareceria com uma queda de pontos que não aconteceu.

### Participação no total de gols

```dax
Gols do Campeonato = CALCULATE([Gols Pró], REMOVEFILTERS(dClube[clube]))
% dos Gols = DIVIDE([Gols Pró], [Gols do Campeonato])
```

### Classificação

```dax
Pontuacao Ranking =
[Pontos] * 1000000000 + [Vitórias] * 1000000 + [Saldo de Gols] * 1000 + [Gols Pró]

Posicao =
IF(
    ISBLANK([Pontos]),
    BLANK(),
    RANKX(ALL(dClube[clube]), [Pontuacao Ranking])
)
```

O desempate segue a ordem: pontos, vitórias, saldo de gols e gols marcados.

### Pontos acumulados por rodada

```dax
Pontos Acumulados =
CALCULATE(
    [Pontos],
    FILTER(ALL(full[rodada]), full[rodada] <= MAX(full[rodada]))
)
```

### Faixas e título dinâmico

```dax
Faixa =
SWITCH(
    TRUE(),
    ISBLANK([Posicao]), BLANK(),
    [Posicao] = 1, "Campeão",
    [Posicao] <= 4, "G4",
    [Posicao] >= 17, "Z4",
    "Meio de tabela"
)

Titulo Classificacao =
IF(
    ISBLANK([Temporada Selecionada]),
    "Classificação (selecione uma temporada)",
    "Classificação de " & [Temporada Selecionada]
)
```

### Limitação das faixas de classificação

A medida `Faixa` classifica o campeão, o G4 (2º ao 4º) e o Z4 (17º em diante) pressupondo 20 clubes, formato presente na base a partir de 2006. Em 2003 e 2004 havia 24 clubes e em 2005 havia 22, de modo que a regra marcaria clubes demais como Z4. Essas três temporadas não devem ser interpretadas pelas faixas.

## Dados

[Dataset do Campeonato Brasileiro de Futebol](https://github.com/adaoduque/Brasileirao_Dataset), de Adão Duque, sob licença CC BY 4.0.

Os arquivos citados na tabela têm o prefixo `campeonato-brasileiro-` e a extensão `.csv`.
