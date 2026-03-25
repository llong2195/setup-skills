# Skills Quick Start

Short, simple setup for Skills and GSD in this repository.

## Install prerequisites

- Node.js 18+
- npm 8+
- Git

## Skills CLI setup

```bash
npm install -g @vudovn/ag-kit
# or use npx without global install
npx @vudovn/ag-kit init
```

## Initialize project for skills

```bash
cd /path/to/project
npx @vudovn/ag-kit init
```

Check generated files:

- `.agents/` or `.agent/`

## Find and install skills

```bash
npx skills find <keyword>
# e.g. npx skills find test, react, deploy
npx skills add <owner/repo@skill>
# example:
npx skills add vercel-labs/agent-skills@find-skills
```

Check generated files:

- `skills-lock.json`

## GSD setup

```bash
npm install -g get-shit-done
# or npx version
npx get-shit-done init
```

Verify `.planning/`, `PROJECT.md`, `STATE.md` appear.

## Quick GSD task

```bash
npx get-shit-done quick "Write simple README guide"
```

## Update workflow

```bash
npx skills check
npx skills update
npx @vudovn/ag-kit init
npx get-shit-done health
```

## Verify installed tools

```bash
npx skills --version
npx get-shit-done --version
```

## Troubleshooting

- If skill missing: rerun `npx @vudovn/ag-kit init`
- If GSD missing: `npm install -g get-shit-done`
- Network issues: check access to `skills.sh`

---

For a longer reference, see `SETUP_SKILLS_GSD_GUIDE.md` and `SKILLS_USAGE.md`.
