# Nairobi localization seed

Snapshot of the live `rainmaker-pgr` localization on https://naipepea.digit.org for tenant `ke.nairobi`. Two locales — `en_IN` (the configured "English" locale, kept as `en_IN` because both the DIGIT bundle and `common-masters.StateInfo.languages` ship that code) and `sw_KE` (Swahili).

## Layout

```
localization/
  en_IN/
    rainmaker-pgr.json
  sw_KE/
    rainmaker-pgr.json
```

Each file is a flat JSON array of `{code, message, module, locale}` records — same shape that `POST /localization/messages/v1/_upsert` accepts in its `messages` field. Sorted alphabetically by `code` for clean diffs.

## How to re-seed a fresh tenant

```bash
TOKEN=...   # employee/admin OAuth token

for loc in en_IN sw_KE; do
  curl -sS -X POST "https://<host>/localization/messages/v1/_upsert" \
    -H "Content-Type: application/json" \
    --data @<(jq -c '{RequestInfo:{authToken:env.TOKEN,apiId:"Rainmaker"},tenantId:"ke.nairobi",messages:.}' \
                "$loc/rainmaker-pgr.json")
done

# Cache is per-tenant in-memory; bust it after a write or _search returns stale data.
curl -sS -X POST "https://<host>/localization/messages/cache-bust" \
  -H "Content-Type: application/json" -d '{"RequestInfo":{"authToken":"'$TOKEN'","apiId":"X"}}'
```

## How to refresh from a live tenant

```bash
for loc in en_IN sw_KE; do
  curl -sS -X POST "https://<host>/localization/messages/v1/_search?tenantId=ke.nairobi&module=rainmaker-pgr&locale=$loc" \
    -H "Content-Type: application/json" \
    -d '{"RequestInfo":{"authToken":"'$TOKEN'","apiId":"X"}}' \
    | jq '.messages | sort_by(.code) | map({code, message, module, locale})' \
    > "$loc/rainmaker-pgr.json"
done
```

## Notes

- The `localePrefix` in MDMS-driven dropdowns (e.g. `RejectionReasons`) is concatenated with the master record's value via `localePrefix + "_" + code`, so when the prefix already ends with `_` you get a **double underscore** in the lookup key (e.g. `CS_REJECTION__OUTSIDE_JURISDICTION`). That's not a typo. Single-underscore variants of those keys do nothing and are not seeded here.
- Other modules (`rainmaker-common`, `digit-ui`, `digit-tenants`, `rainmaker-ke`, `rainmaker-boundary-admin`) ship from upstream CCRS / DIGIT-Core seeds and are not duplicated here. If a Nairobi-specific override is ever needed for those modules, mirror this layout.
