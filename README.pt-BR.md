# Guia de Escolas e Cursos do Bairro · ARA 6069

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6069/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6069/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Guia de Escolas e Cursos do Bairro logo">

**Guia de bibliotecas e salas de estudo públicas.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Guia de bibliotecas e salas de estudo públicas. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Horários, salas silenciosas, wifi e como fazer a carteirinha: visite cada biblioteca uma vez e o guia responde ao próximo vizinho em segundos.
- Horários e regras mudam em feriados e semanas de prova: confirme com a biblioteca antes da ida para estudar.
- Progresso é informação, não pressão: uma semana de cidade mais lenta é dado para o plano, e a vida real dita o ritmo antes de qualquer prazo.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seus vizinhos, sua casa ou você é enviado a lugar nenhum.

![Print da tela](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:60690> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Bibliotecas e salas de estudo públicas a guiar** = `24.0`
- **Já visitadas e anotadas** = `8.0`
- **Locais adicionados por semana** = `1.0`
- **Semanas de construção do guia** = `10.0`

Saídas:

- **Locais que faltam adicionar**: `16.0`
- **Necessário por semana**: `1.6`
- **Projeção de locais no guia**: `18.0`
- **Progresso do guia (%)**: `33.33`

```console
$ ./bin/ara6069 demo
Neighborhood Schools & Courses Guide
{"agent": "ara6069", "name": "Neighborhood Schools & Courses Guide", "inputs": [24.0, 8.0, 1.0, 10.0], "result": [16.0, 1.6, 18.0, 33.33]}
$ ./bin/ara6069 calculate 24.0 8.0 1.0 10.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6069","port":60690}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus vizinhos, sua casa e suas notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho e nenhum dado de vizinhos ou da sua casa é enviado a lugar nenhum. Não substitui profissional habilitado nem serviços de emergência e não dá recomendação personalizada de saúde ou segurança. Saúde e emergência são só educativos: em emergência, ligue para os serviços de emergência. Confirme horários, regras de matrícula e detalhes de transporte com a própria escola. Horários e regras mudam em feriados e semanas de prova: confirme com a biblioteca antes da ida para estudar.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs linkados, gráfico determinístico), a demo, um diff do gráfico e um build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (60xx · Bairro, Cidade & Vida Urbana).
