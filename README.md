# meltano-plugins

Monorepo of [Meltano](https://meltano.com/) / [Singer SDK](https://sdk.meltano.com/) plugins (Meltano extractors and loaders—Singer taps and targets) maintained by PawsForLife. Sources are listed below.

**Repository:** [github.com/PawsForLife/meltano-plugins](https://github.com/PawsForLife/meltano-plugins) (public)

---

## Plugins

| Plugin | Type | Description | Upstream source |
|--------|------|-------------|-----------------|
| **restful-api-tap** | Extractor (tap) | Singer tap that extracts from REST API sources; auto-discovered stream schemas. Supports multiple auth types (Basic, API Key, Bearer, OAuth, AWS). | [Widen/tap-rest-api-msdk](https://github.com/Widen/tap-rest-api-msdk) |
| **tap-talon-one** | Extractor (tap) | Singer tap that extracts campaigns, incremental events, and application config/reference data (application settings, cart item filters, event types) from the Talon.One Management API. | Pet Circle |
| **tap-braze** | Extractor (tap) | Singer tap that extracts Braze campaign and canvas details (attributes: type, schedule, channels, messages, tags, timestamps) from the Braze REST API, fanning one details call out per id from the list endpoints via the Singer SDK parent-child mechanism. | Pet Circle |
| **target-gcs** | Loader (target) | Singer target that loads data to Google Cloud Storage (destination). Writes JSONL to a configurable bucket with configurable key naming. | [Datateer/target-gcs](https://github.com/Datateer/target-gcs) |

The upstream forks are heavily modified; Meltano uses the plugin names shown above.

---

## Installation

These plugins are **custom** (not published to the Meltano Hub or PyPI). Add them to your Meltano project by editing `meltano.yml` with `pip_url` and `namespace`. Do **not** set `variant` on custom plugins (see Troubleshooting). Do not add them via `meltano add` from the Hub.

Install from this GitHub repo using Meltano’s `pip_url` and the **subdirectory** fragment so each plugin is installed from its own path.

### 1. Add the plugin in `meltano.yml`

- Use the `#subdirectory=` fragment in `pip_url`.
- Use a **plain** `git+https://...` URL (do not use the `package @ url` form—some installers fail with "Failed to parse: `@`").
- Set `namespace` for each custom plugin; **omit** `variant` so Meltano uses your project definition instead of looking on the Hub.

**Extractor (restful-api-tap):**

```yaml
plugins:
  extractors:
    - name: restful-api-tap
      namespace: restful_api_tap
      pip_url: git+https://github.com/PawsForLife/meltano-plugins.git#subdirectory=taps/restful-api-tap
      # Optional: pin to a ref (branch, tag, or commit)—put ref before #
      # pip_url: git+https://github.com/PawsForLife/meltano-plugins.git@v1.0.0#subdirectory=taps/restful-api-tap
```

**Extractor (tap-talon-one):**

```yaml
plugins:
  extractors:
    - name: tap-talon-one
      namespace: tap_talon_one
      pip_url: git+https://github.com/PawsForLife/meltano-plugins.git#subdirectory=taps/tap-talon-one
```

**Extractor (tap-braze):**

```yaml
plugins:
  extractors:
    - name: tap-braze
      namespace: tap_braze
      pip_url: git+https://github.com/PawsForLife/meltano-plugins.git#subdirectory=taps/tap-braze
```

**Loader (target-gcs):**

```yaml
plugins:
  loaders:
    - name: target-gcs
      namespace: target_gcs
      pip_url: git+https://github.com/PawsForLife/meltano-plugins.git#subdirectory=loaders/target-gcs
```

### 2. Install and run

```bash
meltano install
```

Then run your pipelines as usual (e.g. `meltano run restful-api-tap target-gcs`).

### Version pinning

To pin to a tag, branch, or commit, put the ref before `#` in the URL:

```yaml
pip_url: git+https://github.com/PawsForLife/meltano-plugins.git@v1.0.0#subdirectory=taps/restful-api-tap
```

### Troubleshooting

- **"Extractor/Loader 'X' is not known to Meltano"** — Custom plugins must **not** set `variant`. Meltano treats `variant` as "look up on the Hub only"; since these plugins are not on the Hub, remove `variant` and ensure `namespace` is set so the project definition is used.
- **"Failed to parse: `@`" / "Expected package name starting with an alphanumeric character, found `@`"** — Do not use the PEP 508 form `package @ git+https://...` in `pip_url`. Use a plain URL: `git+https://github.com/PawsForLife/meltano-plugins.git#subdirectory=...`.

---

## Development

To bootstrap all plugins and git hooks from the repository root:

- Run **`./install.sh`** — discovers plugins via `scripts/list_packages.py`, runs each plugin's `install.sh` (exits on first failure), installs pre-commit if not present, and runs `pre-commit install --hook-type pre-push --hook-type commit-msg`. Run this at least once so each plugin has a `.venv`; the hook depends on it. Checks (ruff, mypy, pytest) run on **`git push`** only, not on commit, and only when the pushed range touches `taps/`, `loaders/` or `scripts/`.
- To run all checks without pushing: **`pre-commit run --all-files --hook-stage pre-push`** (ruff, mypy, and pytest per plugin, plus the `scripts/` tests). A plain `pre-commit run` skips them, because they run at the `pre-push` stage.

### Commit messages

This repo enforces [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) (`<type>(<scope>): <description>`, e.g. `feat(tap-talon-one): add campaigns stream (DNA-9537)`):

- **CI:** the `Lint Commit Messages` workflow checks commits on PRs into `main` with rules mirroring puggle's shared variant (advisory for now; merge commits are ignored). Promotion PRs into `release` are deliberately not linted.
- **Local:** a `commit-msg` gitlint hook rejects non-conventional messages (installed by `./install.sh`; config in `.gitlint`).
- **PR titles:** merges use `PR_TITLE`, so the PR title lands in history — write it in Conventional Commits form with a trailing key, e.g. `feat: add campaigns stream (DNA-9537)`.

See [Pet Circle commit-message linting](https://petcircle.atlassian.net/wiki/spaces/TEC/pages/2786427719) and `.claude/skills/commit/SKILL.md`.

---

## Directory layout

- `taps/restful-api-tap/` — **restful-api-tap** (Singer tap for REST API sources; Meltano extractor (tap))
- `taps/tap-talon-one/` — **tap-talon-one** (Singer tap for Talon.One campaigns, events, and application config/reference data; Meltano extractor (tap))
- `taps/tap-braze/` — **tap-braze** (Singer tap for Braze campaign and canvas details via parent-child list/details fan-out; Meltano extractor (tap))
- `loaders/target-gcs/` — **target-gcs** (Singer target for GCS; Meltano loader (target))

Each subdirectory is a standalone Python package with its own `pyproject.toml` and is installable via `pip` from that path.

---

## Documentation

See [docs/](docs/README.md) for **developing new plugins** (Singer SDK, Singer spec, building taps and targets) and using plugins from this monorepo.

---

## References

- [Meltano — Plugin management (custom fork)](https://docs.meltano.com/guide/plugin-management/#using-a-custom-fork-of-a-plugin)
- [Meltano — Plugin definition syntax](https://docs.meltano.com/reference/plugin-definition-syntax/) — `name`, `variant`, `pip_url`
- [pip VCS support](https://pip.pypa.io/en/stable/topics/vcs-support/) — `subdirectory` and URL fragments
