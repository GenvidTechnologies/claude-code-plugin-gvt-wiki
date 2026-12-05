---
type: convention
title: Issue Triage Conventions
description: Project conventions that /gvt-dev:triage-issues reads for this repository - types, priorities, labels, required fields, splitting, duplicates, dependencies and mutation recipes.
tags: [triage, process]
status: stable
---

# Issue Triage Conventions

> Project conventions consumed by `/gvt-dev:triage-issues`. The skill copies this
> file to the contract path `.gvt-agent.json` resolves for `docs/issue-triage.md`; edit it for your tracker and taxonomy. The companion
> **access mechanics** (fetch queries, label names) live in the `bugTracker`
> block of `.gvt-agent.json` — see the skill's SKILL.md for that block.
>
> This is the **structured-taxonomy variant** (`type:*`/`priority/*`/`area:*`). If
> your repo uses a simple flat category-label set (GitHub's defaults: `bug`,
> `enhancement`, `documentation`, `duplicate`, `question`, …) with no such scheme,
> copy `issue-triage.flat.template.md` instead.
>
> The example commands below assume **GitHub Issues via the `gh` CLI**. Replace
> them with your tracker's equivalents (Jira `acli`, Linear API, …); the section
> headings must stay the same — the skill and analyst locate guidance by heading.

## Types

- `bug` — incorrect behavior in shipped functionality (default).
- `crash` — hard failure, exception, or hang.
- `regression` — worked in a prior build, broken now.

Set the type via the matching `type:*` label; exactly one per issue.

**Non-defect work** (a feature request, docs change, or chore) is *not* a
`type:*` — `type:*` is reserved for defects. Classify it by its category label
instead (`enhancement`, `documentation`, `chore`) and leave `type:*` unset. It
may carry more than one category label when both apply, for example
`documentation` and `chore`. It still gets a `priority/*` and at least one
`area:*`.

An issue that asks to change what the code documents about itself is non-defect
work, even when its title reads like a defect. Read the code's own header and
the docs first. A wrong output found along the way goes into the body, and does
not decide the type. Observed 2026-11-22 on #77: the script did what its header
said ("No flags", "always exits 0"), so the issue is an `enhancement`.

## Priorities

- `P0` — blocks release or breaks the build; fix now.
- `P1` — major feature broken, no workaround; fix this sprint.
- `P2` — broken with a workaround, or a minor feature; schedule.
- `P3` — cosmetic or nice-to-have; backlog.

Decision rule: pick by the worst **observable** impact, not the suspected cause.

## Labels

- `type:*` — exactly one (mutually exclusive): `type:bug`, `type:crash`, `type:regression`.
- `area:*` — one or more subsystem tags:
  - `area:maintain-wiki` — the `maintain-wiki` skill, its `SKILL.md` and its templates.
  - `area:wiki-lint` — the `wiki-lint` script and its tests under `scripts/`.
  - `area:agents` — the `wiki-librarian` and `wiki-editor` agents.
  - `area:hooks` — the git-state guard hook.
  - `area:docs-release` — `README.md`, `MIGRATION.md`, `CHANGELOG.md` and releases.
  - `area:repo-docs` — this repository's own files outside `plugin/`: `wiki/` pages, `CLAUDE.md`, `.gvt-agent.json`, CI (`.github/`) and repository tests.
- `priority/*` — exactly one: `priority/P0` … `priority/P3`.
- `needs-info` — set when required fields are missing; cleared when supplied.
- `duplicate` — set on non-canonical members of a duplicate cluster.
- `triaged` — set **last**, by the skill, when triage is complete.

The triager sets `type:*`, `area:*`, and `priority/*`. Reporters may set `area:*`.

The road block is not a label. It is the `Road block` field of the GitHub
project GenvidTechnologies/1: one option per larger goal of the project, plus
`Standalone` for a bug or small improvement that serves no larger goal. Each
option's description gives the goal and its "done when". Propose a road block
for each triaged issue, and set it only with the coach's approval, through the
recipe "Set road block". When no road block fits and the issue is not
standalone, say so in the triage report: the project may need a new goal.

Read the options and the issue's current road block first, with the recipe
"Read road block". Report the current value beside the proposal. When they are
the same, say "no change" and do not ask or write. The dry run of "Set road
block" also prints the current value, but it needs the gvt-fleet workspace;
"Read road block" needs only `gh`. Observed in the triage of #66 and #67
(2026-11-21): both issues already held the road block that the triage would
have proposed, and this file had no recipe to read it.

## Required fields

Every triaged **bug** must have: a reproduction (steps or a failing case),
expected vs. actual behavior, the build/version, and at least one `area:*` label.
Missing any of these → add `needs-info` and comment exactly what is missing.

A **non-defect** issue (enhancement, docs, chore) has no repro or build/version;
it instead needs a clear **proposed change** (or acceptance criteria, as `- [ ]` rows under an `## Acceptance Criteria` heading) and at least
one `area:*` label. Never `needs-info` an enhancement for lacking a repro — flag
it only when the proposed change itself is too vague to act on.

Check each acceptance criterion against `main` before you stamp the issue. A
criterion that already passes cannot show the change: rewrite it so that it
fails before the change. A grep criterion over `plugin/` also reads
`plugin/CHANGELOG.md`, and the `[Unreleased]` entry that the same criteria ask
for can name the string that the grep must not find: add
`--exclude=CHANGELOG.md`. Observed 2026-11-25 in the triage of #82 to #86: a
criterion of #83 passed before the change, and #82 and #83 each had a grep
criterion that their own changelog entry could fail.

A criterion that lists only cases that give no finding also passes before a new
check exists. Put those cases in one fixture with the case that must give a
finding, and require exactly one finding from the run. Observed 2026-12-05 in
the triage of #103.

This repository is public. A criterion that no private name appears in the new
text is checked by the reviewer, and it does not list the private names: the
list would put them in the issue. The leak guard (`.github/scripts/leak-guard.sh`)
checks only local paths, so it does not grade such a criterion. Observed
2026-12-04 in the triage of #99.

## Splitting

Split when one issue bundles unrelated defects, or when a single defect spans
subsystems that ship independently. Prefer **sub-issues** (a task-list of
checkboxes referencing new issues) when the parent is a tracking umbrella;
prefer **separate issues** when the parts share no parent. Keep the original as
the canonical/umbrella and move each split-out defect's repro into its own issue.

## Duplicates

Policy: **link, do not auto-close.** For a duplicate cluster, choose the
canonical (usually the oldest with the best repro), add `duplicate` to the
others, and comment `Duplicate of #<canonical>` on each. Close a duplicate only
with explicit per-item approval.

## Dependencies

Express a dependency with a comment on the blocked issue: `Blocked by #<id>`
(optionally `Blocks #<id>` on the other). For umbrellas, list dependencies as a
GitHub task-list under a `Depends on` heading.

A comment in another repository's tracker writes each issue of this repository
in full, as `GenvidTechnologies/claude-code-plugin-gvt-wiki#<id>`. Check the
draft with the reference grammar of `/gvt-dev:triage-issues`
(`issue-refs.mjs extract`), with that tracker's repository as `--repo`: a bare
`#<id>` reads as that tracker's own issue. Observed 2026-11-25: the comment
that linked #89 from GenvidTechnologies/claude-code-plugin-gvt-dev#1115 held a
bare `#89`, which the check read as gvt-dev's #89 before the comment was posted.

## Mutation recipes

The exact commands the triage skill runs to apply **approved** changes. `{id}`,
`{type}`, `{otherTypes}`, `{p}`, `{otherPriorities}`, `{a}`, `{canonical}`, `{other}`, `{title}`,
`{tmpfile}`, `{triagedLabel}`, `{needsInfoLabel}`, and `{closeReason}` are substituted
by the skill.

When a recipe's set would be empty, omit its --remove-label flag.

{otherTypes} is the set of type labels, written out in full, with the label being added removed; {otherPriorities} is the set of priority labels, written out in full, with the label being added removed.

- Set type: `gh issue edit {id} --repo GenvidTechnologies/claude-code-plugin-gvt-wiki --add-label "type:{type}" --remove-label "{otherTypes}"`
- Set priority: `gh issue edit {id} --repo GenvidTechnologies/claude-code-plugin-gvt-wiki --add-label "priority/{p}" --remove-label "{otherPriorities}"`
- Add area: `gh issue edit {id} --repo GenvidTechnologies/claude-code-plugin-gvt-wiki --add-label "area:{a}"`
- Remove area: `gh issue edit {id} --repo GenvidTechnologies/claude-code-plugin-gvt-wiki --remove-label "area:{a}"`
- Edit body (language fix / fill missing info): `gh issue edit {id} --repo GenvidTechnologies/claude-code-plugin-gvt-wiki --body-file {tmpfile}` — the skill writes the approved new body to `{tmpfile}` first
- Comment: `gh issue comment {id} --repo GenvidTechnologies/claude-code-plugin-gvt-wiki --body-file {tmpfile}` — the skill writes the comment text to `{tmpfile}` first
- Flag missing info: `gh issue edit {id} --repo GenvidTechnologies/claude-code-plugin-gvt-wiki --add-label {needsInfoLabel}` (pair with a Comment saying what's missing)
- Mark duplicate: `gh issue edit {id} --repo GenvidTechnologies/claude-code-plugin-gvt-wiki --add-label duplicate` then `gh issue comment {id} --repo GenvidTechnologies/claude-code-plugin-gvt-wiki --body "Duplicate of #{canonical}"`
- Close duplicate (only with approval): `gh issue close {id} --repo GenvidTechnologies/claude-code-plugin-gvt-wiki --reason "not planned" --comment "Duplicate of #{canonical}"`
- Close as completed or not planned (only with approval): `gh issue close {id} --repo GenvidTechnologies/claude-code-plugin-gvt-wiki --reason "{closeReason}"` — post the reason first through the Comment recipe; `{closeReason}` is `completed` or `not planned`
- Create split issue: `gh issue create --repo GenvidTechnologies/claude-code-plugin-gvt-wiki --title "{title}" --body-file {tmpfile} --label "type:{type},area:{a}"` — the skill writes the drafted split body to `{tmpfile}` first; for a **non-defect** split, replace `type:{type}` with the category label (`enhancement`/`documentation`/`chore`)
- Create issue (from an audit or a retro, only with approval): `gh issue create --repo GenvidTechnologies/claude-code-plugin-gvt-wiki --title "{title}" --body-file {tmpfile} --label "{category},area:{a}"` — `{category}` is `enhancement`, `documentation` or `chore` for non-defect work, or `type:{type}` for a defect. Set no `priority/*` and no `triaged`: triage sets them. Then read the issue back (`gh issue view {id} --repo GenvidTechnologies/claude-code-plugin-gvt-wiki --json title,labels,body`) and compare the body with `{tmpfile}`. The new issue has no item in project GenvidTechnologies/1: triage adds it through "Set road block". Used 2026-11-25 for #82 to #86; none of them had a project item at triage.
- Link dependency: `gh issue comment {id} --repo GenvidTechnologies/claude-code-plugin-gvt-wiki --body "Blocked by #{other}"`
- Read road block (read-only): `gh api graphql -F n={id} -f query='query($n:Int!){organization(login:"GenvidTechnologies"){projectV2(number:1){field(name:"Road block"){... on ProjectV2SingleSelectField{options{name description}}}}} repository(owner:"GenvidTechnologies",name:"claude-code-plugin-gvt-wiki"){issue(number:$n){projectItems(first:20){nodes{project{number} roadBlock:fieldValueByName(name:"Road block"){... on ProjectV2ItemFieldSingleSelectValue{name}}}}}}}'` — prints every option of the `Road block` field with its description, and the issue's project items with their `Road block` value. Use the item of project number 1. No item of project 1 means the issue is not in the project; a `null` value means the field is not set. The query reads the issue's `projectItems`, which lists only projects of the repository's owner; project 1 is one of them. Run 2026-11-21 on #66: 32 options, and the item of project 1 with its road block.
- Set road block (only with the coach's approval): `node <gvt-fleet workspace>/.claude/skills/groom-road-blocks/scripts/set.mjs --dir <scratch folder> --project GenvidTechnologies/1 "GenvidTechnologies/claude-code-plugin-gvt-wiki#{id}={roadBlock}"`, where `<gvt-fleet workspace>` is the absolute path of the gvt-fleet workspace root. `{roadBlock}` is the full option name, for example `G3 maintain-wiki and wiki-lint are trustworthy`. Without `--apply`, the command is a dry run: it prints the options, the issue's current value and the value it would write, and writes nothing. Run it as a dry run first, then again with `--apply` before the pair. With `--apply`, it creates the `--dir` folder for its query files, adds the issue to the project when it is missing, reads the value back, and prints `OK` for each issue. Run 2026-11-29 on #93: the dry run printed "not in the project; would add the issue to the project and write G3 …" and "dry run: nothing written (add --apply)", and the `--apply` run printed `OK G3 …`. Save the full output of an `--apply` run to a file, and do not pipe it into `tail`: the error of a crash is in the lines before the last. A crash does not show that nothing was written. Before a rerun, read the value with a bare `"GenvidTechnologies/claude-code-plugin-gvt-wiki#{id}"` (no `=`), which only reads. Then run the `--apply` again: it writes only a value that differs. Observed 2026-12-04 on #100: the first `--apply` run ended in a Node crash, the error was lost to `tail -2`, the bare read printed `current Standalone`, and the rerun printed `OK Standalone; holds the value, nothing to write`.
- Set road block through the gvt-fleet CLI (only with the coach's approval): `node <gvt-fleet plugin>/cli/bin/gvt-fleet.mjs --workspace <gvt-fleet workspace> road-block GenvidTechnologies/claude-code-plugin-gvt-wiki#{id} <option>`, where `<gvt-fleet plugin>` is the installed plugin's folder and `<option>` is the full option name, the first word of its name, or `Standalone`. Use this form when the coach's brief names it. The command always needs an option: without one it exits 64 and prints only its usage line, so it has no read-only form. Without `--apply`, it is a dry run: it prints every option, then `<ref>: <current> -> <option>`, with `(would add the issue to the project)` when the issue has no item in the project. With `--apply`, it printed one line, `<ref>: none -> <option>`, and no `OK`. Read the value back with a second dry run: it printed `<ref>: <option> -> <option> (already set)`. Run 2026-12-05 on #103 with gvt-fleet 0.11.0.
- Stamp triaged: `gh issue edit {id} --repo GenvidTechnologies/claude-code-plugin-gvt-wiki --add-label {triagedLabel}`

Read the labels back after this edit: confirm the issue now carries exactly the intended labels before it is stamped triaged (use the tracker's read-one query, or the native issue view).
