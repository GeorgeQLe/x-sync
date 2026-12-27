# x-sync

Run one Git pull per checkout under the current directory. Start with a
read-only list to confirm the scope. The scan includes the current directory.

```bash
git clone https://github.com/GeorgeQLe/x-sync.git
export PATH="$PWD/x-sync:$PATH"
cd ~/Projects
x-sync.sh --list
x-sync.sh --verbose
```

Use Bash and Git. Only directories containing a `.git` directory are selected.
Linked worktrees and submodules with a `.git` file are skipped, as are
`node_modules` and `.build`. The script uses each repository's Git configuration
and current branch. A pull can modify the checkout or leave conflicts to resolve.
Commit or stash work first.

`-h` and `--help` stop before discovery. `--list` prints paths without running
Git. With no options the script pulls. `-v` and `--verbose` add details.
Exit status 1 indicates a conflict or pull failure. Status 2 indicates an
unknown option. Check the skipped count for detached branches, missing
upstreams or unavailable remotes.

Run `bash tests/regression.sh` from this repository to test against temporary
local repositories.
