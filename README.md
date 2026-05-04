# Prometheus Monitoring Setup

This repository contains a simple Prometheus setup for scraping metrics from multiple endpoints.

## What is included

- `prometheus.yml` - Prometheus configuration file
- `prometheus.exe` / `promtool.exe` - Prometheus binaries (not recommended to commit to GitHub)
- `LICENSE`, `NOTICE`

## Prometheus scrape targets

The current configuration scrapes:

1. `prometheus` job: Prometheus scraping itself on `localhost:9090`
2. `demo` job: three demo targets on `demo.promlabs.com` ports `10000`, `10001`, and `10002`
3. `engeniusam` job: attempts to scrape `https://engeniusam.github.io/engeniusam-w-zone/metrics`

The screenshot below shows the Prometheus target status page with four endpoints configured.

![Prometheus scrape targets](image.png)

> Note: the `engeniusam` target is expected to be `DOWN` if the endpoint does not expose Prometheus metrics.

## Run Prometheus

From the repository root on Windows, run:

```powershell
.\prometheus.exe --config.file=prometheus.yml
```

Then open the Prometheus UI at:

```
http://localhost:9090
```

## Best practices

- Do not commit `prometheus.exe` or other binary files to GitHub.
- Use a `.gitignore` file to exclude `.exe`, `.log`, and `data/` directories.
- Keep only configuration and documentation in the repository.

## If you want to push this project to GitHub

Add a `.gitignore` with entries like:

```gitignore
prometheus.exe
promtool.exe
data/
*.exe
```

Then commit and push only the config files and docs.
