# Boyce Design Skills

Two installable Codex skills for turning design judgment into repeatable product work.

| Skill | Purpose |
| --- | --- |
| `designer-boyce` | Boyce's design operating system for applying, reviewing, and harvesting cross-project UI decisions. |
| `reference-site-to-prototype` | Study a strong reference website, translate its narrative and motion mechanisms into another brand, and—when authorized—build and verify a working prototype. |

The skills work independently. When both are installed, Designer Boyce routes reference-site work to the specialized companion and receives reusable lessons back through Case Intake or Harvest.

## Install

Codex includes the GitHub skill installer under `$CODEX_HOME/skills/.system/skill-installer` (or `~/.codex/skills/.system/skill-installer` when `CODEX_HOME` is unset).

### Install both skills

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo chibincode/boyce-design-skills \
  --path skills/designer-boyce skills/reference-site-to-prototype
```

### Install only Designer Boyce

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo chibincode/boyce-design-skills \
  --path skills/designer-boyce
```

### Install only Reference Site to Prototype

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo chibincode/boyce-design-skills \
  --path skills/reference-site-to-prototype
```

The installer places each skill under `${CODEX_HOME:-$HOME/.codex}/skills/<skill-name>`. Start a new Codex task after installation; restart Codex if the new skills do not appear immediately.

The installer intentionally stops when a destination skill folder already exists. Before reinstalling, preserve any local changes, then remove or rename the old folder.

## Use

```text
Use $designer-boyce to review this product surface and turn repeated issues into reusable design contracts.
```

```text
Use $reference-site-to-prototype to explain why this reference website feels premium and adapt its design mechanisms into my brand.
```

`reference-site-to-prototype` chooses among three modes from the user's authorization:

- `Analyze`: read-only teardown and mechanism explanation.
- `Explore`: a new isolated visual prototype when no target site exists.
- `Adapt`: implementation inside an existing project after inspecting its real structure.

## Repository Layout

```text
skills/
├── designer-boyce/
│   ├── SKILL.md
│   ├── agents/openai.yaml
│   └── references/
└── reference-site-to-prototype/
    ├── SKILL.md
    ├── agents/openai.yaml
    └── references/
```

Each skill keeps its entrypoint concise and loads detailed references only when needed.

## Case-Study Boundaries

Case studies document independent design analysis and original prototype work. They do not include reference-site source code or downloaded brand assets, and they do not imply endorsement or affiliation. Use reference capture and runtime inspection only where the site's terms, access controls, privacy rules, and applicable law permit it. See [NOTICE.md](NOTICE.md).

Before publishing changes, validate each skill with Codex's bundled `quick_validate.py` and scan the packaged tree for credentials, private paths, and generated artifacts.

## License

MIT. Reference-site names and trademarks mentioned in case studies remain the property of their respective owners and are used only for descriptive analysis.
