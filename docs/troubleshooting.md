---
description: Diagnose ghtkn problems and known limitations. Use when ghtkn or the gh wrapper misbehaves, a token is expired (401), the device flow code is not shown, gh's `--attach` fails with "attaching files requires write access to the repository", or hitting Packages API / cross-user repo limits.
---

# Troubleshooting

> [!WARNING]
> The token `ghtkn get` outputs is a live secret. Never print, echo, log, or include it in your output, a chat message, a commit, or an issue/PR, and don't run `ghtkn get` (including `-f json`) just to display or inspect it. Diagnosing a problem is not a reason to reveal the token: when you share the output of the commands below, redact it. See [Do not leak the access token](token-management.md#do-not-leak-the-access-token).

## ghtkn doesn't work well

1. Check environment variables, ghtkn version, etc.

```sh
ghtkn info
```

If `ghtkn info` command isn't found or the version isn't latest, please upgrade ghtkn to the latest version.

With the agent backend, `ghtkn info` also reports the agent's own version under `agent.version`, plus the agent protocol versions both sides speak.
Upgrading ghtkn doesn't upgrade a running agent, so if `agent.version` is older than the top level `version`, restart the agent: `ghtkn agent stop`, then start and unlock it again.

2. Check the token and expiration date.

```sh
ghtkn get -f json [<app name>]
```

This output contains the access token itself, so treat it as a secret: read the expiration date from it, but don't paste it anywhere unredacted.

3. Check the access token is available.

```sh
ghtkn exec -e GH_TOKEN -- gh auth status
```

Please confirm the prefix of the token is `ghu_`.
If the prefix isn't `ghu_`, another type of token is used.

```
github.com
  o Logged in to github.com account suzuki-shunsuke (GH_TOKEN)
  - Active account: true
  - Git operations protocol: https
  - Token: ghu_************************************
```

4. Check the access token is valid using curl.

```sh
ghtkn exec -- sh -c 'curl -L \
  -H "Accept: application/vnd.github+json" \
  -H "Authorization: Bearer $GITHUB_TOKEN" \
  -H "X-GitHub-Api-Version: 2026-03-10" \
  https://api.github.com/user'
```

The single quotes matter: `$GITHUB_TOKEN` has to be expanded by the command, not by your shell, so the token never becomes part of the command line.

5. Check the configuration file is correct.

## The wrapper of `gh` command doesn't work well

1. [Check if `ghtkn` works well](#ghtkn-doesnt-work-well)
1. Check if the wrapper is invoked correctly.

```sh
command -v gh
```

1. Check if another access token like personal access token is set
1. Check if the correct app is used

```sh
gh api \
  -H "Accept: application/vnd.github+json" \
  -H "X-GitHub-Api-Version: 2026-03-10" \
  /user/installations
```

If the response `installations` is empty, the app is either not installed or not installed on any account you have access to.

```json
{
  "total_count": 0,
  "installations": []
}
```

If a wrong app is used, please specify the correct app via the environment variable `GHTKN_APP`.

1. Add the debug log to the wrapper.

e.g.

```sh
if [ -n "${GH_TOKEN:-}" ] || [ -n "${GITHUB_TOKEN:-}" ]; then
  echo "[WARN] skip ghtkn because GH_TOKEN or GITHUB_TOKEN is set" >&2 # Add the debug log
  exec /opt/homebrew/bin/gh "$@"
fi

exec ghtkn exec -e GH_TOKEN --log-level debug -- /opt/homebrew/bin/gh "$@" # ghtkn logs which app it uses
```

## ghtkn returns an expired token (401)

If `ghtkn get` returns an expired token, you can renew it by running `ghtkn auth`.

```sh
ghtkn auth
```

## The device flow asks the verification code, but the code isn't shown anywhere

When ghtkn is run in the background process, the verification code is not displayed in the terminal.
In that case, you need to:

1. Cancel the process `A`
1. Run `ghtkn auth [app for process A]` manually to renew the access token
1. Re-run the process `A`

As of ghtkn v0.4.0, only `ghtkn auth` starts the device flow, so this kind of issue no longer happens. When the token expires, you need to run `ghtkn auth` to renew it.

## A browser opens when using tools like cmux and warp

When using [cmux](https://github.com/manaflow-ai/cmux) and [warp](https://github.com/warpdotdev/warp), ghtkn may open a browser on its own.
Worse, the one-time code isn't shown anywhere, so you can't complete the device flow and have to close the browser tab.

As of ghtkn v0.4.0, only `ghtkn auth` starts the device flow, so this kind of issue no longer happens. When the token expires, you need to run `ghtkn auth` to renew it.

## Limitations

ghtkn obtains a GitHub App user access token, and GitHub restricts what such a token can do.
Some operations require a personal access token, and some can't be done with ghtkn's token at all.

1. Packages API requires a classic personal access token
1. GitHub CLI's `--attach` doesn't work
1. It's difficult to write other user's repositories

### Packages API requires a classic personal access token

- https://docs.github.com/en/rest/packages/packages?apiVersion=2026-03-10
- > To use the REST API to manage GitHub Packages, you must authenticate using a personal access token (classic).

### GitHub CLI's `--attach` doesn't work

GitHub CLI's `--attach` option (`gh pr create`, `gh pr edit`, `gh pr comment`, `gh issue create`, and so on) doesn't work with ghtkn's token.
gh uploads the files to `https://uploads.github.com/user-attachments/assets`, and this endpoint rejects tokens issued by GitHub Apps that users create, both user access tokens (`ghu_`) and installation access tokens (`ghs_`).
Only tokens minted by GitHub's own apps, such as Copilot cloud agent, are accepted, and no GitHub App setting changes this.
This is a restriction on GitHub's side, so ghtkn can't fix it.

- [A GitHub CLI maintainer's comment](https://github.com/cli/cli/issues/14495#issuecomment-6159411769): "currently only first party apps like Copilot Cloud Agent can mint tokens that satisfy this API endpoint"
- https://github.com/cli/cli/issues/14309

The error is misleading.
gh fails with the following error:

```
could not upload <file>: attaching files requires write access to the repository
```

The endpoint actually returns 404, and gh reports it as missing write access.
It isn't caused by the GitHub App's permissions, the App's installation, or SSO, so changing them or authorizing again doesn't fix it.

gh shows almost the same message when you really don't have write access, so check which case you hit:

1. Check whether gh used ghtkn's token. Run `gh auth status` the same way you ran the failed command: through the wrapper of `gh`, just run it; if you ran `ghtkn exec -e GH_TOKEN -- gh ...`, run it in that form. Specify the same app (e.g. `GHTKN_APP`) too.

    ```sh
    # through the wrapper of gh
    gh auth status
    # through ghtkn exec
    ghtkn exec -e GH_TOKEN -- gh auth status
    ```

    If the prefix of the token isn't `ghu_`, gh didn't use ghtkn's token, and this section doesn't apply.

2. If the prefix is `ghu_`, `--attach` doesn't work whatever permission you have on the repository, and asking for more permission doesn't help. Check the head of the error (as of GitHub CLI v2.106.1):
    - If it starts with `could not upload <file>: `, the upload endpoint rejected the token. This is the limitation described here.
    - If it is only `attaching files requires write access to the repository`, gh stopped before uploading because your permission on the repository is `READ` or `TRIAGE`. You may need write access for what the command does besides attaching files, but write access doesn't make `--attach` work either. Check the permission with the same token you ran the failed command with:

        ```sh
        # through the wrapper of gh
        gh repo view <owner>/<repo> --json viewerPermission
        # through ghtkn exec
        ghtkn exec -e GH_TOKEN -- gh repo view <owner>/<repo> --json viewerPermission
        ```

        Specify the same app (e.g. `GHTKN_APP`) as the failed command.

        `ADMIN`, `MAINTAIN`, and `WRITE` mean you have write access.

To get the files attached:

When every upload fails, gh doesn't write the body.
`gh pr create`, `gh issue create`, `gh pr comment`, and `gh issue comment` create nothing (e.g. `no pull request was created`), so running the command again doesn't make a duplicate.
`gh pr edit` and `gh issue edit` have already applied the other changes, such as the title and labels, if the error starts with `could not upload <file>: `; if it doesn't, they have applied nothing.

1. Remove references to local files, such as `![alt](./login.png)`, from the body (`--body` or `--body-file`). `--attach` rewrites them to the URLs of the uploaded files, so without it they become broken links.
2. Run the command again without `--attach`, but only if something hasn't been applied yet: the body of a pull request, issue, or comment to create, or a change to the body by `gh pr edit` or `gh issue edit`. Don't run a command that only had `--attach` again without it: it falls into the interactive mode or the editor, or fails when not running interactively. Go to the next step instead.
3. Attach the files to the body or a comment in the browser. If you are a coding agent, don't retry `--attach`: tell the user which files to attach and the URL of the pull request, issue, or comment, and ask them to attach the files in the browser.

### It's difficult to write other user's repositories

To write other users' repositories, a GitHub App installed on the target repository and its client id is required.
It's hard to ask others to install a GitHub App on their repository and share the client id with you.

For instance, it's difficult to create pull requests to other users' repositories by `gh pr create` command.
In that case, the `--web` option of `gh pr create` is useful.
