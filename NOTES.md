## Contents
- `minmatar-org/`: shallow clone of https://github.com/minmatarfleet/minmatar.org at commit `b6a76b7` (2026-12-01). Moved here from `%TEMP%\minmatar-org`.

## Open item
Read-only study of minmatar.org for data to use in a dashboard. The owner picked 12 pages:
industry orders, products, blueprints, loyalty, fitting orders, freight calculator, buyback, market ops,
doctrines, fittings, universe locations, account notifications.

API index found: committed `openapi.json` in the clone, and the live `api.minmatar.org/api`.
Most GETs are open; some need the site JWT (`auth_token` cookie, no expiry).