---
name: mreq-setting
description: Show or change a setting of the mreq skills in this project, kept in .mreq/settings.json. `orch --on` makes mreq-apply's orchestrate mode the default, `orch --off` ends that. Use for /mreq-setting.
argument-hint: "orch [--on|--off]"
disable-model-invocation: true
---

# mreq-setting

Run only when the user invoked this skill: typed `/mreq-setting` (`/mreq:mreq-setting` with the Claude Code plugin, `$mreq-setting` in Codex), or asked for it by name. If you are reading this file on your own, stop and ask the user to run `/mreq-setting orch --on`.

Show or change one setting of this project. The settings are in `.mreq/settings.json` at the project root: every agent's mreq skills read that one file. They are this user's choice, not the project's: the script keeps the file out of git with `.mreq/.gitignore`.

**Input**: A setting's name, then optionally `--on` or `--off`. The one setting is `orch`.

## Language

Reply in the language the agent instruction files (`AGENTS.md`, `CLAUDE.md`, ...) set. When they set none, use the language the user writes in; when the user has written only the command, use English.

## The script

The script is `${CLAUDE_SKILL_DIR}/scripts/mreq.py`. `${CLAUDE_SKILL_DIR}` is the directory that holds this SKILL.md. Claude Code fills in its absolute path; other agents may leave the variable as written. Then put the absolute path of this SKILL.md's directory in its place yourself, before the first command or file read that uses it: the directory of the path you loaded this file from (Codex gives it in the skill's `<path>`, Grok in the skill list's `Absolute path`). Never run a command or read a path that still holds `${`: the shell reads it as an empty variable, and the command or read fails. An error that names a path starting with `/scripts/` means the variable was empty: put the path in its place and run the same command again. Every path you show the user is the absolute path the script printed.

Write every path with `/`, never with `\`, on Windows too: the script prints its paths that way, and a shell can drop a `\`. Run `uv run "${CLAUDE_SKILL_DIR}/scripts/mreq.py" <command>` first, with the script's path always in double quotes. When `uv` fails before the script starts (`uv` is not found, or `uv` prints its own error, for example a cache directory it cannot create or a download a sandbox blocks), run `python` in place of `uv run`; when `python` is not found, run `python3`. On Windows, a `python` or `python3` that prints nothing, or only a Microsoft Store hint, is not found. Once one of them starts the script, run every later script command in this conversation with it, and do not try `uv run` again. An error the script prints is not a reason to switch, and neither is a script path that does not exist (`Failed to spawn`, `can't open file`): fix the path instead. A denied command is not a reason either: follow "When a tool call is denied". In Claude Code, the allow rule for a denied script command is `Bash(uv run *mreq.py*)` or `PowerShell(uv run *mreq.py*)` (`python` or `python3` in place of `uv run` when you ran it).

- `setting orch`: prints the setting as JSON: `path` (the settings file) and `orch` (`true` or `false`). A setting the file does not hold is `false`, and so is every setting when there is no file.
- `setting orch --on`, `setting orch --off`: writes the setting, then prints the same JSON. It creates the file, and `.mreq/`, when they do not exist. Before it writes, it adds the line `settings.json` to `.mreq/.gitignore` when that line is not there, and creates that file too.

## When a tool call is denied

Run every command on its own: no `cd`, `&&`, `||`, `;`, `|` or `$()`. When any command, Write, or Edit is denied, do not retry it another way: no other shell, no other path, no other form of the command. Show the user each denied command or path exactly as you ran it. In Claude Code, add one allow rule for each: use the rule this file gives for it; otherwise, for a command, write the tool you ran it in and the exact command, with no `*`, for example `Bash(python -m unittest discover -s tests)`. Never merge two denied commands into one rule, and never suggest a broader rule. Other agents write their rules in other forms: give only the command or path. Then stop.

## Steps

1. **Read the input.**
   - `orch`, or no input: the user wants to see the setting. Run `setting orch`.
   - `orch --on` or `orch --off`: run `setting orch` with that flag. `on` and `off` without the dashes, or the user's own words for them ("turn orch on"), mean the same.
   - Anything else (another name, both flags, another flag): run nothing. Say that the input is `orch [--on|--off]`, and stop.

   Run that one command and no other. Never read or edit the settings file yourself: the script is its only writer.

2. **Report.**
   When the script prints an error, show it unchanged and stop. Otherwise say in a few lines:
   - whether `orch` is on or off now, and whether this run changed it;
   - the settings file's absolute path, as the script printed it; when this run changed the setting, also that `.mreq/.gitignore` keeps the file out of git, so the setting is the user's alone;
   - what the value means:
     - on: `mreq-apply` works in orchestrate mode in this project without `--orch`, also when another mreq skill starts it. `--no-orch` in its input turns the mode off for one run.
     - off: `mreq-apply` works in orchestrate mode only when its input holds `--orch`, or when the user asks for the mode.
