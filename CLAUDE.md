<!-- GENERATED FILE — do not edit directly.
     Edit claude-md.yaml in this repo + platform.yaml in parent,
     then run: python3 ../parent/docs/claude-md/generate.py
     Source: docs/claude-md/template.md + platform.yaml + claude-md.yaml -->

# CLAUDE.md

**Name:** casehub-ras

## CaseHub Platform Context

**This repo:** Situational awareness, event correlation, case triggers

**CaseHub** is a 31-repo Quarkus/Java platform for accountable multi-agent AI systems.
Four tiers:
- **Foundation:** platform, ledger, work, qhorus, eidos, neocortex, connectors, worker, ras, desiredstate, iot, pages, mosaic
- **Orchestration:** engine
- **Integration:** agency, claudony, workers, openclaw, ops, chat-app, casehub-langchain4j
- **Applications:** aml, clinical, devtown, life, drafthouse, quarkmind, soc, fsitrading, scaffold

This repo sits in the **foundation** tier.

**Pre-release discipline:**
- Best design is paramount — APIs can change across repos. No backward compatibility constraints.
- Right work in the right repo. Check platform docs first: does this already exist? Is this the right owner?
- Check decisions against the platform for coherence. Don't reinvent what another repo provides.

**Documentation — read via parent, write locally:**

Read all docs — including this repo's — through parent:
- `../parent/docs/INDEX.md` — start here, links to every repo and topic
- `../parent/docs/brief/PLATFORM-BRIEF.md` — full capability catalog
- `../parent/docs/repos/<name>/` — any repo's guides via submodule
- GitHub fallback: `https://raw.githubusercontent.com/casehubio/parent/main/docs/`

Parent aggregates all 31 repos as submodules under `docs/repos/<name>/`.
That includes this repo — don't follow links back into your own repo
through parent; you're already here.

Parent is READ-ONLY. Never commit or write to parent.

Write guide updates to this repo's local copies:
- `docs/guides/consumer-guide.md`
- `docs/guides/contributor-guide.md`

CI syncs local guides into parent's copies automatically.

---

## Project Type

**Type:** java

---

## Work Tracking

**Issue tracking:** enabled
**Repository:** casehubio/casehub-ras

All commits reference an issue — `Refs #N` or `Closes #N`. Before implementation,
check for an active issue. If none, run issue-workflow Phase 1 first.

---

## Routing

| Artifact | Destination | Notes |
|----------|-------------|-------|
| specs | project | `docs/specs/` |
| adr | project | `docs/adr/` |
| blog | project | `docs/blog/` |
| handover | workspace |  |

---

## Documentation Index

| Topic | Document | Section |
|-------|----------|---------|
| Architecture (routing model, engine, evaluator) | `docs/guides/contributor-guide.md` | §Internal Architecture |
| Module structure (7 modules) | `docs/guides/contributor-guide.md` | §Full Module Details |
| Internal SPIs (SituationStore, GanglionStateStore, etc.) | `docs/guides/contributor-guide.md` | §Internal SPIs |
| Metrics reference | `docs/guides/contributor-guide.md` | §Metrics Reference |
| Core types reference | `docs/guides/contributor-guide.md` | §Core Types Reference |
| Feedback loop architecture | `docs/guides/contributor-guide.md` | §Feedback Loop |
| Consumer APIs (Ganglion, SituationDefinitionProvider) | `docs/guides/consumer-guide.md` | §Key Consumer APIs and SPIs |
| YAML situation definitions | `docs/guides/consumer-guide.md` | §YAML Situation Definitions |
| CloudEvent consumption pattern | `docs/guides/consumer-guide.md` | §CloudEvent Consumption Pattern |
| Configuration properties | `docs/guides/consumer-guide.md` | §Configuration Properties |
| Design specs | `docs/guides/contributor-guide.md` | §Design Documents |

---

## Build & Test

```bash
mvn --batch-mode install
mvn --batch-mode deploy -DskipTests   # CI only
```

**Use `mvn` not `./mvnw`** — wrapper not configured.

**Versions:** Quarkus `3.39.3`, casehub `0.4-SNAPSHOT`. Bump together across all repos.

---

## Key Principle

casehub-ras contains NO stream infrastructure. Kafka consumers, AMQP consumers,
webhook receivers, and Camel routes all live in casehub-platform stream modules.
casehub-ras observes the `CloudEvent` CDI events they produce.

---

---

## Critical Gotchas

These cause silent failures — read before making changes in the relevant area.

- **`testing/` is never compile or runtime scope** — test only. Putting it at compile scope silently adds mock ganglia to production.
- **casehub-ras never imports transport libraries** — no Kafka, AMQP, Camel, or transport dependencies. It observes `CloudEvent` from `casehub-platform-api`.
- **`casehub-platform-expression` is test scope only** — deployers add it to classpath when expressions are needed. Including at compile scope creates unwanted transitive deps.
- **Ganglion implementations activate by classpath presence** — no CDI config needed, but also no error if missing.
- **SituationConflictException retry** — `JpaSituationStore` uses `@Version` optimistic locking. `SituationEvaluator` catches and retries (max 3). Do not catch this in ganglion code.

---

## IntelliJ MCP Tools

Two servers available: `mcp__intellij__*` and `mcp__intellij-index__*`. Prefer IntelliJ over Bash for all code navigation. Check availability at session start.


---

## Writing Style Guide

Blog and diary entries: load `~/claude-workspace/writing-styles/blog-technical.md` before drafting.
