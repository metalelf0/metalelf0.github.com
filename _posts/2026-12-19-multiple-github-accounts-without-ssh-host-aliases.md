---
title: "Multiple GitHub accounts without SSH host aliases"
date: 2026-12-19T10:30:00+01:00
categories:
  - posts
  - technical
tags:
  - git
  - github
  - ssh
---

If you use both a personal and a work GitHub account on the same machine, you have probably followed the classic `~/.ssh/config` host alias setup. You define a fake host like `work`, bind a second SSH key to it, and clone work repos with `git@work:my-company/repo.git`. Often you add a Git `insteadOf` rule on top so normal `github.com` URLs get rewritten automatically.

That works fine for plain `git push` and `git pull`. It starts breaking as soon as you use tools that inspect the remote URL.

I ran into this with `gh-stack`. Like several other GitHub CLI extensions, it reads the hostname straight from the Git remote URL to figure out which GitHub instance to talk to. When it sees `git@work:my-company/repo.git`, it rejects `work` as an unknown host and refuses to run.

The fix is to stop faking hostnames. Keep every remote pointing at plain `github.com`, and let Git choose the SSH key by directory with `includeIf` and `core.sshCommand`.

## 1. Pick the SSH key per directory

In `~/.gitconfig`, include your default personal config first, then override it for your work folder with `includeIf`. Order matters here because the last matching setting wins:

```ini
[include]
	path = ~/.gitconfigs/personal
[includeIf "gitdir:~/code/work/"]
	path = ~/.gitconfigs/work
```

Notice the trailing slash in `~/code/work/`. Git requires it to match every repository inside that directory.

Now set `core.sshCommand` in each included file. You can keep `user.name` and `user.email` in the same files too.

In `~/.gitconfigs/personal`:

```ini
[core]
	sshCommand = ssh -i ~/.ssh/id_ed25519_personal -o IdentitiesOnly=yes
```

In `~/.gitconfigs/work`:

```ini
[core]
	sshCommand = ssh -i ~/.ssh/id_ed25519_work -o IdentitiesOnly=yes
```

Do not skip `-o IdentitiesOnly=yes`. Without it, `ssh` offers whatever keys are already loaded in your `ssh-agent` first. If your personal key is in the agent, GitHub will authenticate you as your personal account before it ever tries the work key, and the push will fail with a permission error.

## 2. Remove old `insteadOf` rules

If you previously told Git to rewrite `github.com` URLs to your SSH host alias, remove those rules. Find them with:

```sh
git config --global --get-regexp '^url\.'
```

Look for blocks like this in `~/.gitconfig` and delete them:

```ini
[url "git@work:my-company/"]
	insteadOf = git@github.com:my-company/
```

If you leave them behind, Git will keep silently rewriting `github.com` back to your alias.

## 3. Reset existing remotes to `github.com`

For repositories you already cloned with the old alias, switch `origin` back to a standard GitHub URL:

```sh
git remote set-url origin git@github.com:my-company/repo.git
```

## 4. Verify the setup

Inside a work repository, check that Git can reach the remote and that your CLI tools recognize the host:

```sh
git ls-remote origin HEAD
gh stack submit --draft
```

You can also confirm which config Git resolved for the current directory:

```sh
git config --show-origin core.sshCommand
```

> One detail to keep in mind: the `gh` CLI API token is separate from your SSH key. Fixing `core.sshCommand` handles Git transport over SSH, not GitHub API calls. If you are logged into `gh` with more than one account, run `gh auth switch` before opening or updating PRs, or export `GH_TOKEN` per directory.
{: .prompt-tip }

Every remote stays a standard `github.com` URL, and tools that parse remote hosts stop breaking.
