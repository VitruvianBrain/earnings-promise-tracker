# Install

[← back to README](../README.md)

## One command

```bash
npx skills add VitruvianBrain/earnings-promise-tracker
```

Useful flags: `-g` (global), `-a claude-code -a cursor`, `--copy`, `--list`.

> **Private repo:** until public, the machine needs access to clone `VitruvianBrain/earnings-promise-tracker`. Use the local script if you already have the clone.

## Local install

```bash
git clone https://github.com/VitruvianBrain/earnings-promise-tracker.git
cd earnings-promise-tracker
bash tools/install-skill.sh
```

Copies `skills/earnings-promise-tracker/` → `~/.claude/skills/earnings-promise-tracker/`. Override with `SKILLS_DIR=...`.

## Claude.ai

Zip the `skills/earnings-promise-tracker` folder → Settings → Capabilities → Skills → upload.

## Codex

```bash
npx skills add VitruvianBrain/earnings-promise-tracker -a codex -g
```

Keep the YAML `description` on one line (≤600 chars).

## Manual

```bash
mkdir -p ~/.claude/skills/earnings-promise-tracker
cp skills/earnings-promise-tracker/SKILL.md ~/.claude/skills/earnings-promise-tracker/SKILL.md
```
