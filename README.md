# Social Media Skills: 16 agent skills for small teams and creators who want a posting plan they can keep, posts that fit each platform and replies that build trust

**Social Media Skills is a free, open-source collection of 16 agent skills for running social media accounts: planning posts, adapting them to each platform, writing captions and hooks, replying to the community and reporting each month. Each skill is a SKILL.md file that teaches an agent the questions to ask, the order of work, the traps and the checks for one social media job. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/social-media-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/social-media-skills/actions/workflows/ci.yml) [![Skills: 16](https://img.shields.io/badge/skills-16-0c6b4e.svg)](#all-16-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/social-media-skills/)**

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
| [caption-writer](skills/caption-writer/SKILL.md) | Writes social media captions in the brand's voice that add something the image or video does not already say, with a strong first line, readable line breaks, one call to action, honest claims and the right disclosure, and offers two or three versions to choose from. |
| [carousel-post-builder](skills/carousel-post-builder/SKILL.md) | Plans a multi-slide carousel post slide by slide, with a cover that earns the swipe, one idea per slide, a reading path, readable text sizes, alt text per slide and a final slide with one action, and hands over a design brief. |
| [community-reply-playbook](skills/community-reply-playbook/SKILL.md) | Sets up how a brand answers comments, mentions and direct messages, with a daily check routine, reply types, tone rules, saved replies that still sound human, routing to sales or support, response time goals and privacy rules, and drafts replies for the user to approve. |
| [content-pillars-setup](skills/content-pillars-setup/SKILL.md) | Defines three to five content pillars for a brand or creator, each tied to an audience need and a business goal, with example post ideas, formats, proof the brand can show, and a rough share of posts. |
| [content-repurposing-plan](skills/content-repurposing-plan/SKILL.md) | Turns one long piece of content, such as a blog post, webinar, podcast episode, talk or long video, into a set of social posts that each stand alone, with a source map, clip and quote list, formats per platform, a spread-out schedule and credit for guests. |
| [hashtag-keyword-research](skills/hashtag-keyword-research/SKILL.md) | Finds the hashtags and search keywords the target audience really uses on each platform, sorts them by size and relevance, removes banned or off-topic ones, and builds small reusable sets per content pillar, plus keyword-rich captions and alt text for social search. |
| [hook-writer](skills/hook-writer/SKILL.md) | Writes and tests opening lines, first video frames, titles and thumbnail text that make the right people stop scrolling, using proven patterns, a promise the post actually keeps, and a simple way to compare hooks with the account's own data. |
| [monthly-social-report](skills/monthly-social-report/SKILL.md) | Produces a one to two page monthly social media report that leads with what happened against the month's goal, explains the numbers with consistent definitions, compares like with like, separates organic from paid, names the top and bottom posts with reasons, and ends with three decisions for next month. |
| [negative-comment-response](skills/negative-comment-response/SKILL.md) | Handles a single negative comment, complaint, bad review or hostile reply on social media by deciding whether it is a fair complaint, a misunderstanding, a troll or abuse, then drafting a calm public reply, a private follow-up and an internal note, without deleting honest criticism. |
| [platform-format-adapter](skills/platform-format-adapter/SKILL.md) | Adapts one post idea into native versions for each platform the user is on, changing the format, length, first line, aspect ratio, link placement and call to action, and checks current size and length limits against each platform's own help pages. |
| [post-performance-review](skills/post-performance-review/SKILL.md) | Explains why a social post did well or badly by comparing it with the account's own typical results for the same format, checking where views came from, separating hook, topic, format, timing and paid effects, and turning the finding into one test for the next posts. |
| [pre-publish-checklist](skills/pre-publish-checklist/SKILL.md) | Runs a final check on a social post before it goes live, covering facts, spelling, links and tracking, tags and handles, image and video quality, captions and alt text, disclosure, rights and permissions, timing against the news, the right account, and approval, and reports pass or fix per line. |
| [repost-permission-request](skills/repost-permission-request/SKILL.md) | Gets clear, recorded permission before a brand reposts customer photos, videos, reviews or creator content, by writing a short request message, stating exactly how the content will be used, crediting the creator correctly and keeping a permission log, and never assuming a tag means consent. |
| [social-content-calendar](skills/social-content-calendar/SKILL.md) | Builds a realistic monthly social media calendar from the team's actual capacity, business dates and content pillars, with one row per post that says the platform, format, goal, owner, asset status and publish date. |
| [social-crisis-holding-statement](skills/social-crisis-holding-statement/SKILL.md) | Guides the first hours of a social media crisis, such as a viral complaint, product problem, staff misconduct, outage or offensive post, by pausing scheduled posts, gathering facts, naming one decision maker, drafting a short holding statement and update plan, and logging every step. |
| [social-profile-audit](skills/social-profile-audit/SKILL.md) | Audits a brand or creator's social profiles one by one, covering name and handle consistency, profile photo, bio, link, contact details, pinned posts, highlights, verification of real details and signs of neglect, and returns a prioritised fix list with rewritten bios. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| I post randomly and keep running out of ideas. | [social-content-calendar](skills/social-content-calendar/SKILL.md) |
| Write a caption for this photo that does not sound like an ad. | [caption-writer](skills/caption-writer/SKILL.md) |
| People stop watching my videos in the first few seconds. | [hook-writer](skills/hook-writer/SKILL.md) |
| Someone left an angry comment on our post. What do we say? | [negative-comment-response](skills/negative-comment-response/SKILL.md) |
| Why did this post get half the usual views? | [post-performance-review](skills/post-performance-review/SKILL.md) |
| My client wants a monthly social media report. | [monthly-social-report](skills/monthly-social-report/SKILL.md) |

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

As often as your team can keep up with good posts and replies for months, not weeks. Platforms publish their own guidance and it changes, so start from your real hours, hold a steady rhythm and adjust using your own results.

### What are content pillars?

Content pillars are three to five recurring topics an account posts about, each tied to something the audience needs and something the business can prove. They make planning faster because every idea either fits a pillar or is dropped.

### How many hashtags should I use?

There is no fixed number that works everywhere. How much hashtags matter differs by platform and changes over time, so check each platform's current creator guidance and use a few specific, on-topic tags rather than many generic ones.

### Should I delete negative comments?

Not if they are honest criticism. Reply calmly, fix what you can and move details to a private message. Hide or remove only comments that break your published rules, such as hate, threats, spam, scams or personal data.

### Can I repost a customer's photo if they tagged my brand?

A tag is not permission. Ask the creator for permission for the specific use, credit them, and keep a record of their reply, especially before using their content in ads or on your website.

### What should a monthly social media report include?

A short headline on the month's goal and result, a few goal and health metrics with stated definitions, the top and bottom posts with reasons, community activity, paid results kept separate from organic, and three decisions for next month.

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
