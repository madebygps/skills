# madebygps/skills

Custom agent skills for [GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-copilot-cli). These are personal workflow skills built around how [@madebygps](https://github.com/madebygps) uses Copilot CLI for open source maintenance and content creation.

## Skills

### `chronicle`

Writes a story-driven narrative of a coding session and posts it as a PR comment. Covers the problem, investigation, planning, execution, and outcome in flowing prose paragraphs, not bullet lists. Weaves in user quotes and includes session metadata (AI model, cost).

**Invoke with:** "chronicle this session" or "write a chronicle for PR #80"

### `blog-post`

Turns session work or a technical topic into a blog post for [madebygps/madebygpsblog](https://github.com/madebygps/madebygpsblog). Writes in mitchellh-inspired prose style: problem-first, honest, no bullet lists. Opens a draft PR with the finished file.

**Invoke with:** "write a blog post about this" or "turn what we did into a post for my blog"

## Installing a Skill

### Personal skill (works in any project)

```bash
# Create the skills directory if it doesn't exist
mkdir -p ~/.copilot/skills

# Download a skill
gh api repos/madebygps/skills/contents/<skill-name>/SKILL.md --jq '.content' | base64 -d > /tmp/skill.md
mkdir -p ~/.copilot/skills/<skill-name>
mv /tmp/skill.md ~/.copilot/skills/<skill-name>/SKILL.md
```

Or use the `gh skill` command if you have the GitHub CLI extension:

```bash
gh skill install madebygps/<skill-name>
```

### Project skill (works only in a specific repo)

```bash
mkdir -p .github/skills/<skill-name>
gh api repos/madebygps/skills/contents/<skill-name>/SKILL.md --jq '.content' | base64 -d > .github/skills/<skill-name>/SKILL.md
```

After installing, reload skills in an active session:

```
/skills reload
```

## Using a Skill

Skills activate automatically when your prompt matches their description. You can also invoke them directly:

```
Use the /chronicle skill to write a chronicle for this session
Use the /blog-post skill to turn what we built into a post
```

## License

MIT
