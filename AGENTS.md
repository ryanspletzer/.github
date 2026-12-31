# ryanspletzer/.github

Default community health files for every repository under the `ryanspletzer` account.
GitHub treats a repository named `.github` specially:
files of the supported kinds here become the default
for any public repository in the account that lacks its own.

## Layout

- `.github/ISSUE_TEMPLATE/` holds the default issue forms and `config.yml`.
  This folder is both the account-wide default and this repository's own templates.
- `SECURITY.md` at the root is the default security policy.
- `.github/workflows/` and `.github/dependabot.yml` apply to this repository only;
  GitHub never inherits them.

## Constraints

- A change here reaches every inheriting repository as soon as it lands on `main`.
  Keep the forms generic: no project names, toolchains, or version schemes.
- A repository with any file in its own `.github/ISSUE_TEMPLATE` folder inherits no templates,
  so a per-repo override must restate everything it still wants.
- Issue form links cannot be repo-relative;
  a `contact_links` entry in `config.yml` would point every repository at the same URL.
- Supported default kinds are `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `FUNDING.yml`,
  `GOVERNANCE.md`, `SECURITY.md`, `SUPPORT.md`,
  issue and pull request templates, and discussion category forms.
  A `LICENSE` is never inherited.
- Do not add a pull request template or `CODEOWNERS`; the house baseline does not use them.
- The defaults only work while this repository is public.

## Checks

Run these before pushing; CI runs the same commands.

```bash
npx --yes markdownlint-cli2@0.25.0 "**/*.md" "#node_modules"
uvx --exclude-newer "3 days" yamllint .
uvx --exclude-newer "3 days" zizmor@1.33.1 .github/
uvx --exclude-newer "3 days" typos@1.53.0
uvx --exclude-newer "3 days" --from betterleaks-cli@2.0.3 betterleaks git . --redact --no-banner
```

GitHub validates issue form schema only when a form is rendered.
After changing a form, open the new-issue page of an inheriting repository to confirm it loads.

## Style

- Markdown uses semantic line breaks and must pass markdownlint-cli2.
- YAML uses two-space indents and must pass yamllint with `.yamllint`.

## House-rule exceptions

- Repo name `.github` is not lower-case kebab-case (2026-12-17):
  GitHub requires this exact name for default community health files.
