# .github

Default community health files for repositories under
[ryanspletzer](https://github.com/ryanspletzer).

GitHub applies the files here to every public repository in the account
that does not carry its own file of the same kind.
See [Creating a default community health file][defaults] for the mechanism.

## What is here

| File | Purpose |
| ---- | ------- |
| `.github/ISSUE_TEMPLATE/bug.yml` | Bug report form |
| `.github/ISSUE_TEMPLATE/config.yml` | Keeps blank issues available next to the form |
| `SECURITY.md` | How to report a vulnerability privately |

## How the defaults apply

- A repository with any file in its own `.github/ISSUE_TEMPLATE` folder
  uses none of the default issue templates.
- A repository with its own `SECURITY.md` uses that one.
- The defaults only take effect while this repository is public.
- Workflows, `LICENSE`, and `dependabot.yml` are never inherited;
  the ones in this repository cover this repository alone.

## Contributions

This is a personal repository that is public for reference only.
It does not accept outside issues or pull requests.
Feel free to fork it.

[defaults]: https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file
