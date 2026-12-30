# PlantDoctor

Knowledge-enhanced diagnostic tool for crop pests, diseases and weeds.

This repository contains the standalone reference implementation of the diagnostic
workflow described in the paper: a user selects a diagnostic category and uploads
an image, the request is routed to the matching recognition contract, the returned
label is linked to a structured knowledge record, and the full transaction is
written to an access log.

The deployed PlantDoctor service currently exposes **8 diagnostic categories**
(five crops and three pest/weed categories) in its user interface. The standalone
implementation reproduces the workflow, routing table, JSON contracts, knowledge
lookup rule and access logging, and runs offline with no external service or
credentials. It is not a copy of the institutional platform hosting the production
service; see [Relationship to the production deployment](#9-relationship-to-the-production-deployment).

- Repository: <https://github.com/yanfangwang05/plantdoctor>
- Hosted live service: <https://www.agriknow.cn/app/assisting/diseases.html>
- License: MIT

---

## 1. Quick start

Requirements: **JDK 17** and **Maven 3.9+**. Nothing else is required for the
default offline profile—no database, no service registry, no message broker and no
image-recognition account.

```bash
git clone https://github.com/yanfangwang05/plantdoctor.git
cd plantdoctor
mvn clean package
java -jar target/plantdoctor-1.0.0.jar
```

Then open <http://localhost:8080>. The demo page lists the diagnostic categories,
lets you upload an image, and displays the returned label, linked knowledge record
and recent access log.

Expected startup output in the default offline (`mock`) profile:

```text
The following 1 profile is active: "mock"
Tomcat started on port 8080 (http)
Started PlantDoctorApplication in 2.1 seconds
Mock recognition fixtures loaded: 0 by hash, 13 by file name, 10 category defaults
```

Health check:

```bash
curl http://localhost:8080/actuator/health
# {"status":"UP"}
```

Command-line diagnosis using a bundled sample image:

```bash
curl -F "cropType=WHEAT" -F "file=@samples/wheat_rust.jpg" \
     http://localhost:8080/api/diagnosis
```

Full offline verification (build, startup, 25 HTTP assertions, shutdown):

```bash
./scripts/smoke-test.sh
```

---

## 2. Repository layout

```text
pom.xml                       Spring Boot 3.3.5, JDK 17, Maven Central artifacts only
.env.example                  Environment variable template for remote/prod deployment
src/main/java/cn/caas/plantdoctor/
  domain/InsectCropType       Diagnostic category routing table (enumeration)
  controller/                 HTTP endpoints (/api/diagnosis, /api/knowledge, /api/crop-types, /api/meta)
  service/RecognitionService  Pluggable recognition provider boundary (mock | remote | custom)
  service/KnowledgeService    Knowledge lookup boundary
  repository/                 Access-log persistence
  util/FileStorageUtil        Upload validation and safe renaming
src/main/resources/
  application.yml             Base configuration (default profile: mock)
  application-mock.yml        Offline demo/test profile (H2 + fixtures)
  application-prod.yml        Production profile (MySQL + external recognition service)
  schema.sql, data.sql        In-memory schema and 24 seed knowledge records
  mock/recognition.json       Fixture responses for offline workflow verification (not a model)
  static/index.html           Self-contained demo web page (no external assets)
docs/
  AI_SERVICE.md               External recognition API contracts (credentials omitted)
  KNOWLEDGE_BASE.md           Knowledge table schema, lookup rule and boundaries
  DESENSITIZATION.md          Record of credential and platform desensitization
samples/                      Sample images for local workflow verification
evaluation/                   Evaluation script, test manifest and label mapping (see Section 7)
scripts/smoke-test.sh         End-to-end offline HTTP verification script
```

---

## 3. Diagnostic workflow

```text
image + category (multipart/form-data: file, cropType)
      |
      v
[ routing ]  category -> provider identifier (InsectCropType)
      |
      +--> general path   (8 exposed categories)       POST crop_id + image URL
      +--> dedicated path (2 retained code categories) multipart imageType + bytes
      |
      v
[ label + confidence ]
      |
      v
[ knowledge linkage ]  zh_name exact match, then zh_alias_name containment
      |
      v
[ access log ]  label, confidence, provider, matched flag, raw response
```

### 3.1 Diagnostic categories and routing table

The deployed PlantDoctor interface exposes **8 diagnostic categories**: five crops
(Apple, Citrus, Grape, Rice, Wheat) and three pest/weed categories (Insect pest,
Fall armyworm, Grass weed). All 8 exposed categories are served by the general
recognition contract.

Two additional crop entries (`SOYBEAN` and `CORN`, routed to a separate dedicated
contract) are retained in the `InsectCropType` enumeration, fixtures and automated
tests to preserve the dual-contract routing architecture for future activation;
they are not exposed in the current production interface and are excluded from the
8-category quantitative evaluation reported in the paper.

| Category | Chinese | UI status | Path | Provider identifier |
|---|---|---|---|---|
| `APPLE` | 苹果 | Exposed | general | `crop_id=123` |
| `CITRUS` | 柑橘 | Exposed | general | `crop_id=1` |
| `GRAPE` | 葡萄 | Exposed | general | `crop_id=127` |
| `RICE` | 水稻 | Exposed | general | `crop_id=132` |
| `WHEAT` | 小麦 | Exposed | general | `crop_id=131` |
| `INSECT` | 虫体 | Exposed | general | `crop_id=143` |
| `YEE` | 草地贪夜蛾 | Exposed | general | `crop_id=142` |
| `GRASS` | 杂草 | Exposed | general | `crop_id=2` |
| `SOYBEAN` | 大豆 | Retained in code (not exposed in current UI) | dedicated | `imageType=15` |
| `CORN` | 玉米 | Retained in code (not exposed in current UI) | dedicated | `imageType=14` |

`InsectCropType` is the single source of truth in code and can be inspected at
runtime via `GET /api/crop-types`.

### 3.2 Recognition contracts

Both recognition contracts belong to a licensed commercial provider and are
documented, without credentials or vendor URLs, in [docs/AI_SERVICE.md](docs/AI_SERVICE.md).
The general contract exchanges client credentials for a bearer access token
(cached for 23 hours, one hour short of its stated lifetime) and submits an image
reference; the dedicated contract submits image bytes as multipart form data with
an institution-issued license string.

The provider returns a Chinese pest, disease or weed label and, on the general
path, a confidence score. It does not return a taxonomy code or a structured
knowledge record, which is why the knowledge linkage step follows recognition.

### 3.3 Knowledge linkage

Knowledge linkage is a deterministic name-based lookup, not semantic retrieval or
open-set reasoning:

1. exact match on the canonical Chinese name (`zh_name`);
2. otherwise containment match on the alias column (`zh_alias_name`).

When multiple records share an alias, the first matched row is returned. When a
returned label has no matching knowledge record, the response returns the label
and confidence without treatment advice (`diseaseData` empty) and records
`knowledgeMatched=false` in the access log, preventing unmatched labels from being
paired with arbitrary control measures. Details and boundaries are documented in
[docs/KNOWLEDGE_BASE.md](docs/KNOWLEDGE_BASE.md).

---

## 4. HTTP API

Every JSON endpoint returns the same envelope:

```json
{"success": true, "message": null, "data": {...}}
```

| Method | Path | Parameters | Purpose |
|---|---|---|---|
| GET | `/api/crop-types` | – | Routing table from `InsectCropType` |
| GET | `/api/meta` | – | Version, active recognition mode, category count |
| POST | `/api/diagnosis` | `file`, `cropType` (`multipart/form-data`) | Full diagnostic workflow |
| GET | `/api/knowledge` | `name` | Knowledge lookup without recognition |
| GET | `/api/diagnosis/logs` | `limit` (default 20, max 200) | Recent access log entries |
| GET | `/actuator/health` | – | Liveness check |

`cropType` accepts the numeric code, upper-case key (`WHEAT`) or English display
name (`Wheat`). Unknown categories and non-image uploads are rejected before
storage.

Example diagnosis response:

```json
{
  "success": true,
  "message": null,
  "data": {
    "diagnosis": {
      "insectName": "小麦条锈病",
      "trustLevel": 0.9899,
      "provider": "mock"
    },
    "diseaseData": {
      "zhName": "小麦条锈病",
      "hazardSymptoms": "...",
      "preventionMethods": "..."
    },
    "logId": "9f1c..."
  }
}
```

`diseaseData` is empty when the label matches no knowledge record. Column names
are converted from `snake_case` to `camelCase` so the payload shape matches the
production service.

---

## 5. Configuration

### 5.1 Profiles

| Profile | Database | Recognition provider | Intended use |
|---|---|---|---|
| `mock` (default) | Embedded H2 (initialized at startup) | Bundled fixtures | Offline workflow verification, demos, unit/smoke tests |
| `prod` | MySQL (`spring.sql.init.mode=never`) | Configured external provider | Live deployment with authorized credentials |

```bash
java -jar target/plantdoctor-1.0.0.jar                              # mock (offline)
java -jar target/plantdoctor-1.0.0.jar --spring.profiles.active=prod # prod (live)
```

`prod` disables SQL schema initialization (`spring.sql.init.mode=never`) so it
never overwrites an existing production knowledge database. In `prod`, missing
credentials produce an explicit error rather than silently falling back to mock
fixtures.

### 5.2 Environment variables

Copy `.env.example` to `.env` and set only the variables required for your
deployment. All variables are optional in the default `mock` profile.

| Variable | Required when | Meaning |
|---|---|---|
| `RECOGNITION_BASE_URL`, `RECOGNITION_TOKEN_PATH`, `RECOGNITION_PREDICT_PATH` | `remote` mode, general path | External recognition endpoint addresses |
| `RECOGNITION_CLIENT_ID`, `RECOGNITION_CLIENT_SECRET` | `remote` mode, general path | Vendor-issued client credentials |
| `CORN_SOY_URL`, `CORN_SOY_LICENSE` | `remote` mode, retained dedicated path | Dedicated endpoint address and license string |
| `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` | `prod` profile | MySQL connection parameters |
| `PLANTDOCTOR_UPLOAD_DIR` | Optional | Local upload storage path (default `./uploads`) |
| `PLANTDOCTOR_PUBLIC_BASE_URL` | `remote` mode, general path | Public base URL exposing `/uploads/**` when the external API fetches images by URL |

No credentials, secrets or vendor URLs are committed to the repository,
`application*.yml` or test fixtures.

---

## 6. Reproducing the workflow vs. evaluating live diagnostic performance

Because the underlying production recognition API is a paid, institution-licensed
commercial service, credentials cannot be redistributed in an open-source
repository. Independent researchers have three clear options depending on their
goal:

### 6.1 Offline workflow verification (`mock` profile)

The default `mock` profile replaces only the recognition provider while running
the real routing, validation, knowledge linkage, HTTP API and logging code.

**Labels in `src/main/resources/mock/recognition.json` are fixed fixtures, not
model predictions:**

- Lookup order is SHA-256 hash → file name → category default.
- Fixtures do not inspect image content.
- Accuracy, precision, recall or F1 computed in `mock` mode is meaningless and
  must never be reported as diagnostic performance.

### 6.2 Live diagnostic performance testing via the hosted PlantDoctor service

To test real end-to-end diagnostic performance without holding commercial vendor
credentials, independent researchers can submit test images directly through the
publicly accessible hosted PlantDoctor service:

- **Hosted web interface:** <https://www.agriknow.cn/app/assisting/diseases.html>

The hosted deployment is backed by the licensed commercial recognition service
and the full production knowledge base. Both the hosted service and this
standalone release accept `multipart/form-data` requests with the same `file` and
`cropType` input fields (the standalone release exposes `POST /api/diagnosis`,
while the hosted institutional platform mounts the endpoint under its platform
path). Because recognition depends on an external commercial service whose models
and network conditions may evolve over time, live metrics observed on future runs
may differ slightly from the snapshot reported in the paper.

### 6.3 Local live deployment or integrating an alternative/local model

Researchers who prefer local execution with real models can either:

1. **Use authorized vendor credentials:** configure the environment variables in
   `.env.example` and start with `--spring.profiles.active=prod`; or
2. **Plug in a local or alternative recognition provider:** implement the single
   `RecognitionService` interface (`providerId()` and `recognize(Path, String, InsectCropType)`)
   and register it via `plantdoctor.recognition.mode`. No changes to controllers,
   routing, knowledge lookup or access logging are required. Returned labels
   should use Chinese names compatible with `zh_name` / `zh_alias_name` in the
   knowledge table. See [docs/AI_SERVICE.md](docs/AI_SERVICE.md) Section 6.

---

## 7. Quantitative evaluation and reproducibility materials

In the paper, live end-to-end evaluation was conducted sequentially on **493 test
images** across the **8 exposed diagnostic categories** (133 fine-grained labels)
through the deployed PlantDoctor service, yielding:

- **Valid responses:** 492 / 493 (99.8%; 1 HTTP transport failure in Apple)
- **Detection rate:** 96.5% (475 / 492; 17 returned `unrecognized`)
- **Micro-Precision:** 83.6% (397 / 475)
- **Micro-Recall:** 80.7% (397 / 492)
- **Micro-F1:** 82.1%
- **End-to-end latency:** median 6.11 s, mean 8.64 s (range 0.73–69.21 s)

Because part of the 493-image evaluation set originates from field diagnosis
records and third-party image collections, the complete image archive cannot be
redistributed due to privacy, copyright and platform restrictions. To support
transparent verification of the evaluation protocol and metric calculation, the
`evaluation/` directory provides:

- `evaluation/eval_accuracy.py` — evaluation and metric computation script
  (detection rate, per-category accuracy, micro-precision, micro-recall, micro-F1
  and latency statistics);
- `evaluation/test_manifest.csv` — metadata manifest for the evaluated dataset
  (category and reference labels);
- `evaluation/label_mapping.csv` — label equivalence/mapping table used during
  scoring;
- `samples/` — publicly shareable sample images for verifying the workflow.

---

## 8. Automated tests

```bash
mvn test                 # 15 unit and Spring MVC workflow tests
./scripts/smoke-test.sh  # build, start packaged jar, 25 HTTP assertions, stop
```

Both suites run completely offline and deterministically without network access.
`scripts/smoke-test.sh` verifies:

| Check | Purpose |
|---|---|
| `/actuator/health` responds `UP` | Artifact starts with no external DB or credentials |
| `/api/crop-types` serves the routing table | Published routing table matches code |
| General and dedicated paths diagnose end to end | Both recognition contracts and linkage are wired |
| Alias label resolves to canonical record | Fallback to `zh_alias_name` works |
| Unknown label is reported unmatched | Unmatched labels suppress treatment advice |
| Unknown category and non-image are rejected | Validation runs before storage |
| Requests appear in `/api/diagnosis/logs` | Access log captures both matched and unmatched requests |

---

## 9. Relationship to the production deployment

The deployed service runs inside an institutional platform (AIKS). This repository
re-implements the diagnostic workflow as a clean, standalone Spring Boot service:

| Production platform component | Standalone replacement |
|---|---|
| Internal parent POM and private artifacts | `spring-boot-starter-parent` 3.3.5, Maven Central only |
| Dubbo RPC knowledge service | `KnowledgeService` interface + local JDBC (`JdbcTemplate`) |
| Nacos configuration and service registry | `application*.yml` and environment variables |
| MyBatis-Plus | Spring `JdbcTemplate` |
| Beetl templates and platform static bundle | Single self-contained `static/index.html` |
| `system`-scoped local jars | None; builds cleanly on any machine with JDK 17 + Maven 3.9+ |

Preserved faithfully from the deployed system: the category routing table, both
external recognition contracts, the name/alias knowledge lookup rule, the camelCase
JSON response structure and the access-log schema.

---

## 10. Data and knowledge base

- **Seed data in this repository:** `schema.sql` and `data.sql` initialize an
  in-memory H2 table with 24 hand-written example records sharing the exact column
  schema of the production table (`caas_diseases_pests_agridata`). These seed rows
  are for workflow verification only and cannot be used to evaluate retrieval
  coverage.
- **Production knowledge base:** The deployed service uses 4,938 standardized
  records drawn from the Crop Pest, Disease and Weed Database of the Agricultural
  Academic Service Platform
  (<https://agri.nais.net.cn/specialtyresources/list19-1.html>, maintained by the
  Agricultural Information Institute of the Chinese Academy of Agricultural
  Sciences; full access requires platform registration). The platform database
  compiles entries from multiple specialized plant-protection collection sources,
  consolidates duplicates by canonical name, and checks control measures against
  officially published CAAS plant protection guidelines with manual expert review.
  It is an institutional asset and is not redistributed here; see
  [docs/KNOWLEDGE_BASE.md](docs/KNOWLEDGE_BASE.md).

---

## 11. Desensitization

All credentials, internal hostnames and institution-specific identifiers were
removed or externalized to environment variables. The complete record is in
[docs/DESENSITIZATION.md](docs/DESENSITIZATION.md). No real secrets appear in the
repository or its commit history.

---

## 12. License and contact

Released under the **MIT License**; see [LICENSE](LICENSE). The license applies to
the source code in this repository and does not grant rights to the third-party
commercial recognition services or the institutional production knowledge base.

Questions and issue reports: please open an issue on
<https://github.com/yanfangwang05/plantdoctor/issues>.

---

## 中文快速开始

- **运行环境**：JDK 17 + Maven 3.9+（默认离线 `mock` 模式无需数据库、注册中心或识别服务账号）。
- **在线托管测试入口**：<https://www.agriknow.cn/app/assisting/diseases.html>（可直接提交图像体验真实识别与知识关联效果，无需商业识别凭证）。

```bash
git clone https://github.com/yanfangwang05/plantdoctor.git
cd plantdoctor
mvn clean package
java -jar target/plantdoctor-1.0.0.jar      # 默认 mock 模式
```

浏览器打开 <http://localhost:8080>，选择诊断类别并上传图像，即可验证完整流程：
类别路由 → 识别标签 → 知识关联 → 访问日志。

命令行验证：

```bash
curl -F "cropType=WHEAT" -F "file=@samples/wheat_rust.jpg" http://localhost:8080/api/diagnosis
./scripts/smoke-test.sh          # 编译 + 启动 + 25 项 HTTP 断言 + 自动关闭
```

使用与复现说明：

1. **诊断类别口径**：当前生产服务界面对外开放 **8 个诊断类别**（苹果、柑橘、葡萄、水稻、小麦、虫体、草地贪夜蛾、杂草，均走通用识别契约）；代码中保留 `SOYBEAN`（大豆）与 `CORN`（玉米）两个专用契约枚举项及测试样例用于架构兼容与后续扩展，未在当前生产界面开放，也不纳入论文的 8 类定量评估。
2. **`mock` 模式边界**：`mock/recognition.json` 中的标签为固定预置样例而非模型预测，仅用于离线流程验证；不得使用 `mock` 模式结果计算准确率、精确率、召回率或 F1。
3. **真实性能测试**：研究者可通过公开托管服务（<https://www.agriknow.cn/app/assisting/diseases.html>）直接测试真实诊断效果，或在本地 `prod` 模式下通过环境变量（见 `.env.example`）配置自有授权凭证，亦可实现 `RecognitionService` 接口接入本地或替代识别模型。
