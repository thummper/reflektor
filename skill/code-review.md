# Code review

collect.mjs sends you here when the reader has turned on Code review in the page's Settings. They want a deeper bug hunt than your own read, and accept that it takes longer and costs more tokens. The steps named below are the ones in SKILL.md.

## When to skip it

Skip it, go on with step 4, and say why in one line in your message at step 7 when:

- This agent has no `compound-engineering:ce-code-review` skill. Only Claude Code with the compound-engineering plugin has it.
- collect ran with `--update`. Keep the findings already in report.json, and run the review again only when the user asks.

## Run it

After step 3b and before step 4, run the skill `compound-engineering:ce-code-review` with these arguments, using the sha collect printed after `base`:

```
mode:agent base:<sha>
```

- `mode:agent` makes it return one JSON object and change no files.
- It diffs that base against the working tree, so it sees uncommitted changes too. It may miss untracked files.
- It starts its own reviewer subagents and takes a few minutes. The draft page from step 3b is already open, so the reader can read the diffs meanwhile.

When `status` is not `complete`, go on without it, and give its `reason` in one line at step 7.

## Put the findings in the report

Use `findings`. Drop any finding with `pre_existing: true` and any on a file the report does not cover (with `--since` or `--files`). Then, for each one:

- Make it a `risk` highlight in the section that holds its `file`. `text` is its `title` plus `why_it_matters`, cut to one or two sentences. `ref` is its `file` and `line`. `fix` is its `suggested_fix`; write one yourself when it has none.
- When your own read found the same problem, keep one highlight and merge the two.
- A P0 also gets a `beforeMerge` item with kind `manual`.
- When a section would pass 5 highlights, keep the most severe. Put each finding left over in a `lineNotes` entry on its file, starting with its severity, such as `P2: ...`. Drop P3 findings first when a file has no room.

Add each of `testing_gaps` to `testing.gaps` unless one there says the same.

In subagent mode, give each subagent the findings for its files, and tell it to add them by the rules above.

In your message at step 7, say how many findings the review added, and its `verdict`.
