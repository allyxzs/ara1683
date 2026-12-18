# ARA 1683 · Quantum Concepts Explorer

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

![demo](assets/demo.gif)

<img src="assets/logo.svg" width="150" alt="logo">

> Explains wave–particle duality through the double-slit experiment: fringe spacing, photon energy and honest analogies.

## What it does

Fringe spacing Δy = λ·L/d. An analogy is a map, not the territory.

- Wavelength (nm): `550`
- Slit separation (µm): `100`
- Screen distance (m): `1`

Demo inputs `[550, 100, 1]` → **Fringe spacing = 5.5 mm**.

![print](assets/print.png)

![grafico](assets/grafico.svg)

## Run it

```sh
make serve   # http://127.0.0.1:16830
./bin/ara1683 demo
./bin/ara1683 calc exemplo/entrada.json
./bin/ara1683 grafico assets/grafico.svg
```

## API

`GET /api/health` → `{"ok":true,"agente":"ara1683","porta":16830}` · `GET /api/demo` · `POST /api/calc` with `{"x":…,"y":…,"z":…}`.

## Tests

```sh
make check   # tests + demo + grafico diff + example
```
Tests cover the core formula, the trilingual page (EN/PT/ES dictionaries with identical keys, selector, saved preference) and the three READMEs.

## Privacy

Local-first and private: binds only to `127.0.0.1:16830`, standard library only, zero dependencies, no CDN, no telemetry, no account. The demo is deterministic and offline (fixed reference date 2026-12-18, fictional inputs).

## Honest limits

Local and private: your data never leaves this machine. Simplified educational model — inputs are not validated against real instruments and results carry the uncertainty of the stated factors.

## License

MIT © 2026 allyxzs — see [LICENSE](LICENSE).
