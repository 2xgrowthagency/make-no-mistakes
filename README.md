# Make No Mistakes

Make No Mistakes helps developers and reviewers choose checks that match the
risk of a change. Crosscheck, its verification engine, checks evidence against
the exact version under review.

**Requirements:** Git, a POSIX shell, Python 3.11+ with `venv` and `pip`, and
network access to fetch Python dependencies. You only need Codex or Claude Code
if you want to use the skills there.

## Quickstart

Install the Crosscheck `0.3.0-rc.1` candidate from source. No model account is
needed for the runtime or this smoke check.

```bash
git clone https://github.com/2xgrowthagency/make-no-mistakes.git
cd make-no-mistakes
./scripts/install-runtime.sh .venv-crosscheck
.venv-crosscheck/bin/crosscheck evaluate --help
```

The installer creates `.venv-crosscheck` and refuses to overwrite an existing
environment. The last command lists what you need to evaluate a target.

## When to use it

- For small, reversible edits, the [Make No Mistakes skill](plugins/crosscheck/skills/make-no-mistakes/SKILL.md)
  starts with the diff and the finished work. For higher-risk code changes, it
  calls for focused tests and fresh independent verification. Kun Chen's
  upstream `no-mistakes` skill and CLI are separate and only apply when the
  repository is eligible and their use is authorized.
- Use Crosscheck when you can supply evidence and a fresh read of the exact
  target. UI checks need a live run and current desktop and mobile screenshots.
  Record interactions in order for multi-step flows and verify persisted changes
  when the workflow writes data.
- Crosscheck does not run your tests, launch a verifier, or make the target
  read-only. It cannot guarantee zero defects. A valid `PASS` clears only the
  checked target, not a merge or deployment decision.

## Optional skill setup

The skills are separate from the Python runtime. Run these commands from a
checkout you've reviewed.

### Codex

Use a Codex CLI that supports `codex plugin marketplace add` and `codex plugin add`.

```bash
codex plugin marketplace add "$PWD"
codex plugin add crosscheck@independent-qa-agent
```

Start a fresh task and invoke `$make-no-mistakes` to choose checks or `$crosscheck`
for independent verification. `independent-qa-agent` is the marketplace ID.

### Claude Code

Replace `/path/to/target-project` with an existing project directory.

```bash
./scripts/install-claude-skill.sh /path/to/target-project crosscheck
./scripts/install-claude-skill.sh /path/to/target-project make-no-mistakes
```

The installer writes to the project's `.claude/skills/` and won't overwrite
existing skills. Install `crosscheck` first, then `make-no-mistakes`. Start a
fresh session in that project and invoke `/make-no-mistakes` or `/crosscheck`.

See the [migration guide](docs/migration.md) for existing installations and
the [instruction discovery checks](docs/integrations.md#instruction-discovery)
for testing skill loading separately from installation.

## Runtime usage

A fresh, independent verifier supplies the evidence manifest and current target
snapshot. The caller must keep the target read-only and the verifier separate
from whoever produced the work.

```bash
.venv-crosscheck/bin/crosscheck evaluate \
  --manifest /path/to/evidence/evidence-manifest.json \
  --evidence-root /path/to/evidence \
  --current-target /path/to/current-target.json \
  --target-root /path/to/read-only-product \
  --output /path/to/new-private-report-directory
```

Keep the report and receipt with the original evidence. Exit codes are `0` for
`PASS`, `1` for `FAIL`, and `2` for `BLOCKED` or invalid inputs. Before relying on
a stored result, run `.venv-crosscheck/bin/crosscheck verify-receipt` with a fresh
target snapshot, the same evidence inputs and `--receipt /path/to/receipt.json`
instead of `--output`. A changed target or expired result needs new verification.

See the [runtime contracts](docs/contracts.md),
[supported target types](plugins/crosscheck/runtime/crosscheck/profiles.json),
[synthetic evidence bundle](examples/evidence),
[example result comments](examples/comments) and
[integration interfaces](docs/integrations.md).

## Development

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python tests/validate.py
.venv/bin/python -m unittest discover -s tests -v
.venv/bin/python tests/install_smoke.py
git diff --check
```

See [contribution and release requirements](CONTRIBUTING.md).

[MIT license](LICENSE). Migration behavior derives from John Chan’s public v0.2.1
implementation.
