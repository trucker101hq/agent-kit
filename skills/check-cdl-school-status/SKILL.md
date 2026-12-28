---
name: check-cdl-school-status
description: Check whether a CDL school or training provider is on the FMCSA Training Provider Registry, under review, or was removed. Use before someone pays or enrolls, or when they ask if a truck driving school is legitimate or approved.
---

# Check a CDL school's registry status

First-time Class A and B applicants must finish entry-level driver training with a provider on the federal registry (49 CFR 380.609).

1. Call `check_school_status` on `https://trucker101.com/mcp` with the school's `name` and, if known, its two-letter `state`. Without MCP: `GET https://trucker101.com/api/v1/schools/search?q=NAME&state=TX`.
2. Match on city and ZIP, not only the name. Many schools have similar names.
3. For one location's history, call `get_school` with its `slug`.

## Reading the result

- `on_registry`: locations listed now. `registry_status` can be `active` or `in_review`.
- `open_to_public: false`: the location trains only its own employees.
- `removed`: locations FMCSA has taken off the registry, with the date and stated reason. A school can appear in both lists if it registered again.
- No match does not prove a school is unregistered. It may be listed under a legal name.

Do not call a school fraudulent because it was removed; report the date and reason as given. The data is updated daily, so send the person to https://tpr.fmcsa.dot.gov/ for the current status.
