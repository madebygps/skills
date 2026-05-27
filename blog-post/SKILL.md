---
name: blog-post
description: >
  Write a technical blog post and open a draft PR on madebygps/madebygpsblog.
  Use this skill when asked to "write a blog post", "turn this into a post",
  "draft a post for my blog", or "write up what we did". Produces a prose
  narrative in mitchellh-inspired style (no bullet lists, honest technical
  voice, problem-first structure) and opens a draft PR with the finished file.
license: MIT
metadata:
  version: "1.0"
  author: madebygps
argument-hint: "Optional: topic or title. If omitted, derives from current session or PR work."
---

# Blog Post

Takes session work, a PR, or a topic and turns it into a technical blog post for [madebygps/madebygpsblog](https://github.com/madebygps/madebygpsblog). Inspired by the prose style of [madebygps.com/blog](https://www.madebygps.com/blog/verify-time-wall-clock/): technical, honest, problem-first, no bullet lists, no fluff.

## Output Contract

Before opening the PR, all of the following must be true:

1. A Markdown file exists at `src/content/blog/<slug>.md` on a new branch.
2. The frontmatter is valid: `title`, `description`, `pubDate`, `tags` (max 2, lowercase).
3. Every section is prose paragraphs. No bullet lists as the primary format.
4. No em dashes in any prose.
5. A draft PR is open on `madebygps/madebygpsblog` targeting `main`.
6. The PR description explains what the post covers and requests specific review feedback.

## Blog Repo Frontmatter Schema

```yaml
---
title: "Your Post Title"
description: "One sentence description for SEO and previews."
pubDate: YYYY-MM-DD
tags: ["tag1", "tag2"]          # max 2 tags, lowercase, e.g. ["linux", "ctf"]
featureImage: "https://..."     # optional
canonicalUrl: "https://..."     # optional, if cross-posting
---
```

## Workflow

```
- [ ] Phase 1: Understand the topic and gather context
- [ ] Phase 2: Draft the outline
- [ ] Phase 3: Write the post
- [ ] Phase 4: Create branch, commit, open draft PR
```

---

### Phase 1: Understand the Topic

Before writing anything, answer these questions. Use session history, PR context, or ask the user:

1. **What is the post about?** State the core problem or topic in one sentence.
2. **Who is the reader?** (e.g., someone learning Linux, a developer who uses CTFs)
3. **What should the reader walk away knowing or feeling?**
4. **What are the key sections?** (see Phase 2 for the default structure)
5. **Are there code snippets, PRs, or tools to reference?**

If the post is based on recent session work, query the session store:

```sql
SELECT turn_index, user_message
FROM turns
WHERE session_id = '<current_session_id>'
  AND user_message IS NOT NULL
ORDER BY turn_index ASC
LIMIT 30;
```

---

### Phase 2: Draft the Outline

Posts should follow one of these two structures depending on the topic type.

**For a change or fix (most technical posts):**

| Section | Purpose |
|---------|---------|
| **Opening** | Hook the reader with the context. No "In this post I will..." |
| **The Goal / Background** | Why does this thing exist? What was the original design intent? |
| **How It Used to Work** | The before state. Include a short code snippet if helpful. |
| **How It Works Now** | The after state. What changed and why. Link the PR. |
| **Should It Change Further?** | Honest take on remaining trade-offs. Short and direct. |

**For a concept or learning post:**

| Section | Purpose |
|---------|---------|
| **Opening** | The question or problem that led to this post |
| **What I Thought** | The assumption or misconception before digging in |
| **What I Found** | The actual answer, with evidence |
| **Why It Matters** | Practical implications |
| **What I Changed** | If applicable: what you did differently as a result |

Confirm the outline with the user before writing the full draft if the topic is ambiguous.

---

### Phase 3: Write the Post

Write all prose in full paragraphs. Apply these rules throughout:

**Voice and tone:**
- Write in first person ("I", "we") or describe the work directly ("the implementation", "the command")
- Past tense for what happened; present tense for what is true now
- Plain language. If a non-engineer wouldn't follow the sentence, rewrite it
- Honest about trade-offs and limits. Do not oversell

**Format rules:**
- No em dashes. Use commas or new sentences instead
- No bullet lists as the main content of any section
- Headers use sentence case
- Code blocks for all commands, file snippets, and function signatures
- Keep the post focused. Cut anything that does not serve the reader's takeaway

**Opening paragraph:**
Do not start with "In this post..." or "Today we're going to...". Open with the situation or the problem, and let the post structure carry the rest.

**Linking:**
- Link to the relevant PR(s) with anchor text, not bare URLs
- Link to learntocloud.guide or related resources when relevant
- If this post references a session chronicle, link to it and explain what it is

---

### Phase 4: Create Branch, Commit, Open Draft PR

**Step 1: Generate a slug from the post title**

The filename and branch name should be lowercase kebab-case. For example:
- "The verify time Command and Wall Clock Semantics" → `verify-time-wall-clock`
- File: `src/content/blog/verify-time-wall-clock.md`
- Branch: `blog/verify-time-wall-clock`

**Step 2: Get the current main SHA and create a branch**

```bash
MAIN_SHA=$(gh api repos/madebygps/madebygpsblog/git/ref/heads/main --jq '.object.sha')

gh api repos/madebygps/madebygpsblog/git/refs \
  -X POST \
  -f ref="refs/heads/blog/<slug>" \
  -f sha="$MAIN_SHA"
```

**Step 3: Commit the file via GitHub API**

```python
import json, base64, subprocess, urllib.request

content = """<full markdown post content here>"""

body = {
    "message": "draft: <post title>\n\nCo-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>",
    "content": base64.b64encode(content.encode()).decode(),
    "branch": "blog/<slug>"
}

token = subprocess.check_output(['gh', 'auth', 'token'], text=True).strip()
req = urllib.request.Request(
    "https://api.github.com/repos/madebygps/madebygpsblog/contents/src/content/blog/<slug>.md",
    data=json.dumps(body).encode(),
    headers={"Authorization": f"token {token}", "Content-Type": "application/json"},
    method="PUT"
)
with urllib.request.urlopen(req) as resp:
    result = json.load(resp)
    print("Created:", result['content']['html_url'])
```

**Step 4: Open a draft PR**

```bash
gh pr create \
  --repo madebygps/madebygpsblog \
  --head "blog/<slug>" \
  --base main \
  --title "draft: <post title>" \
  --body "Draft post covering <topic>. Please review for tone and accuracy before publishing." \
  --draft
```

---

## Edge Cases

| Situation | What to do |
|-----------|-----------|
| Topic is too broad for one post | Ask the user to narrow it to one core takeaway |
| No code to show | Describe the logic in prose, do not force a code block |
| Post references unreleased work | Note clearly in the draft body that the PR must merge before publishing |
| The user wants bullet points | Use them sparingly in reference sections (e.g., a schema or command table), never in narrative sections |
| Slug already exists in repo | Append a date suffix: `verify-time-wall-clock-2026` |
| Post is based on a session chronicle | Link to the chronicle in the post and explain what it is in one sentence |

---

## Blog Style Reference

The target style is [mitchellh.com/writing/ghostty-memory-leak-fix](https://mitchellh.com/writing/ghostty-memory-leak-fix):
- Long-form prose with no bullet lists
- Technical depth without jargon padding
- The author's reasoning is visible, including dead ends
- Honest about what they do not know or what they chose not to fix
- Ends with a clear, direct answer to the implied question of the post
