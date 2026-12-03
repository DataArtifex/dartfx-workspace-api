# SPECIFICATIONS: `dartfx-workspace-api`

`dartfx-workspace-api` exposes the programmatic domain and **GraphFS** (Graph-Native Semantic Filesystem) capabilities of `dartfx-workspace` as a containerized FastAPI microservice with a canonical HTML web portal (`/ui`), AsyncAPI 3.0 event streams, and CloudEvents webhooks for **n8n** (`dartfx-n8n-nodes-workspace`) and AI agents.

## Core Requirements

1. **100% `dartfx-foo-api` Template Compliance**:
   - Hardened non-root Dockerfile (`dartfx/api-base:latest`), `docker-compose.yaml`, `ForwardedPrefixMiddleware`, dynamic `CORS_ORIGINS`, `/status` and `/healthz` probes.
2. **Dual Persistence Engine**:
   - SQLAlchemy 2.0 ORM supporting SQLite (`sqlite:///...`) and PostgreSQL (`postgresql+psycopg://...`).
3. **Multi-Layer Security & Fine-Grained ACLs**:
   - Macro 3-Tier Multi-Tenant Access:
     - Anonymous public access to a quota-limited ephemeral sandbox workspace (`visibility="public"`).
     - User/Team API keys for private and team workspaces (`visibility="private" | "team"`).
     - Admin API keys for space/workspace lifecycle, API key provisioning, KB wipes, and system diagnostics.
   - Fine-Grained GraphFS Resource ACLs & ABAC:
     - Distinguishes `READ_METADATA` (discovering graph nodes, FAIR Data Schemas, and summary profiles) from `READ_CONTENT` (downloading or running SQL on restricted datasets).
     - Enforces topology-driven **`referenced` immutability locks** (`in_degree > 0`, blocking deletion/overwrite of referenced resources).
4. **Full GraphFS Resource, Categorization, Versioning & Bundle Lifecycle**:
   - Physical directory listing (`data/`, `meta/`, `docs/`, `media/`, `code/`, `work/`, `other/`, and custom folders) plus virtualized GraphFS projections (`/@lineage/`, `/@by-classifier/`, `/@by-concept/`, `/@by-tag/`, `/@by-state/`, `/@products/`, `/@citations/`).
   - Polymorphic resources: local files, compressed containers (`.zip`, `.7z`, `.tar.gz`), single-file transparent space compression (`.zst`, `.gz`), external URLs/citations, API resources, and future database-backed locators.
   - Multi-dimensional categorization: semantic `classifiers`, SKOS controlled vocabulary `concepts`, and `tags`.
   - Dual-mode native versioning (`side_by_side` and `vaulted_head` via `prov:wasRevisionOf`).
   - Flexible `BundleResource` (Data Product) assembly with flat or custom virtual directory trees, standard package manifests (**FAIR Data Schema**, **RO-Crate**, **Frictionless Data Package**), and streaming ZIP downloads.
   - W3C PROV-O provenance inspection (`prov:Entity`, `prov:Activity`, and `SoftwareAgent` / `AIAgent` / `HumanAgent` attribution) and RDF serialization (`turtle`, `json-ld`, `xml`, `n3`).
5. **Parameterized Workflows & Multi-Protocol Async Jobs**:
   - Exposes the configurable GraphFS Workflow Engine (`GET /workspaces/{id}/workflows`, `POST /workspaces/{id}/workflows/{workflow_id}`) with typed user-adjustable input parameters.
   - Built-in progressive workflows including **`qsv-fairify`** (colocated QSV index, stats, moarstats, schema, frequency, and optional `describegpt` without transpose), **`readstat-extract`**, **`tocsv`**, **`fairschema-build`** (`fairschema-toolkit` bridge to DDI, DCAT, Croissant, CDIF), and compression/extraction workflows.
   - Supports REST `202` polling, SSE streams, WebSocket channels, CloudEvents Webhook callbacks (powering `dartfx-n8n-nodes-workspace`), and AsyncAPI 3.0 schema.
6. **Hierarchical Logging & Audit Trail**:
   - Cascading **System → Space → Workspace** logging configuration and immutable `.dartfx/logs/audit.jsonl` provenance/security audit trail.
7. **Canonical HTML Web Client (`/ui`)**:
   - Gateway-prefix-aware web UI covering physical and virtual GraphFS browsing, resource state badging (`referenced` 🔒 vs. `mutable` ✏️), categorization & lineage inspection, dynamic workflow parameter configuration drawers (`QSV-Fairify` and beyond), SPARQL/SQL querying, live SSE job monitoring, and admin governance.
