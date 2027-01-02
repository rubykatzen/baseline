# Baseline

Baseline gives developers who move between language stacks a zero-configuration,
homogeneous development experience across repositories and organizations.

Connect the workflows a repository needs. Baseline detects applicable linters,
supplies their CI runtimes and configurations, and verifies shared policies and
files. Repositories satisfy those policies or declare explicit exceptions.

The examples use the latest
[Baseline release](https://github.com/rubykatzen/baseline/releases) and are
updated automatically with every release. Dependabot keeps the pin current in
consumer repositories.

## Scope

Baseline covers how a repository is maintained: linting, GitHub settings, shared
files, and notifications. A workflow belongs here if it is useful to a
repository that deploys nothing, such as a library.

Building, deploying, and updating Docker apps belongs in
[Flightdeck](https://github.com/rubykatzen/flightdeck), which uses Baseline.
Baseline does not depend on Flightdeck.

## Lint automatically

Create `.github/workflows/lint.yml`:

<!-- x-release-please-start-version -->

```yaml
name: Lint
on:
  push:
    branches: ["main"]
  pull_request:
jobs:
  lint:
    uses: rubykatzen/baseline/.github/workflows/lint-shared.yml@v0.19.2
```

<!-- x-release-please-end -->

That is enough to get CI linting. Baseline inspects the tracked files, selects
every applicable linter, installs its runtime, and runs it with the canonical
configuration. Adding a new supported file type automatically enables its
linter on the next run.

When the repository contains `.pre-commit-config.yaml`, Baseline also checks
that its local hooks match the automatically selected CI linters.

## Check GitHub configuration

Create `.github/workflows/github.yml`:

<!-- x-release-please-start-version -->

```yaml
name: GitHub
on:
  push:
    branches: ["main"]
  pull_request:
jobs:
  github:
    permissions:
      contents: read
      issues: read
    uses: rubykatzen/baseline/.github/workflows/github-shared.yml@v0.19.2
```

<!-- x-release-please-end -->

Baseline checks the repository settings, labels, and issue types against
[`config/github.yml`](config/github.yml). This includes squash-only merging,
automatic branch deletion, auto-merge, and the canonical label and issue type
sets and colors. Release Please labels are allowed but optional, as is the
Epic issue type.

Issue types are set at the organization level, not per repository, so unlike
labels the check only verifies that the required and optional types are
present and correctly defined. Other types in the organization are ignored,
since an organization may use issue types for repositories outside Baseline's
policy.

The caller grants both permissions because a reusable workflow can reduce its
caller's `GITHUB_TOKEN` permissions, but cannot elevate them.

## Check shared repository files

Create `.github/workflows/embedder.yml`:

<!-- x-release-please-start-version -->

```yaml
name: Embedder
on:
  push:
    branches: ["main"]
  pull_request:
jobs:
  embedder:
    uses: rubykatzen/baseline/.github/workflows/embedder-shared.yml@v0.19.2
```

<!-- x-release-please-end -->

Baseline checks that the repository contains every fragment declared in
[`config/embedder.yml`](config/embedder.yml), including the shared Dependabot
configuration and agent instructions. A failure reports all differences, not
only the first missing fragment.

Repositories using an optional shared policy can add its Embedder configuration:

<!-- x-release-please-start-version -->

```yaml
jobs:
  embedder:
    uses: rubykatzen/baseline/.github/workflows/embedder-shared.yml@v0.19.2
    with:
      extra: '["release-please"]'
```

<!-- x-release-please-end -->

Optional configurations live under [`config/embedder/`](config/embedder/). The
`release-please` configuration checks the common release configuration, workflow,
and pull request title policy while leaving package-specific publishing local.

## Notify Telegram about pull requests

Create `.github/workflows/notify-telegram-pr.yml`:

<!-- x-release-please-start-version -->

```yaml
name: Notify Telegram PR
on:
  pull_request:
    types: [opened, ready_for_review, reopened, closed]
  schedule:
    - cron: "0 10 * * *"
  workflow_dispatch:
jobs:
  notify:
    uses: rubykatzen/baseline/.github/workflows/notify-telegram-pr-shared.yml@v0.19.2
    with:
      telegram-chat-id: ${{ vars.TELEGRAM_CHAT_ID }}
    secrets:
      telegram-bot-token: ${{ secrets.TELEGRAM_BOT_TOKEN }}
```

<!-- x-release-please-end -->

Baseline sends notifications for opened, reopened, ready, and merged pull
requests, plus a daily digest of up to ten open non-draft pull requests. Empty
digests do not send a message.

The workflow uses `pull_request` rather than `pull_request_target`, which GitHub
restricts on public repositories by default. Pull requests from forks do not
receive Actions secrets, so they are not announced. Pull requests opened by
Dependabot only receive Dependabot secrets: store `TELEGRAM_BOT_TOKEN` as a
Dependabot secret as well to announce them. The shared workflow still accepts
`pull_request_target` for callers that have not migrated yet.

Store `TELEGRAM_CHAT_ID` as an Actions variable, keep `TELEGRAM_BOT_TOKEN` as a
secret, and pass both explicitly rather than using `secrets: inherit`.

## Notify Telegram about releases

Create `.github/workflows/notify-telegram-release.yml`:

<!-- x-release-please-start-version -->

```yaml
name: Notify Telegram release
on:
  release:
    types: [published]
jobs:
  notify:
    uses: rubykatzen/baseline/.github/workflows/notify-telegram-release-shared.yml@v0.19.2
    with:
      telegram-chat-id: ${{ vars.TELEGRAM_CHAT_ID }}
    secrets:
      telegram-bot-token: ${{ secrets.TELEGRAM_BOT_TOKEN }}
```

<!-- x-release-please-end -->

Baseline sends one notification when a release or prerelease is published. The
release tag links to the GitHub Release. Pass the chat ID as an Actions variable
and the bot token as a secret.

## Publish releases on LinkedIn

Create `.github/workflows/publish-linkedin-release.yml`:

<!-- x-release-please-start-version -->

```yaml
name: Publish LinkedIn release
on:
  release:
    types: [published]
jobs:
  publish:
    uses: rubykatzen/baseline/.github/workflows/publish-linkedin-release-shared.yml@v0.19.2
    with:
      telegram-chat-id: ${{ vars.TELEGRAM_CHAT_ID }}
    secrets:
      linkedin-access-token: ${{ secrets.LINKEDIN_ACCESS_TOKEN }}
      telegram-bot-token: ${{ secrets.TELEGRAM_BOT_TOKEN }}
```

<!-- x-release-please-end -->

Baseline publishes stable releases to the authenticated member's public LinkedIn
feed. It converts the repository name, description, topics, release name, body,
and URL to LinkedIn's `little` text format. Repository topics become PascalCase
hashtags.
The workflow resolves the member identity through OpenID Connect and reports the
resulting LinkedIn post URN. Drafts and prereleases are skipped.

`telegram-chat-id` and `telegram-bot-token` are optional. When both are set, the
workflow sends a Telegram message reporting whether the LinkedIn post succeeded
or failed. Omit them to skip these notifications.

Create a LinkedIn developer application with the `Share on LinkedIn` and `Sign
In with LinkedIn using OpenID Connect` products. Generate a member token with
the `openid`, `profile`, and `w_member_social` scopes, then store it as the
`LINKEDIN_ACCESS_TOKEN` Actions secret. LinkedIn member access tokens normally
expire after 60 days and must be replaced manually unless the application has
partner-only programmatic refresh access.

The publish request is sent once and is not retried automatically. Do not rerun
a failed job until confirming that LinkedIn did not create the post; a connection
failure after LinkedIn accepts the request can otherwise produce a duplicate.

## Notify Telegram about closed issues

Issue notifications are optional and can use a different Telegram channel from
pull request notifications. Create `.github/workflows/notify-telegram-issue.yml`:

<!-- x-release-please-start-version -->

```yaml
name: Notify Telegram issue
on:
  issues:
    types: [closed]
jobs:
  notify:
    if: contains(github.event.issue.labels.*.name, 'notify')
    uses: rubykatzen/baseline/.github/workflows/notify-telegram-issue-shared.yml@v0.19.2
    with:
      telegram-chat-id: ${{ vars.TELEGRAM_ISSUE_CHAT_ID }}
    secrets:
      telegram-bot-token: ${{ secrets.TELEGRAM_BOT_TOKEN }}
```

<!-- x-release-please-end -->

The caller decides which closed issues should produce a notification. Change or
remove the `if` condition to match the repository's policy. Baseline only
formats and sends the message; it does not modify the issue or its labels.

## Explicit exceptions

Automatic policy is the default. When a repository intentionally differs, pass
a JSON array through `skip`:

<!-- x-release-please-start-version -->

```yaml
jobs:
  lint:
    uses: rubykatzen/baseline/.github/workflows/lint-shared.yml@v0.19.2
    with:
      skip: '["rubocop", "herb"]'
```

<!-- x-release-please-end -->

The GitHub and Embedder workflows use the same convention:

```yaml
with:
  skip: '["labels"]'
```

```yaml
with:
  skip: '["message-prefix"]'
```

Fragments from an optional Embedder configuration use the
`<configuration>/<fragment>` namespace and can be skipped independently:

```yaml
with:
  extra: '["release-please"]'
  skip: '["release-please/include-component-in-tag"]'
```

Omit `release-please` from `extra` instead when none of its policy should apply.
Unknown names fail the workflow. A skipped linter must also be absent from the
Baseline entry in `.pre-commit-config.yaml`, keeping local and CI linting equal.

## Local linting

CI runtime installation is automatic. For local pre-commit use, create
`.pre-commit-config.yaml` and keep only the hooks relevant to the repository:

<!-- x-release-please-start-version -->

```yaml
repos:
  - repo: https://github.com/rubykatzen/baseline
    rev: v0.19.2
    hooks:
      - id: yamllint
      - id: pymarkdown
      - id: ruff
      - id: tombi
      - id: shellcheck
      - id: actionlint
      - id: rubocop
      - id: erb-lint
      - id: herb
```

<!-- x-release-please-end -->

Pre-commit hooks are thin wrappers and expect their tools on `PATH`. Install the
Python and standalone tools used by the repository:

```bash
python -m pip install pre-commit yamllint pymarkdownlnt ruff tombi
brew install shellcheck actionlint
```

### Ruby projects

Ruby projects get RuboCop, erb_lint, and Herb, with Baseline's configuration,
from one gem:

```ruby
group :development, :test do
  gem "rubykatzen-baseline", require: false
end
```

After `bundle install`, create the project config stubs:

```bash
bundle exec baseline-install
```

The generated `.rubocop.yml` and `.erb_lint.yml` inherit the configs shipped in
the gem. Project-specific existing violations can remain in
`.rubocop_todo.yml` or `.erb_lint_todo.yml`; Baseline continues to catch new
violations.

## Keep Baseline current

Dependabot keeps workflow references, pre-commit hooks, Python packages, and
Ruby gems current. The Embedder workflow verifies the canonical
`.github/dependabot.yml`, so consumer repositories do not maintain that
configuration independently.

Dependabot opens `chore(deps):` pull requests, which do not request a release by
default. Rename a release-worthy dependency update to `fix(deps):` to request a
patch release.

## Supported linters

| Key | Files | Configuration |
|---|---|---|
| `yamllint` | `*.yml`, `*.yaml` | `config/yamllint.yml` |
| `pymarkdown` | Markdown | `config/pymarkdown.json` |
| `ruff` | Python source and stubs | `config/ruff.toml` |
| `tombi` | `*.toml` | consumer config or Tombi defaults |
| `shellcheck` | `*.sh` | `config/shellcheck.rc` |
| `actionlint` | GitHub Actions workflows | actionlint defaults |
| `rubocop` | Ruby source, Gemfiles, Rakefiles, and gemspecs | `config/rubocop.yml` |
| `erb-lint` | HTML ERB templates | `config/erb_lint.yml` |
| `herb` | HTML and Rails template variants | Herb defaults |

See [LINTERS-DEFAULTS-OVERRIDES.md](LINTERS-DEFAULTS-OVERRIDES.md) for deliberate
deviations from upstream linter defaults.

## License

Baseline is released under the [MIT License](LICENSE).
