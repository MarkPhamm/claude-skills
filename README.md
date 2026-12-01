# claude-skills

My Claude Code setup: my own skills, global instructions, and one script that installs every plugin and skill pack I use.

## Install on a new computer

```
git clone https://github.com/MarkPhamm/claude-skills.git
cd claude-skills
./install.sh
```

Then open a new Claude Code session and type `/tldr` to check.

**Requirements**

| Tool | Needed for | Check |
|---|---|---|
| [Claude Code](https://claude.com/claude-code) | everything | `claude --version` |
| Node 20+ (22+ for taste-skill) | HyperFrames, Emil Kowalski, dbt skills, taste-skill | `node -v` |
| Python 3.10+ | logo-design scripts | `python3 --version` |
| Chrome / Chromium | taste-skill browser check | — |

If a step fails, fix the requirement and run `./install.sh` again. Running it twice is safe.

## What's inside

| Path | What it is | Installed to |
|---|---|---|
| `skills/` | My own skills | `~/.claude/skills/` |
| `CLAUDE.md` | Global instructions (no AI attribution in commits or PRs) | `~/.claude/CLAUDE.md` (existing file backed up as `CLAUDE.md.bak`) |
| `settings.json` | Model, effort per model, advisor model, compaction window, theme, no commit attribution, and which skills are turned off | merged into `~/.claude/settings.json` (other keys, including `autoMode`, left as they are) |
| `memory/` | Generic memories: how I like Claude to write, review and commit | every `~/.claude/projects/*/memory/` (added, existing memories kept) |
| `install.sh` | Installs everything below | — |

## My skills

| Skill | What it does |
|---|---|
| [`tldr`](skills/tldr/SKILL.md) | `/tldr` summarises a conversation, file, PR, branch, URL or log in 80 words max: bottom line, up to 3 bullets, next action |
| [`write-like-mark-substack`](skills/write-like-mark-substack/SKILL.md) | Drafts a Substack post, title or LinkedIn blurb in my voice, matched to my posts at [markphammm.substack.com](https://markphammm.substack.com/); can re-pull the latest posts first |
| [`draw-like-me`](skills/draw-like-me/SKILL.md) | Hand-sketched Substack covers and diagrams in my ink style (violet highlighter, one blue accent) |
| [`sync-md-to-substack`](skills/sync-md-to-substack/SKILL.md) | Pushes a local Markdown post to a Substack draft, or pulls a draft back into the file |
| [`issues-resolvers`](skills/issues-resolvers/SKILL.md) | Triages open GitHub issues, plans the ones worth fixing, then opens a PR per approved plan |
| [`issues-finders-and-resolvers`](skills/issues-finders-and-resolvers/SKILL.md) | Audits a product, files the top problems as issues, and merges a fix for each |
| [`ux-ui-best-practice`](skills/ux-ui-best-practice/SKILL.md) | Restructures a flat page with UX laws, then adds purposeful motion |
| [`humanize`](skills/humanize/SKILL.md) | `/humanize` rewrites text so it reads like a person wrote it: strips AI tells, keeps every fact and the writer's voice |

## Plugins

| Plugin | Source | What it does |
|---|---|---|
| superpowers | [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | Workflow skills: brainstorming, plans, TDD, systematic debugging, code review |
| code-review | [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | Reviews a pull request |
| mattpocock-skills | [mattpocock/skills](https://github.com/mattpocock/skills) | Engineering skills: `/tdd`, `/grill-me`, `/to-spec`, `/triage`, `/pr`, `/diagnosing-bugs`. Run `/setup-matt-pocock-skills` once per repo |
| example-skills | [anthropics/skills](https://github.com/anthropics/skills) | Anthropic's example skills: skill creator, frontend design, canvas art, MCP builder |
| andrej-karpathy-skills | [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) | Coding guidelines based on Karpathy's notes on LLM coding pitfalls |
| ponytail | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | Pushes toward the smallest change that solves the task; `/ponytail-review`, `/ponytail-audit` |
| caveman | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | Terse replies to cut output tokens; `/caveman`, `/caveman-review`, `/caveman-commit` |
| i-have-adhd | [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) | Replies lead with the next action, numbered steps, short lists |
| taste-skill | [leonxlnx/taste-skill](https://github.com/leonxlnx/taste-skill) | Art direction, reference images and a browser check for frontend pages |
| logo-design | [kaankiziltug/logo-design-skill](https://github.com/kaankiziltug/logo-design-skill) | Logo design from brief to SVG to brand guidelines, with a 1,400+ logo reference library |
| pr-review-toolkit | [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | Specialist review agents: tests, silent failures, types, comments |
| feature-dev | [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | Guided feature workflow: explore, design, build, review |
| security-guidance | [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | Hook that warns about risky patterns (injection, unsafe eval) as Claude edits |
| context7 | [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | Pulls current library docs into the session |
| data | [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) | SQL, statistical analysis, dashboards, data validation |
| product-management | [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) | Specs, roadmaps, product planning |
| enterprise-search | [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) | One query across your mail, chat and docs |
| session-report | [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | HTML report of token usage per plugin, skill and prompt, from local transcripts |
| brag | [latent-spaces/brag](https://github.com/latent-spaces/brag) | `/brag` turns a project website into a short launch video |
| anfra | [holistics/anfra-skills](https://github.com/holistics/anfra-skills) | Anfra analytics: AML models, AQL queries, Data Apps |

## Skill packs

Installed with [`npx skills`](https://skills.sh) or their own CLI, not as plugins.

| Pack | Source | Skills |
|---|---|---|
| HyperFrames (21 skills) | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | Video and motion graphics: `hyperframes`, `embedded-captions`, `faceless-explainer`, `motion-graphics`, `product-launch-video`, `slideshow`, `media-use` and more |
| Emil Kowalski (15 skills) | [emilkowalski/skills](https://github.com/emilkowalski/skills) | UI and animation: `animate`, `animate-expo`, `improve-animations`, `review-animations`, `apple-design`, `mobile-native`, `break-ui`, `prototype`, `write-swift` and more |
| dbt Labs | [dbt-labs/dbt-agent-skills](https://github.com/dbt-labs/dbt-agent-skills) | dbt: building models, unit tests, Semantic Layer, dbt Cloud job troubleshooting, Mesh impact checks, warehouse moves, Fusion migration |
| Hallmark | [nutlope/hallmark](https://github.com/nutlope/hallmark) | Design skill for new pages that should not look generated |
| Agent Reach | [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | Read-only fetch of posts, comments, captions and listings when built-in web tools cannot |

## Claude Code on the web

Cloud sessions don't read this machine's `~/.claude`. To get the same setup in each one, paste this into the **Setup script** of your environment (claude.ai/code → environment selector → Edit environment). It runs as root before Claude starts:

```
git clone --depth 1 https://github.com/MarkPhamm/claude-skills /tmp/claude-skills && /tmp/claude-skills/install.sh
```

`CLAUDE.md`, settings and memories land in `/root/.claude`. claude.ai account and org skills sync on their own. The docs say a cloud session doesn't read `~/.claude/skills`, so for a skill to show up there for sure, also upload it as a claude.ai skill (claude.ai → Customize → Skills).

## Not in this repo

These arrive on their own and need no install:

- **claude.ai skills** (`docx`, `pdf`, `pptx`, `xlsx`, `morning`, `skill-creator` …) sync when you log in to Claude Code.
- **Built-in skills** (`/code-review`, `/simplify`, `/loop`, `claude-api` …) ship with Claude Code.

## Overlaps to know about

- **Reply style:** caveman and i-have-adhd both control how Claude writes. Disable one if replies look clipped: `claude plugin disable caveman@caveman`.
- **Code review:** built-in `/code-review`, the code-review plugin, `/ponytail-review`, `/caveman-review` Matt Pocock's `code-review` and pr-review-toolkit all trigger on "review this".
- **`prototype`:** both Emil Kowalski's pack and mattpocock-skills have one.

## Add something new

**Your own skill:**

```
cp -R ~/.claude/skills/<name> skills/
git add skills/<name> && git commit -m "Add <name> skill" && git push
```

**A plugin:** add its GitHub repo to the `for m in …` line and `<plugin>@<marketplace>` to the `for p in …` line in `install.sh`, then add a row to the table above.
