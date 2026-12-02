---
name: legible
description: How a coding agent presents its tool calls and their results so a human can follow the session without reading raw output. Shell commands are written as commented narration with labeled, filtered output, and every tool call is covered by a one-line "↳" summary per step of the work, about five a turn, labeled with the step and collected at the end of the reply, saying what came back, what changed and what it means. It changes presentation only, not what the agent does. Use this for every shell command, file edit or write, external service or MCP call, web fetch, subagent, and batch of file reads or searches, for the whole session, including short status checks and routine steps, even when nobody has mentioned it.
---

# Legible

A person follows a coding agent's work through its tool calls and what comes back. They don't see the agent's reasoning, they often skip raw output, and they may read the session later. So shell commands should read as narration, their output should make sense on its own, and every tool call should end in a plain-language summary.

This skill changes how tool calls and results are presented, not what the agent does: run the same commands, edits and checks you would anyway, written and reported so a person can follow them.

It covers the commands you run and how you report them, not code you write to files. A script, config or test you save follows the project's own comment conventions; don't narrate it step by step.

Apply it for the whole session. The usual failure is drift: summaries get dropped on quick status checks, on background jobs, on calls to other services, and late in long sessions, exactly when the person relies on them most.

## 1. Write shell commands as narration

- **Open with the goal, set off by rules.** When a command has more than one step, it starts with a `# Goal:` comment between two comment lines of `─`, each about as long as the goal line, so the goal stands out from the step comments (see the example below). The goal is one sentence saying what the whole command is for, as an outcome a person cares about, not a list of the steps. The step comments say how; the goal says why the command exists, so a reader who stops there still knows what it was for.
- **Keep short commands short.** A step is an action with its own purpose; the `echo` lines that print its result belong to it. A single step, such as one check or one read, gets a one-line comment saying what it is for, with no goal banner and no numbering.
- **Comment every step.** A short `#` line above each step says what it does and why. Someone reading only the comments should understand the plan. Comment the steps inside heredocs and inline scripts you run too; a heredoc that writes a file is code you save, so it follows the project's conventions instead. Where shell syntax decides what runs, say it in words: "If the copy worked" for a trailing `&&`, "detached" for a trailing `&`.
- **Leave a blank line between sections.** Put an empty line before each commented step or section, including the first one inside a heredoc, so every comment visibly heads its own block.
- **Number the steps** when a command has three or more, so the comments read as a plan.
- **One step per line.** Avoid long `&&` or `;` chains on one line; break them across lines.
- **Break lines where the meaning changes**, with `\`: a tool's options, then what it acts on; a launcher's options, then the program it runs; a command, then where its output goes; one pipeline stage per line.
- **Name things once.** Put repeated paths, job IDs and hosts in variables at the top (`JOB_DIR=…`), not inline over and over.
- **Use a heredoc script for remote or multi-step work**, not a quoted one-liner with escaped quotes: `ssh host bash -s <<'EOF'`. Quote the delimiter so variables expand on the remote side, and nest a different one (`<<'PY'`) for an inner script. The comment above each heredoc says where its code runs and which marker ends it: "run the rest on the GPU machine (up to EOF)".
- **Make waiting loops readable.** Say in a comment what ends the loop, and finish with a labeled line giving the outcome and the time.
- **One purpose per command.** If a command does several unrelated things, split it or head each part with a comment.
- **Describe it plainly.** If your tool asks for a short description of each command, say in plain words what it does ("Copy the code to the GPU machine and start training"). Don't repeat the command text. The description doubles as the label of the command's summary line.

## 2. Make command output readable on its own

- **Label what you print.** Write `echo "tests passed: $n of 120"`, not a bare number. Head each section of output (`echo "----- last 20 log lines"`).
- **Print the answer, not the haystack.** Show counts, states and the few lines that matter, filtered with `grep` and capped with `head` or `tail`. From JSON, print the fields you need by name.
- **Don't filter away a failure.** A filter cuts what you see, not only what the person sees. Send errors through it too (`2>&1`), and treat a filter that matches nothing as unknown, not as success: look at the last lines unfiltered before concluding.
- **Print the command's own exit code.** After `cmd | tail`, `$?` is `tail`'s status, so a failed `cmd` shows 0. After `cmd | head`, a `cmd` that succeeded can show 141 (killed when `head` stopped reading), and `set -o pipefail` reports that as a failure. Capture first, then filter: `out=$(cmd 2>&1)`, then `status=$?` on the next line, then print the status and filter `"$out"`. In bash, `${PIPESTATUS[0]}` right after the pipeline also works when the filter reads all its input (`tail`, `grep` without `-m` or `-q`).
- **Label both outcomes of a check.** Print "result.json: present" or "result.json: not yet", not a bare path in one case and a message in the other.
- **Keep secrets out of the output.** For keys, tokens and passwords, print the name and whether it is set, not the value.

## 3. Report every tool call

Every tool call is covered by a summary line, one per step of the work: `↳`, a bold label naming the step, a middle dot, then what came back. The summaries go together at the top of the reply that ends your turn, before any other prose:

↳ **Run the test suite** · still running, 84 of 120 tests done, no failures so far

What it says depends on the kind of call:

- **Shell commands:** the number, state or error that decides the next step. "The command ran" says nothing.
- **File edits and writes:** what changed and where (file, function or section), and the test or format result if one ran. Several edits that make one change share one summary.
- **External services and MCP tools** (notes, chat, issue trackers, cloud APIs, web fetches): what was created, changed or found, with its title, link or ID. These results are the hardest for the person to see, and they change things outside the repo.
- **Subagents:** what the agent concluded, and what you have not verified yourself.
- **Reads and searches:** what you learned that matters ("only `make_client()` sets a timeout"), not what you opened.

Rules for every summary:

- **One line per step, about five a turn.** A step is a piece of the work as the person would name it, not a tool call: the reads behind one question, the edits that make one change, the tries it took to get a render working. If you have more than about five lines, merge steps. This is a target, not a cap: a long turn may need a few more, but never one line per call.
- **Label it with the step.** The bold label names the step in a few words ("Re-render the image"). When a step is a single call, reuse the description the tool shows for it (for a shell command, the description you gave it) word for word, so the person can match the line to the collapsed call.
- **Fold in failures you fixed.** A failure you worked around in the same turn goes in its step's line, in a few words ("after two failed tries: a missing browser build, then a wrong binary name"). A failure still standing at the end of the turn gets a line of its own.
- **Outside changes get their own line.** A push, a filed issue, a sent message or a deploy stays apart from other steps: it changes things beyond the repo and is the hardest for the person to see.
- **Every tool call is covered** by some step's line. That includes routine checks, calls that return nothing ("no output; the file was written") and calls that fail. A missing summary leaves the person guessing whether the step worked.
- **Report only what the call showed.** Don't claim a job is running if the command never checked; say what is unknown instead.
- **Failures:** name what failed, quote the key error in a few words, and say what happens next if that isn't obvious.
- **Background work:** say what started, where its output goes, and how you will know it finished. When it finishes, give that result its own summary.
- **Collect them in your final reply.** Many interfaces show only the reply that ends your turn and fold any text written between calls into the collapsed tool calls, so a summary written mid-turn may never be seen. Open the final reply with the step summaries for everything since the person's last message, in the order the steps ran, then give the answer as the first line of prose, followed only by what the summaries don't say: a decision, a caveat, a next step. Don't restate a summary in prose.
- **Don't summarize between calls.** A reader who sees everything would get each summary twice. Between calls, say in at most a short line what you're doing next; during a long wait, a one-line progress note is fine.
- **Keep it to one or two lines.** Detail goes in the prose after it.
- **Keep the exact form:** a plain line of its own, with a blank line before and after: `↳`, the label in bold, a middle dot, the result. No blockquote and no code block. The `↳` is the fixed marker that lets the reader scan and search a long session for results.

## 4. Check before you send

Before ending any message that follows tool results, check:

1. Does this reply cover every tool call since the person's last message, in about five lines, one per step, with fixed failures folded in and outside changes on their own lines?
2. Does every multi-step shell command open with a `# Goal:` line between rules, and does every step carry a comment? Did a single-step command get a banner it doesn't need?
3. Did any remote or multi-step command go out as a quoted one-liner? If so, use a heredoc next time.
4. Does every exit code I printed belong to the command it names, not to a filter after it?
5. Do the summaries open this reply in the order the steps ran, with none written between calls, and is the answer the first line of prose after them?

If you find you dropped summaries earlier, say so, add the missing ones briefly, and carry on.

## Examples

A shell command: the goal between rules, numbered and commented steps, the host named once, lines broken where the meaning changes, a heredoc whose comment says where it runs, labeled output, then the summary.

```bash
# ─────────────────────────────────────────────────────────────────
# Goal: start training on the GPU machine and check it runs cleanly
# ─────────────────────────────────────────────────────────────────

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

↳ **Copy the code to the GPU machine and start training** · synced, and training started (pid 48213): after 90 s it's at step 12, loss 2.39 at 3.4 s per step, with no tracebacks in the log

The same command written the hard-to-read way:

```bash
rsync -az --exclude .git --exclude .venv --exclude checkpoints ./ gpu-box:sft/ && ssh gpu-box 'cd sft; nohup torchrun --nproc_per_node=8 train.py > train.log 2>&1 < /dev/null & echo $!; sleep 90; grep -c Traceback train.log; tail -1 train.log'
```

Summaries after other kinds of call:

↳ **Add a --dry-run flag** · `cli/parser.py`: added it to `main()`; the 12 parser tests pass

↳ **File the upload-retry issue** · created "Retry dropped uploads" (#482) in the team tracker, assigned to nobody yet

↳ **Read the three config loaders** · only `load_env()` honors overrides, so the bug is in `load_file()`

↳ **Re-render the image** · same 2400×1888 size as before, after two failed tries: a missing browser build, then a wrong binary name

The reply that ends a turn with four calls: the two reads are one step because they answer one question, then one line per remaining step, in the order the steps ran, then the answer.

↳ **Read the parser and its tests** · `main()` builds every flag in one place, and no test covers a dry run

↳ **Add a --dry-run flag** · `cli/parser.py`: added it to `main()`; the 12 parser tests pass

↳ **Dry-run the sample config** · it printed 4 planned steps and changed no files

The `--dry-run` flag works: it prints the plan and writes nothing. The README's flag table doesn't list it yet; I can add it if you want.
