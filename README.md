# Nairobi DIGIT Configs

Fresh dump of all DIGIT configuration from `naipepea.digit.org` (tenant: `ke.nairobi`).

**Dumped**: 2026-05-04

## Structure

```
mdms/
  schemas/           # 36 MDMS v2 schema definitions
  data/
    ke/              # Root tenant (ke) MDMS records
    ke/nairobi/      # City tenant (ke.nairobi) MDMS records
localization/        # Localization messages (en_IN, sw_KE)
workflow/            # PGR workflow business service definitions
accesscontrol/       # Access control roles
employees.json       # 52 employees (PII stripped)
boundaries.json      # Boundary tree (ADMIN hierarchy)
boundary-hierarchy.json  # Boundary hierarchy definition
```

## MDMS Data Summary

| Schema | ke (root) | ke.nairobi |
|--------|-----------|------------|
| ServiceDefs (PGR complaint types) | 37 | 38 |
| Department | 31 | 22 |
| Designation | 37 | 29 |
| IdFormat | 178 | 178 |
| ACCESSCONTROL-ROLEACTIONS | 384 | 384 |
| ACCESSCONTROL-ACTIONS-TEST | 253 | 253 |
| tenant.tenants | 12 | 4 |
| ThemeConfig | 1 | 1 |
| AutoEscalation | 8 | 8 |

## Localization Summary

| File | Messages |
|------|----------|
| rainmaker-common (en_IN, ke) | 1,791 |
| rainmaker-pgr (en_IN, ke) | 1,333 |
| rainmaker-hr (en_IN, ke) | 344 |
| rainmaker-common (en_IN, ke.nairobi) | 1,786 |
| rainmaker-pgr (en_IN, ke.nairobi) | 1,339 |
| rainmaker-common (sw_KE) | 1,787 |
| rainmaker-pgr (sw_KE) | 1,566 |

## Usage

These configs can be used to:
- Reproduce the Nairobi DIGIT environment on a fresh server
- Diff against Bomet or other deployments
- Track configuration drift over time
- Seed a new environment via MDMS v2 API or MCP tools
