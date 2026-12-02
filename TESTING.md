# Test report

Tested by **Chaitanya Dhamdhere** on 2026-12-02, from this repository's own code.

| | |
|---|---|
| Machine | macOS 27.2.1, Apple Silicon (arm64) |
| Toolchain | Node v24.14.0, Go go1.26.3, Python 3.12 (uv), npm 11.9.0 |
| Overall | **All checks passed** |

## Results

| Step | Result | Time | Command |
|---|---|---|---|
| validate | PASS | 0s | `python3 '/private/tmp/claude-501/-Users-chaitu0608-Library-Application-Support-Claude-scratch-workspaces-db5d305c-9545-4198-b22e-df2d6bf5783` |

## What this means

Conductor is a set of agent skills, not compiled code, so the test is structural: both plugin manifests parse, and all 6 skills have valid frontmatter, a name matching their folder (as the Agent Skills spec requires) and real instructions.

## Output

<details><summary>validate — PASS</summary>

```text
manifest ok: plugin.json
manifest ok: .claude-plugin/marketplace.json
ok  conductor-implement  (name=conductor-implement)
ok  conductor-new-track  (name=conductor-new-track)
ok  conductor-revert  (name=conductor-revert)
ok  conductor-review  (name=conductor-review)
ok  conductor-setup  (name=conductor-setup)
ok  conductor-status  (name=conductor-status)
6 skills, 0 problems
```

</details>


## Agent Stack guide check

Install changed upstream: Conductor is now a plugin for Antigravity (`agy plugins install`) and Claude Code (`/plugin install conductor`), not a Gemini CLI extension. Guide and doctor check fixed.
