# Architecture - Current Active Files

**Last Updated:** 2026-11-30 07:55:48

> ⚠️ **IMPORTANT for AI Assistants and Developers**
>
> **Only reference files listed in this document.**
>
> Files in `/deprecated/` are obsolete and should be **completely ignored**.
> They exist only for historical reference and will be deleted after 30 days.

---

## Project Structure

```
Directory tree (install 'tree' for better visualization):
/Users/jodyedgar/Dropbox/scripts
/Users/jodyedgar/Dropbox/scripts/.claude
/Users/jodyedgar/Dropbox/scripts/.git
/Users/jodyedgar/Dropbox/scripts/.necro
/Users/jodyedgar/Dropbox/scripts/chat
/Users/jodyedgar/Dropbox/scripts/claude-config-share
/Users/jodyedgar/Dropbox/scripts/content
/Users/jodyedgar/Dropbox/scripts/deprecated
/Users/jodyedgar/Dropbox/scripts/echo-sonos-master
/Users/jodyedgar/Dropbox/scripts/echo-sonos-master/echo
/Users/jodyedgar/Dropbox/scripts/echo-sonos-master/echo/custom_slots
/Users/jodyedgar/Dropbox/scripts/echo-sonos-master/lambda
/Users/jodyedgar/Dropbox/scripts/echo-sonos-master/lambda/src
/Users/jodyedgar/Dropbox/scripts/echo-sonos-master/node-sonos-http-api
/Users/jodyedgar/Dropbox/scripts/echo-sonos-master/server
/Users/jodyedgar/Dropbox/scripts/github
/Users/jodyedgar/Dropbox/scripts/jobreport
/Users/jodyedgar/Dropbox/scripts/jobreport/node_modules
/Users/jodyedgar/Dropbox/scripts/nas
/Users/jodyedgar/Dropbox/scripts/necro
/Users/jodyedgar/Dropbox/scripts/necro/bin
/Users/jodyedgar/Dropbox/scripts/necro/docs
/Users/jodyedgar/Dropbox/scripts/necro/lib
/Users/jodyedgar/Dropbox/scripts/necro/templates
/Users/jodyedgar/Dropbox/scripts/necro/tests
/Users/jodyedgar/Dropbox/scripts/node-sonos-http-api-master
/Users/jodyedgar/Dropbox/scripts/node-sonos-http-api-master/lib
/Users/jodyedgar/Dropbox/scripts/node-sonos-http-api-master/lib/actions
/Users/jodyedgar/Dropbox/scripts/node-sonos-http-api-master/node_modules
/Users/jodyedgar/Dropbox/scripts/node-sonos-http-api-master/static
/Users/jodyedgar/Dropbox/scripts/node-sonos-http-api-master/static/docs
/Users/jodyedgar/Dropbox/scripts/node-sonos-http-api-master/static/tts
/Users/jodyedgar/Dropbox/scripts/sales
/Users/jodyedgar/Dropbox/scripts/shopify
/Users/jodyedgar/Dropbox/scripts/tickets
/Users/jodyedgar/Dropbox/scripts/tickets/.necro
/Users/jodyedgar/Dropbox/scripts/tickets/batch
/Users/jodyedgar/Dropbox/scripts/tickets/deprecated
/Users/jodyedgar/Dropbox/scripts/tickets/qa
/Users/jodyedgar/Dropbox/scripts/tickets/qa-logs
/Users/jodyedgar/Dropbox/scripts/tickets/qa-logs/scratchpad
/Users/jodyedgar/Dropbox/scripts/tickets/qa/node_modules
/Users/jodyedgar/Dropbox/scripts/timeline
/Users/jodyedgar/Dropbox/scripts/timeline/__pycache__
/Users/jodyedgar/Dropbox/scripts/travel
```

## Active Source Directories

No standard source directories found.

## Scripts

### Shell Scripts (.sh)

- `chat/draft.sh` ⚡
- `content/youtube.sh` ⚡
- `echo-sonos-master/server/daemon.sh` ⚡
- `echo-sonos-master/server/pi-daemon.sh` ⚡
- `echo-sonos-master/server/pi-restart.sh` ⚡
- `echo-sonos-master/server/restart.sh` ⚡
- `jobreport.sh` ⚡
- `nas/wake-nas.sh` ⚡
- `necro/lib/common.sh` ⚡
- `necro/necro-generator.sh`
- `node-sonos-http-api-master/dockerstart.sh` ⚡
- `sales/_sales-lib.sh`
- `sales/sales.sh` ⚡
- `shopify/add-clinerules-to-project.sh` ⚡
- `shopify/get-staging-url.sh` ⚡
- `shopify/github-apps-add-repo.sh` ⚡
- `shopify/setup-shopify-store.sh` ⚡
- `tickets/_firestore-lib.sh` ⚡
- `tickets/batch/qa-capture.sh` ⚡
- `tickets/batch/workflow.sh` ⚡
- `tickets/qa/compare-screenshots.sh` ⚡
- `tickets/qa/extract-feedbucket.sh` ⚡
- `tickets/quote-analyzer.sh` ⚡
- `tickets/quote-batch-fetch.sh` ⚡
- `tickets/quote-compare.sh` ⚡
- `tickets/quote-fetch-ticket.sh` ⚡
- `tickets/quote-workflow.sh` ⚡
- `tickets/ticket-batch-complete.sh` ⚡
- `tickets/ticket-batch-fetch.sh` ⚡
- `tickets/ticket-estimator.sh` ⚡
- `tickets/ticket-navigate.sh` ⚡
- `tickets/ticket-qa.sh` ⚡
- `tickets/ticket-update-credits.sh` ⚡
- `tickets/ticket.sh` ⚡
- `timeline/search.sh` ⚡

### PowerShell Scripts (.ps1)

No PowerShell scripts found.

## Documentation

- `claude-config-share/mcp-servers.md` (4.4 KB)
  - MCP Server Setup Guide
- `claude-config-share/README.md` (6.5 KB)
  - Claude Code Configuration Sharing Package
- `claude-config-share/rules-inbox.md` (1.6 KB)
  - Claude Rules Inbox
- `claude-config-share/rules.md` (6.1 KB)
  - Global Claude Rules Template
- `claude-config-share/WINDOWS-ADD-CLAUDE-RULE-PROMPT.md` (3.1 KB)
  - Prompt to Generate Windows Add-Claude-Rule Script
- `claude-config-share/WINDOWS-NECRO-PROMPT.md` (4.9 KB)
  - Prompt to Generate Windows Necro Script
- `echo-sonos-master/README.md` (10.7 KB)
  - echo-sonos
- `jobreport/RECORDING-STACK-HANDOFF.md` (22.3 KB)
  - Screen-recording stack: build brief
- `necro/NECRO_CLAUDE_CODE_INSTRUCTIONS.md` (8.5 KB)
  - NECRO SETUP - Instructions for Claude Code
- `necro/NECRO_IMPLEMENTATION_GUIDE.md` (12.1 KB)
  - Necro System - Implementation Guide for Claude Code
- `necro/README.md` (14.7 KB)
  - Necro - Project Archaeology & Cleanup System
- `necro/SKILL_MIGRATION_PLAN.md` (8.8 KB)
  - Necro Skill Migration Plan
- `necro/WINDOWS-GENERATION-PROMPT.md` (4.9 KB)
  - Prompt to Generate Windows Necro Script
- `node-sonos-http-api-master/LICENSE.md` (1.1 KB)
  - The MIT License (MIT)
- `node-sonos-http-api-master/README.md` (11.4 KB)
  - [![PayPal donate button](https://img.shields.io/badge/paypal-donate-yellow.svg)]

## Package.json Scripts

No package.json found.

## Git Information

**Current Branch:** `master`

**Recent Commits:**
```
5d1e9e9 github-apps-add-repo.sh: make executable
782654b jobreport auth: finish when a renamed store redirects to its new admin handle
1022496 tickets: canonical status vocabulary (Bucky #641) — Scoping default, Internal/Client Review, strict validation
43451eb necro: add `necro watch` second-agent watcher; fix --help recursion
8fde406 shopify: add new theme repos to the Bucky GitHub Apps during store setup
```

---

## ⛔ DO NOT USE - Deprecated Files

**All files in `/deprecated/` are obsolete and must not be referenced.**

The deprecated directory contains old code that has been replaced or is no longer used.
These files are kept temporarily (30 days) for historical reference only.

**For replacement information:** Check `deprecated/DEPRECATION_LOG.md`

---

## Using This Document

### For Developers

This document should be consulted:
- Before starting new development work
- When debugging existing features
- During code reviews
- When refactoring code

### For AI Coding Assistants

When working with this project:
1. **Only reference files listed in this document**
2. **Completely ignore `/deprecated/` directory**
3. **Check this document for current implementations**
4. **Ask for clarification if a file isn't listed**

### Keeping Current

Run `necro arch` to regenerate this document with the latest project state.

**Recommended:** Update before major work sessions and after significant changes.

