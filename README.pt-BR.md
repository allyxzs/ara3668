# Estradas e rodovias · Estimador de altitude e esforço · ARA 3668

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Estima o esforço para viagens de estrada com modelo tipo Naismith: tempo, subida por km, índice de esforço e energia.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Estima o esforço para viagens de estrada com modelo tipo Naismith: tempo, subida por km, índice de esforço e energia. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Regra de Naismith: 1 hora por 5 km mais 1 hora por 600 m de subida, antes do terreno.
- Subida por km separa passeio de dia de montanha mais rápido que a distância.
- Energia aqui é estimativa de planejamento, não medida médica; coma e beba por sensação e horário.
- Carga conta: cada quilo extra é carregado em cada metro de subida.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:36680> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

Entradas (see `exemplo/entrada.json`):

- **Distância (km, seu número)** = `320.0`
- **Subida total (m)** = `900.0`
- **Descida total (m)** = `720`
- **Mochila / carga (kg)** = `8.0`

Saídas:

- **Tempo tipo Naismith (horas)**: `65.9`
- **Subida por km (m/km)**: `2.81`
- **Índice de esforço**: `333.8`
- **Energia estimada (kcal)**: `23421.0`

```console
$ ./bin/ara3668 demo
Roads & Highways Elevation & Effort Estimator
{"agent": "ara3668", "name": "Roads & Highways Elevation & Effort Estimator", "inputs": [320.0, 900.0, 720, 8.0], "result": [65.9, 2.81, 333.8, 23421.0]}
$ ./bin/ara3668 calculate 320.0 900.0 720 8.0 3
```

![Figura principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3668","port":36680}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus números nunca saem desta máquina.

## Limites honestos

Auxílio de planejamento, não navegação: este agente não tem mapa externo, GPS nem dados ao vivo - cada distância, escala, deslocamento e declinação é um número que você digita do seu mapa ou plano. A matemática de rota, rumo e esforço é exata para o modelo declarado (deslocamentos locais planos, esforço tipo Naismith), mas terreno real, clima, interdições e sua condição decidem o dia. Leve sempre mapa e bússola reais e confira fontes oficiais antes de ir.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo, variante, validação, página trilíngue, READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (36xx · Maps, Territories & Orientation).
