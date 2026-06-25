# CLAUDE.md — Project Instructions

This repository is migrating **Servicefund Web** from ASP.NET MVC + AngularJS
to an **Angular 20 SPA**. The migration is the primary activity of this
codebase; treat every code change as either a migration step or maintenance
of one.

## How to use this file

This document is loaded automatically into every Claude Code session. It is
the contract between the human engineers and the model. Two companion
documents are the authoritative architecture sources of truth and MUST be
consulted before generating any non-trivial code:

- [docs/migration/source-inventory.md](docs/migration/source-inventory.md) —
  the as-is system. Use it to understand what currently exists and what must
  be preserved.
- [docs/migration/target-contract.md](docs/migration/target-contract.md) —
  the to-be system. **Prescriptive rules** (MUST / MUST NOT / SHOULD) for
  every line of Angular 20 code in this repo.

If a request would violate any MUST rule in the target contract, stop and
push back rather than generating the code.

## Migration direction

**Source → Target.** Always one-way. Never write new AngularJS, ASP.NET MVC,
or Razor code in this repository. When a legacy file is touched, prefer
replacement over modification.

## Default behaviors for migration work

1. **Locate the source feature first.** Before generating Angular code,
   identify which row of section 4 in `source-inventory.md` you are porting,
   and which legacy file(s) embody it.
2. **Quote the rule.** When choosing between patterns, cite the relevant
   section of `target-contract.md` in your reasoning (e.g. "per §3 we route
   this HTTP call through an NgRx Effect").
3. **Reject forbidden patterns at the source.** If the user asks for
   something in `target-contract.md §12` (jQuery, `$scope`, direct DB
   calls, etc.), refuse and propose the compliant alternative.
4. **Surface the inventory delta.** When you finish a migration unit, state
   which source-inventory row is now satisfied and what remains.

## Lexicon

Use the target lexicon, not the legacy one:

- "Feature Module" — not "page" or "controller"
- "Selector" / "Action" / "Reducer" / "Effect" — not "ViewModel"
- "Experience API" — not "WebApi service"
- "Auth API" — covers both Azure AD OIDC and PlainID
- "Humana UI Library" — the shared component library; never reinvented

## Out of scope for this repository

- Server-side .NET code. Backend changes are tracked in a separate repo.
- The legacy ASP.NET MVC project. Do not propose edits there from here.
- Hybrid AngularJS + Angular 20 setups. The migration is a clean cut.

## PR expectations

Every migration PR description includes the checklist from
`target-contract.md §13`. If the model is asked to draft a PR description,
include that block verbatim and fill it in honestly — leave items unchecked
rather than fabricate compliance.
