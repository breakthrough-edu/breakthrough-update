# Update my Breakthrough tools

Check every skill I installed from Breakthrough, and bring it up to date with me.

Scope: the skills on this machine whose source is the GitHub owner `breakthrough-edu`. Nothing else. Not skills from anyone else, not anything I have not installed, and not code I wrote myself by following a Breakthrough guide (a chat bot, for example). Programs those skills installed to run in the background (a Pipe, a bot, a scheduled backup) are looked at in step 5 and never changed by this prompt. Talk to me in the language I use. Work through the steps in order, and stop wherever a step says stop.

## 1. Look, and change nothing

* Read `~/.agents/.skill-lock.json`. Keep every entry whose `source` starts with `breakthrough-edu/`. For each one, note its name, `source`, `skillPath`, `skillFolderHash` and `updatedAt`. If there are none, tell me and stop.
* For each one, look at `~/.claude/skills/<name>`. A real folder, or a link into `~/.agents/`, is a normal install. A link that points anywhere else is somebody's working copy: mark it "left alone" and never update it. An entry that has a `ref` was pinned to one version on purpose: mark it "left alone" too.
* A reading copy of each repository. You need `git` for this; if it is not installed, tell me and stop. For every repository among those entries, make a copy outside my vault that holds the history but not the file contents: `git clone --filter=blob:none --no-checkout https://github.com/<source>.git ~/.cache/breakthrough-update/<repository name>` (if that folder already exists, run `git -C <that folder> fetch` instead). One copy covers every skill from the same repository. This reads GitHub through git, not through GitHub's request counter.
* The latest version. The skill's folder is the folder that holds its `skillPath`. In that copy, `git rev-parse origin/HEAD:<skill folder>` is the latest version (`origin/HEAD^{tree}` when the skill sits at the repository root). Same as `skillFolderHash`: current. Different: behind. If the folder is not there any more, mark it "renamed or retired upstream", and run `curl -sI https://github.com/<source>`: a `location:` line pointing at another repository is where it went.
* My own changes. For every skill that is not "left alone", `git ls-tree -r <skillFolderHash>` in that copy lists the files of the version I installed, each with its hash. Compare each one with `git hash-object` of the same file in my installed copy. A file that differs, or a file I have that is not in that list, is a change I made.
* What changed. For every skill that is behind, `git log --since=<updatedAt> --format=%s origin/HEAD -- <skill folder>` in that copy lists what was changed since my last update. Write one plain sentence, in my language, about what the update changes for me. Do not paste those lines.
* The installer itself reads GitHub without signing in, which GitHub allows about 60 times an hour. If an `npx skills` command fails with a rate limit message, tell me to wait an hour and run this again, and stop.

## 2. Show me one table before you touch anything

One row per skill: its name, the Breakthrough repository it came from, the date it was last updated, its state, and for a skill that is behind, your one sentence. The states are:

* current
* behind
* behind, and I changed files in it (name the files)
* renamed or retired upstream
* left alone (say why: a working copy, or pinned)

If `my-second-brain` is in the table, say under it that its own vault upgrades are checked after the update, in step 4.

## 3. Update, on my yes

* Ask me once: update every skill that is behind and that I did not change? On my yes, run `npx skills update -g <those names> -y` with exactly those names. Never run it without names.
* A skill I changed: one at a time. Show me the files that differ. On my yes, first copy those files to `~/Breakthrough-update-backup/<today>/<skill name>/`, then update that skill alone.
* A skill that was renamed or retired upstream: never run the update on it, because the updater reads a rename as a deletion and can remove the skill. Instead, find its new name: run `npx skills add <the repository the redirect led to> --list` and pick the skill that is plainly the same one under a new name (usually the old name with `breakthrough-` in front). If there is not exactly one such skill, tell me what you see and leave it. Otherwise ask me, and on my yes run `npx skills add -g <that repository> -s <new name> -a claude-code codex -y` (the `-a claude-code codex` keeps the installer from putting copies into every other agent it knows). Leave the old one installed; it keeps working. Then tell me that both are now on this machine, and offer once to remove the old one with `npx skills remove -g <old name> -y`. Run that only on its own yes, and if I changed files in the old one, copy them to the backup folder first.
* Then read `~/.agents/.skill-lock.json` again and check that every skill you updated or added now has the latest `skillFolderHash`. Tell me any that do not.

## 4. My 2nd Brain's own upgrades

Only if `my-second-brain` is installed and was not left alone. If I said no to updating it, skip this step and say so.

* Find my vault (ask me if you cannot tell which folder it is) and read `99_Meta/bootstrap-progress.md`.
* Read `~/.claude/skills/my-second-brain/SKILL.md` again, from disk. From here on that freshly updated file is your only source for what can be upgraded. Do not work from memory, or from a copy of the skill loaded earlier in this session.
* Compare, and still change nothing:
  * The retrofits. In that `SKILL.md`, under "Mode routing", every numbered step that calls itself a retrofit says how to tell whether it is already there (a marker number to compare, a flag in `bootstrap-progress.md`, or a file to look for). Run that check, and only that check, for each one. Steps that add or remove something when I ask (a Pipe, a Watcher, a person joining) are not upgrades: leave them out.
  * The companion skills. For every folder inside the skill's own `skills/` folder, look at `~/.claude/skills/<that name>`. A link that resolves into the updated skill is current. A real folder is a copy: compare it file by file with the one inside the skill. Not there at all means the skill ships it and this machine does not have it. A link that resolves anywhere else is another copy of the same skill (usually an older SOP Builder or Base Schema Design installed on its own), unless step 1 marked it a working copy, which stays left alone: it is behind, and on my yes do exactly what the updated skill's step 6.6 item 1 says for another copy.
  * My vault's own rules and templates (`99_Meta/structure-doctrine.md`, `99_Meta/Templates/`, `CLAUDE.md`). Do not compare them line by line, and an update never changes them on its own. Where a retrofit's own check reads one of these files (a marker or a line to look for), run that check: it reads, it does not compare. If I say yes to that retrofit, its step decides what it changes.
  * What the releases ask of me. In the reading copy, `git show origin/HEAD:CHANGELOG.md`. For every release dated on or after the `updatedAt` you noted in step 1, read its "What you must do after updating". Anything there that no row of the second table covers (a change to my vault's own law, for example), list under the table, one line each, with the words I say to do it. Do not do it.
* Show me a second table, one row per item, in one of four states: current; behind, can be upgraded (say what the upgrade changes, in one plain sentence); not installed, can be added; left alone (my vault's own rules; say so once).
* Upgrade one item at a time, and only on my yes:
  * For each row that is behind, ask me, then do it exactly the way the updated `SKILL.md` step for that item says, including its own check that the change is live in the file Claude Code actually loads.
  * A companion skill that is an out-of-date copy: show me which files differ. On my yes, replace that folder's contents with the one inside the updated skill, and leave it a copy. The setup step's rule about never touching a folder that already exists is for a first install; here my yes is what allows it. Never do this to a link.
  * A companion skill that is not there at all: on my yes, install it the way the updated skill's own setup step for companion skills says, and the same way the others on this machine are installed (linked if they are links, copied if they are copies).
  * Anything else that is not installed: do not install it. Tell me what to say when I want it; the updated `SKILL.md` names the words for each one.
  * Where a step says to stop and report, stop and report. Do not find a way around it.

## 5. Programs my skills run in the background

Some Breakthrough skills install programs that run on their own (a Pipe, a bot, a scheduled job), each from its own copy of the code. Updating the skill does not touch those copies. This step only looks.

* For every Breakthrough skill in the first table other than `my-second-brain` that is not left alone (updated just now or already current), read its `~/.claude/skills/<name>/SKILL.md` again, from disk. If it has a section whose heading is exactly "After an update", run the one check that section names, and nothing else. A skill without that section: say nothing about it.
* Run only a check that reads. If what that section names would install, apply, restart, start or write anything, do not run it; tell me what it says instead.
* Show me a third table, one row per program the check lists: what it is, the skill it belongs to, and whether it runs the current code or older code (with the files that differ, in a few words). Under it, the words that update them, said by me in a new session: "apply the new version to my machines" (or the same words in my language). Do not apply anything here, even if I ask: a new session loads the updated skill properly, and some programs need me at the computer.
* One line under that table: a company computer is not on it; it is updated separately, with `./maint apply-update` in its maintenance folder.

## For the whole job

Never delete or move anything in my vault. Do every step yourself, never through a subagent. When something does not look the way these steps expect, tell me what you see instead of guessing. End with what changed, what did not, and what is still waiting for my yes, and remind me to open a new session: one that is already running may not load what just changed.
