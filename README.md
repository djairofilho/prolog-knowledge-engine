# Knowledge Engine for Game Recommendation

Academic project for the Logic and Discrete Mathematics course.

The goal is to build a knowledge engine in Prolog from a public games
dataset. The knowledge base answers questions through facts, logic rules,
and executable queries, working as a content-based symbolic recommender.

## Topic

A game recommendation system using Prolog.

The project uses attributes such as genre, price, rating, year, platform,
publisher, and popularity to recommend games through declarative rules.

## Data Source

Official dataset source:

- [Steam Games Dataset 2025 - Kaggle](https://www.kaggle.com/datasets/artermiloff/steam-games-dataset)

Source table used:

```text
games_march2025_cleaned.csv
```

This file is the only data source used in the knowledge base.

## Architecture

Main pipeline:

```text
Raw CSV dataset
-> field selection and cleaning in Python
-> processed CSV
-> automatic Prolog fact generation
-> knowledge base
-> logic rules
-> executable queries
```

## Folder Structure

```text
projeto/
|-- data/
|   |-- raw/
|   |   `-- games_march2025_cleaned.csv
|   `-- processed/
|       `-- games_clean.csv
|-- docs/
|   |-- arquitetura.md
|   |-- dataset.md
|   |-- decisoes.md
|   `-- perguntas.md
|-- etl/
|   |-- clean_dataset.py
|   |-- download_dataset.py
|   `-- generate_prolog.py
|-- prolog/
|   |-- generated/
|   |   `-- base_conhecimento.pl
|   |-- src/
|   |   |-- queries.pl
|   |   `-- regras.pl
|   `-- main.pl
|-- pyproject.toml
|-- uv.lock
`-- README.md
```

## File Responsibilities

### `data/raw/games_march2025_cleaned.csv`

Raw CSV file downloaded from Kaggle. It is the project's single source
table and must not be edited manually.

### `data/processed/games_clean.csv`

CSV processed by the ETL. Contains only the fields selected and
standardized for Prolog base generation.

### `etl/download_dataset.py`

Downloads `games_march2025_cleaned.csv` into `data/raw/`.

### `etl/clean_dataset.py`

Reads the raw CSV, selects the project fields, handles missing values,
standardizes values, and generates `data/processed/games_clean.csv`.

### `etl/generate_prolog.py`

Converts the processed CSV into Prolog facts and generates
`prolog/generated/base_conhecimento.pl`.

### `prolog/generated/base_conhecimento.pl`

Automatically generated file containing the knowledge base facts.

Example:

```prolog
nome(app_1145360, 'Hades').
genero(app_1145360, action).
preco(app_1145360, 73.99).
avaliacao(app_1145360, 98).
ano(app_1145360, 2020).
plataforma(app_1145360, windows).
publisher(app_1145360, supergiant_games).
popularidade(app_1145360, 251000).
```

### `prolog/src/regras.pl`

Contains the recommender's logic rules, such as:

- cheap game;
- well-rated game;
- popular game;
- recommended by genre and platform;
- best game of a genre;
- absolute highlight of the base.

### `prolog/src/queries.pl`

Contains executable queries for demonstrating the project. Besides the
five main queries, the file includes a query with declarative ordering
using `setof/3`.

### `prolog/main.pl`

The Prolog project's entry point. Loads the generated base, the rules,
and the queries.

### `docs/`

Supporting documentation:

- `dataset.md`: dataset origin and scope;
- `arquitetura.md`: project organization;
- `decisoes.md`: criteria adopted in the rules;
- `perguntas.md`: the assignment questions and their logic.

## Selected Fields

The project works with 9 fields, mixing qualitative and quantitative
variables:

| Field | Type | Usage |
|---|---|---|
| `game_id` | identifier | game key in the base |
| `nome` | qualitative | display |
| `genero` | qualitative | user preference |
| `preco` | quantitative | cost-benefit |
| `avaliacao` | quantitative | perceived quality |
| `ano` | quantitative | recency |
| `plataformas` | qualitative | compatibility |
| `publisher` | qualitative | editorial context |
| `popularidade` | quantitative | relevance in the base |

## How to Run

Sync the environment with `uv`:

```bash
uv sync
```

Download the raw CSV from Kaggle:

```bash
uv run python etl/download_dataset.py
```

Generate the processed CSV and the Prolog base:

```bash
uv run python etl/clean_dataset.py
uv run python etl/generate_prolog.py
```

Load the project in SWI-Prolog:

```bash
swipl -q -s prolog/main.pl
```

If you prefer to open the interpreter first:

```prolog
consult('prolog/main.pl').
```

## Main rules

Some of the base criteria:

- `jogo_barato/1`: price less than or equal to `20`;
- `jogo_preco_intermediario/1`: price between `20` and `50`;
- `jogo_bem_avaliado/1`: rating greater than or equal to `85`;
- `jogo_mal_avaliado/1`: rating less than or equal to `50`;
- `jogo_popular/1`: popularity greater than or equal to `5000`;
- `jogo_muito_popular/1`: popularity greater than or equal to `50000`;
- `jogo_recente/1`: year greater than or equal to `2022`.

## Project Queries

The queries below can be run directly in the Prolog prompt.

### Question 1

`action` games for `windows` recommended by the base.

Query name:

```prolog
recomendados_action_windows(Lista).
```

Inside the query:

```prolog
findall(Nome, (recomendado_por_genero_e_plataforma(Jogo, action, windows), nome(Jogo, Nome)), Lista).
```

Query result:

```prolog
Lista = ['Counter-Strike 2', 'Grand Theft Auto V Legacy', 'Team Fortress 2' | ...].
```

### Question 2

Which games have good cost-benefit.

Query name:

```prolog
recomendados_custo_beneficio(Lista).
```

Inside the query:

```prolog
findall(Nome-Preco-Nota, (recomendado_custo_beneficio(Jogo), nome(Jogo, Nome), preco(Jogo, Preco), avaliacao(Jogo, Nota)), Lista).
```

Query result:

```prolog
Lista = ['Counter-Strike 2'-0.0-86, 'Grand Theft Auto V Legacy'-0.0-87, 'Team Fortress 2'-0.0-89 | ...].
```

### Question 3

Which promising releases exist for `windows`.

Query name:

```prolog
lancamentos_promissores_windows(Lista).
```

Inside the query:

```prolog
findall(Nome-Ano, (recomendado_lancamento_promissor(Jogo, windows), nome(Jogo, Nome), ano(Jogo, Ano)), Lista).
```

Query result:

```prolog
Lista = ['Black Myth: Wukong'-2024, 'ELDEN RING'-2022, 'Baldur''s Gate 3'-2023 | ...].
```

### Question 4

What is the best `rpg` game according to the base criteria.

Query name:

```prolog
melhor_jogo_rpg(Nome, Nota, Popularidade).
```

Inside the query:

```prolog
melhor_do_genero(rpg, Jogo), nome(Jogo, Nome), avaliacao(Jogo, Nota), popularidade(Jogo, Popularidade).
```

Query result:

```prolog
Nome = 'Persona 4 Golden',
Nota = 97,
Popularidade = 64224.
```

### Question 5

Which games are absolute highlights of the base.

Query name:

```prolog
destaques_absolutos(Lista).
```

Inside the query:

```prolog
findall(Nome-Nota-Popularidade, (recomendado_destaque(Jogo), nome(Jogo, Nome), avaliacao(Jogo, Nota), popularidade(Jogo, Popularidade)), Lista).
```

Query result:

```prolog
Lista = ['Terraria'-97-1102434, 'Garry''s Mod'-96-985010, 'Black Myth: Wukong'-96-825621 | ...].
```

### Question 6

How a specific game is classified in the base.

Query name:

```prolog
classificacoes_black_myth_wukong(Lista).
```

Inside the query:

```prolog
setof(Classificacao, Jogo^(nome(Jogo, 'Black Myth: Wukong'), classificacao_jogo(Jogo, Classificacao)), Lista).
```

Query result:

```prolog
Lista = [bem_avaliado, destaque, excelente, muito_popular, popular, recente].
```

### Question 7

What is the worst `rpg` game according to the base criteria.

Query name:

```prolog
pior_jogo_rpg(Nome, Nota, Popularidade).
```

Inside the query:

```prolog
pior_do_genero(rpg, Jogo), nome(Jogo, Nome), avaliacao(Jogo, Nota), popularidade(Jogo, Popularidade).
```

Query result:

```prolog
Nome = 'Shallow Space',
Nota = 23,
Popularidade = 181.
```

The queries above are the same ones documented in
`prolog/src/queries.pl`, to make the SWI-Prolog demonstration easier.

## SWI-Prolog usage tips

- type `;` to ask for more answers when a query does not return a ready
  list;
- use `make.` to reload the files after a change;
- use `halt.` to exit the interpreter.

## Relation to the assignment

The project was structured to meet the course requirements:

- a single source table from a public dataset;
- between 6 and 10 selected fields;
- a mix of qualitative and quantitative attributes;
- ETL in Python;
- automatically generated Prolog base;
- questions answered with Prolog queries;
- rules that go beyond simple filters.
