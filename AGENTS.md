# Working on Human-ton

Human-ton is a portable Korean and English prose-editing skill. The host agent
performs the editing; the Python scripts install the package and compare
literals. Both scripts use only the Python 3.9+ standard library.

## Entry points

- `skills/human-ton/SKILL.md`: editing workflow and version metadata.
- `skills/human-ton/references/`: language, rhythm, voice, examples, and limits.
- `scripts/install.py`: shared installer for Codex, Claude Code, and Kiro CLI.
- `integrations/kiro/human-ton.json`: project-scope Kiro agent template.
- `skills/human-ton/scripts/check_literals.py`: optional read-only comparison.
- `tests/`: installer and literal-checker behavior tests.
- `docs/README.md`: documentation index; `docs/design.md` records the design.

## Local checks

Run commands from the repository root:

```bash
python3 -m unittest discover -s tests -v
git diff --check
```

Use the temporary-directory workflow in `docs/onboarding.md` for installation
checks. Keep development runs separate from installed personal skills.
The unit tests require no host CLI or model access.

## Invariants

- Edit the canonical package under `skills/human-ton/`. Keep its references
  relative to that directory and retain both license and attribution files.
  Root project docs are not copied into installations.
- Preserve meaning, register, and the requested editing scope. Treat unchanged
  natural prose as a valid result. Never describe literal checks as semantic
  validation or claim an AI detection score.
- Keep installation preflight across all selected destinations, conflict
  refusal without `--replace`, source staging, and backups outside skill
  discovery paths. Preserve rejection of symlinks and overlapping paths.
  Filesystem renames are atomic per path, not a crash-proof transaction.
- Keep the Kiro template's project `skill://` resource. The installer rewrites
  it for user scope. Its tools are `read` and `write`; only `read` is preapproved.
- The literal checker reads UTF-8 and returns JSON with exit codes `0/1/2`.
  Preserve exact counts, its read-only behavior, and explicit semantic limits.

## Documentation and evidence

Keep the existing Korean README, changelog, and historical design/evaluation
records in their current language. New public guides use English followed by
Korean with matching commands and facts.

Update affected guides and the Unreleased changelog for user-facing changes.
Change `metadata.version` only as part of an intended release. Preserve released
entries and existing `evals/results/` evidence; record later evaluations
separately with their actual CLI, model, skill version, and checks.

For editing-rule changes, review relevant cases in `evals/cases.json` as well as
the code tests. `evals/trigger-cases.json` is a fixture set, not evidence of
measured automatic selection. Report model or CLI checks only when performed.
