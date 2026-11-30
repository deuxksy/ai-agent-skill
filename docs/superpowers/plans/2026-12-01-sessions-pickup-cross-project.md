# Cross-Project Pickup Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Browse and select handoffs from any project.

**Architecture:** Update the pickup skill to build one numbered list from project archives under the existing state root. Apply browsing and selection to that list before running the existing restore preview.

**Tech Stack:** Runtime-neutral Agent Skills Markdown.

**Spec:** `docs/superpowers/specs/2026-12-01-sessions-pickup-cross-project-design.md`

## Global Constraints

Keep the handoff writer, storage format, symlink checks, and explicit restore approval. Show 5 entries by default and add 5 per `더 보기` request.

## Review Focus

- Check that `latest.md`, deeper folders, and symlinks are excluded from counts.
- Check that duplicate filenames and bare numeric arguments resolve unambiguously.
- Check that project filtering and pagination preserve original numbers.
- Check that cross-project selection avoids comparing the source handoff with an unrelated checkout.

### Task 1 — Update lookup and selection

- [x] Check that the current skill lacks the cross-project list expansion rule.
- [x] Edit `plugins/sessions/skills/pickup/SKILL.md` to define safe enumeration, ordering, counts, pagination, filtering and argument resolution. Update `plugins/sessions/README.md` with the new usage.
- [x] Check the expected list behavior with 8 archives across 2 projects, including a duplicate filename. The first page contains 5 entries and expansion adds the remaining 3. Filtering preserves numbers. The fixture covers symlink and scope exclusions, and the skill text retains the approval gate.
- [x] Run `git diff --check` and inspect the final diff.
