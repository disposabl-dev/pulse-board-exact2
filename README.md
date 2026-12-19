# Pulse Board (Exact 2)

Comparison engineering sprint & incident board built on **`disposabl-exact` (Exact 2)** to benchmark local & CI build times side-by-side against [`pulse-board-exact3`](https://github.com/disposabl-dev/pulse-board-exact3).

## Run
```sh
cd app
EXACT=/path/to/exact2 bun exact.mjs web-build --out dist
EXACT=/path/to/exact2 bun exact.mjs test web
```

## License
MIT
