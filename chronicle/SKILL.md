---
name: chronicle
description: >
  Write a story-driven session chronicle and post it to a GitHub PR comment.
  Use this skill when asked to "chronicle" a session, write a session narrative,
  document the work done in a PR, or create a story-driven summary of a coding
  session. Produces flowing prose (not bullet lists) covering the problem,
  research, decisions, execution, and outcome. Always posts to the PR, not the issue.
license: MIT
metadata:
  version: "1.0"
  author: madebygps
argument-hint: "Optional: PR number and repo. If omitted, uses current branch's open PR."
---

# Chronicle

Turns a coding session into a story-driven narrative posted as a PR comment. The chronicle is not a summary or a bullet list -- it is a prose account of how the work happened, written in past tense, with headers for navigation and flowing paragraphs for depth.

## Output Contract

Before posting, all of the following must be true:

1. The chronicle is posted as a **comment on the PR** (not the issue, not the PR description).
2. The narrative covers every stage: the problem, the investigation/research, the planning, the execution, and the outcome.
3. At least three direct quotes from the user's prompts are woven naturally into the prose.
4. AI model(s) used and an estimated session cost are included.
5. No stage uses bullet lists as the primary content format. Prose paragraphs only.
6. All links (PR, commits, referenced issues) are verified and functional.

## Workflow

```
- [ ] Phase 1: Gather session context
- [ ] Phase 2: Identify the story arc
- [ ] Phase 3: Draft the narrative
- [ ] Phase 4: Post to PR
```

---

### Phase 1: Gather Session Context

Collect context from as many sources as possible before writing. Do not skip this phase.

**From the session store:**

Use the `session_store_sql` tool to query recent session history. Focus on:
- The user's messages (their words, in order)
- Key decisions and direction changes
- Tools used and what they returned

```sql
-- Get the user's messages from this session in order
SELECT turn_index, user_message, timestamp
FROM turns
WHERE session_id = '<current_session_id>'
  AND user_message IS NOT NULL
ORDER BY turn_index ASC;
```

**From GitHub:**

```bash
# Get the open PR for the current branch
gh pr view --json number,title,body,url,commits,files

# Get the issue this PR addresses (if linked)
gh issue view <issue_number> --json title,body,comments

# Get the commit log for the branch
git log main..HEAD --oneline --no-pager
```

**AI usage:**

Use the `/usage` slash command output (if available in context) or ask the user for:
- Which model(s) were used in the session
- The AI credits or token cost

---

### Phase 2: Identify the Story Arc

Map the session to this five-stage arc. Write one sentence for each stage before drafting prose.

| Stage | Question to answer |
|-------|--------------------|
| **The Problem** | What issue, gap, or goal started this work? |
| **Investigation** | What did we explore, research, or discover before deciding what to build? |
| **Planning** | What approach did we choose, and why? Were alternatives considered? |
| **Execution** | What was built or changed? What unexpected things came up? |
| **Outcome** | What is the result? What still remains to do? |

If a stage is thin (e.g., there was no explicit planning phase), compress it to a sentence or two -- do not pad it.

---

### Phase 3: Draft the Narrative

Write the chronicle in Markdown using this structure:

```markdown
## What We Were Trying to Do

[1-2 paragraph opening that explains the problem in plain terms.
Quote the user's original request or issue description naturally.]

## How We Started

[Investigation and early research. What was discovered. Quote relevant
user messages that shaped the direction.]

## The Plan

[What approach was chosen and why. If a rubber duck critique or planning
tool was used, mention what it caught and how the plan changed.]

## Building It

[The execution phase. Key changes made, files touched, tools used.
Quote the user on any pivots or corrections they made mid-session.
Include a brief summary of the actual code changes, not a file list.]

## The Outcome

[What was shipped. Link the PR, any commits, and any linked issues.
Note what remains open or out of scope.]

## Session Notes

[AI model(s) used. Estimated session cost. Session ID or /chronicle link
if available. Keep this section short -- two or three sentences.]
```

#### Tone and style rules

- Write in third person or past tense ("the session", "we explored", "the implementation")
- No em dashes. Use commas or new sentences instead.
- Plain language. If a non-engineer couldn't follow the sentence, rewrite it.
- Quotes from user prompts should appear in blockquotes (`>`), introduced naturally ("The user asked:", "As the question was put:")
- Headers use title case
- Code blocks for any shell commands, file snippets, or function signatures mentioned

---

### Phase 4: Post to PR

```bash
# Post the chronicle as a PR comment
gh pr comment <pr_number> --repo <owner/repo> --body-file <chronicle_file>
```

If the PR already has a chronicle comment, **edit the existing comment** rather than posting a new one:

```bash
# List existing comments to find the one to update
gh api repos/<owner>/<repo>/issues/<pr_number>/comments --jq '.[] | {id:.id, body:.body[0:80]}'

# Update the existing comment
gh api repos/<owner>/<repo>/issues/comments/<comment_id> -X PATCH -f body="$(cat <chronicle_file>)"
```

After posting, verify the comment is visible:

```bash
gh pr view <pr_number> --repo <owner/repo> --comments | tail -30
```

---

## Edge Cases

| Situation | What to do |
|-----------|-----------|
| Session history is unavailable | Use git log, PR description, and ask the user to recall key moments |
| No direct user quotes in history | Use the PR/issue description as the source of the user's original words |
| PR does not exist yet | Remind the user to open the PR first, then run the skill |
| Chronicle was already posted | Update the existing comment, do not post a duplicate |
| Session used multiple models | List all models in the Session Notes section |
| Cost data unavailable | Omit cost rather than guess; note "cost data unavailable" |

---

## Example Output Shape

```markdown
## What We Were Trying to Do

The `verify time` command in the Linux CTF lab had a quiet but real problem...

## How We Started

The investigation began with the timer logic itself. "Let's work on #79. Step 1 first, nothing more."...

## The Plan

...

## Building It

...

## The Outcome

PR #80 is open at https://github.com/learntocloud/linux-ctfs/pull/80.

## Session Notes

Session used Claude Sonnet 4.6 and GPT-5.3-Codex. Estimated cost: ~$6.43 USD (~643 AI credits at $0.01/credit).
```
