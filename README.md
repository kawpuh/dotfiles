# dotfiles
Files are hard-linked into `$HOME` by [`bin/dotsync`](bin/dotsync), which syncs in both directions.

```sh
git clone https://github.com/kawpuh/dotfiles ~/dotfiles
~/dotfiles/bin/dotsync sync        # set up; existing files that differ are left alone
~/dotfiles/bin/dotsync repo --all  # replace those with the repo's versions (backs them up)
```

Day to day:

```sh
dotsync             # what has drifted, and what sync would do
dotsync sync        # reconcile home and repo
dotsync pull        # git pull, then sync
dotsync add <file>  # track a new file
```

sync never commits or pushes. See `dotsync help` for the rest.

Not intended for public use, but I've gotten a lot of value out of others people's dotfiles that have shown up in search results.
