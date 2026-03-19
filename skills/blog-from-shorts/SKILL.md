---
name: blog-from-shorts
description: "Use when the user wants to turn a completed YouTube Short into a blog article. Trigger on: 'blog from short', 'short to blog', 'next blog article', 'publish blog', 'blog from queue', or any request to convert a YouTube Short into a blog post."
---

# YouTube Short to Blog Article

Turn completed YouTube Shorts into SEO-optimized blog articles and publish them to your site. This skill runs fully autonomously: it reads a queue, picks the next video that needs a blog post, writes the article, commits, and pushes.

## Configuration

Before using this skill, update the paths below to match your project:

- **Queue file**: Path to a markdown file tracking your YouTube Shorts (columns: video number, title, keyword, status, YouTube ID)
- **Articles directory**: Where your article source files live
- **Article registry**: An index file that imports/exports all articles
- **Project root**: Your website's source code root

## Step 1: Find the Next Video That Needs a Blog Post

1. Read the queue file and identify all videos marked as completed.
2. Read the article registry to see which article files already exist.
3. For each completed video, check whether a matching article file exists. Match by comparing the video's keyword/topic against existing article slugs and content.
4. Pick the first completed video (by queue order) that does not yet have a blog article.
5. Note the video's **YouTube ID** from the queue table. This is used for embedding the Short in the article.
6. If every completed video already has a blog post, stop and report "All caught up, no new articles to write."

## Step 2: Research the Topic

Before writing, gather context so the article is accurate and links naturally to existing content:

1. Read 2-3 existing articles in the articles directory to absorb the voice, structure, and linking patterns.
2. Note which existing articles could be cross-linked from the new one. Internal linking is valuable for SEO and user experience.
3. Review the video's keyword from the queue. This is the primary SEO keyword. Think about 3-5 related long-tail keywords to naturally incorporate.

## Step 3: Write the Article

Generate a blog article that matches your project's existing article pattern exactly. The article should feel authentic and genuinely helpful to your audience.

### Content Guidelines

**Length**: 800-1,200 words of body content. Long enough to be genuinely useful and rank well, short enough that nobody bounces.

**Structure**:
- Start with a `# H1` heading that includes the primary keyword naturally
- A `> Key Takeaways` blockquote near the top (4-6 bullet points summarizing the article)
- 4-6 `## H2` sections that break the topic into scannable chunks
- A FAQ section at the bottom with 3-5 questions (these can become FAQ schema markup)
- A final section with a relevant call to action (keep it natural, not salesy)

**Voice and Tone**:
- Write like a knowledgeable friend, not a corporate blog
- Second person ("you") throughout
- Short paragraphs. 2-4 sentences max
- No jargon without explanation. If you use a technical term, explain it right away
- No filler phrases like "it's important to note that" or "it goes without saying"
- Vary sentence length. Mix short punchy sentences with longer explanatory ones
- The goal is warmth and clarity

**SEO**:
- Primary keyword from the queue should appear in: H1, first paragraph, one H2, meta title, meta description
- Related long-tail keywords woven in naturally (don't force them)
- Meta title: under 60 characters, includes primary keyword
- Meta description: 150-160 characters, compelling, includes primary keyword
- Include 2-4 internal links to other blog posts where relevant
- Use FAQ items for FAQ schema. 3-5 questions that someone searching this topic would actually ask

**What NOT to do**:
- Don't restate the YouTube Short script verbatim. The blog article expands on the topic with depth the short couldn't cover
- Don't use AI-sounding phrases: "dive into", "let's explore", "in today's article", "navigating the complexities"
- Don't fabricate statistics or cite sources that don't exist

### Article File Format

Follow your project's existing article file pattern. Common patterns include:

**TypeScript/JavaScript**:
```typescript
export const article = {
  slug: 'your-slug-here',
  publishDate: 'YYYY-MM-DD',
  title: 'Your SEO Title Here',
  youtubeVideoId: 'VIDEO_ID_FROM_QUEUE',
  meta: {
    title: 'Your Meta Title (Under 60 Chars)',
    description: 'Your meta description, 150-160 characters.',
    keywords: 'primary keyword, secondary keyword',
  },
  tags: ['Relevant Tag', 'Another Tag'],
  faqItems: [
    {
      question: "A question someone would actually search?",
      answer: "A clear, complete answer in 2-3 sentences."
    }
  ],
  content: `
# Your H1 Heading Here

Article content in markdown...
`,
};
```

**Markdown with frontmatter**:
```markdown
---
title: Your SEO Title Here
slug: your-slug-here
date: YYYY-MM-DD
tags: [Relevant Tag, Another Tag]
description: Your meta description here.
---

# Your H1 Heading Here

Article content...
```

Adapt whichever format matches your project.

**Slug format**: lowercase, hyphenated, descriptive. Derived from the topic.

**Tags**: Pick 2-3 from existing tags used across your blog or create a new one if truly needed.

**publishDate**: Use today's date.

## Step 4: Write the File and Register It

1. Save the article file to your articles directory using your project's naming convention.
2. If your project uses a registry/index file, add the import or reference to it.

## Step 5: Quality Check

Before committing, verify:

1. Run your project's type checker or build command to confirm zero errors.
2. Run your project's linter to confirm zero warnings.
3. Review the content for AI-sounding phrases, fabricated statistics, and formatting issues.
4. Confirm the slug doesn't collide with an existing article.

If any check fails, fix the issues before proceeding.

## Step 6: Commit and Push

```bash
cd <YOUR_PROJECT_ROOT>
git add <changed files>
git commit -m "blog: add article from short - {video title}"
git push
```

Your CI/CD pipeline will handle deployment from here.

## Step 7: Submit to Search Engine (Optional)

If you have a Google Search Console indexing script or similar, submit the new article URL for immediate crawling:

```bash
# Example: submit to Google Indexing API
your-indexing-script --url https://yoursite.com/blog/{slug}
```

Skip this step if you don't have an indexing script set up.

## Step 8: Report

Output a brief summary:
- Article title and slug
- URL where it will be live
- Which queue video it came from
- YouTube Short embedded (yes/no + video ID)
- Any internal links included
- Indexing submission result (if applicable)
