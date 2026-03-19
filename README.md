# blog-from-shorts

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) plugin that turns completed YouTube Shorts into SEO-optimized blog articles, fully autonomously.

## What It Does

This skill runs an end-to-end content pipeline:

1. **Finds the next video** from a queue file that doesn't have a blog article yet
2. **Researches the topic** by reading existing articles to match voice and find internal linking opportunities
3. **Writes an 800-1,200 word article** following strict content, voice, and SEO guidelines
4. **Generates an article file** matching your project's exact format (TypeScript, Markdown, etc.)
5. **Runs quality checks** (build, lint, content review)
6. **Commits and pushes** so your site auto-deploys
7. **Submits to Google Search Console** for immediate indexing (optional)

Run it on-demand or as a daily scheduled task.

## Structure

```
blog-from-shorts/
├── .claude-plugin/
│   └── plugin.json          # Plugin metadata
├── skills/
│   └── blog-from-shorts/
│       └── SKILL.md         # The full skill definition
├── README.md
└── LICENSE
```

## Setup

After installing, you need to customize the skill for your project:

1. **Queue file** — create a markdown file tracking your YouTube Shorts with columns for video number, title, keyword, status, and YouTube ID
2. **Article format** — update the file format section in SKILL.md to match your project's article/post data structure (TypeScript, Markdown with frontmatter, etc.)
3. **Content guidelines** — adjust voice/tone rules, word count, SEO strategy, and forbidden phrases to match your brand
4. **Build commands** — swap in your project's type checker and linter
5. **Deploy pipeline** — update git workflow for your repo and deploy platform
6. **Search indexing** — point to your GSC indexing script or remove that step

## Install

```
/plugin install blog-from-shorts
```

Or clone this repo into `~/.claude/plugins/`.

## Usage

Once installed, Claude will automatically invoke this skill when you say:

- "blog from short"
- "next blog article"
- "short to blog"
- "publish blog from queue"

You can also set it up as a [scheduled task](https://docs.anthropic.com/en/docs/claude-code/scheduled-tasks) to run daily.

## Queue Format

The skill expects a markdown queue file with completed videos. Example:

```markdown
| # | Title | Keyword | Status | YouTube ID |
|---|-------|---------|--------|------------|
| 1 | How to File for Divorce | filing for divorce | Done | abc123 |
| 2 | Cost of Divorce | divorce cost | Done | def456 |
| 3 | Child Custody Basics | child custody | In Progress | |
```

Videos marked "Done" (or similar) that don't already have a matching blog article will be picked up by the skill.

## License

MIT
