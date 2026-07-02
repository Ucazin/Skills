---
number: 60
title: "62/211 SKILL.md files have invalid YAML frontmatter — skills load with empty metadata, never trigger"
type: other
state: closed
created: 2026-04-17
url: "https://github.com/secondsky/claude-skills/issues/60"
reactions: 0
comments: 0
---

# 62/211 SKILL.md files have invalid YAML frontmatter — skills load with empty metadata, never trigger

## Summary

**29% of skills (62/211) in this repo have YAML frontmatter that fails to parse.** The Claude Code plugin loader silently drops all frontmatter fields when parsing fails, so affected skills load with no `name`, `description`, or trigger keywords — meaning they never auto-surface based on user input and don't appear in the skill list.

Discovered via `claude plugin validate` after installing `nextjs@claude-skills`:

```
$ claude plugin validate ~/.claude/plugins/cache/claude-skills/nextjs/3.2.2
✘ frontmatter: YAML frontmatter failed to parse: YAML Parse error: Unexpected token.
  At runtime this skill loads with empty metadata (all frontmatter fields silently dropped).
```

## Two distinct failure patterns

...