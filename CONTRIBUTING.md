# Contributing to repotool

Thanks for your interest in contributing. Bug reports, fixes and new features
are all welcome.

Everyone participating in this project is expected to follow the
[Code of Conduct](CODE_OF_CONDUCT.md).

## Reporting bugs

Report bugs and request features through [GitHub
Issues](https://github.com/tenstorrent-riscv-software/repotool/issues). For a
bug, include:

- the output of `rt --version`, `git --version` and `python3 --version`
- the relevant `[[repo]]` entries from your manifest
- the command you ran and its output; rerunning with `-v`, where the command
  supports it, shows every git invocation and its output

Do not report security vulnerabilities through public issues; follow the
[security policy](SECURITY.md) instead.

## Submitting changes

Bug fixes and new functionality are submitted as pull requests. Pull requests
are reviewed weekly. For a large change, consider opening an issue first to
discuss the approach.

### Development setup

You need Python 3.12 or later, git, and [`just`](https://github.com/casey/just).

```
$ just venv            # create .venv with the dev dependencies
$ just install_hooks   # optional: run lint, typecheck and tests on commit
```

The hooks require [`prek`](https://github.com/j178/prek), which must be
installed separately. The configuration uses prek's built-in hooks (`repo:
builtin`), which the `pre-commit` tool doesn't support.

### Requirements for changes

- **Keep `repotool.py` self-contained.** It is designed to be copied into
  other repositories and run on its own, so it must stay a single file that
  depends only on the Python 3.12 standard library.
- **Add tests.** Behaviour changes need tests in `tests/`. Tests build real git
  repositories in pytest's `tmp_path`; don't use mocks.
- **Pass the checks.** `just test`, which runs lint, typecheck and pytest, must
  pass. CI runs the same checks on every pull request.
- **Update the documentation.** Document user-visible changes in the relevant
  page under `docs/`, and in `README.md` only if the overview changes. Record
  changes to a design decision in [`docs/design.md`](docs/design.md).
- **Add SPDX headers** to new source files:

  ```
  # SPDX-License-Identifier: Apache-2.0
  # SPDX-FileCopyrightText: 2026 Tenstorrent USA, Inc.
  ```

### Commit messages

Use a scoped subject in the imperative mood, `<scope>: <description>`, where
the scope is the command or area changed, for example
`sync: Fetch a missing pinned rev by name`. Use the body to explain why the
change is needed, not just what it does.

### Versioning

repotool follows [Semantic Versioning](https://semver.org). The version is
recorded in two places that must match: `__version__` in `repotool.py`, which
`rt --version` prints, and `version` in `pyproject.toml`, which packaging tools
report. Pull requests don't change it; the version only changes when a release
is made.

Between releases the version is a development version: the next patch release
with a `.dev0` suffix, e.g. `0.2.1.dev0` after `0.2.0`. The commit that
copies `repotool.py` into another repository should name the repotool commit
it came from, but `rt --version` is what users see. If unreleased code
reported the last release's version, `rt --version` couldn't tell a copy
taken from `main` apart from the release. Under
[PEP 440](https://peps.python.org/pep-0440/) a development version sorts after
the previous release and before the next one (`0.2.0 < 0.2.1.dev0 < 0.2.1`).
The suffix is written `.dev0` rather than `.dev` because packaging tools
normalize `.dev` to `.dev0`; writing the normalized form keeps `rt --version`
and `pip show` identical.

The development version is only a guess at the next release. It doesn't
commit the project to a patch release: if the changes warrant one, the next
release can be `0.3.0` instead.

To make a release:

1. Choose the version from the changes since the last release tag: a patch
   release for bug fixes only, a minor release for new features or behaviour
   changes. Before 1.0, a minor release may also include incompatible changes.
2. Set both version strings to the release version and commit, e.g.
   `repotool: Bump version to 0.2.1`.
3. Tag that commit with an annotated tag, `git tag -a v0.2.1`.
4. Set both version strings to the next patch release's development version
   and commit, e.g. `repotool: Bump version to 0.2.2.dev0`.

### Coding agents

repotool is developed with the help of large language model (LLM) coding
tools. If you use one, point it at [`AGENTS.md`](AGENTS.md), which describes
the architecture, the decisions that changes must respect, and the conventions
above.

## License

By contributing, you agree that your contributions are licensed under the
[Apache License 2.0](LICENSE), the license that covers this project, except
for contributions to the documentation in `docs/`, which are licensed under
[CC BY 4.0](LICENSE-DOCS).
