## Getting Started

This page orients a new reader to Regress. It does not duplicate the [README](https://github.com/ssandy33/regress/blob/main/README.md) — it points to it, and surrounds it with the wiki context.

## What is Regress?

A self-hosted retail-trading research workbench that combines regression analysis, a wheel-strategy options scanner, and a trade journal in one product surface. See [[Project Overview|Project-Overview]] for the full picture.

This is a **personal-use** tool. It is not packaged for general consumption, has no marketing site, and ships under [Semantic Versioning](https://semver.org/) currently in the `0.x` line — interfaces may change between minor versions.

## Run it locally

The fastest path is Docker Compose. Full instructions live in the [README](https://github.com/ssandy33/regress/blob/main/README.md#quick-start-docker), but the short version is:

```bash
git clone https://github.com/ssandy33/regress.git
cd regress
cp backend/.env.example backend/.env
# Edit backend/.env with FRED_API_KEY, SCHWAB_APP_KEY, SCHWAB_APP_SECRET
docker-compose up --build
```

Then open `http://localhost:3000`.

For non-Docker setups, see [Development Setup](https://github.com/ssandy33/regress/blob/main/README.md#development-setup-without-docker) in the README.

## What you need before first run

- **FRED API key** (free) — required for economic / rates / housing data. [Get one here](https://fred.stlouisfed.org/docs/api/api_key.html).
- **Schwab developer credentials** — required for stock and options data. Register at [developer.schwab.com](https://developer.schwab.com).
- **Alpha Vantage API key** (optional, free tier) — used only for the earnings-calendar feature in the options scanner. [Get one here](https://www.alphavantage.co/support/#api-key).

If you have no credentials yet, you can still bring the app up — the Settings page surfaces source readiness, and most analysis modes will degrade gracefully with stale-data banners.

## First-run path

Once the app is running, a reasonable first-run path:

1. **Dashboard** (`/dashboard`) — confirms the app is alive and shows what data sources are connected.
2. **Settings** — connect FRED and Schwab. The wiki's [[Roadmap]] notes that this onboarding flow is fragmented today; expect to visit two places.
3. **Journal → Import** — if you have a Schwab account with options activity, try the importer. If it returns 0 trades, see the [Schwab Trader API issue](https://github.com/ssandy33/regress/issues/125) and use the [CSV import workaround](https://github.com/ssandy33/regress/pull/126) introduced in v0.5.0.
4. **Analysis** (`/analysis`) — run a linear or multi-factor regression on a ticker you care about.
5. **Options scanner** — explore CSP / CC opportunities filtered against capital, DTE, delta, and earnings buffers.

## Deploying to a server

Regress ships with a Caddy + Docker Compose deployment for a single VPS. See [Production Deployment](https://github.com/ssandy33/regress/blob/main/README.md#production-deployment) in the README — that section is the source of truth and is kept current with each release.

## Where to go next

- [[Project Overview|Project-Overview]] — what's built, what the gaps are, and the SWOT view.
- [[Roadmap]] — near, medium, and longer-term direction.
- [[Changelog]] — release-by-release history and known issues.
- [GitHub Issues](https://github.com/ssandy33/regress/issues) — bugs, feature requests, and active work.

## Reporting problems

This is a personal project; issues and PRs are welcome but cadence is best-effort. When filing a bug:

- Note the version (`/dashboard` footer or the running container tag).
- Include the relevant Schwab / FRED source state if data is involved.
- For import problems, attach the preview response shape if possible.

See [[Changelog]] for the most recent **Known issues** list — your bug may already be tracked.
