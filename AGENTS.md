# AGENTS.md

The notes every bot reads before it starts. The PLAYBOOK says what each station does; this file says what
is true about *this* repository. Sections are numbered because `factory/brief.tsv` selects and skips them
by number — renumbering them changes what each station is shown.

## 1. What this repository is

The Bot Factory Orca plugin, and the factory it installs. There is no application to run: the product is
the plugin (`plugin/`, TypeScript, rendered by Orca) and the engine it ships (`engine/`, `lines/`, POSIX
shell plus a little Python). A change here is judged by reading and by the test suites, never by using an
app, so any instruction about launching or recording a running product does not apply.

Layout that matters:

- `plugin/` — the panels and worker. `orca plugin test .` runs its tests.
- `engine/bin/`, `engine/tests/` — the scripts every line shares.
- `lines/dev/` — the dev line: its own `bin/`, `tests/`, `stations.tsv`, `PLAYBOOK.md`, `roles/`.
- `factory/` — what `install.sh` wrote into this checkout. **Generated.** Change `engine/` or `lines/dev/`
  and reinstall; an edit made directly in `factory/bin/` is overwritten by the next update.
- `.orca/` — generated typings, gitignored.

## 2. Before you change anything

`factory/` is in `FACTORY_PROTECTED_PATHS`, so a PR touching it is parked for the owner rather than approved
by bots alone. That is deliberate: it is the running factory. The same goes for `.github/` and
`tools/dev/verify.sh`.

If a change belongs in the engine, edit `engine/bin/<script>.sh`, then run
`bash install.sh --line dev <this checkout>` so `factory/` matches. Commit both.

## 3. Shell style

The engine runs under `set -euo pipefail`. Keep to POSIX-compatible bash, quote every expansion, and prefer
`local` in functions.

Portability is not optional here: this repository is developed on more than one platform, and the engine has
already been bitten by BSD-only assumptions. Before using a tool, check that the flag you want exists in both
BSD and GNU versions. Known traps, all of them real bugs that were fixed:

- `lockf` is BSD-only. Use `lock_run` from `engine/bin/lib.sh`.
- `stat -f %z` is BSD; GNU reads `-f` as "filesystem status" and prints a block to **stdout** before failing,
  so a `||` fallback alone is not enough — the first attempt has to be silenced on stdout too.
- `date -j -f` is BSD; GNU parses with `-d`.
- In Python, `str(Path)` uses the platform separator. Use `.as_posix()` for anything recorded or compared.
- Python's text mode writes CRLF on Windows. Pass `newline=""` when rewriting a file in place.

## 4. Tests

- `orca plugin test .` — the plugin's own tests.
- `./test.sh` — installs each line into a throwaway repo and runs every engine and line test there.
- `bash factory/tests/<name>-test.sh` — one suite against the installed factory.

Neither suite is fully green on Windows yet; `tools/dev/verify.sh` says exactly which parts it runs and why.
A test that fails for a platform reason is a bug to report, not a result to work around.

## 5. Evidence in pull requests

Every PR carries evidence: test output, or the exact commands you ran and what came back. The repository's
own pull request template asks for it, and a PR without it is not reviewed. Paste the real output; do not
summarise a run you did not do.

## 6. Commits and pull requests

One logical change per PR, small enough to read in one sitting. Write the commit message to explain why the
change is right, not what the diff already shows. Say plainly what you did not verify.

## 7. What to do when you are unsure

Stop and say so, in the PR or the issue. A parked PR with a clear question costs far less than a confident
change in the wrong direction. This is a tool other people run unattended on their own machines; a wrong
guess here runs on their hardware, not yours.
