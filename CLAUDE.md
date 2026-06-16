# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

A **Claude skill system** for external OSINT and attack-surface reconnaissance. It ships two installable skills (plain Markdown files) that Claude loads at inference time, plus Python helper scripts, documentation, and CI/CD validation. There is no build step, no package manager, and no compiled output — the deliverable is the content of the Markdown files themselves.

## Project structure

```
skills/
  osint-methodology/SKILL.md   # "How to think" — 455 lines, v2.2
  offensive-osint/SKILL.md     # "What to reach for" — 4,213 lines, v2.1.1
  offensive-osint/scripts/
    secret_scan.py              # stdlib-only regex scanner (stdin → JSONL)
    h1_reference.py             # HackerOne GraphQL agent (no API key)
docs/
  architecture.md               # Design models, asset graph, output schema
  coverage.md                   # Honest gap analysis
  installation.md               # Multi-env install
  usage.md                      # Trigger phrases and patterns
examples/                       # 4 end-to-end engagement walkthroughs
tests/smoke-test-prompts.md     # 33 manually-graded verification prompts
scripts/sync-skill-content.sh   # Optional: populates SKILL.md from docs/full-skills/
```

## Validation commands

```bash
# Python syntax check
python3 -m py_compile skills/offensive-osint/scripts/secret_scan.py
python3 -m py_compile skills/offensive-osint/scripts/h1_reference.py

# secret_scan.py smoke test (expects AWS + JWT hits)
echo 'AKIAIOSFODNN7EXAMPLE
ghp_abc1234567890123456789012345678901234
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxIn0.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c' | \
  python3 skills/offensive-osint/scripts/secret_scan.py

# Markdown lint (requires markdownlint-cli2)
markdownlint-cli2 '**/*.md'

# YAML frontmatter validation (built-in CI step)
python3 - <<'EOF'
import yaml, sys
for path in ["skills/osint-methodology/SKILL.md", "skills/offensive-osint/SKILL.md"]:
    content = open(path).read()
    end = content.index("---", 3)
    data = yaml.safe_load(content[3:end])
    assert all(f in data for f in ["name","description","version","triggers"])
    print(f"OK: {data['name']} v{data['version']} ({len(data['triggers'])} triggers)")
EOF

# Shell script lint
shellcheck scripts/sync-skill-content.sh
```

CI runs all of the above on every push/PR via `.github/workflows/lint.yml`. Disabled markdown rules: MD013 (line length), MD024 (duplicate headings), MD025 (single title), MD033 (inline HTML), MD041 (first-line heading).

## Two-skill architecture

The split between the two skills is deliberate (see `docs/architecture.md`):

- **osint-methodology** — strategic and procedural. Covers the 5-stage recon pipeline, asset-graph discipline, confidence/severity/detectability models, OpSec, time budgeting, and client deliverables. ~18 numbered sections.
- **offensive-osint** — tactical reference catalog. Covers tool tables, 48-pattern secret catalog, 80+ dorks, vendor fingerprints, identity-fabric endpoints, 9 read-only validators, 80+ severity-matrix examples. ~51 numbered sections.

Most user prompts activate both simultaneously. They are complementary, not overlapping.

## Key models (must understand before editing content)

**Confidence:** TENTATIVE (1 source, inferred) → FIRM (2+ sources or direct observation) → CONFIRMED (verified + multiple independent corroborations). Per-asset upgrade workflows are in `methodology §2.1`.

**Severity:** CRITICAL → HIGH → MEDIUM → LOW → INFO. Anchored to worked examples in `arsenal §40` (80+ entries), not abstract definitions. Escalation rules handle edge cases.

**Detectability:** LOW (passive: CT logs, Wayback, Shodan InternetDB) → MEDIUM (targeted probes: user-enum, GraphQL, screenshots) → HIGH (active: port scans, fuzzing, brute-force). Every probe technique in the arsenal carries a detectability tag.

**Asset graph:** 29 typed asset types, 23 typed edges. Every discovery must be a typed asset (`sub:api.example.com`, not a bare string) with provenance tracked.

**Finding output schema** (the canonical output shape):
```yaml
id, module, asset_key, category, severity, confidence, title,
description, evidence: {url, timestamp, sha256, raw}, references, remediation
```

## SKILL.md file conventions

- Files start with a YAML frontmatter block (`---`) containing: `name`, `description`, `version`, `triggers` (list, minimum 5).
- Top-level sections use `##` numbered sequentially: `## 16. Pre-built Wordlists`.
- Subsections use `###` numbered: `### 16.13 Copy-Paste Probes`.
- Code blocks always specify language (` ```bash `, ` ```python `, ` ```regex `).
- Tables for structured data; bulleted lists for unordered enumerations.
- Voice: direct and operator-facing. "Probe the path." not "You should consider probing the path."
- New finding patterns must include a confidence level and map to the §9/§40 severity rubric.
- New probe techniques must include a detectability tag (low/medium/high).

## Trigger phrase discipline

Triggers in YAML frontmatter are the exact words a user would type, not formal names. `kubelet exposed` is a correct trigger; `Kubernetes Kubelet API exposure on port 10250` is not. When adding a new capability, add at least one trigger phrase to the relevant SKILL.md's frontmatter.

## Commit message format

```
<type>(<scope>): <subject>

Types: feat, fix, docs, style, refactor, test, chore
Examples:
  feat(arsenal): add Zscaler vendor fingerprint to §16.16
  fix(methodology): correct EPSS threshold tier in §28.2
  docs(readme): update coverage table for v2.2
```

## What NOT to add

The skills deliberately exclude: active exploitation (PoC code, exploit chains), post-exploitation, Active Directory (BloodHound, Kerberoasting), malware development, C2 frameworks, real PII/credentials in examples, and defensive/blue-team detection content. PRs adding any of these will be rejected.

## Versioning

Semantic versioning in YAML `version:` field. MAJOR = section renumbering or output schema changes. MINOR = new sections or techniques. PATCH = typo/link/severity fixes. When top-level sections are added in a minor release, existing sections may renumber — document the mapping in `CHANGELOG.md` under `[Unreleased]`.

## Installation (how skills are used)

```bash
mkdir -p ~/.claude/skills
cp -r skills/osint-methodology ~/.claude/skills/
cp -r skills/offensive-osint   ~/.claude/skills/

# Or symlink for auto-sync on git pull:
ln -sf "$(pwd)/skills/osint-methodology" ~/.claude/skills/
ln -sf "$(pwd)/skills/offensive-osint"   ~/.claude/skills/
```
