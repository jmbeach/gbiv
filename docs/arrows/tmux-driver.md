# Arrow: tmux Driver

The only gbiv component that touches the tmux CLI: list_windows, list_panes, capture_pane, send_keys.

**Status**: OK (sampled 2026-12-27) — All 27 specs implemented.

## References

| Artifact | Location |
|---|---|
| HLD sections | `docs/high-level-design.md` |
| LLD | `docs/llds/tmux-driver.md` |
| EARS specs | `docs/specs/tmux-driver.md` |
| Source | `crates/gbiv-core/src/tmux.rs`, `crates/gbiv/src/orchestration/tmux_driver.rs` |
| Tests | Inline `#[cfg(test)]` modules in both source files |

## Spec Coverage

| Category | Spec IDs | Implemented | Deferred | Gaps |
|---|---|---|---|---|
| Shared core primitives | TMX-DRV-001..012 | 12 | 0 | 0 |
| Orchestration-only operations | TMX-DRV-013..027 | 15 | 0 | 0 |
| **Total** | | **27** | **0** | **0** |

## Architecture

**Purpose:** Centralize tmux subprocess invocation, argument escaping, and exit-code handling so the rest of gbiv can be tested against a fake driver.

**Key Operations:**
1. `list_windows` — enumerate windows in a session
2. `list_panes` — enumerate panes in a window with `pane_id`, `pane_pid`, `pane_current_command`, `pane_current_path`
3. `capture_pane` — capture recent textual contents of a pane
4. `send_keys` — type text into a pane and press Enter

## Work Required

None.
