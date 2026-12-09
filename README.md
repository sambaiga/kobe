<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="assets/logo.svg" alt="kobe: profiles, generator, skills" width="480">
  </picture>
</p>

<p align="center">
  <strong>Start every new Python project on solid ground.</strong><br>
  Two ready-made project setups, a one-command generator, and the coding skills that go with them.
</p>

---

## What is Kobe?

*Kobe* is Swahili for **tortoise**, the animal that carries its foundation on its back.

Starting a Python project usually means hours of setup: choosing tools, wiring up testing, adding security checks, writing automation. Kobe does that for you. You run one command and get a new project that already follows good practice, with quality checks, tests, and security built in from day one.

**In short:** Kobe is a starter kit. It does not do your project's work. It makes sure your project begins well set up.

## Who is it for?

| If you are... | Kobe gives you... |
|---|---|
| **A researcher or student** | A repository set up for reproducible experiments, so others can rerun your results |
| **A developer building a package** | A library ready to publish to PyPI, with testing and releases automated |
| **A team lead or reviewer** | One shared standard, so every project looks and behaves the same way |

## Quick start

You need [uv](https://docs.astral.sh/uv/) installed. Then pick the setup that fits:

```bash
# A research or reproducibility project
uv run python new.py my-study --profile experiment

# A package you plan to publish to PyPI
uv run python new.py my-library --profile library
```

Then enter your new project and check that everything works:

```bash
cd my-study
uv sync             # install dependencies
make hooks          # turn on the automatic checks
make check          # run all checks
make docker-build   # optional: build a small Docker image (needs Docker)
```

<details>
<summary><strong>Does your project need a private git dependency?</strong></summary>

<br>

Add a token name when generating:

```bash
uv run python new.py my-study --profile experiment --private-token TWIGA_TOKEN
```

This sets up the GitHub workflows and installs `git` in the Docker build stage. To build the image, pass your token as a build secret:

```bash
make docker-build DOCKER_FLAGS="--secret id=token,env=TWIGA_TOKEN"
```

</details>

## Choose your profile

Both profiles share the same base. They differ only where a library and an experiment really differ.

| | **`library`** | **`experiment`** |
|---|---|---|
| **Best for** | Code others will install and use | Research, analysis, reproducibility |
| **Layout** | Package at the repository root, one module per focus, public API in `__init__.py`, `py.typed` | Package in four layers (see below), with an import contract |
| **Extras** | Optional extras, Python 3.12 and 3.13 test matrix, automatic PyPI publishing on a `v*` tag, changelog via commitizen | `data/`, `notebooks/`, `paper/`, regenerated `results/` (not committed), `make run`, `make status`, optional private-dependency token |
| **Docker** | `make docker-build` | `make docker-build`, and `make docker-run` to run the experiment |
| **Minimum test coverage** | 80 % | 70 % |

<details>
<summary><strong>The four layers of the <code>experiment</code> profile</strong></summary>

<br>

| Layer | Role |
|---|---|
| `conditions` | Declarations: what you are testing |
| `scoring` | Pure calculations, with no file or network access |
| `analysis` | Reading and writing data (I/O) |
| `steps` | The command-line entry points |

An import contract enforces the layering, so the layers cannot quietly depend on each other in the wrong direction.

</details>

## What every project gets

Whichever profile you choose, your new project includes:

| Area | What you get |
|---|---|
| **Dependencies** (`uv`) | Locked, reproducible installs, with the lock file committed |
| **Code quality** (`ruff`, `ty`) | Style, complexity limits, and type checking, with no ignored rules at the start |
| **Testing** (`pytest`) | Strict configuration, warnings treated as errors, coverage floor, property-based tests with `hypothesis` |
| **Pre-commit checks** (`prek`) | Automatic checks before each commit and push |
| **Security** | Secret and private-key detection, `bandit`, weekly `pip-audit`, workflow auditing with `zizmor` |
| **Automation** (GitHub Actions) | CI with pinned, least-privilege workflows and Dependabot updates |
| **Docker** | A small image that runs as a non-root user |
| **Collaboration** | A `.claude/CLAUDE.md` with working rules and a pull request template with a checklist |

<details>
<summary><strong>Technical details for each area</strong></summary>

<br>

**uv**
- `requires-python`, `.python-version`, `required-version`
- Dependency groups (PEP 735) with `default-groups`
- A committed `uv.lock`, and `uv sync --locked` in CI
- `uv build` and `uv publish --trusted-publishing always`
- `uvx` for one-off tools

**prek** (a fast Rust drop-in for pre-commit; the hook file is `config/pre-commit.yaml`, so run `uvx pre-commit run -c config/pre-commit.yaml` if you prefer pre-commit)
- On commit: ruff, codespell, secret and private-key detection, bandit, the `uv-lock` check, commitizen, and a hook that rejects AI co-author trailers
- On push: `ty`, a Google-docstring check, and `deptry`

**ruff**
- Limits on complexity, branches and statements
- No `print` in library code
- numpy and pandas checks
- Google-style docstrings

**ty**
- Type checking that starts with no ignored rules

**pytest**
- Strict markers and config, warnings as errors
- Branch coverage with a floor
- `hypothesis` for invariants
- `diff-cover` requiring 90 % coverage of the lines a pull request changes

**GitHub Actions**
- Actions pinned by commit SHA
- Least-privilege permissions and `persist-credentials: false`
- Weekly `pip-audit`
- `zizmor` to audit the workflows
- A main-branch guard
- Dependabot for the actions, the lock file and the Docker image

**Docker**
- `docker/Dockerfile`: two stages on `python:3.12-slim`, a locked `uv` install with a cache mount, and only the virtual environment copied into the final image
- `docker/Dockerfile.dockerignore` keeps the build context small
- The `experiment` profile adds `docker/compose.yaml`, which mounts `data/` read-only and writes `results/` to your machine

</details>

## What your project looks like

Settings live in their own folders, so the top level stays easy to read.

```text
my-study/
├── my_study/          your code
├── tests/             your tests
├── config/            settings for the automatic checks
├── docker/            Docker files
├── scripts/           helper scripts
├── .github/           automation on GitHub
├── .claude/           working rules for Claude Code
├── Makefile           the commands you run
└── pyproject.toml     dependencies and tool settings
```

The `experiment` profile also has `data/`, `notebooks/` and `paper/`.

## The coding skills

The `skills/` folder holds reusable coding guidance, written as skills for Claude Code:

| Skill | Covers |
|---|---|
| `coding-standards` | General code quality rules |
| `python-performance` | Writing faster Python |
| `python-testing` | Testing practice |
| `numerical-correctness` | Getting numbers right |
| `project-organisation` | Structuring a project |
| `pytorch-lightning-engineering` | Deep learning code with PyTorch Lightning |

**Install them once:**

```bash
skills/install.sh
```

This links each skill into `~/.claude/skills`, so an edit here is live in every project. The script skips any skill that already exists there as a real folder. Move that folder away first if you want Kobe's version.

## Changing the standard

The profile files are plain files, not templates. Edit them directly.

- **Safe to change:** CI generates each profile into a temporary project and runs ruff, ty, deptry, the import contract, the tests and the hooks on it, and builds and runs its Docker image. A profile that stops working fails here first.
- **Existing projects:** A new project is a snapshot. To bring an older project up to date, diff it against the profile.

## Design choices and known limits

<details>
<summary><strong>Why these choices? What is not yet verified?</strong></summary>

<br>

- **No template engine.** A new project is a snapshot, so copier's `update` was not needed, and plain files can be linted and tested. If you later want to push changes to existing projects, copier is the natural next step.
- **prek is 0.x.** It is used because it is faster and compatible with the existing config. The `pygrep`, `python` and `system` hook types this repo uses were checked. Fall back to `uvx pre-commit` if it ever misbehaves.
- **ty is young.** It starts strict here. Keep it pinned and treat any ignored rule as debt with a date.
- **Not verified here:**
  - The GitHub workflows only run on GitHub. The generated project's tests and hooks are run locally and in this repository's CI.
  - `uv publish` and the Dependabot `uv` ecosystem should be checked on the first real release and the first Dependabot run.
  - CI builds the private-dependency image with a placeholder token; fetching a real private repository in Docker has not been tried.

</details>

## License

Apache-2.0. See [LICENSE](LICENSE).
