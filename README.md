# paper-writer

A Claude skill that drafts, structures and revises research papers in Birkneh Tadesse's voice and methodological style (IMRaD; public health, epidemiology, vaccine and WASH studies).

- **New drafts** from notes, outlines or statistical results, organized around findings rather than output tables.
- **Revisions** that keep the argument and every number intact, tighten the prose, and return the revised text first, then a short list of edits and the spots that need his input.
- **Fidelity rules:** no invented statistics or citations; gaps marked `[INSERT: …]`, doubtful claims `[VERIFY: …]`, missing sources `[CITE: …]`. Causal language matched to the study design.

The skill is in [`.claude/skills/paper-writer/`](.claude/skills/paper-writer/SKILL.md). Its `references/` folder holds a living style profile built from his published papers (JMIR Public Health Surveill 2023; Clin Infect Dis 2022) and drafts, a draft-to-final QA checklist, and journal formatting conventions.

## Install

- **Claude Code on the web:** start a session at claude.ai/code with this repository selected.
- **Claude Code (all projects):** copy `.claude/skills/paper-writer` to `~/.claude/skills/`.
- **Claude Code (one project):** copy it to `.claude/skills/` in that project.
- **claude.ai:** zip the `paper-writer` folder and upload it as a custom skill in your settings.

## Use

Type `/paper-writer`, or share notes, results or a draft section with a request like:

```
Task type: New draft / Revision / Outline / Abstract
Target section(s): Introduction, Methods, Results, Discussion
Target journal: ...
Context / key findings / notes: ...
```
