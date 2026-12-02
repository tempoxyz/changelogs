<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/banner-light.svg">
    <img alt="changelogs" src=".github/banner-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  Changelog management for Rust, Python, Go, and TypeScript¹ workspaces.
  <br>
  <sub>¹ TypeScript support is coming soon.</sub>
</p>

## Quick Start

```bash
# Install changelogs
curl -sSL changelogs.sh | sh

# Initialize changelogs in your workspace
changelogs init

# Add a changelog for your changes
changelogs add

# See what would be released
changelogs status

# Apply version bumps and generate changelogs
changelogs version
```

## Workflows

```mermaid
flowchart LR
    subgraph Development
        A[Make Changes] --> B[Open PR]
        B --> C{Bot comments<br/>with changelog link}
        C --> D[Add changelog]
        D --> E[Merge PR]
    end
    subgraph Release
        E --> F[/RC PR created/]
        F --> G[Merge RC PR]
        G --> H[/📦 Packages released/]
    end
```

### Development

| # | Step | Description |
|:-:|:-----|:------------|
| 1 | Make changes & open PR | Implement your feature or fix |
| 2 | Bot comments on PR | Links to add/edit changelog (AI pre-fills if enabled) |
| 3 | Add changelog & merge | Changelog gets staged in `.changelog/` |

### Release

| # | Step | Description |
|:-:|:-----|:------------|
| 1 | Push to main | Triggers release workflow |
| 2 | RC PR created | Version bumps and changelog updates |
| 3 | Merge RC PR | Packages published, GitHub releases created |

## Installation

### Pre-built binaries (recommended)

```bash
curl -sSL https://changelogs.sh | sh
```

Or download directly from [GitHub Releases](https://github.com/wevm/changelogs/releases):

| Platform | Download |
|----------|----------|
| Linux (x86_64) | [changelogs-linux-amd64](https://github.com/tempoxyz/changelogs/releases/latest/download/changelogs-linux-amd64) |
| Linux (ARM64) | [changelogs-linux-arm64](https://github.com/tempoxyz/changelogs/releases/latest/download/changelogs-linux-arm64) |
| macOS (Intel) | [changelogs-darwin-amd64](https://github.com/tempoxyz/changelogs/releases/latest/download/changelogs-darwin-amd64) |
| macOS (Apple Silicon) | [changelogs-darwin-arm64](https://github.com/tempoxyz/changelogs/releases/latest/download/changelogs-darwin-arm64) |

## Commands

| Command | Description |
|---------|-------------|
| `init` | Initialize `.changelog/` directory |
| `add` | Create a new changelog interactively |
| `add --ai "<command>"` | Generate changelog using AI (see [Supported AI Providers](#supported-ai-providers)) |
| `status` | Show pending changelogs and releases |
| `version` | Apply version bumps and update changelogs |
| `version --prerelease rc` | Apply prerelease bumps like `1.6.0-rc1`, then `1.6.0-rc2` |
| `publish` | Publish unpublished packages to their registry (crates.io, PyPI) and tag the releases |
| `publish --registry <name>` | Publish to another Cargo registry or PyPI repository |
| `notes <tag>` | Print the changelog section of a release tag, such as `v1.2.0` or `name@1.2.0` |

### JSON output

`version --json` (with or without `--dry-run` and `--prerelease`) and
`publish --json` print a JSON document on stdout and their progress on stderr,
for scripts such as the GitHub Action:

- `version`: `{"format": "root" | "per-crate", "releases": [{"name", "old_version", "new_version", "bump", "is_promotion", "changelog_path", "notes"}], "unified_version", "unified_tag"}`. `notes` is the changelog section added for the release, and `unified_version` and `unified_tag` (with any `tag_prefix`) are set in root format.
- `publish`: `{"published": [{"name", "version", "tag"}], "skipped": [{"name", "version", "tag", "reason"}], "failed": [{"name", "version", "error"}], "tags_created": [...], "tag_prefix", "release_tags"}`. `release_tags` are the tags of the workspace's current versions. It is printed even when publishing fails, before the non-zero exit.

## Configuration

`.changelog/config.toml`:

```toml
# How to bump packages that depend on changed packages
dependent_bump = "patch"  # patch, minor, or none

# Packages to ignore
ignore = []

# Private Rust packages to version and tag without publishing
private = []

# Prefix for every release tag, for several workspaces in one repository
tag_prefix = "python/"  # python/v1.2.0 in root format, python/pkg@1.2.0 per crate

[changelog]
format = "per-crate"  # or "root"

# Fixed groups: all always share the same version
[[fixed]]
members = ["crate-a", "crate-b"]

# Linked groups: versions sync when released together  
[[linked]]
members = ["sdk-core", "sdk-macros"]
```

## Changelog Format

`.changelog/brave-lions-dance.md`:

```markdown
---
my-crate: minor
other-crate: patch
---

Added new feature X that does Y.

Fixed bug Z in the parser.
```

## Custom AI Instructions

Override the default AI prompt by placing an `instructions.md` file in your `.changelog/` directory:

`.changelog/instructions.md`:

The file contents are used as the prompt template. Use `{packages}` and `{diff}` as placeholders:

```markdown
Generate a changelog entry for this diff.

Available packages: {packages}

---
<package-name>: patch
---

Description.

Version rules:
- "major": any removal or rename of public API
- "minor": new features
- "patch": bug fixes, internal changes

{diff}
```

Priority: `--instructions` flag > `.changelog/instructions.md` > built-in default.

## Supported AI Providers

The `--ai` flag and GitHub Action `ai` input accept any CLI command that reads from stdin and outputs text. The diff is piped to the command, and the output becomes the changelog entry.

| Provider | Command | Required Secret | Install |
|----------|---------|-----------------|---------|
| Amp | `amp -x` | `AMP_API_KEY` | `npm install -g @sourcegraph/amp` |
| Claude Code | `claude -p` | `ANTHROPIC_API_KEY` | `npm install -g @anthropic-ai/claude-code` |
| OpenAI | `openai api chat.completions.create -m gpt-4o` | `OPENAI_API_KEY` | `pip install openai` |
| Gemini | `gemini` | `GOOGLE_API_KEY` | `npm install -g @anthropic-ai/gemini-cli` |


### Examples

```bash
# Using Amp
changelogs add --ai "amp -x"

# Using Claude
changelogs add --ai "claude -p"

```

## GitHub Actions

### Check Changelogs on PRs

Comments on PRs with changelog status. If no changelog exists and `ai` is provided, generates one and pre-fills the "Add changelog" link.

```yaml
name: Changelog

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  changelog:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - run: npm install -g @sourcegraph/amp

      - uses: wevm/changelogs/check@master
        with:
          ai: 'amp -x'
        env:
          AMP_API_KEY: ${{ secrets.AMP_API_KEY }}
```

On fork pull requests, GitHub provides a read-only `GITHUB_TOKEN`. The check
still runs and sets the `found` output, but skips the PR comment by default.
Set `comment: true` only when passing a token that can write PR comments.

The check compares against `origin/<ref>` (`ref` defaults to the PR's base
branch), so check out with `fetch-depth: 0`. When it generates an entry, it
builds the CLI from the action's own ref with `cargo`.

### Create RC PR or Release

Creates a release candidate PR when changelogs exist, or publishes packages when the RC PR is merged.

```yaml
name: Release

on:
  push:
    branches:
      - main
      - 'release/**'

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: wevm/changelogs@master
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

**The release action automatically handles both versioning and publishing:**

1. **If changelogs exist** → Creates/updates a "Version Packages" PR
2. **If no changelogs** (PR was just merged) → Publishes unpublished packages to crates.io

### Post-Version Command

Use `post-version-command` to run a command after version bumps but before the PR is created (e.g. refreshing lockfiles):

```yaml
- uses: wevm/changelogs@master
  with:
    post-version-command: 'cargo metadata --format-version=1 > /dev/null'
```

### Prerelease Versioning

Use `prerelease` to create release candidate PRs before a stable release:

```yaml
- uses: wevm/changelogs@master
  with:
    prerelease: rc
```

This runs `changelogs version --prerelease rc`, creating versions like
`1.6.0-rc1` and incrementing an existing `1.6.0-rc1` to `1.6.0-rc2`.
Running `changelogs version` without `--prerelease` promotes an existing
prerelease version to its stable version, such as `1.6.0`.

In the GitHub Action, leave `prerelease` unset for the stable release workflow.
When there are no pending changelog files but package versions are still
prereleases, the action opens a stable-promotion PR instead of publishing
immediately.

### Scheduled Releases

Use `auto-merge` with a `schedule` trigger to release at a regular cadence. On
scheduled runs the version PR is set to squash auto-merge, so it merges once
required checks pass and the resulting push publishes the packages. Weeks with
no pending changelogs open no PR and release nothing. PRs that promote a
prerelease to stable are never auto-merged.

```yaml
on:
  push:
    branches: [main]
  schedule:
    - cron: '17 15 * * 1'

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/create-github-app-token@v2
        id: app-token
        with:
          app-id: ${{ vars.RELEASE_APP_ID }}
          private-key: ${{ secrets.RELEASE_APP_PRIVATE_KEY }}
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
          token: ${{ steps.app-token.outputs.token }}
      - uses: wevm/changelogs@master
        with:
          auto-merge: ${{ github.event_name == 'schedule' }}
          github-token: ${{ steps.app-token.outputs.token }}
```

The repository must allow auto-merge and squash merging. `github-token` must be
able to merge pull requests; the built-in `GITHUB_TOKEN` cannot trigger the
publish run on merge, so use a GitHub App token. A PR whose checks have already
passed is merged immediately. Once enabled, auto-merge stays on until the PR
merges, so changelogs pushed after the scheduled run ship in the same release.

### Action Inputs

| Input | Description | Default |
|-------|-------------|---------|
| `branch` | Branch name for the version PR. Defaults to `changelog-release/{trigger-branch}`, enabling independent release PRs per branch. | `changelog-release/{trigger-branch}` |
| `commit` | Commit message for version bump | `Version Packages` |
| `conventional-commit` | Use conventional commit format | `false` |
| `prerelease` | Prerelease identifier for release candidates, such as `rc` | - |
| `post-version-command` | Command to run after version bumps but before PR creation | - |
| `auto-merge` | Enable squash auto-merge on the version PR so it merges once required checks pass | `false` |
| `crate-token` | Crates.io API token for publishing (Rust) | - |
| `pypi-token` | PyPI API token for publishing (Python) | - |
| `pypi-attestations` | Sign Python distributions with PEP 740 attestations when publishing through Trusted Publishing | `true` |
| `draft-releases` | Create GitHub releases as drafts so a later job can attach assets and publish them (needed with immutable releases). The `releaseTags` output lists the tags whose releases were created or are still drafts. | `false` |
| `working-directory` | Directory of the workspace to release, relative to the repository root. See [Monorepos](#monorepos). The check action takes the same input. | `.` |
| `publish-mode` | `"registry"` publishes to crates.io/PyPI (default). `"tags-only"` intentionally skips registry authentication; only git tags and GitHub releases are created. When no registry authentication is configured, registry upload is skipped automatically. | `registry` |

### Tag-only publishing (binary releases)

Projects that release **binaries** rather than publishing to a package registry
can use `changelogs` without providing any registry token. When
`CARGO_REGISTRY_TOKEN` (Rust) or `TWINE_PASSWORD` (Python) is absent,
`changelogs publish` silently skips the registry upload, creates git tags for
each package, and exits successfully — so the GitHub release step that follows
runs normally.

Rust workspaces with no registry-publishable members retain their private
packages automatically. Mixed workspaces can select private release packages
explicitly, while leaving unlisted helper packages excluded:

```toml
private = ["my-binary"]
```

A non-empty `private` list selects only those private workspace members. Public
members remain discoverable, and `ignore` can exclude any package from release
planning. Selected private packages use git tags instead of registry state.

After selecting the release packages, no registry authentication or extra
Action input is required:

```yaml
- uses: wevm/changelogs@master
  # No registry authentication configured -> tags-only mode automatically
  env:
    GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

Set `publish-mode: tags-only` to make the intent explicit and force registry
authentication to be skipped even if registry credentials or PyPI Trusted
Publishing are available:

```yaml
- uses: wevm/changelogs@master
  with:
    publish-mode: tags-only
  env:
    GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

### Multi-branch releases

To maintain independent release trains per branch (e.g. patch releases on
`release/v1.5` alongside new features on `master`), configure your release
workflow to run on each release branch. The action then automatically creates a
separate release PR per trigger branch:

| Trigger branch  | Release PR branch                  |
|-----------------|------------------------------------|
| master          | changelog-release/master           |
| release/v1.5    | changelog-release/release/v1.5     |
| release/v2.0    | changelog-release/release/v2.0     |

Changelog entries on each branch are independent. To override the release PR
branch name, set the `branch` input explicitly:

```yaml
- uses: wevm/changelogs@master
  with:
    branch: my-custom-release-branch
```

### Monorepos

Several workspaces, even of different ecosystems, can release from one
repository. Give each its own directory with its own manifest and
`.changelog/`, and its own `tag_prefix` so their tags never collide:

```text
python/   pyproject.toml, .changelog/config.toml: tag_prefix = "python/"
rust/     Cargo.toml,     .changelog/config.toml: tag_prefix = "rust/"
go/       go.mod,         .changelog/config.toml: tag_prefix = "go/"
```

The CLI works on the workspace it is run in, so run it from that directory.
Its AI diff (`add --ai`) covers only that directory. In CI, run one job per
workspace, pass its directory as `working-directory` to both actions, and
give each release job its own `branch`:

```yaml
- uses: tempoxyz/changelogs/check@<sha>
  with:
    working-directory: python
    ecosystem: python

- uses: tempoxyz/changelogs@<sha>
  with:
    working-directory: python
    ecosystem: python
    branch: changelog-release/main-python
```

Each workspace then gets its own changelog comment on a PR, its own release
PR titled with its tag (such as `python/v1.2.0`), and GitHub releases for its
own tags only. Release notes compare against the previous tag with the same
prefix.

With a `tag_prefix`, Go and Swift need the `// changelogs:version` comment in
their manifest, since their fallback reads unprefixed `v*` tags. A Go module
in a subdirectory is served by `proxy.golang.org` as `<repo>/<dir>` from tags
named `<dir>/vX.Y.Z`, so its prefix should be its directory.

### Action Outputs

| Output | Description |
|--------|-------------|
| `hasChangelogs` | Whether there are pending changelogs |
| `pullRequestNumber` | The PR number if created/updated |
| `published` | Whether packages were published |
| `publishedPackages` | JSON array of published packages |

## Ecosystem Notes

### Python

Changelogs supports Python packages using PEP 621 `pyproject.toml` files.

**Requirements:**
- `pyproject.toml` with `[project]` section containing `name` and `version`
- Static version (dynamic versions not supported)
- Semantic versioning (no PEP 440 epochs or local versions)
- `python -m build` and `twine` installed (`pip install build twine`), plus `pypi-attestations` to attach attestations

**Limitations:**
- One package per workspace (several workspaces can share a repository; see [Monorepos](#monorepos))
- PEP 621 only (no `setup.py` or `setup.cfg`)

**Authentication:**

You can authenticate to PyPI with either a static API token or [Trusted
Publishing](https://docs.pypi.org/trusted-publishers/) (OIDC). The action picks
OIDC automatically when `pypi-token` is empty and the workflow has
`id-token: write`. PyPI auth setup only runs when `ecosystem: python` is set, so
include that input for both static-token and Trusted Publishing workflows.

Static API token:

```yaml
- uses: wevm/changelogs@master
  with:
    ecosystem: python
    pypi-token: ${{ secrets.PYPI_API_TOKEN }}
```

Trusted Publishing (recommended — no long-lived secrets):

```yaml
jobs:
  release:
    runs-on: ubuntu-latest
    environment: release
    permissions:
      contents: write
      pull-requests: write
      id-token: write   # required for OIDC trusted publishing
    steps:
      - uses: actions/checkout@v5
        with:
          persist-credentials: false
      - uses: wevm/changelogs@master
        with:
          ecosystem: python
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

You also need to register a Trusted Publisher on PyPI under the project's
**Publishing** settings. The repository, workflow filename, and (optionally)
environment must match the workflow above.

With Trusted Publishing, the action signs each distribution with a [PEP 740
attestation](https://docs.pypi.org/attestations/) through Sigstore and uploads
it with the package, so PyPI shows where and how it was built. Set
`pypi-attestations: false` to turn this off. Uploads with `pypi-token` carry no
attestations, since PyPI accepts them only from a Trusted Publisher.

### Go

Changelogs supports Go modules using `go.mod` files. Go is unusual: versions
live in **git tags**, not in the manifest. To remember the bumped version
between the `version` and `publish` CI runs, changelogs writes it inline as a
comment in `go.mod`:

```go
// changelogs:version 1.2.3
module github.com/owner/repo
```

**Requirements:**
- `go.mod` at the repository root with a `module` directive
- Semantic versioning for git tags (`v1.2.3`)

**Package name:** Go uses the **full module path** as the package name (e.g.
`github.com/owner/repo`). This is what you write in changelog frontmatter:

```markdown
---
github.com/owner/repo: minor
---
```

**Publishing:**
- No registry token required — pushing the git tag publishes to `proxy.golang.org`
- Tag format is `vX.Y.Z` (no package-name prefix)
- Already-published versions are skipped via a `proxy.golang.org/<module>/@v/v<ver>.info` lookup

**Limitations:**
- One module per workspace (several workspaces can share a repository; see [Monorepos](#monorepos))
- Major version bumps (≥ v2) do not currently rewrite the `module .../vN` suffix

### SwiftPM

Changelogs supports Swift Package Manager packages using root `Package.swift`
files. SwiftPM versions live in **git tags**, not in the manifest. To remember
the bumped version between the `version` and `publish` CI runs, changelogs writes
it inline as a comment in `Package.swift`:

```swift
// swift-tools-version: 5.10
// changelogs:version 1.2.3
import PackageDescription
```

**Requirements:**
- `Package.swift` at the repository root with `Package(name: "...")`
- Semantic versioning for git tags (`v1.2.3`)

**Package name:** Swift uses the package's `Package(name:)` value as the package
name. This is what you write in changelog frontmatter:

```markdown
---
TempoKit: minor
---
```

**Publishing:**
- No registry token required — pushing the git tag publishes the SwiftPM package
- Tag format is `vX.Y.Z` (no package-name prefix)

**Limitations:**
- Single-package repos only (no Swift package monorepo support)
- Dependency version updates currently support `.package(url: ..., from: "...")`
  and `.package(url: ..., exact: "...")`

## License

MIT OR Apache-2.0
