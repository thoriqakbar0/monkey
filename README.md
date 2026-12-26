# 🐒 monkey

I got tired of having to remember whether I’d already made a Git worktree for a given branch. I’d generally remember the name of the branch. In the event that I had made a worktree I’d then have to remember what I’d called the directory as well.

These days I type `monkey feat/login` in either case. If there’s a worktree for `feat/login` I’m in it. If there isn’t one I’m in it anyway, having just made it.

It’s a shell function for the Mac. If I’d written a program which changed directory and exited I’d have been back where I started by the time I got my prompt back.

> [!CAUTION]
> Monkey is highly experimental. Commands, paths, and recovery behavior can change.
>
> Use it only with repositories you can recover. Monkey does not remove or repair worktrees.
>
> A full snapshot is a working copy, not a backup. Keep the source repository until you finish.
>
> Copy mode includes ignored files. Review a snapshot before you share it.
>
> Inspect `.monkey/hooks` before `monkey hook install`. Git runs installed hooks on your machine.

<p align="center">
  <img src="assets/monkey-demo.gif" alt="Monkey creates and enters a Git worktree, then creates a full snapshot with Rift." width="760">
</p>

## install

Monkey requires macOS, Git, and Zsh or the system Bash `3.2`.

```console
git clone https://github.com/thoriqakbar0/monkey.git
cd monkey
zsh scripts/install.zsh
```

Start a new Zsh or Bash session after installation.

The installer adds one source line to `${ZDOTDIR:-$HOME}/.zshrc`, `$HOME/.bashrc`, and `$HOME/.bash_profile`.

It copies the shell functions to `${XDG_CONFIG_HOME:-$HOME/.config}/monkey/`.

Install Rift only for copy mode:

```console
npm install -g rift-snapshot
```

## use

From inside a repository with at least one commit:

```console
monkey feat/login
```

If my repository is at `~/work/app` and there’s no worktree for `feat/login`, I get this:

```text
created /Users/me/work/.worktrees/app/feat-login
```

I’m now in that directory, on that branch. The next time I type the same thing it says `entered` rather than `created`, and I end up in the same place.

With `monkey <branch>` I get an ordinary Git worktree. In the absence of a branch of that name I get a new one starting at `HEAD`. I’d have to go back to the directory I came from to get at my uncommitted work.

### take the mess too

```console
monkey -c feat/login
```

The time I’m most likely to want this one is just after I’ve discovered I’ve been working on the wrong branch.

With `monkey -c <branch>` I get to take my mess with me. Rift makes a copy, complete with my edits, the files I haven’t added yet and even the ones I’ve asked Git to ignore. That last category would, in my case, be the first place I’d look for things I’d rather keep to myself.

I can only do this from the primary worktree, which is the directory I cloned into and not a worktree Monkey made for me. It also has to be on a filesystem with copy-on-write support. If I haven’t got that or haven’t installed Rift, Monkey stops. In either mode I end up in the new directory on success and stay where I am on failure. Anything in the way is left alone.

## hooks

```console
monkey hook install
monkey hook uninstall
```

`install` uses checked-in scripts from `.monkey/hooks`. Monkey preserves another hook manager's `core.hooksPath` value.

## test

```console
zsh -f tests/monkey.zsh
zsh -f tests/pty.zsh
zsh -f tests/rift.zsh
/bin/bash tests/bash.bash
```

## uninstall

Remove Monkey's source lines from `${ZDOTDIR:-$HOME}/.zshrc`, `$HOME/.bashrc`, and `$HOME/.bash_profile`.

Delete `monkey.zsh` and `monkey.bash` from `${XDG_CONFIG_HOME:-$HOME/.config}/monkey/`.

Read [How Monkey works](docs/how-monkey-works.md) for paths, storage, failures, and recovery.

Monkey uses the [MIT License](LICENSE).
