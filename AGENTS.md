# Working in this repository

Read [README.md](README.md) for user-facing behavior.

## Find the source

| Path | Purpose |
|---|---|
| `plugins/pstack-codex/skills/` | Skill instructions, playbooks, references, and helpers |
| `plugins/pstack-codex/config/models.defaults.json` | Shipped model and reasoning defaults |
| `plugins/pstack-codex/.codex-plugin/plugin.json` | Plugin metadata and release version |
| `.agents/plugins/marketplace.json` | Marketplace registration |
| `plugins/pstack-codex/skills/poteto-mode/scripts/` | PR helper, history reader, and worktree audit |
| `scripts/upstream/` | Upstream comparison and synchronization |
| `scripts/port/` | Adaptation manifest and port checks |
| `scripts/release/` | Build and packaging commands |
| `tests/` | Plugin runtime regression tests |
| `upstream.lock.json` | Initial and last synchronized upstream commits |

Edit source files in this checkout. Keep personal configuration and task artifacts outside the installed plugin cache.

## Preserve the port's behavior

- Keep upstream mappings and synchronization rules in [UPSTREAM.md](UPSTREAM.md). Follow its [exclusions](UPSTREAM.md#exclusions), [user-decision gate](UPSTREAM.md#check-and-prepare), and [copy and adaptation checks](UPSTREAM.md#verify-the-copy-and-adaptations) when changing porting rules or adaptations, or synchronizing upstream.
- Follow the [Codex runtime](plugins/pstack-codex/skills/poteto-mode/references/codex-runtime.md) for explicit skill invocation, local subagents, and other runtime conventions. Update dependent instructions when changing that contract.
- Keep model and reasoning effort as separate configuration fields. Preserve default roles unless the task changes them. Keep personal overrides outside the plugin and do not change the main chat's model.
- Resolve plugin paths relative to their files. Do not add personal paths, accounts, or credentials.
- Preserve license notices and source attribution.

## Write for the reader

- Keep README focused on installation, use, configuration, requirements, and removal.
- Add documentation under `docs/` only for durable information needed to use or maintain the project. Put temporary plans, debug logs, and task validation records in ignored `.work/` or the task's external runtime directory.
- Remove obsolete content from `.work/` after each release.
- Follow [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/). In [CHANGELOG.md](CHANGELOG.md), group notable user-visible changes by type under `Unreleased`. Keep each entry short and combine related fixes. Describe the user-visible effect and any required upgrade steps. Use `Fixed` for bug fixes. Omit internal work and routine documentation edits.
- When preparing a release, move the entries into a dated version section, add its comparison link, and update the `Unreleased` link to start at the new tag.
- After each release, update the local pstack-codex installation to the released version using [install.md](install.md). Preserve the current marketplace source and confirm that the installed version is enabled.
- Do not include validation steps or a Validation section in release descriptions. Report actual verification results in the chat.
- Update documentation when behavior changes. Do not describe planned checks as completed or old validation results as current guarantees.

## Verify the affected files

Run commands from the repository root unless shown otherwise. Choose checks for the changed behavior and report what actually ran.

- For documentation and skill instructions, inspect local links, referenced commands, and any affected cross-references. Run `git diff --check`.
- For changed Bash scripts, run `bash -n` and exercise the affected command. For changed JavaScript helpers, run `node --check` and the relevant behavior checks.
- For PR helper or history-reader changes, install development dependencies and run the relevant tests from the helper directory:

```bash
cd plugins/pstack-codex/skills/poteto-mode/scripts
bun install --frozen-lockfile
bun test
bun run typecheck
```

Upstream maintenance commands require Python 3, Bash, and Git. For upstream tracker changes, run `bash scripts/upstream/upstream.test.sh`.

When PR helper source or dependencies change, run `bash scripts/release/build.sh` and include the generated `plugins/pstack-codex/skills/poteto-mode/scripts/dist/watch-pr.mjs` and any changed dependency license notice. Do not edit the generated bundle by hand.

For packaging changes, run `bash scripts/release/package.test.sh` to build and verify a ZIP in a temporary directory. The packager discovers skill files, invocation metadata, and content under `references/`, `playbooks/`, and `assets/` automatically. Update the explicit file lists in the packager and test when a fixed input is added or removed.

To produce a release ZIP, build `watch-pr.mjs` first if it is missing or stale, then run `bash scripts/release/package.sh`. The script replaces any existing `dist/pstack-codex-<version>.zip` for that version.

## Commit messages

Follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/).

Use `<type>[optional scope][!]: <description>`. Use `feat` for new features, `fix` for bug fixes, and `docs` for documentation changes. Mark breaking changes with `!` or a `BREAKING CHANGE:` footer.

Describe the final change and its purpose. Keep debugging history and temporary check logs out of commit messages and PR descriptions.
