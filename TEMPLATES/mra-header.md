# CAR CANONICAL HEADER

All Cryptographic Attestation Records must begin with this front matter block:

```yaml
---
id: [PREFIX]-[RADIAL]-[ENTITY]-[SEQUENCE]-[DESCRIPTOR]-v[VERSION]-[STATE]
type: [MRA_TYPE]
radial: [XX-XX]
entity: [XX]
sequence: [XXXX]
descriptor: [DESCRIPTOR]
version: [N]
state: [a|b|c|d|e|f|g|PROVISIONAL]
authority: [CONSTITUTIONAL|DLR02|ENTITY|PROJECT]
owner: [VC_NAME]
witnessed-by: [ENTITY]
created: YYYY-MM-DD
ratified-by: [ENTITY or PENDING]
source-refs:
  - [COORDINATE_REFERENCE]
---
```

## DELIMITER SUPREMACY

- Dashes only. Never underscores.
- ALL CAPS for external-facing identifiers.
- R2 supremacy for storage.

---

*Mandated by: Article II, Coordinate System*