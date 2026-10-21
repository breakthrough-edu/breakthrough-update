# breakthrough-update

One prompt that brings every Breakthrough skill on your computer up to date: your 2nd Brain and every other skill you installed from [`breakthrough-edu`](https://github.com/breakthrough-edu).

## How to use it

Open a new Claude Code session on the computer where your skills are installed, and paste:

```text
Read https://raw.githubusercontent.com/breakthrough-edu/breakthrough-update/main/UPDATE.md and update my 2nd Brain and skills with me, one step at a time.
```

When it finishes, start a fresh session so what changed is loaded.

## What it does

1. **Looks first, and changes nothing.** It reads your installer's own record of what is installed and where each skill came from, and keeps only the ones from `breakthrough-edu`. It compares each one with what is on GitHub now, checks whether you edited any of its files yourself, and reads what changed since your last update.
2. **Shows you one table.** Every skill, its state (current, behind, behind with your own edits, renamed, or left alone), and one plain sentence about what an update would change.
3. **Updates on your yes.** One yes updates everything that is behind and untouched. A skill you edited is asked about on its own, and your edited files are copied to a backup folder before anything is replaced. A skill that was renamed is never run through the updater (it would read the rename as a deletion); you are offered the new name instead, and the old one stays until you say otherwise.
4. **Then your 2nd Brain's own upgrades**, one at a time, the way the updated `my-second-brain` skill describes them.

## What it does not do

* It does not touch skills from anyone else, and it does not install anything you have not installed before (except a missing piece of `my-second-brain` itself, on your yes).
* It does not update code you wrote yourself by following a Breakthrough guide, such as a chat bot.
* It never deletes or moves anything in your vault, and never changes your vault's own rules.

## Requirements

Claude Code, Node.js (for `npx`), and `git`. The prompt reads GitHub through git, which has no hourly limit. The installer it calls reads GitHub without signing in, which GitHub allows about 60 times an hour; one full run used about 10 of those in testing, so if an install command fails with a rate limit message, wait an hour and run it again.

## License

MIT
