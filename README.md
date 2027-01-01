# Social Media Skills: 16 agent skills for social media marketing, with a content calendar, captions, hooks, hashtags, comment replies and monthly reports for small teams and creators

**Social Media Skills is a free, open-source collection of 16 agent skills for social media marketing and management: a content calendar and content pillars, captions, hooks, hashtags, carousels, cross-posting, replies to comments and DMs, crisis statements and a monthly social media report. Each skill is a SKILL.md file that teaches an agent the questions to ask, the order of work, the traps and the checks for one social media job. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/social-media-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/social-media-skills/actions/workflows/ci.yml) [![Skills: 16](https://img.shields.io/badge/skills-16-0c6b4e.svg)](#all-16-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/social-media-skills/)**

If these skills save you time, a ⭐ star on GitHub helps other people find them.

## Install

Choose skills from a list, for any supported agent (needs Node.js 22 or newer):

```bash
npx skills add asimcreative/social-media-skills
```

Install one skill by name:

```bash
npx skills add asimcreative/social-media-skills --skill social-content-calendar
```

In Claude Code, add the marketplace once, then install the plugin:

```text
/plugin marketplace add asimcreative/social-media-skills
/plugin install social-media-skills@social-media-skills
```

To install by hand, copy a folder from `skills/` into your agent's skills folder, for example `.claude/skills/`.

## All 16 skills

| Skill | What it does |
| --- | --- |
| [caption-writer](skills/caption-writer/SKILL.md) | Writes social media captions in the brand's voice that add what the photo or video does not show, with a first line that survives the "more" cut-off, one call to action, honest claims and the right ad disclosure, and gives two or three versions to pick from. |
| [carousel-post-builder](skills/carousel-post-builder/SKILL.md) | Plans a carousel post slide by slide, with a cover that earns the swipe, one idea per slide, headlines that tell the story alone, readable text, alt text per slide, one final action and a design brief for whoever makes it. |
| [community-reply-playbook](skills/community-reply-playbook/SKILL.md) | Sets up how a brand answers comments, mentions and direct messages, with a daily check routine, reply types, tone rules, saved replies that still sound human, routing to sales or support, response time goals and privacy rules, and drafts replies for the user to approve. |
| [content-pillars-setup](skills/content-pillars-setup/SKILL.md) | Defines three to five content pillars for a brand or creator from real evidence, each tied to an audience need, a business goal and proof the brand can show, with post ideas, formats, a rough share of posts and a metric per pillar. |
| [content-repurposing-plan](skills/content-repurposing-plan/SKILL.md) | Turns one long piece of content, such as a blog post, webinar, podcast episode, talk or YouTube video, into social posts that each stand alone, with a source map, clip and quote list, format per platform, a spread-out schedule and consent and credit for guests. |
| [hashtag-keyword-research](skills/hashtag-keyword-research/SKILL.md) | Finds the hashtags and search phrases the target audience really uses on each platform, checks what each tag contains, drops spammy, restricted or risky ones, builds small sets per content pillar, and places keywords in captions, on-screen text and alt text for social search. |
| [hook-writer](skills/hook-writer/SKILL.md) | Writes and tests opening lines, first video frames, titles and thumbnail text that stop the right people scrolling, using hook patterns, a promise the post actually keeps, and a hook log that compares patterns with the account's own retention data. |
| [monthly-social-report](skills/monthly-social-report/SKILL.md) | Produces a one to two page monthly social media report that leads with the result against the month's goal, states metric definitions, compares like with like, keeps paid apart from organic, names top and bottom posts with reasons, and ends with three decisions for next month. |
| [negative-comment-response](skills/negative-comment-response/SKILL.md) | Handles one negative comment, complaint, bad review or hostile reply on social media by sorting it as a fair complaint, misunderstanding, venting, troll or abuse, then drafting a calm public reply, a private follow-up and an internal note, without deleting honest criticism. |
| [platform-format-adapter](skills/platform-format-adapter/SKILL.md) | Adapts one post idea into native versions for each platform the user is on, changing format, length, first line, aspect ratio, link placement and call to action, and checks current size and length limits on each platform's own help pages. |
| [post-performance-review](skills/post-performance-review/SKILL.md) | Explains why a social post did well or badly by comparing it with the account's own median and middle range for the same format and age, checking where views came from, separating hook, topic, format, timing and paid effects, and turning the finding into one test. |
| [pre-publish-checklist](skills/pre-publish-checklist/SKILL.md) | Runs a final check on a social post before it goes live, covering facts, spelling, links and tracking, handles, image and video quality, captions and alt text, ad disclosure, rights, music licences, timing against the news, the right account and approval, and reports pass or fix per line. |
| [repost-permission-request](skills/repost-permission-request/SKILL.md) | Gets clear, recorded permission before a brand reposts customer photos, videos, reviews or creator content, by writing a short request that states the exact use, crediting the creator, keeping a permission log, and never treating a tag as consent. |
| [social-content-calendar](skills/social-content-calendar/SKILL.md) | Builds a realistic monthly social media content calendar sized to the hours the team really has, placed around business dates and content pillars, with one row per post for platform, format, goal, owner, status and publish date, plus open slots for news. |
| [social-crisis-holding-statement](skills/social-crisis-holding-statement/SKILL.md) | Guides the first hours of a social media crisis, such as a viral complaint, product safety problem, staff misconduct, outage or offensive post, by pausing scheduled posts, gathering facts, naming one decision maker, drafting a short holding statement and update plan, and logging every step. |
| [social-profile-audit](skills/social-profile-audit/SKILL.md) | Audits a brand or creator's social media profiles one by one, covering name and handle consistency, profile photo, bio, link, contact details, pinned posts, highlights, admin access and signs of neglect, and returns a ranked fix list with rewritten bios. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| I post randomly and keep running out of ideas. | [social-content-calendar](skills/social-content-calendar/SKILL.md) |
| Write a caption for this photo that does not sound like an ad. | [caption-writer](skills/caption-writer/SKILL.md) |
| People stop watching my reels in the first few seconds. | [hook-writer](skills/hook-writer/SKILL.md) |
| Someone left an angry comment on our post. What do we say? | [negative-comment-response](skills/negative-comment-response/SKILL.md) |
| Why did this post get half the usual views? | [post-performance-review](skills/post-performance-review/SKILL.md) |
| My client wants a monthly social media report and I do not know what to put in it. | [monthly-social-report](skills/monthly-social-report/SKILL.md) |

## Who it is for

For small business owners, freelancers, creators and in-house marketers who run social accounts with little time and no big agency behind them. You get skills that size a content calendar to the hours you really have, turn one idea into native posts per platform, write captions and hooks that keep their promise, handle angry comments and the first hours of a crisis calmly, get permission before reposting customer content, and report results with honest definitions and three decisions for next month. The agent drafts and checks; it never posts, replies or deletes anything without your OK.

## How a skill works

1. The agent sees only the name and description of each installed skill.
2. When your request matches a description, the agent loads the full instructions.
3. The agent follows the steps, checks the result, and tells you what it did and what it could not check.

You can also name a skill yourself: "Use the social-content-calendar skill."

## What is in each skill

- **A clear trigger:** the situations and the words people use when they need it.
- **The order of work:** what to find out first and what to do next.
- **Known traps:** the mistakes that cause real problems.
- **Proof:** how to check that the result is right.
- **Limits:** what needs your decision or approval, and what the agent must not guess.

## Quality checks

`npm test` runs on every change. It checks the format of every skill, every relative link, the syntax of code samples, filler wording and promises that cannot be kept, and how much text any two skills share. It cannot prove that advice fits your situation, so review what your agent does.

## FAQ

### How often should I post on social media?

As often as your team can keep up good posts and replies for months, not weeks. Platforms publish their own guidance and it changes, so start from the hours you really have, hold a steady rhythm and adjust using your own results.

### What are content pillars?

Content pillars are three to five recurring topics an account posts about, each tied to something the audience needs and something the business can prove. They make planning faster because every idea either fits a pillar or is dropped.

### How many hashtags should I use on Instagram?

There is no fixed number that works everywhere, and platform advice on hashtags changes over time. Check the platform's current creator guidance and use a few specific, on-topic tags, and put the words people search for in the caption and on-screen text too.

### How do you respond to negative comments on social media?

Reply in public, calmly and quickly, with a specific apology or correction, then move order or account details to a private message. Do not delete honest criticism; hide or remove only comments that break your published rules, such as hate, threats, spam, scams or personal data.

### Can I repost a customer's photo if they tagged my brand?

A tag is not permission. Ask the creator for permission for the specific use, credit them, and keep a record of their reply, and ask again before using it in ads or on your website.

### How do you calculate engagement rate?

Divide a post's engagements (reactions, comments, shares and saves) by its reach, its views or the follower count, then multiply by 100. The three methods give different numbers, so state which one you use and never compare rates worked out in different ways.

### What are agent skills?

An agent skill is a folder with a SKILL.md file: a short description that says when it applies, and instructions for doing one kind of task well. The agent reads the full instructions only when your request matches the description.

### Which tools can use these skills?

Any agent that supports the open Agent Skills format, including Claude Code, Codex, Cursor and GitHub Copilot. The files are plain Markdown, so you can also paste one into any chat assistant.

### Are these skills free for commercial work?

Yes. The MIT license covers personal, client and commercial use.

### Can I suggest or fix a skill?

Yes. Open an issue or a pull request at https://github.com/asimcreative/social-media-skills. Corrections with a source are the most welcome.

## See also

- [web-dev-skills](https://github.com/asimcreative/web-dev-skills): 410 agent skills for web developers
- [More open-source projects by the author](https://github.com/asimcreative)

If a skill saved you time, a star helps other people find it.

## License and author

[MIT](LICENSE). Made by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a full-stack developer from Karachi, Pakistan.
