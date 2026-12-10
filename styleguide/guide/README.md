---
description: Core writing rules for Acme documentation. GitBook Agent loads this page on every task.
---

# Acme style guide

This is a mock style guide for testing Git Sync on a style guide space. The core rules live on this page, the first entry in `SUMMARY.md`.

## Voice and tone

Write like a helpful colleague: direct, friendly, and plain. Prefer short sentences. Explain why a step matters when it isn't obvious.

## Core rules

| ID    | Rule                                    | Do                                      | Don't                                        | Exception                                   |
| ----- | --------------------------------------- | --------------------------------------- | -------------------------------------------- | ------------------------------------------- |
| SG-1  | Never use "simply", "just" or "easily"  | ✅ "Click **Save**."                     | ❌ "Simply click **Save**."                   | None                                        |
| SG-2  | Use present tense                       | ✅ "The command creates a file."         | ❌ "The command will create a file."          | Events actually in the future               |
| SG-3  | Address the reader as "you"             | ✅ "You can export a report."            | ❌ "Users can export a report."               | Describing roles or permissions             |
| SG-4  | Use sentence case for headings          | ✅ "Set up your workspace"               | ❌ "Set Up Your Workspace"                    | Product names                               |
| SG-5  | No exclamation points in body text      | ✅ "Your report is ready."               | ❌ "Your report is ready!"                    | Quoted UI text                              |
| SG-6  | Bold UI labels, don't quote them        | ✅ Click **Export**.                     | ❌ Click "Export".                            | None                                        |
| SG-7  | Write numbers one to nine as words      | ✅ "three steps"                         | ❌ "3 steps"                                  | Version numbers, measurements, UI values    |
| SG-8  | Spell out an acronym on first use       | ✅ "single sign-on (SSO)"                | ❌ "SSO" with no expansion                    | API, URL, HTML                              |

## Formatting

* Use numbered lists for steps and bullets for everything else.
* Put code, file names and commands in `code` formatting.
* Use a hint block only for information the reader would regret missing.

For product names and terms, see [Word list](word-list.md). For page templates, see [Content types](content-types.md).

## Ownership

* **Owner:** Docs team
* **Review cadence:** Quarterly
* **Propose a change:** Edit the source in Confluence. Changes reach GitBook through a sync pull request.

## Decision log

| Date       | Decision                                                  | Rule |
| ---------- | --------------------------------------------------------- | ---- |
| 2026-12-10 | Created mock style guide to test Git Sync on a style guide | —    |
