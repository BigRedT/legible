---
name: legible
description: How a coding agent writes the shell commands it runs so a human can read them at a glance. Commands read as commented narration, one step per line, with remote work in heredoc scripts; their output is labeled, filtered to what matters and keeps failures and exit codes visible. It changes how commands are written, not what the agent does, and adds no summaries to replies. Use this for every shell command, for the whole session, including short status checks and routine steps, even when nobody has mentioned it.
---

# Legible

A person follows a coding agent's work through the commands it runs and what they print. They don't see the agent's reasoning and they often skip raw output, so a command should read as narration and its output should make sense on its own.

This skill changes how commands are written, not what the agent does: run the same commands and checks you would anyway, written so a person can follow them. It adds nothing to your replies.

It covers the commands you run, not code you write to files. A script, config or test you save follows the project's own comment conventions; don't narrate it step by step.

Apply it for the whole session. The usual failure is drift: quick status checks and late-session commands slide back into dense one-liners.

## 1. Write shell commands as narration

- **Say what a long command is for, only when its steps don't.** Numbered step comments usually make the purpose plain. When they don't, as in a long remote script, the first line is a `# Goal:` comment saying in one sentence what the whole command is for, as an outcome a person cares about, followed by a blank line. Don't box it in rule lines: interfaces often print the first line after the tool's name, which pushes a rule out of line with the rest.
- **Keep short commands short.** A step is an action with its own purpose; the `echo` lines that print its result belong to it. A single step, such as one check or one read, gets a one-line comment saying what it is for, with no numbering.
- **Comment every step.** A short `#` line above each step says what it does and why. Someone reading only the comments should understand the plan. Comment the steps inside heredocs and inline scripts you run too; a heredoc that writes a file is code you save, so it follows the project's conventions instead. Where shell syntax decides what runs, say it in words: "If the copy worked" for a trailing `&&`, "detached" for a trailing `&`.
- **Leave a blank line between sections.** Put an empty line before each commented step or section, including the first one inside a heredoc, so every comment visibly heads its own block.
- **Number the steps** when a command has three or more, so the comments read as a plan.
- **One step per line.** Avoid long `&&` or `;` chains on one line; break them across lines.
- **Break lines where the meaning changes**, with `\`: a tool's options, then what it acts on; a launcher's options, then the program it runs; a command, then where its output goes; one pipeline stage per line.
- **Name things once.** Put repeated paths, job IDs and hosts in variables at the top (`JOB_DIR=…`), not inline over and over.
- **Use a heredoc script for remote or multi-step work**, not a quoted one-liner with escaped quotes: `ssh host bash -s <<'EOF'`. Quote the delimiter so variables expand on the remote side, and nest a different one (`<<'PY'`) for an inner script. The comment above each heredoc says where its code runs and which marker ends it: "run the rest on the GPU machine (up to EOF)".
- **Make waiting loops readable.** Say in a comment what ends the loop, and finish with a labeled line giving the outcome and the time.
- **One purpose per command.** If a command does several unrelated things, split it or head each part with a comment.
- **Describe it plainly.** If your tool asks for a short description of each command, say in plain words what it does ("Copy the code to the GPU machine and start training"). Don't repeat the command text.

## 2. Make command output readable on its own

- **Label what you print.** Write `echo "tests passed: $n of 120"`, not a bare number. Head each section of output (`echo "----- last 20 log lines"`).
- **Print the answer, not the haystack.** Show counts, states and the few lines that matter, filtered with `grep` and capped with `head` or `tail`. From JSON, print the fields you need by name.
- **Don't filter away a failure.** A filter cuts what you see, not only what the person sees. Send errors through it too (`2>&1`), and treat a filter that matches nothing as unknown, not as success: look at the last lines unfiltered before concluding.
- **Print the command's own exit code.** After `cmd | tail`, `$?` is `tail`'s status, so a failed `cmd` shows 0. After `cmd | head`, a `cmd` that succeeded can show 141 (killed when `head` stopped reading), and `set -o pipefail` reports that as a failure. Capture first, then filter: `out=$(cmd 2>&1)`, then `status=$?` on the next line, then print the status and filter `"$out"`. In bash, `${PIPESTATUS[0]}` right after the pipeline also works when the filter reads all its input (`tail`, `grep` without `-m` or `-q`).
- **Label both outcomes of a check.** Print "result.json: present" or "result.json: not yet", not a bare path in one case and a message in the other.
- **Keep secrets out of the output.** For keys, tokens and passwords, print the name and whether it is set, not the value.

## 3. Check before you run

Before sending a command, check:

1. Does every step carry a comment, numbered when there are three or more? If the steps don't make a long command's purpose plain, does it open with a `# Goal:` line?
2. Did any remote or multi-step command go out as a quoted one-liner? If so, use a heredoc instead.
3. Does every exit code I print belong to the command it names, not to a filter after it?

## Example

A `# Goal:` line (the command runs remote steps, so they alone don't say what it is for), numbered and commented steps, the host named once, lines broken where the meaning changes, a heredoc whose comment says where it runs, and labeled output.

```bash
# Goal: start training on the GPU machine and check it runs cleanly

# The GPU machine
HOST=gpu-box

# 1. Copy the code over, skipping git history, venv and checkpoints
rsync -az --exclude .git --exclude .venv --exclude checkpoints \
  ./ "$HOST:sft/" &&

# If the copy worked, run the rest on the GPU machine (up to EOF)
ssh "$HOST" bash -s <<'EOF'

# 2. Train on all 8 GPUs, detached so it keeps going after ssh exits
cd sft
nohup torchrun --nproc_per_node=8 train.py \
  > train.log 2>&1 < /dev/null &
echo "started: pid $!"

# 3. Loading the model takes a while, so wait 90 seconds, then check
sleep 90
echo "tracebacks in log: $(grep -c Traceback train.log)"
echo "last log line: $(tail -1 train.log)"
EOF
```

The same command written the hard-to-read way:

```bash
rsync -az --exclude .git --exclude .venv --exclude checkpoints ./ gpu-box:sft/ && ssh gpu-box 'cd sft; nohup torchrun --nproc_per_node=8 train.py > train.log 2>&1 < /dev/null & echo $!; sleep 90; grep -c Traceback train.log; tail -1 train.log'
```
