# Architecture Guardrails — Three Approaches Compared

This repository now contains **three concurrent mechanisms** for enforcing
the Servicefund Web → Angular 20 migration architecture. All three reference
the same authoritative sources of truth:

- [docs/migration/source-inventory.md](docs/migration/source-inventory.md)
- [docs/migration/target-contract.md](docs/migration/target-contract.md)

Each mechanism is a different *delivery vehicle* for those rules. They are
not mutually exclusive — they can stack — but each has a distinct profile.

---

## At a glance

| Dimension              | A · CLAUDE.md            | B · Skill                       | C · Subagent              |
|------------------------|--------------------------|---------------------------------|---------------------------|
| File                   | [CLAUDE.md](CLAUDE.md)   | [.claude/skills/architecture-guardrails/SKILL.md](.claude/skills/architecture-guardrails/SKILL.md) | [.claude/agents/architecture-conformance-reviewer.md](.claude/agents/architecture-conformance-reviewer.md) |
| When it activates      | Every turn, every session | When the model decides the description matches the task | Only when explicitly invoked (`Agent` tool) |
| Context cost           | Loaded on every turn      | Loaded on trigger               | Loaded only in the subagent's own context |
| User control           | None — implicit          | Triggered by phrasing          | Explicit invocation       |
| Output                 | Shapes generation        | Shapes generation              | Returns a verdict (PASS / NEEDS CHANGES / FAIL) |
| Primary failure mode   | Context bloat            | Missed triggers                 | Forgetting to invoke      |

---

## Approach A — CLAUDE.md at repo root

**What it is.** A short top-level instruction file that links to the two
spec documents. It is auto-loaded into every Claude Code session for this
repo, so every turn — generation, refactor, even casual chat — sees the
migration direction, the lexicon, and the pointer to the contract.

### Pros
- **Zero friction.** No invocation, no naming, no triggers. The model
  cannot forget to load it.
- **Survives subagent fan-out.** When you delegate to `Explore` or
  `general-purpose`, those agents inherit the CLAUDE.md context.
- **Discoverable.** New engineers see it the moment they open the repo.
- **Single editing surface.** Tweaking the rules is one PR to one file.

### Cons
- **Context tax on every turn**, including tasks that have nothing to do
  with migration (debugging a Python script, drafting an email). On a
  long session that compounds.
- **Implicit, not enforced.** The model reads it but a hurried turn can
  still cut corners — there is no separate verification pass.
- **One voice for everything.** You cannot easily say "be strict when
  generating, be permissive when reviewing." Same rules apply to both.
- **Bloats CLAUDE.md if you grow it.** The file is small today; over
  time the temptation to dump more rules in will erode signal.

### Use it when
- The architecture rules apply broadly to *all* work in the repo.
- The team is small and there's no review/generation split.
- You want a "tripwire that always fires" — even casual asks pick it up.

---

## Approach B — A custom Skill (`architecture-guardrails`)

**What it is.** A skill at
`.claude/skills/architecture-guardrails/SKILL.md` that activates only when the
user's prompt looks like migration work. It runs a six-step procedure
(load contract → locate inventory row → plan → generate → self-check →
close the loop) every time it triggers.

### Pros
- **Pays its cost only when relevant.** The skill body sits dormant until
  the model decides this turn is migration work. Sessions that don't touch
  migration don't pay for it.
- **Encodes a *procedure*, not just facts.** CLAUDE.md says "here are the
  rules." A skill says "here is the *workflow*: do this, then this, then
  this." That's more powerful for repetitive structured work.
- **Self-checklist embedded.** The skill includes a pre-delivery checklist
  the model runs against its own output. This catches most violations
  before the user sees them.
- **Composable.** You can add `architecture-guardrails-tests`, `architecture-guardrails-state`,
  etc. as sibling skills if the rule set grows.

### Cons
- **Trigger sensitivity.** If the user's phrasing doesn't match the
  description ("can you write me a quick helper that does X?"), the skill
  may not fire — and you get unguarded generation.
- **Two places to edit.** Skill body + spec docs. Easy to drift.
- **Less discoverable.** A new engineer has to know skills exist and
  inspect `.claude/skills/`.
- **Not portable to other tools.** CLAUDE.md is loaded by many Anthropic
  and third-party tools; skills are a Claude Code construct.

### Use it when
- Migration work is one of *several* activities in the repo and you don't
  want guardrails firing during the others.
- The workflow has multiple steps that benefit from being scripted
  (inventory lookup → planning → generation → self-check).
- You want a *named entry point* — engineers can think "use the migration
  skill" rather than "rely on default behavior."

---

## Approach C — A subagent (`architecture-conformance-reviewer`)

**What it is.** A specialist agent at
`.claude/agents/architecture-conformance-reviewer.md`, invoked explicitly via the `Agent`
tool. It does *not* generate code — its sole job is to audit code already
produced and return a structured verdict against the contract.

### Pros
- **Independent verification.** The reviewer reads the contract fresh,
  with no memory of how the code was written or why. That's the most
  reliable way to catch a model that talked itself into a violation.
- **Structured output.** PASS / NEEDS CHANGES / FAIL with rule citations.
  You can wire this into CI, into a `/review` slash command, or into a
  PR-bot — the format is predictable.
- **Doesn't pollute the main context.** The reviewer's reads and findings
  live in its own conversation; only the verdict comes back. Big files
  audited there don't bloat your primary thread.
- **Tools restricted to read-only** (`Read, Grep, Glob, Bash`) so it
  *cannot* "helpfully fix" what it finds — it can only report. That's
  what you want from a reviewer.

### Cons
- **Requires explicit invocation.** If the main agent forgets to call
  the reviewer (or the human forgets), nothing is enforced. The other
  two approaches are *opt-out*; this one is *opt-in*.
- **Latency cost.** A reviewer turn is a full extra round-trip — context
  load, audit, verdict. Not appropriate for every five-line change.
- **No generation-time prevention.** Catches violations after they're
  written, not before. Sometimes that means re-doing work the primary
  agent could have done correctly first time.
- **Maintenance overhead.** You now have a third document to keep
  aligned with the spec.

### Use it when
- You want a PR-gate quality bar — code does not merge until the reviewer
  passes it.
- The cost of a missed violation is high (regulatory, security,
  compliance — Humana healthcare context fits this).
- You want a second opinion that is *not* the same agent that wrote the
  code. (See: marking your own homework.)

---

## How they stack

These are not exclusive. The most effective configuration is **all three,
layered**:

1. **CLAUDE.md** is the universal floor. Every turn knows the direction
   and lexicon, even if no other mechanism fires.
2. **The skill** activates on migration-shaped tasks and runs the
   structured procedure. It will catch most violations at generation time.
3. **The subagent** is the gate. Before commit / before PR, invoke
   `architecture-conformance-reviewer` and require a PASS verdict.

A rough rule of thumb for the human reviewer to also follow:
- **Floor**: CLAUDE.md catches drift.
- **Generator**: the skill enforces patterns while writing.
- **Gate**: the subagent verifies independently before merge.

---

## Recommendations & open questions

### Strongly recommend
- **Keep the spec files as the single source of truth.** The three
  delivery vehicles must never restate rules — they only *reference* the
  specs. Otherwise you'll get rule drift.
- **Pin the contract.** When `target-contract.md` changes, bump a version
  header at the top so reviewers know what edition they're auditing
  against.
- **Tie the inventory to actual file paths.** Today the inventory's
  section 4 lists feature areas in the abstract. As features are ported,
  edit each row to point at the new `src/app/features/<name>/` path and
  mark it MIGRATED.

### Worth considering
- **A `/migrate` slash command** that invokes the skill explicitly, for
  engineers who want to opt-in deliberately rather than rely on the
  description-matcher.
- **A `/review-migration` slash command** that invokes the subagent on
  the current branch's diff automatically.
- **A pre-commit hook** that fails if any forbidden §12 pattern lands
  in staged files. This is the cheapest enforcement of all and doesn't
  depend on the model behaving correctly.

### Open questions for the team
- Do we want the subagent invoked **automatically** on every code-change
  turn, or only on demand? Automatic catches more, manual is cheaper.
- Where do **partial migrations** live? An inventory row is binary
  (MIGRATED or not) but real ports take weeks. Consider a "% complete"
  column or a separate `migration-progress.md`.
- How are **waivers** captured? Today the contract says "deviations
  require a waiver in the PR description." That's discoverable in
  GitHub but not in the code. A `// migration-waiver: §3, reason=X`
  comment convention might be worth adding.

---

## File map

```
.
├── CLAUDE.md                                  ← Approach A
├── ARCHITECTURE_NOTES.md                      ← this file
├── .claude/
│   ├── skills/
│   │   └── architecture-guardrails/
│   │       └── SKILL.md                       ← Approach B
│   └── agents/
│       └── architecture-conformance-reviewer.md  ← Approach C
└── docs/
    ├── architecture-source.png                ← legacy diagram
    ├── architecture-target.png                ← target diagram
    └── migration/
        ├── source-inventory.md                ← shared spec
        └── target-contract.md                 ← shared spec
```
