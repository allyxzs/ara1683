# ARA 1683 · Explorador de Conceitos Quânticos

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

![demo](assets/demo.gif)

<img src="assets/logo.svg" width="150" alt="logo">

> Explica a dualidade onda–partícula pelo experimento da dupla fenda: espaçamento das franjas, energia do fóton e analogias honestas.

## O que faz

Espaçamento Δy = λ·L/d. Analogia é mapa, não território.

- Comprimento de onda (nm): `550`
- Separação das fendas (µm): `100`
- Distância da tela (m): `1`

Entradas da demo `[550, 100, 1]` → **Espaçamento das franjas = 5.5 mm**.

![print](assets/print.png)

![grafico](assets/grafico.svg)

## Como rodar

```sh
make serve   # http://127.0.0.1:16830
./bin/ara1683 demo
./bin/ara1683 calc exemplo/entrada.json
./bin/ara1683 grafico assets/grafico.svg
```

## API

`GET /api/health` → `{"ok":true,"agente":"ara1683","porta":16830}` · `GET /api/demo` · `POST /api/calc` com `{"x":…,"y":…,"z":…}`.

## Testes

```sh
make check   # testes + demo + diff do grafico + exemplo
```
Os testes cobrem a fórmula central, a página trilíngue (dicionários EN/PT/ES com chaves idênticas, seletor, preferência salva) e os três READMEs.

## Privacidade

Local e privado: escuta só em `127.0.0.1:16830`, só biblioteca padrão, zero dependências, sem CDN, sem telemetria, sem conta. A demo é determinística e offline (data de referência fixa 2026-12-18, entradas fictícias).

## Limites honestos

Local e privado: seus dados nunca saem desta máquina. Modelo educacional simplificado — as entradas não são validadas contra instrumentos reais e os resultados carregam a incerteza dos fatores declarados.

## License

MIT © 2026 allyxzs — see [LICENSE](LICENSE).
