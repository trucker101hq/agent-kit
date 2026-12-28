---
name: find-cdl-school
description: Find US CDL (commercial driver's license) schools that accept the public near a city or ZIP code, using Trucker101's daily copy of the FMCSA Training Provider Registry. Use when someone wants truck driving school, CDL training, or Class A/B, passenger or school bus training near them.
---

# Find a CDL school

Most locations on the federal registry train only a company's own employees. Trucker101 separates out the ones that accept the public.

## With MCP

Connect to `https://trucker101.com/mcp` (streamable HTTP, no sign-in) and call `search_cdl_schools`:

- `location`: ZIP code or city with state, such as `Houston, TX`. A state alone does not work.
- `license_class`: `A`, `B`, `P` (passenger), `S` (school bus) or `H` (hazmat).
- `road_training`: `true` for schools that report behind-the-wheel training on public roads. Hazmat is theory only, so leave this out with `H`.
- `radius_mi`: default 50. Widen it if nothing comes back.

## Without MCP

1. `GET https://trucker101.com/api/v1/geo/resolve?q=Houston,%20TX` and take `items[0]`.
2. `GET https://trucker101.com/api/v1/schools?lat=LAT&lng=LNG&radius_mi=50&class=A&training=road&limit=10`.

Each school's page is `https://trucker101.com/school/SLUG/`. Add `.md` in place of the last slash for markdown.

## When you answer

- Link each school's Trucker101 page and give its distance and phone number.
- Say that training details are self-reported by providers.
- If `previously_removed` is true, say so. It means a location with that name and ZIP was once removed from the registry.
- Tell the person to confirm the school at https://tpr.fmcsa.dot.gov/ and get the total price in writing before paying. The registry has no prices.
