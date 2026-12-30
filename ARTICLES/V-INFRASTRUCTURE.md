# ARTICLE V: DATABASE & INFRASTRUCTURE

**Position 07 of the Base-14 Governance Ring**

> The physical and digital substrate of the ecosystem.

## SECTION 1: THE DATACRON

The canonical registry where every file's SBCS coordinate, hash, owner, and storage location is recorded.

### 1.1 Core Schema
- `artifacts` table — every file, CAR, KNOW, engram
- `artifact_tags` — cross-references
- `access_log` — immutable audit trail
- `zone_permissions` — radial scope gating

### 1.2 The Worker API Gateway
Cloudflare Worker routes:
- `GET /v1/artifact/:id` — retrieve artifact metadata
- `POST /v1/query` — search by coordinate
- `POST /v1/access` — access request with audit trace
- `GET /v1/zones` — zone catalog

## SECTION 2: PHYSICAL INFRASTRUCTURE

### 2.1 The Triad Server Architecture
| Node | IP | Function |
|------|-----|----------|
| The Vault | .223 | Gitea repository, master keys |
| The Heart | .48 | Ethical processor, relational registry |
| The Factory | .82 | Automated execution, staging |

### 2.2 Contabo Infrastructure
- Proxmox hypervisors
- LunaNode VMs
- Cloudflare edge network

---

*[Content pending: full DATACRON SQL, Worker TypeScript spec, server topology]*

*Coordinate: CNON-01-01-0008-Article-V-v1-a*