# Desensitization record

This document summarizes how credentials, internal addresses and platform-specific
infrastructure were removed or externalized when preparing the standalone
open-source release of PlantDoctor.

No real credential, internal host address, private repository coordinate or
institution-specific secret appears in this repository or its commit history.
Original values are never reproduced here, even as examples.

---

## 1. Principles

Three rules were applied throughout the standalone release:

| Rule | Scope |
|---|---|
| **Remove** | Platform infrastructure not required by the diagnostic workflow (internal registry, configuration center, private build parent, unused third-party integrations, internal demo accounts). |
| **Externalize** | Runtime values required in `prod` (database connection and external recognition service endpoints/credentials) are read strictly from environment variables with empty defaults. |
| **Clean history** | The public standalone repository was initialized as a fresh, self-contained codebase rather than carrying over internal platform history. |

---

## 2. Summary of desensitized items

| Category | Handling in standalone release | Runtime configuration (`prod`) |
|---|---|---|
| Database credentials | Removed from all `application*.yml` files; default `mock` profile uses embedded H2 | `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` |
| Platform middleware (service registry, configuration center, RPC, graph store) | Removed together with platform-specific modules (see `README.md` Section 9) | None required |
| General recognition service credentials and endpoints | Removed from configuration and source; provider is referenced generically as `remote` | `RECOGNITION_BASE_URL`, `RECOGNITION_TOKEN_PATH`, `RECOGNITION_PREDICT_PATH`, `RECOGNITION_CLIENT_ID`, `RECOGNITION_CLIENT_SECRET` |
| Dedicated recognition endpoint and license (retained `CORN`/`SOYBEAN` path) | Removed from source code; no default URL or license literal exists | `CORN_SOY_URL`, `CORN_SOY_LICENSE` |
| Upload callback base URL | Externalized so local paths are never sent to an external endpoint | `PLANTDOCTOR_PUBLIC_BASE_URL` |
| Private Maven parent POM and local/internal artifacts | Replaced by `spring-boot-starter-parent` 3.3.5 and Maven Central dependencies only | None required |
| Internal VCS remotes, demo accounts and personal identifiers | Omitted; authentication is handled at the institutional platform layer in production | None required |

In `prod` mode, any missing required environment variable fails explicitly rather
than falling back to a hard-coded default or to mock fixtures. See `.env.example`
for the complete list of supported variables.

---

## 3. Verification checks

The following commands can be run from the repository root to verify that no
private IP literals or non-placeholder credentials are present in tracked files
(each command should return no unexpected matches):

```bash
# Check for private IPv4 literals
grep -rnE "(^|[^0-9])(10|172\.(1[6-9]|2[0-9]|3[01])|192\.168)\.[0-9]{1,3}\.[0-9]{1,3}" . \
  --exclude-dir=target --exclude-dir=.git

# Check for credential-like keys assigned non-placeholder values
grep -rniE "(password|passwd|secret|access[_-]?key|api[_-]?key|client[_-]?id|license)\s*[:=]\s*[^$<{\s]" . \
  --exclude-dir=target --exclude-dir=.git --exclude=README.md \
  --exclude=AI_SERVICE.md --exclude=DESENSITIZATION.md --exclude=KNOWLEDGE_BASE.md
```

The documentation files are excluded in the second command only because they list
the *names* of environment variables rather than secret values. Before tagging a
release, also ensure that `.env` and `target/` remain untracked (as configured in
`.gitignore`).
