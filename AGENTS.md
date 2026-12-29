# AGENTS.md

## Testing instructions

- Run `cargo nextest run`

## Linked-Intent Development (MANDATORY)

**Consult the `linked-intent-dev` skill for ALL code changes.** All changes start with intent:

```
HLD → LLDs → EARS → Tests → Code
```

- **New features**: Full workflow (HLD → LLD → EARS → Plan)
- **Bug fixes**: Coherence check only (verify existing specs/tests/code align)
- **If unsure**: Use the full workflow

Mutation, not accumulation — docs reflect current intent, not history.

### Navigation

`gbiv` is a single product — one binary, one crate — with two functional domains:
**worktree management** and **fleet orchestration** (the `gbiv start` daemon + the
`gbiv-orchestrate` skill). Docs are flat, not split per-product.

| What you need | Where to look |
|---|---|
| High-level design | `docs/high-level-design.md` |
| Low-level designs | `docs/llds/` |
| EARS specs | `docs/specs/` |
| Implementation plans | `docs/planning/` |
| Arrow of intent tracking | `docs/arrows/index.yaml` (domains grouped under `taxonomy`) |

### Terminology

- **LLD**: Low-level design — detailed component design docs in `docs/llds/`
- **EARS**: Easy Approach to Requirements Syntax — structured requirements in `docs/specs/`. Markers: `[x]` implemented, `[ ]` active gap, `[D]` deferred
- **Arrow**: A traced dependency from HLD through code, tracked in `docs/arrows/`

### Code Annotations

Annotate code with `@spec` comments linking to EARS IDs:

```
// @spec AUTH-UI-001, AUTH-UI-002
```

Test files also reference specs for traceability.

<!-- vat:agent-instructions -->
## Backlog (VAT)

This project tracks tasks in `backlog/backlog.md` with
[VAT](https://github.com/jmbeach/vat). Use the `vat` commands below to change
a task's ID or status instead of editing its `[...]` markers by hand.

`backlog/` is a separate git repo, `jmbeach/gbiv-backlog`, and this repo ignores
it. If it is missing, clone it to `backlog/`. Don't run `vat init`, which would
start a second, unconnected backlog.

### Adding a task

Add a one-line `- ` bullet above the first `---` line that follows the file's
frontmatter, without an ID. Keep the title to 120 characters or fewer, not
counting `[...]` tags; `vat sync` rejects longer ones and changes nothing.
Put any further detail on indented lines directly under the bullet:

```
- rewrite the cache layer
    why: the LRU is thrashing on hot keys
    start with the session cache
```

Then run `vat sync`. It gives each new bullet a permanent ID such as
`[gbv-7k2]`, moves the indented lines into `backlog/items/<id>.md`, and
leaves a link to that file on the bullet. To add detail later, edit the item
file, or indent more lines under the bullet and sync again to append them.

### Working on a task

Read the bullet and its item file, if it has one, before starting.

- `vat start <id>`: claim the task. It fails if someone already has it.
- `vat block <id> <blocker-id>` / `vat unblock <id>`: mark a task as waiting on
  another, or clear that.
- `vat done <id>`: finish the task. This deletes the bullet and its item file,
  and unblocks tasks that were waiting on it.

`vat start` needs your name set once: `vat config set user.name <name>`.
The `vat` command never runs git. After using it, commit and push from inside
`backlog/` (`git -C backlog ...`); others can't see a claim until it is pushed.
The `vat` skill commits and pushes for you, but only when `backlog/` has no
uncommitted or unpushed changes.
