# ARA 1683 · Explorador de Conceptos Cuánticos

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

![demo](assets/demo.gif)

<img src="assets/logo.svg" width="150" alt="logo">

> Explica la dualidad onda–partícula con el experimento de doble rendija: espaciado de franjas, energía del fotón y analogías honestas.

## Qué hace

Espaciado Δy = λ·L/d. La analogía es un mapa, no el territorio.

- Longitud de onda (nm): `550`
- Separación de rendijas (µm): `100`
- Distancia de la pantalla (m): `1`

Entradas de la demo `[550, 100, 1]` → **Espaciado de franjas = 5.5 mm**.

![print](assets/print.png)

![grafico](assets/grafico.svg)

## Cómo ejecutarlo

```sh
make serve   # http://127.0.0.1:16830
./bin/ara1683 demo
./bin/ara1683 calc exemplo/entrada.json
./bin/ara1683 grafico assets/grafico.svg
```

## API

`GET /api/health` → `{"ok":true,"agente":"ara1683","porta":16830}` · `GET /api/demo` · `POST /api/calc` con `{"x":…,"y":…,"z":…}`.

## Pruebas

```sh
make check   # pruebas + demo + diff del gráfico + ejemplo
```
Las pruebas cubren la fórmula central, la página trilingüe (diccionarios EN/PT/ES con claves idénticas, selector, preferencia guardada) y los tres README.

## Privacidad

Local y privado: escucha solo en `127.0.0.1:16830`, solo biblioteca estándar, cero dependencias, sin CDN, sin telemetría, sin cuenta. La demo es determinista y offline (fecha de referencia fija 2026-12-18, entradas ficticias).

## Límites honestos

Local y privado: tus datos nunca salen de esta máquina. Modelo educativo simplificado — las entradas no se validan contra instrumentos reales y los resultados llevan la incertidumbre de los factores declarados.

## License

MIT © 2026 allyxzs — see [LICENSE](LICENSE).
