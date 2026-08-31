# git-commit-message skill

A portable [Agent Skill](https://agentskills.io/) for generating well-structured git commit messages using a hash-tag convention with scope suffixes.

## Install

```bash
npx skills add paq85/git-commit-message-skill --skill git-commit-message
```

## What it does

- Enforces a `#tag` + `[Scope]` commit subject format
- Provides clear tag selection rules (`#feat`, `#fix`, `#dev`, `#devops`, `#itops`, etc.)
- Defines multi-line ordering by user/business significance
- Includes branch-name derivation from commit subjects
- Works with any project — no hardcoded names

## Structure

```
skills/
  git-commit-message/
    SKILL.md
```
