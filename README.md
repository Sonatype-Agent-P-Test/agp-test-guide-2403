# agp-test-guide-2403

Test repository for [GUIDE-2403](https://sonatype.atlassian.net/browse/GUIDE-2403) — _AGP Maven: property-aware routing misses direct `${property}` version refs in child module dependencies_.

## What This Tests

When a child module declares a dependency with `<version>${property}</version>` and that property is defined in the parent POM, AGP must:

1. Detect the `${property}` reference in the child's `<dependencies>`
2. Resolve which POM defines that property (walk up parent chain)
3. Route the update to `versions:set-property` in the correct POM directory

**Previously**, AGP only detected property routing via BOM imports and groupId-prefix heuristics — direct property refs in child deps were missed.

## Module Structure

```
agp-test-guide-2403/          ← parent POM (properties defined here)
├── ai-module/                ← GUIDE-2403 target: spring-ai + commons-lang3
├── observability-module/     ← GUIDE-2403 target: opentelemetry
└── web-module/               ← Regression: BOM-managed Spring Boot starters
```

## Test Scenarios

| Module | Deps | Property | Expected |
|--------|------|----------|----------|
| `ai-module` | `spring-ai-openai`, `spring-ai-core` | `${spring-ai.version}` | Updated via `versions:set-property` in root POM |
| `ai-module` | `commons-lang3` | `${commons-lang3.version}` | Updated via `versions:set-property` in root POM |
| `observability-module` | `opentelemetry-api`, `-sdk`, `-exporter-otlp` | `${otel.version}` | Updated via `versions:set-property` in root POM |
| `web-module` | Spring Boot starters | BOM-managed | Still works (regression) |
| `web-module` + `observability-module` | `jackson-databind` | `${jackson.version}` | Deduplicated, updated once in root POM |

## How to Run

```bash
cd agp-test-guide-2403
AGP_API_TOKEN=<your-pat> AGP_API_URL=https://api.guide-dev.sonatype.dev agp run . --verbose
```

## Expected Results

### Pass Criteria (GUIDE-2403 fix verified)
- `org.springframework.ai` group: **succeeded** (not "Update failed")
- `io.opentelemetry` group: **succeeded** (not "Update failed")
- `org.apache.commons:commons-lang3`: **succeeded**
- No `"Ignoring a dependency with the version set using a property"` in Maven output
- Properties updated in **root** `pom.xml`, not child module POMs

### Regression (must still pass)
- `org.springframework.boot` starters: succeeded (BOM-managed)
- `com.fasterxml.jackson.core`: succeeded (property in parent, deduped across modules)
