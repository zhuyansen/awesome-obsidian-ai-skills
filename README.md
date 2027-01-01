# Awesome Obsidian AI Skills

[中文](README.zh-CN.md)

Open-source **Obsidian skills, MCP servers and AI plugins** that let Claude Code, Codex and other agents read, write and organize your vault, plus second-brain workflows an agent maintains. 161 repos, each one read and security-graded by [AgentSkillsHub (agentskillshub.top)](https://agentskillshub.top).

Live page with filters: **[https://agentskillshub.top/best/obsidian-second-brain/](https://agentskillshub.top/best/obsidian-second-brain/)** · refreshed every 8 hours

## Which one to install

We ran 10 of these end to end (5 gave a result). This is what we would pick; the [full test](#tested) is below.

- 🥇 **If you want an MCP server for your vault: [mcpvault](https://github.com/bitbonsai/mcpvault)**  
  It reads the vault folder itself, so it works without the Obsidian app running, and it answered all 15 through its own tools for about twice the tokens of plain file tools. That is the price of using it from a client that has no file access.
- 🥈 **If you work in Claude Code and want a vault workflow: [claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian)**  
  The cheapest of the tools that ran (about 1.7 times the control). It did not change how questions get answered: Claude Code read the notes with its own tools. Install it for the note-taking workflow, not for recall.

**Check before you install:** mcp-obsidian (the most-starred MCP server here needs Obsidian open with the Local REST API plugin, as do obsidian-mcp-tools and obsidian-mcp-server); obsidian-mcp (all 15 right, at six times the tokens of plain file tools).

If you already use Claude Code in the vault folder, you may not need any of these to ask your notes a question: with no tool installed it answered all 15, including the three the vault cannot answer, for the fewest tokens.

*Listed by tokens used. Accuracy does not rank them: every tool that ran, and Claude Code with plain file tools, answered all 15 questions. One run each, on a 560-note vault.*


## What these projects look like

<table>
<tr>
<td align="center" valign="top" width="33%"><b>🧩 Obsidian skills</b><br><sub>40 repos</sub><br><br><a href="https://github.com/917Dhj/DeepPaperNote"><img src="assets/previews/917Dhj__DeepPaperNote.jpg" width="260" alt="917Dhj/DeepPaperNote"></a><br><sub>Skills that teach an agent to work in your vault.</sub><br><a href="#type-skill"><b>View the list →</b></a></td>
<td align="center" valign="top" width="33%"><b>🔌 Obsidian MCP servers</b><br><sub>36 repos</sub><br><br><sub>MCP servers and bridges that give an assistant your vault.</sub><br><a href="#type-mcp"><b>View the list →</b></a></td>
<td align="center" valign="top" width="33%"><b>🧱 Obsidian AI plugins</b><br><sub>39 repos</sub><br><br><a href="https://github.com/SystemSculpt/obsidian-systemsculpt-ai"><img src="assets/previews/SystemSculpt__obsidian-systemsculpt-ai.jpg" width="260" alt="SystemSculpt/obsidian-systemsculpt-ai"></a><br><sub>Obsidian plugins with an LLM or agent inside.</sub><br><a href="#type-plugin"><b>View the list →</b></a></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><b>🧠 Second brain workflows</b><br><sub>20 repos</sub><br><br><a href="https://github.com/mistrysiddh/hermes-brain-template"><img src="assets/previews/mistrysiddh__hermes-brain-template.jpg" width="260" alt="mistrysiddh/hermes-brain-template"></a><br><sub>Second-brain and PKM systems on Obsidian that an agent keeps.</sub><br><a href="#type-second_brain"><b>View the list →</b></a></td>
<td align="center" valign="top" width="33%"><b>🔄 Import, publish & sync</b><br><sub>26 repos</sub><br><br><a href="https://github.com/lemoncloud-io/doki"><img src="assets/previews/lemoncloud-io__doki.jpg" width="260" alt="lemoncloud-io/doki"></a><br><sub>Import, capture, publish and sync with AI.</sub><br><a href="#type-sync"><b>View the list →</b></a></td>
</tr>
</table>

## Contents

- [🧪 Tested end to end](#tested)
- [🧩 Obsidian skills](#type-skill) (40)
- [🔌 Obsidian MCP servers](#type-mcp) (36)
- [🧱 Obsidian AI plugins](#type-plugin) (39)
- [🧠 Second brain workflows](#type-second_brain) (20)
- [🔄 Import, publish & sync](#type-sync) (26)

## How a repo gets on the list

1. It connects AI agents or LLMs with Obsidian; Obsidian is central. A general note app, an LLM wiki not built on Obsidian, or a second-brain app of its own does not count.
2. It is software someone can install or run, not a list of links or a placeholder.
3. It has a README. Without one it cannot be graded.
4. At 50 stars or more it is listed on topic alone. Under 50 it must also clear a README quality bar (shows it working, one-command start, a concrete outcome, complete docs), and have 5 stars.

The questions are answered by a decision model reading each README, not by hand. A repo near a cut-off can land on either side; open an issue if one is misfiled.

<a id="tested"></a>
## 🧪 Tested end to end

On 2026-10-10 we ran 10 of these tools and 5 ran. Each was installed in a throwaway sandbox and asked the same 15 questions about a 560-note test vault (daily notes, projects, meetings, people, with near misses planted). The questions follow LongMemEval's five abilities, three each: find one fact, reason across notes, reason about dates, keep up with a fact that a later note changed, and say so when the vault does not hold the answer. A judge (gpt-6-astra, three passes) marked the answers. Claude Code with plain file tools did the same as a control.

**What we found:** Every one that ran answered all 15, and so did the control: on a vault this size, search and read are enough. What differs is cost. The control used 32,109 tokens; the tools used 1.7 to 6.1 times that. The three skills that ran did their searching with Claude Code's own file tools, not through the skill. And 3 of the 10 could not run without the Obsidian desktop app open.

| # | Tool | ★ | Right (of 15) | Calls through the tool | Plain file calls | Tokens (× control) | Time |  |
|---|---|---|---|---|---|---|---|---|
| 1 | [claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian) | 14,802 | 15/15 | 1 | 7 | 53,840 (1.7×) | 1.5 min | [evidence](https://agentskillshub.top/best-runs/obsidian/AgriciDaniel__claude-obsidian.html) |
| 2 | [obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain) | 4,633 | 15/15 | 0 | 8 | 60,051 (1.9×) | 1.2 min | [evidence](https://agentskillshub.top/best-runs/obsidian/eugeniughelbur__obsidian-second-brain.html) |
| 3 | [mcpvault](https://github.com/bitbonsai/mcpvault) | 1,682 | 15/15 | 22 | 2 | 67,784 (2.1×) | 1.1 min | [evidence](https://agentskillshub.top/best-runs/obsidian/bitbonsai__mcpvault.html) |
| 4 | [obsidian-wiki](https://github.com/Ar9av/obsidian-wiki) | 3,537 | 15/15 | 1 | 9 | 74,339 (2.3×) | 1.4 min | [evidence](https://agentskillshub.top/best-runs/obsidian/Ar9av__obsidian-wiki.html) |
| 5 | [obsidian-mcp](https://github.com/StevenStavrakis/obsidian-mcp) | 741 | 15/15 | 36 | 3 | 194,602 (6.1×) | 1.4 min | [evidence](https://agentskillshub.top/best-runs/obsidian/StevenStavrakis__obsidian-mcp.html) |

**Could not run in a sandbox:** obsidian-skills (Its skills teach an agent to write Obsidian formats (Markdown, Bases, Canvas); the only one that reads a vault drives the Obsidian app.); obsidian-mind (Its server only exposes folders listed in a manifest inside the vault, and its search needs qmd; our test vault has neither, and adding them would change the vault.); mcp-obsidian (Works only through the Local REST API plugin inside the running Obsidian desktop app; a headless sandbox has none.); obsidian-mcp-tools (Works only through the Local REST API plugin inside the running Obsidian desktop app; a headless sandbox has none.); obsidian-mcp-server (Works only through the Local REST API plugin inside the running Obsidian desktop app; a headless sandbox has none.)

[All results, prompts and scripts](https://github.com/zhuyansen/agent-skills-hub/blob/main/ops/obsidian-runs/RESULTS.md) · [https://agentskillshub.top/best/obsidian-second-brain/#test-results](https://agentskillshub.top/best/obsidian-second-brain/#test-results)

<a id="type-skill"></a>
## 🧩 Obsidian skills

[Open this type on the live page, sorted by stars →](https://agentskillshub.top/best/obsidian-second-brain/#type-skill)

| Repo | Stars | What it does | Security |
|---|---:|---|---|
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 60.4k | Teach your agent to use Obsidian and open formats including Markdown, Bases, JSON Canvas. | [SAFE](https://agentskillshub.top/skill/obsidianmd/obsidian-skills/) |
| [AgriciDaniel/claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian) | 17.4k | Self-organizing AI second brain for Obsidian + Claude Code. Drop any source and Claude reads, links, and files it into one connected knowledge graph… | [SAFE](https://agentskillshub.top/skill/AgriciDaniel/claude-obsidian/) |
| [eugeniughelbur/obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain) | 5.8k | Persistent memory for Claude Code, Codex and 6 other AI agents, stored as plain markdown in your Obsidian vault. New: Crew, one shared logbook so Cla… | [SAFE](https://agentskillshub.top/skill/eugeniughelbur/obsidian-second-brain/) |
| [Ar9av/obsidian-wiki](https://github.com/Ar9av/obsidian-wiki) | 4.2k | Framework for AI agents to build and maintain a digital brain through Obsidian wiki \| Memory System for Agents | [SAFE](https://agentskillshub.top/skill/Ar9av/obsidian-wiki/) |
| [SamurAIGPT/llm-wiki-agent](https://github.com/SamurAIGPT/llm-wiki-agent) | 3.8k | A personal knowledge base that builds and maintains itself. Drop in sources — Claude (or Codex/Gemini) reads them, extracts knowledge, and maintains… | [SAFE](https://agentskillshub.top/skill/SamurAIGPT/llm-wiki-agent/) |
| [axtonliu/axton-obsidian-visual-skills](https://github.com/axtonliu/axton-obsidian-visual-skills) | 3.7k | Visual Skills Pack for Obsidian: generate Canvas, Excalidraw, and Mermaid diagrams from text with Claude Code — by Axton Liu (@axtonliu) | [SAFE](https://agentskillshub.top/skill/axtonliu/axton-obsidian-visual-skills/) |
| [Astro-Han/karpathy-llm-wiki](https://github.com/Astro-Han/karpathy-llm-wiki) | 3.0k | Agent Skills-compatible LLM wiki for Claude Code, Cursor, and Codex. Build a Karpathy-style knowledge base from raw sources, citations, and linting. | [SAFE](https://agentskillshub.top/skill/Astro-Han/karpathy-llm-wiki/) |
| [juliye2025/evil-read-arxiv](https://github.com/juliye2025/evil-read-arxiv) | 1.9k | Claude Code+Obsidian，邪修读论文就是快 | [SAFE](https://agentskillshub.top/skill/juliye2025/evil-read-arxiv/) |
| [avenoxai/avenoxbeyin](https://github.com/avenoxai/avenoxbeyin) | 1.9k | Your AI second brain in one command — open-source Obsidian + Claude Code system with persistent cross-session memory. avenox.lol/beyin.md | [SAFE](https://agentskillshub.top/skill/avenoxai/avenoxbeyin/) |
| [917Dhj/DeepPaperNote](https://github.com/917Dhj/DeepPaperNote) | 1.6k | Turn one dense paper into an Obsidian note worth keeping: read the way its field reads it, linked to the papers already in your vault, and aimed at y… | [SAFE](https://agentskillshub.top/skill/917Dhj/DeepPaperNote/) |
| [bevibing/tutor-skills](https://github.com/bevibing/tutor-skills) | 1.5k | A Claude Code skill that turns PDFs, docs, and codebases into Obsidian study vaults | [SAFE](https://agentskillshub.top/skill/bevibing/tutor-skills/) |
| [NicholasSpisak/second-brain](https://github.com/NicholasSpisak/second-brain) | 817 | LLM-maintained personal knowledge base for Obsidian. Based on Andrej Karpathy's LLM Wiki pattern. | [SAFE](https://agentskillshub.top/skill/NicholasSpisak/second-brain/) |
| [XMihura/Kanvas](https://github.com/XMihura/Kanvas) | 562 | Manage projects visually with humans and AI agents | [SAFE](https://agentskillshub.top/skill/XMihura/Kanvas/) |
| [pablo-mano/Obsidian-CLI-skill](https://github.com/pablo-mano/Obsidian-CLI-skill) | 469 | Obsidian Skill for Claude Code and other agents | [SAFE](https://agentskillshub.top/skill/pablo-mano/Obsidian-CLI-skill/) |
| [Encod3d-Sec/TORCH](https://github.com/Encod3d-Sec/TORCH) | 347 | Karpathy LLM based claude harness for PenetrationTesting / Bugbounty using obsidian | [SAFE](https://agentskillshub.top/skill/Encod3d-Sec/TORCH/) |
| [AgriciDaniel/claude-canvas](https://github.com/AgriciDaniel/claude-canvas) | 309 | AI-orchestrated visual production for Obsidian Canvas. Create presentations, flowcharts, mood boards, knowledge graphs, and galleries with intelligen… | [SAFE](https://agentskillshub.top/skill/AgriciDaniel/claude-canvas/) |
| [ArtemXTech/claude-code-obsidian-starter](https://github.com/ArtemXTech/claude-code-obsidian-starter) | 232 | Free starter kit: Claude Code + Obsidian. Pre-configured vault with skills for projects, tasks, clients, and daily routines. Just open and go. | [SAFE](https://agentskillshub.top/skill/ArtemXTech/claude-code-obsidian-starter/) |
| [EESJGong/scholar-skill](https://github.com/EESJGong/scholar-skill) | 227 | An OpenClaw skill for academic reading, knowledge linking, reflection, and knowledge evolution in Obsidian. | [SAFE](https://agentskillshub.top/skill/EESJGong/scholar-skill/) |
| [gapmiss/obsidian-plugin-skill](https://github.com/gapmiss/obsidian-plugin-skill) | 208 | Agent SKILL for Obsidian.md plugin development | [SAFE](https://agentskillshub.top/skill/gapmiss/obsidian-plugin-skill/) |
| [Michael-OvO/obsidian-knowledge-agent](https://github.com/Michael-OvO/obsidian-knowledge-agent) | 203 | Agent-driven pipeline that turns raw material (PDFs, slides, syllabi, papers, URLs) into structured, teaching-quality Obsidian notes: ingest, compile… | [SAFE](https://agentskillshub.top/skill/Michael-OvO/obsidian-knowledge-agent/) |
| [ravila4/claude-adhd-skills](https://github.com/ravila4/claude-adhd-skills) | 181 | Claude Code skills and hooks for staying organized with AI agents. | [SAFE](https://agentskillshub.top/skill/ravila4/claude-adhd-skills/) |
| [IssacW228/student-llm-wiki](https://github.com/IssacW228/student-llm-wiki) | 169 | 📚 Student LLM Wiki — AI-compiled knowledge base for university students. Drop course slides, get a persistent interlinked wiki. Feynman review, exam… | [SAFE](https://agentskillshub.top/skill/IssacW228/student-llm-wiki/) |
| [benoror/obsidianos_work](https://github.com/benoror/obsidianos_work) | 166 | ObsidianOS - Work Vault | [CAUTION](https://agentskillshub.top/skill/benoror/obsidianos_work/) |
| [kv0906/pm-kit](https://github.com/kv0906/pm-kit) | 142 | AI-augmented PM workspace for Coding Agents — daily standups, decisions, blockers, docs, and sprint reviews as markdown skills | [SAFE](https://agentskillshub.top/skill/kv0906/pm-kit/) |
| [SherwinQ/karpathy-wiki](https://github.com/SherwinQ/karpathy-wiki) | 125 | 基于 [Andrej Karpathy]提出的 [LLM Wiki 模式]构建的 Agent Skill，通过四阶段流水线将碎片化信息转化为结构化、可检索、持续增长的个人知识库。 | [SAFE](https://agentskillshub.top/skill/SherwinQ/karpathy-wiki/) |
| [songzhuozhu/obsidian-llm-wiki](https://github.com/songzhuozhu/obsidian-llm-wiki) | 121 | Turn your LLM into a wiki maintainer. Inspired by Karpathy's LLM Wiki. Built for Obsidian, Claude Code & Codex. \| 让 LLM 成为你的 wiki 维护者。受 Karpathy 的 L… | [SAFE](https://agentskillshub.top/skill/songzhuozhu/obsidian-llm-wiki/) |
| [jdpolasky/ai-chief-of-staff](https://github.com/jdpolasky/ai-chief-of-staff) | 116 | The original AI Chief of Staff built on Claude Code and Obsidian. ADHD prosthetic, open to anyone. Superseded by chief-of-staff-2. | [SAFE](https://agentskillshub.top/skill/jdpolasky/ai-chief-of-staff/) |
| [jovaneyck/obsidian-ai-agent-stuff](https://github.com/jovaneyck/obsidian-ai-agent-stuff) | 99 | Code and prompts for AI-augmented obsidian usecases | [SAFE](https://agentskillshub.top/skill/jovaneyck/obsidian-ai-agent-stuff/) |
| [LearnPrompt/afu-llm-todo](https://github.com/LearnPrompt/afu-llm-todo) | 87 | Afu · LLM Todo: turn an Obsidian inbox into a living wiki, then into todo cards for this week. | [SAFE](https://agentskillshub.top/skill/LearnPrompt/afu-llm-todo/) |
| [smixs/autograph](https://github.com/smixs/autograph) | 83 | Schema-as-code memory for AI agents in Obsidian: typed cards, entity dedup, link repair, update-in-place, and Ebbinghaus decay. Plain Markdown you ow… | [SAFE](https://agentskillshub.top/skill/smixs/autograph/) |
| [raja-patnaik/obsidian-agent](https://github.com/raja-patnaik/obsidian-agent) | 76 | A complete system for managing Obsidian vaults with Claude Code and Cowork. Designed for two vaults (work and personal) with consistent structure, fr… | [SAFE](https://agentskillshub.top/skill/raja-patnaik/obsidian-agent/) |
| [AgriciDaniel/gogh](https://github.com/AgriciDaniel/gogh) | 72 | Gogh is a source-cited Obsidian operating brain that turns six frontend design skills into one advisable stack for AI coding agents. | [SAFE](https://agentskillshub.top/skill/AgriciDaniel/gogh/) |
| [byenzyme/enzyme-skill](https://github.com/byenzyme/enzyme-skill) | 66 | Agent Skill for exploring Obsidian vaults with Enzyme — self-contained, cross-agent compatible | [CAUTION](https://agentskillshub.top/skill/byenzyme/enzyme-skill/) |
| [caibucaiAI/caicai-english-buddy](https://github.com/caibucaiAI/caicai-english-buddy) | 65 | 把真实英语口语对话沉淀成 Obsidian 每日记录、单词本、反馈标签与周复盘的 Codex Skill | [SAFE](https://agentskillshub.top/skill/caibucaiAI/caicai-english-buddy/) |
| [AdamTylerLynch/obsidian-agent-memory-skills](https://github.com/AdamTylerLynch/obsidian-agent-memory-skills) | 55 | Agent skill package that gives your agent persistent memory via an [Obsidian](https://obsidian.md) knowledge vault. Your agent automatically orients… | [SAFE](https://agentskillshub.top/skill/AdamTylerLynch/obsidian-agent-memory-skills/) |
| [aplaceforallmystuff/daily-patterns-pack](https://github.com/aplaceforallmystuff/daily-patterns-pack) | 43 | Claude Code + Obsidian: Log sessions to daily notes, analyze patterns, build automations. A feedback loop that learns how you work. | [SAFE](https://agentskillshub.top/skill/aplaceforallmystuff/daily-patterns-pack/) |
| [2233admin/obsidian-llm-wiki](https://github.com/2233admin/obsidian-llm-wiki) | 39 | Your markdown vault, compiled into a 6-persona MCP team for Claude Code, Codex, OpenCode, and Gemini CLI. Headless-first. Cites, doesn't guess. | [SAFE](https://agentskillshub.top/skill/2233admin/obsidian-llm-wiki/) |
| [azuma520/obsidian-graph-query](https://github.com/azuma520/obsidian-graph-query) | 36 | Let your AI agent query your Obsidian vault's knowledge graph directly. | [SAFE](https://agentskillshub.top/skill/azuma520/obsidian-graph-query/) |
| [quanru/lifeos-skill](https://github.com/quanru/lifeos-skill) | 10 | LifeOS Skill for Codex and Claude Code. Find open tasks in local Markdown and Obsidian vaults, cite source lines, and build weekly reviews with @life… | [SAFE](https://agentskillshub.top/skill/quanru/lifeos-skill/) |
| [MikeBirdTech/obsidian-plugin-generator](https://github.com/MikeBirdTech/obsidian-plugin-generator) | 8 | Generate an Obsidian plugin with the help of AI | [SAFE](https://agentskillshub.top/skill/MikeBirdTech/obsidian-plugin-generator/) |

<a id="type-mcp"></a>
## 🔌 Obsidian MCP servers

[Open this type on the live page, sorted by stars →](https://agentskillshub.top/best/obsidian-second-brain/#type-mcp)

| Repo | Stars | What it does | Security |
|---|---:|---|---|
| [MarkusPfundstein/mcp-obsidian](https://github.com/MarkusPfundstein/mcp-obsidian) | 4.6k | MCP server that interacts with Obsidian via the Obsidian rest API community plugin | [SAFE](https://agentskillshub.top/skill/MarkusPfundstein/mcp-obsidian/) |
| [coddingtonbear/obsidian-local-rest-api](https://github.com/coddingtonbear/obsidian-local-rest-api) | 3.3k | A secure REST API and Model Context Protocol (MCP) server for your vault. | [SAFE](https://agentskillshub.top/skill/coddingtonbear/obsidian-local-rest-api/) |
| [lucasastorian/llmwiki](https://github.com/lucasastorian/llmwiki) | 1.9k | Open Source Implementation of Karpathy's LLM Wiki. Upload documents, connect your Claude account via MCP, and have it write your wiki ! | [SAFE](https://agentskillshub.top/skill/lucasastorian/llmwiki/) |
| [bitbonsai/mcpvault](https://github.com/bitbonsai/mcpvault) | 1.8k | A lightweight Model Context Protocol (MCP) server for safe Obsidian vault access | [SAFE](https://agentskillshub.top/skill/bitbonsai/mcpvault/) |
| [jacksteamdev/obsidian-mcp-tools](https://github.com/jacksteamdev/obsidian-mcp-tools) | 829 | Add Obsidian integrations like semantic search and custom Templater prompts to Claude or any MCP client. | [SAFE](https://agentskillshub.top/skill/jacksteamdev/obsidian-mcp-tools/) |
| [StevenStavrakis/obsidian-mcp](https://github.com/StevenStavrakis/obsidian-mcp) | 758 | A simple MCP server for Obsidian | [SAFE](https://agentskillshub.top/skill/StevenStavrakis/obsidian-mcp/) |
| [cyanheads/obsidian-mcp-server](https://github.com/cyanheads/obsidian-mcp-server) | 739 | Read, write, search, and surgically edit Obsidian vault notes, tags, and frontmatter via MCP. STDIO or Streamable HTTP. | [SAFE](https://agentskillshub.top/skill/cyanheads/obsidian-mcp-server/) |
| [itechmeat/open-second-brain](https://github.com/itechmeat/open-second-brain) | 678 | Shared memory 🧠 for your AI agents across every machine you use. A nightly 😴 dream pass turns repeated corrections into confirmed rules, while agents… | [SAFE](https://agentskillshub.top/skill/itechmeat/open-second-brain/) |
| [aaronsb/obsidian-mcp-plugin](https://github.com/aaronsb/obsidian-mcp-plugin) | 474 | High-performance Model Context Protocol (MCP) server for Obsidian that provides AI tools with direct vault access through semantic operations and HTT… | [CAUTION](https://agentskillshub.top/skill/aaronsb/obsidian-mcp-plugin/) |
| [iansinnott/obsidian-claude-code-mcp](https://github.com/iansinnott/obsidian-claude-code-mcp) | 367 | Connect Claude Code and other AI tools to your Obsidian notes using Model Context Protocol (MCP) | [SAFE](https://agentskillshub.top/skill/iansinnott/obsidian-claude-code-mcp/) |
| [newtype-01/obsidian-mcp](https://github.com/newtype-01/obsidian-mcp) | 309 | Obsidian MCP (Model Context Protocol) Server | [SAFE](https://agentskillshub.top/skill/newtype-01/obsidian-mcp/) |
| [GumbyEnder/hermes-kanban](https://github.com/GumbyEnder/hermes-kanban) | 275 | A dedicated Obsidian plugin + Hermes skill that turns Hermes into an autonomous project executor using Kanban boards inside your Obsidian vault. | [SAFE](https://agentskillshub.top/skill/GumbyEnder/hermes-kanban/) |
| [jimprosser/obsidian-web-mcp](https://github.com/jimprosser/obsidian-web-mcp) | 199 | Secure remote MCP server for Obsidian vaults -- access your notes from Claude, your phone, or any MCP client, anywhere. OAuth 2.0 auth, Cloudflare Tu… | [SAFE](https://agentskillshub.top/skill/jimprosser/obsidian-web-mcp/) |
| [willynikes2/knowledge-base-server](https://github.com/willynikes2/knowledge-base-server) | 192 | Make every AI agent you use smarter. Persistent memory with SQLite FTS5, MCP server, Obsidian sync, and self-learning intelligence pipeline. | [SAFE](https://agentskillshub.top/skill/willynikes2/knowledge-base-server/) |
| [devwhodevs/engraph](https://github.com/devwhodevs/engraph) | 176 | Local knowledge graph for AI agents. Hybrid search + MCP server for Obsidian vaults. | [SAFE](https://agentskillshub.top/skill/devwhodevs/engraph/) |
| [Epistates/turbovault](https://github.com/Epistates/turbovault) | 164 | Markdown and OFM SDK w/ MCP server that transforms your Obsidian vault into an intelligent knowledge system | [SAFE](https://agentskillshub.top/skill/Epistates/turbovault/) |
| [istefox/obsidian-mcp-connector](https://github.com/istefox/obsidian-mcp-connector) | 160 | Your Obsidian vault, exposed to Claude, Codex, Cursor and any MCP client. Runs inside Obsidian, on-device semantic search, no cloud round-trip, no bi… | [SAFE](https://agentskillshub.top/skill/istefox/obsidian-mcp-connector/) |
| [flowing-abyss/obsidian-hybrid-search](https://github.com/flowing-abyss/obsidian-hybrid-search) | 133 | Hybrid search for Obsidian vaults via plugin, CLI, and MCP server | [SAFE](https://agentskillshub.top/skill/flowing-abyss/obsidian-hybrid-search/) |
| [Vasallo94/ObsidianRAG](https://github.com/Vasallo94/ObsidianRAG) | 127 | Ask questions about your Obsidian notes using local AI. Privacy-first RAG with Ollama, LM Studio, or any OpenAI-compatible server. Obsidian plugin +… | [SAFE](https://agentskillshub.top/skill/Vasallo94/ObsidianRAG/) |
| [klemensgc/modular-context-obsidian-plugin](https://github.com/klemensgc/modular-context-obsidian-plugin) | 107 | modularOS: all your AI agents in one place. A Mac app by the notch for Claude Code and Codex, an Obsidian plugin, and Multiplayer to ask a teammate's… | [SAFE](https://agentskillshub.top/skill/klemensgc/modular-context-obsidian-plugin/) |
| [petersolopov/obsidian-claude-ide](https://github.com/petersolopov/obsidian-claude-ide) | 107 | Obsidian plugin — real-time editor context for Claude Code | [SAFE](https://agentskillshub.top/skill/petersolopov/obsidian-claude-ide/) |
| [luffysolution-svg/obsidian-vault-mcp](https://github.com/luffysolution-svg/obsidian-vault-mcp) | 97 | obsidian-vault-mcp | [SAFE](https://agentskillshub.top/skill/luffysolution-svg/obsidian-vault-mcp/) |
| [C-Bjorn/MegaMem](https://github.com/C-Bjorn/MegaMem) | 85 | Transform your Obsidian vault into a powerful knowledge graph with MCP support | [SAFE](https://agentskillshub.top/skill/C-Bjorn/MegaMem/) |
| [ccf/agentcairn](https://github.com/ccf/agentcairn) | 85 | Long-term, cross-project memory for AI coding agents. Your own Obsidian vault as the source of truth. Daemonless and without opaque databases, your m… | [UNSAFE](https://agentskillshub.top/skill/ccf/agentcairn/) |
| [es617/obsidian-sync-mcp](https://github.com/es617/obsidian-sync-mcp) | 84 | MCP server for Obsidian — access your vault from any AI agent, even when your machine is off. Powered by Self-hosted LiveSync. | [CAUTION](https://agentskillshub.top/skill/es617/obsidian-sync-mcp/) |
| [PublikPrinciple/obsidian-mcp-rest](https://github.com/PublikPrinciple/obsidian-mcp-rest) | 69 | An MCP server implementation for accessing Obsidian via local REST API | [SAFE](https://agentskillshub.top/skill/PublikPrinciple/obsidian-mcp-rest/) |
| [bepitulaz/obsidian-multivault-mcp](https://github.com/bepitulaz/obsidian-multivault-mcp) | 65 | Multi-vault and multiuser Obsidian MCP | [SAFE](https://agentskillshub.top/skill/bepitulaz/obsidian-multivault-mcp/) |
| [msdanyg/smart-connections-mcp](https://github.com/msdanyg/smart-connections-mcp) | 61 | Give Claude semantic memory of your Obsidian vault — local semantic search over Smart Connections embeddings via MCP. Multi-vault, block-level, 100%… | [SAFE](https://agentskillshub.top/skill/msdanyg/smart-connections-mcp/) |
| [fazer-ai/mcp-obsidian](https://github.com/fazer-ai/mcp-obsidian) | 52 | MCP server for Obsidian (TypeScript + Bun) | [SAFE](https://agentskillshub.top/skill/fazer-ai/mcp-obsidian/) |
| [sodam-ai/SoDam-WikiMate](https://github.com/sodam-ai/SoDam-WikiMate) | 50 | AI에게 '정리해줘'라고 하면 흩어진 자료를 옵시디언(원본)에 노트로 정리하고, 관련 노트끼리 연결·분류·요약하고, 선택적으로 노션에 색인하는 Claude Code 플러그인 + 이식형 MCP 코어. 보관함 자동탐지·정리·자동 링크/MOC·자동 분류·요약(원자 노트)·… | [SAFE](https://agentskillshub.top/skill/sodam-ai/SoDam-WikiMate/) |
| [oomkapwn/enquire-mcp](https://github.com/oomkapwn/enquire-mcp) | 38 | The #1 Obsidian MCP for AI memory — freshness-aware, cited, local-first and read-only by default. Dataview, Bases, PDFs, every agent. | [SAFE](https://agentskillshub.top/skill/oomkapwn/enquire-mcp/) |
| [Piotr1215/mcp-obsidian](https://github.com/Piotr1215/mcp-obsidian) | 25 | simple mcp server for interacting with local obsidian notes | [SAFE](https://agentskillshub.top/skill/Piotr1215/mcp-obsidian/) |
| [zzyong24/thirdspace-pub](https://github.com/zzyong24/thirdspace-pub) | 15 | ThirdSpace — 基于 MCP 协议的个人知识管理系统，兼容 Obsidian | [SAFE](https://agentskillshub.top/skill/zzyong24/thirdspace-pub/) |
| [yejianye/ob-smart-connections-mcp](https://github.com/yejianye/ob-smart-connections-mcp) | 14 | MCP Server for Obsidian Smart Connections plugin | [SAFE](https://agentskillshub.top/skill/yejianye/ob-smart-connections-mcp/) |
| [dan6684/smart-connections-mcp](https://github.com/dan6684/smart-connections-mcp) | 11 | MCP server that exposes Obsidian Smart Connections vector database to Claude Code via semantic search | [SAFE](https://agentskillshub.top/skill/dan6684/smart-connections-mcp/) |
| [substrate-systems/evermatter](https://github.com/substrate-systems/evermatter) | 11 | Evermatter: governed long-term memory for AI agents. A typed knowledge graph with sources, evidence and epistemic status, served over MCP to Claude,… | [SAFE](https://agentskillshub.top/skill/substrate-systems/evermatter/) |

<a id="type-plugin"></a>
## 🧱 Obsidian AI plugins

[Open this type on the live page, sorted by stars →](https://agentskillshub.top/best/obsidian-second-brain/#type-plugin)

| Repo | Stars | What it does | Security |
|---|---:|---|---|
| [YishenTu/claudian](https://github.com/YishenTu/claudian) | 16.5k | An Obsidian plugin that embeds Claude Code, Codex and other agents as an AI collaborator in your vault. | [SAFE](https://agentskillshub.top/skill/YishenTu/claudian/) |
| [logancyang/obsidian-copilot](https://github.com/logancyang/obsidian-copilot) | 8.2k | Run agents in Obsidian - OpenCode, Codex, Claude Code etc. | [SAFE](https://agentskillshub.top/skill/logancyang/obsidian-copilot/) |
| [RAIT-09/obsidian-agent-client](https://github.com/RAIT-09/obsidian-agent-client) | 2.5k | Bring AI agents into Obsidian via Agent Client Protocol (ACP), such as Claude Code, Codex and Gemini CLI. | [SAFE](https://agentskillshub.top/skill/RAIT-09/obsidian-agent-client/) |
| [nhaouari/obsidian-textgenerator-plugin](https://github.com/nhaouari/obsidian-textgenerator-plugin) | 2.0k | Text Generator is a versatile plugin for Obsidian that allows you to generate text content using various AI providers, including OpenAI, Anthropic, G… | [SAFE](https://agentskillshub.top/skill/nhaouari/obsidian-textgenerator-plugin/) |
| [Lapis0x0/obsidian-yolo](https://github.com/Lapis0x0/obsidian-yolo) | 1.4k | Agent-native AI assistant — chat, write, whiteboard, learning, all in one. | [SAFE](https://agentskillshub.top/skill/Lapis0x0/obsidian-yolo/) |
| [s2b-dev/smart-second-brain](https://github.com/s2b-dev/smart-second-brain) | 1.4k | A free, open-source Obsidian plugin that makes your vault smarter: better search, an interactive knowledge graph, and an AI assistant that knows your… | [SAFE](https://agentskillshub.top/skill/s2b-dev/smart-second-brain/) |
| [green-dalii/obsidian-llm-wiki](https://github.com/green-dalii/obsidian-llm-wiki) | 938 | Karpathy's LLM Wiki implementation plugin for Obsidian - turns notes and PDFs into a linked, LLM-powered knowledge base with entity pages, concept pa… | [SAFE](https://agentskillshub.top/skill/green-dalii/obsidian-llm-wiki/) |
| [infiolab/infio-copilot](https://github.com/infiolab/infio-copilot) | 655 | A Cursor-inspired AI assistant for Obsidian that offers smart autocomplete and interactive chat with your selected notes | [SAFE](https://agentskillshub.top/skill/infiolab/infio-copilot/) |
| [freestylefly/wesight-obsidian](https://github.com/freestylefly/wesight-obsidian) | 489 | WeSight Obsidian plugin for local agent runtimes. | [SAFE](https://agentskillshub.top/skill/freestylefly/wesight-obsidian/) |
| [hkcanan/katmer-code](https://github.com/hkcanan/katmer-code) | 482 | Multi-provider AI sidebar for Obsidian — Claude, Gemini, Codex, Antigravity. Per-tab routing, same-tab consult, inline diff, CLAUDE.md auto-mirror, a… | [SAFE](https://agentskillshub.top/skill/hkcanan/katmer-code/) |
| [qgrail/obsidian-ai-assistant](https://github.com/qgrail/obsidian-ai-assistant) | 373 | AI Assistant Plugin for Obsidian | [SAFE](https://agentskillshub.top/skill/qgrail/obsidian-ai-assistant/) |
| [TarsLab/obsidian-tars](https://github.com/TarsLab/obsidian-tars) | 338 | Obsidian tars plugin that supports text generation based on tag suggestions, using services like DeepSeek, Claude, OpenAI, OpenRouter, SiliconFlow, G… | [SAFE](https://agentskillshub.top/skill/TarsLab/obsidian-tars/) |
| [pssah4/vault-operator](https://github.com/pssah4/vault-operator) | 270 | Real AI agent for your vault. Coworker, Copilot & thinking partner, that maintains your memory & knowledge, adapts to your workflows, uses plugins, s… | [SAFE](https://agentskillshub.top/skill/pssah4/vault-operator/) |
| [clairefro/obsidian-chat-cbt-plugin](https://github.com/clairefro/obsidian-chat-cbt-plugin) | 244 | AI-powered journaling plugin for your Obsidian notes, inspired by cognitive behavioral therapy | [SAFE](https://agentskillshub.top/skill/clairefro/obsidian-chat-cbt-plugin/) |
| [vasilecampeanu/obsidian-weaver](https://github.com/vasilecampeanu/obsidian-weaver) | 222 | Weaver is an Obsidian plugin that integrates a ChatGPT-like interface into your note-taking workflow. This plugin makes it easy to access AI-generate… | [SAFE](https://agentskillshub.top/skill/vasilecampeanu/obsidian-weaver/) |
| [Roasbeef/obsidian-claude-code](https://github.com/Roasbeef/obsidian-claude-code) | 217 | A native Obsidian plugin that embeds Claude as an AI assistant directly within your vault. | [SAFE](https://agentskillshub.top/skill/Roasbeef/obsidian-claude-code/) |
| [SystemSculpt/obsidian-systemsculpt-ai](https://github.com/SystemSculpt/obsidian-systemsculpt-ai) | 197 | Chat with your Obsidian vault using your own Claude Code or Codex on desktop, or hosted AI. Edit notes with approval modes, transcribe audio and find… | [SAFE](https://agentskillshub.top/skill/SystemSculpt/obsidian-systemsculpt-ai/) |
| [lucagrippa/obsidian-ai-tagger](https://github.com/lucagrippa/obsidian-ai-tagger) | 156 | Simplify tagging in Obsidian. Instantly analyze and tag your document with one click for efficient note organization. | [SAFE](https://agentskillshub.top/skill/lucagrippa/obsidian-ai-tagger/) |
| [edonyzpc/personal-assistant](https://github.com/edonyzpc/personal-assistant) | 150 | A plugin that harnesses AI agents and streamlining techniques to help you automatically manage Obsidian. | [SAFE](https://agentskillshub.top/skill/edonyzpc/personal-assistant/) |
| [rpggio/obsidian-chat-stream](https://github.com/rpggio/obsidian-chat-stream) | 146 | Obsidian canvas plugin for using AI completion with threads of canvas nodes | [SAFE](https://agentskillshub.top/skill/rpggio/obsidian-chat-stream/) |
| [takeshy/obsidian-gemini-helper](https://github.com/takeshy/obsidian-gemini-helper) | 123 | AI chat, workflow automation, semantic search (RAG), LLM Wiki (OKF), and ontology-based rule checking with Google Gemini. Desktop and mobile. | [SAFE](https://agentskillshub.top/skill/takeshy/obsidian-gemini-helper/) |
| [mcncarl/ailu](https://github.com/mcncarl/ailu) | 121 | Local Agent chat and content publishing studio for Obsidian. | [SAFE](https://agentskillshub.top/skill/mcncarl/ailu/) |
| [Agents365-ai/obsidian-ai-tagger-universe](https://github.com/Agents365-ai/obsidian-ai-tagger-universe) | 112 | An intelligent Obsidian plugin that leverages AI to automatically analyze note content and suggest relevant tags, supporting both local and cloud-bas… | [SAFE](https://agentskillshub.top/skill/Agents365-ai/obsidian-ai-tagger-universe/) |
| [takeshy/obsidian-local-llm-hub](https://github.com/takeshy/obsidian-local-llm-hub) | 104 | All-in-one local AI hub for Obsidian — LLM chat with vault tools, MCP servers, RAG, workflow automation, encryption, and edit history. Fully private,… | [SAFE](https://agentskillshub.top/skill/takeshy/obsidian-local-llm-hub/) |
| [Pardesco/hypernovum](https://github.com/Pardesco/hypernovum) | 103 | Agent Ops for your second brain - a 3D IDE for Obsidian built on Three.js. Visualize your vault as a code city, dispatch AI coding agents (Claude Cod… | [SAFE](https://agentskillshub.top/skill/Pardesco/hypernovum/) |
| [istib/obsidian-paperclip](https://github.com/istib/obsidian-paperclip) | 98 | Browse, comment on, and assign Paperclip issues to agents — without leaving Obsidian. | [SAFE](https://agentskillshub.top/skill/istib/obsidian-paperclip/) |
| [manimohans/obsidian-local-llm-helper](https://github.com/manimohans/obsidian-local-llm-helper) | 95 | An Obsidian plugin to process text, chat with AI, and semantically search your notes — works with any OpenAI-compatible LLM server (Ollama, LM Studio… | [SAFE](https://agentskillshub.top/skill/manimohans/obsidian-local-llm-helper/) |
| [deivid11/obsidian-claude-code-plugin](https://github.com/deivid11/obsidian-claude-code-plugin) | 88 | Interactive Claude Code integration for Obsidian | [SAFE](https://agentskillshub.top/skill/deivid11/obsidian-claude-code-plugin/) |
| [googlicius/obsidian-steward](https://github.com/googlicius/obsidian-steward) | 86 | A vault-specific agent equipped with agentic capacity, fast search, flexible commands, vault management, and terminals to "jump" into other CLI agent… | [SAFE](https://agentskillshub.top/skill/googlicius/obsidian-steward/) |
| [cybaea/obsidian-vault-intelligence](https://github.com/cybaea/obsidian-vault-intelligence) | 83 | Obsidian vault intelligence | [SAFE](https://agentskillshub.top/skill/cybaea/obsidian-vault-intelligence/) |
| [jiang198012/workbuddian](https://github.com/jiang198012/workbuddian) | 83 | Obsidian 插件:把本地 CodeBuddy CLI 或 Hermes agent 变成 vault 内 AI 聊天——流式回复、@引用、双后端切换。Obsidian plugin turning local CodeBuddy CLI or Hermes agent into an in-… | [SAFE](https://agentskillshub.top/skill/jiang198012/workbuddian/) |
| [0xneobyte/VaultAI](https://github.com/0xneobyte/VaultAI) | 72 | An AI chatbot plugin for Obsidian using the Gemini API for note summarization, content generation, and more. Enhance your workflow with AI assistance… | [SAFE](https://agentskillshub.top/skill/0xneobyte/VaultAI/) |
| [TheManuelML/obsidian-agent](https://github.com/TheManuelML/obsidian-agent) | 72 | Empower your Obsidian vault with an AI agent from the provider of your choice. | [SAFE](https://agentskillshub.top/skill/TheManuelML/obsidian-agent/) |
| [Sparky4567/obsidian_ai_plugin](https://github.com/Sparky4567/obsidian_ai_plugin) | 68 | Lets to use local llms in your Obsidian Vaults, extend your stories or create entirely new texts based on your previous input | [SAFE](https://agentskillshub.top/skill/Sparky4567/obsidian_ai_plugin/) |
| [bayradion/rabbitmap](https://github.com/bayradion/rabbitmap) | 63 | An infinite canvas plugin for Obsidian with AI chat nodes. Create visual workspaces where you can have multiple LLM conversations alongside your note… | [SAFE](https://agentskillshub.top/skill/bayradion/rabbitmap/) |
| [Xia-Ataraxia/obsidian-metadata-auto-classifier](https://github.com/Xia-Ataraxia/obsidian-metadata-auto-classifier) | 59 | Obsidian plugin that uses AI providers to generate tags and frontmatter metadata for your notes. | [SAFE](https://agentskillshub.top/skill/Xia-Ataraxia/obsidian-metadata-auto-classifier/) |
| [KeloYuan/Niki-AI](https://github.com/KeloYuan/Niki-AI) | 56 | 🧠 Obsidian plugin that embeds Claude Code as an AI writing companion — smart context, undo, diff preview, multi-thread chat. | [SAFE](https://agentskillshub.top/skill/KeloYuan/Niki-AI/) |
| [Momoyu404/geminese](https://github.com/Momoyu404/geminese) | 55 | geminese is an Obsidian plugin that embeds Gemini CLI as an AI collaborator in your vault. Your vault becomes Gemini's working directory, giving it f… | [CAUTION](https://agentskillshub.top/skill/Momoyu404/geminese/) |
| [vieiraae/obsidian-sidekick](https://github.com/vieiraae/obsidian-sidekick) | 55 | Meet your AI sidekick — a second brain that brings agents, tools, skills, autocompletion, and smart workflows directly into your notes | [SAFE](https://agentskillshub.top/skill/vieiraae/obsidian-sidekick/) |

<a id="type-second_brain"></a>
## 🧠 Second brain workflows

[Open this type on the live page, sorted by stars →](https://agentskillshub.top/best/obsidian-second-brain/#type-second_brain)

| Repo | Stars | What it does | Security |
|---|---:|---|---|
| [breferrari/obsidian-mind](https://github.com/breferrari/obsidian-mind) | 5.6k | A self-organizing Obsidian vault that gives AI coding agents persistent memory. | [SAFE](https://agentskillshub.top/skill/breferrari/obsidian-mind/) |
| [agenticnotetaking/arscontexta](https://github.com/agenticnotetaking/arscontexta) | 3.5k | Claude Code plugin that generates individualized knowledge systems from conversation. You describe how you think and work, have a conversation and ge… | [SAFE](https://agentskillshub.top/skill/agenticnotetaking/arscontexta/) |
| [ballred/obsidian-claude-pkm](https://github.com/ballred/obsidian-claude-pkm) | 1.9k | A complete starter kit for an Obsidian + Claude Code personal knowledge management system. | [SAFE](https://agentskillshub.top/skill/ballred/obsidian-claude-pkm/) |
| [undefined-ui/second-brain-os](https://github.com/undefined-ui/second-brain-os) | 1.7k | Guides and resources for AI engineers: an agents course, five handbooks, a hands-on second-brain project and a vetted reading list. | [SAFE](https://agentskillshub.top/skill/undefined-ui/second-brain-os/) |
| [alchaincyf/obsidian-ai-orange-book](https://github.com/alchaincyf/obsidian-ai-orange-book) | 1.5k | Obsidian + Claude Code: Rebuild Your Second Brain with AI · 橙皮书系列 · 用AI重建你的第二大脑 | [SAFE](https://agentskillshub.top/skill/alchaincyf/obsidian-ai-orange-book/) |
| [jaredrhod/ai-memory-vault](https://github.com/jaredrhod/ai-memory-vault) | 777 | Give your AI a real, persistent memory. The open-source system plus templates that turn an Obsidian vault into your AI's working memory. No vector da… | [SAFE](https://agentskillshub.top/skill/jaredrhod/ai-memory-vault/) |
| [shannhk/llm-wikid](https://github.com/shannhk/llm-wikid) | 439 | Karpathy-style LLM knowledge base for Obsidian. Clone, run Claude Code, start building your second brain. | [SAFE](https://agentskillshub.top/skill/shannhk/llm-wikid/) |
| [lpaiu-cs/osk-system](https://github.com/lpaiu-cs/osk-system) | 169 | Source-grounded MCP memory for AI agents. Local Markdown files compatible with Obsidian and Git. | [SAFE](https://agentskillshub.top/skill/lpaiu-cs/osk-system/) |
| [Abilityai/cornelius](https://github.com/Abilityai/cornelius) | 125 | AI-powered second brain template for Claude Code + Obsidian | [SAFE](https://agentskillshub.top/skill/Abilityai/cornelius/) |
| [brianpetro/obsidian-smart-templates](https://github.com/brianpetro/obsidian-smart-templates) | 119 | Smart Templates is an AI powered templates for generating structured content in Obsidian. Works with Local Models, Anthropic Claude, Gemini, OpenAI a… | [SAFE](https://agentskillshub.top/skill/brianpetro/obsidian-smart-templates/) |
| [johnfkoo951/cmds-llm-wiki](https://github.com/johnfkoo951/cmds-llm-wiki) | 112 | LLM Wiki template — Karpathy 3-layer pattern + Gold In Gold Out purpose gate + dual Claude Code·Codex harness (11 commands, 2 hooks, 18 web clipper t… | [SAFE](https://agentskillshub.top/skill/johnfkoo951/cmds-llm-wiki/) |
| [jameesy/foundry-vault](https://github.com/jameesy/foundry-vault) | 101 | An agentic Obsidian vault: you curate, the agent compiles. | [SAFE](https://agentskillshub.top/skill/jameesy/foundry-vault/) |
| [bbuch82/agentic-second-brain-guide](https://github.com/bbuch82/agentic-second-brain-guide) | 89 | A guide to setup a Second Brain with MD files, Obsidian, and OpenClaw. Or: How to become a super human. | [CAUTION](https://agentskillshub.top/skill/bbuch82/agentic-second-brain-guide/) |
| [beiyuii/personal-api-skill](https://github.com/beiyuii/personal-api-skill) | 85 | Turn your Obsidian vault into a personal identity layer — any AI agent knows who you are in 30 seconds. | [SAFE](https://agentskillshub.top/skill/beiyuii/personal-api-skill/) |
| [louisfb01/obsidian-agent-vault-template](https://github.com/louisfb01/obsidian-agent-vault-template) | 85 | A ready-to-use Obsidian vault for running an AI agent (Claude, Codex, etc.) as a personal OS: skills, grounding notes, and a self-improving feedback… | [SAFE](https://agentskillshub.top/skill/louisfb01/obsidian-agent-vault-template/) |
| [chaenmasahiro0425/exbrain](https://github.com/chaenmasahiro0425/exbrain) | 66 | Exbrain 2.0 — 自律成長する外付けAI脳。Claude Code × Obsidian × 4層アーキテクチャ(raw/wiki/digest/identity) + 夜間compile + 週次lint | [SAFE](https://agentskillshub.top/skill/chaenmasahiro0425/exbrain/) |
| [ashish141199/obsidian-claude-code](https://github.com/ashish141199/obsidian-claude-code) | 54 | Obsidian workflow template for Claude Code - slash commands and structure for knowledge management | [SAFE](https://agentskillshub.top/skill/ashish141199/obsidian-claude-code/) |
| [sean-esk/second-brain-gtd](https://github.com/sean-esk/second-brain-gtd) | 54 | Second brain using obsidian, and claude code with skills for your assistant | [SAFE](https://agentskillshub.top/skill/sean-esk/second-brain-gtd/) |
| [ignromanov/llm-obsidian-wiki](https://github.com/ignromanov/llm-obsidian-wiki) | 18 | Claude Code plugin for building persistent, compounding knowledge bases in Obsidian. Inspired by Karpathy's LLM Wiki pattern. | [SAFE](https://agentskillshub.top/skill/ignromanov/llm-obsidian-wiki/) |
| [mistrysiddh/hermes-brain-template](https://github.com/mistrysiddh/hermes-brain-template) | 12 | Hermes Second Brain 🧠. Obsidian second-brain vault template for a Hermes AI agent — session archive + memory review pipeline, Kanban boards, template… | [SAFE](https://agentskillshub.top/skill/mistrysiddh/hermes-brain-template/) |

<a id="type-sync"></a>
## 🔄 Import, publish & sync

[Open this type on the live page, sorted by stars →](https://agentskillshub.top/best/obsidian-second-brain/#type-sync)

| Repo | Stars | What it does | Security |
|---|---:|---|---|
| [codexu/note-gen](https://github.com/codexu/note-gen) | 13.2k | Capture first. Organize later. A local-first Markdown app that turns scattered records into clear notes with AI. | [SAFE](https://agentskillshub.top/skill/codexu/note-gen/) |
| [Railly/agentfiles](https://github.com/Railly/agentfiles) | 872 | Browse, create, and edit AI agent files across Claude Code, Cursor, Codex, and 12 coding tools — from Obsidian. | [SAFE](https://agentskillshub.top/skill/Railly/agentfiles/) |
| [ArtemXTech/personal-os-skills](https://github.com/ArtemXTech/personal-os-skills) | 554 | Claude Code skills for Obsidian | [SAFE](https://agentskillshub.top/skill/ArtemXTech/personal-os-skills/) |
| [smixs/agent-second-brain](https://github.com/smixs/agent-second-brain) | 548 | An always-on second brain you talk to. Voice notes in Telegram → typed, linked knowledge in your Obsidian vault. Runs 24/7 on the Claude subscription… | [SAFE](https://agentskillshub.top/skill/smixs/agent-second-brain/) |
| [nemocake/claude-obsidian-assistant](https://github.com/nemocake/claude-obsidian-assistant) | 476 |  | [SAFE](https://agentskillshub.top/skill/nemocake/claude-obsidian-assistant/) |
| [chenxiachan/xhs-claude-skills](https://github.com/chenxiachan/xhs-claude-skills) | 445 | Claude Code slash commands for extracting Xiaohongshu posts into Obsidian notes | [SAFE](https://agentskillshub.top/skill/chenxiachan/xhs-claude-skills/) |
| [treylom/knowledge-manager](https://github.com/treylom/knowledge-manager) | 308 | 읽은 글·영상·PDF·한글 문서를 Obsidian 노트로 정리하고 출처와 함께 되찾아 주는 Claude Code 플러그인 \| Turn articles, videos, PDFs, and HWP files into linked Obsidian notes | [SAFE](https://agentskillshub.top/skill/treylom/knowledge-manager/) |
| [dannymcc/Granola-to-Obsidian](https://github.com/dannymcc/Granola-to-Obsidian) | 227 | An Obsidian plugin to automatically sync notes from Granola AI | [SAFE](https://agentskillshub.top/skill/dannymcc/Granola-to-Obsidian/) |
| [SIXIANGGUO/cc-note-ops](https://github.com/SIXIANGGUO/cc-note-ops) | 209 | Obsidian note operations panel powered by Claude Code | [SAFE](https://agentskillshub.top/skill/SIXIANGGUO/cc-note-ops/) |
| [h1papc11/healthcare-ai-agent-vault](https://github.com/h1papc11/healthcare-ai-agent-vault) | 141 | ai agent healthcare vault for family that combines Obsidian templates, AI prompt workflows, and a TypeScript preprocessing pipeline for Apple Health… | [SAFE](https://agentskillshub.top/skill/h1papc11/healthcare-ai-agent-vault/) |
| [iurykrieger/claude-bedrock](https://github.com/iurykrieger/claude-bedrock) | 115 | Second Brain automation for Obsidian vaults — entity management, ingestion, compression, and sync via Claude Code skills | [SAFE](https://agentskillshub.top/skill/iurykrieger/claude-bedrock/) |
| [ekadetov/llm-wiki](https://github.com/ekadetov/llm-wiki) | 113 | LLM Wiki — Claude Code plugin for persistent, compounding knowledge bases in Obsidian | [SAFE](https://agentskillshub.top/skill/ekadetov/llm-wiki/) |
| [crimeacs/claude-note](https://github.com/crimeacs/claude-note) | 96 | Local-first Markdown memory & pre-action recall for Claude Code, Codex, Antigravity & OpenCode. Obsidian + QMD hybrid search. 95.2% LongMemEval-S (So… | [SAFE](https://agentskillshub.top/skill/crimeacs/claude-note/) |
| [capitalparser/notebooklm-wiki-pipeline](https://github.com/capitalparser/notebooklm-wiki-pipeline) | 95 | Turn Google Drive PDFs into Obsidian wiki notes via NotebookLM MCP without loading full PDFs into Claude context | [SAFE](https://agentskillshub.top/skill/capitalparser/notebooklm-wiki-pipeline/) |
| [trapoom555/claude-paperloom](https://github.com/trapoom555/claude-paperloom) | 95 | Claude Code Plugin for Self-maintaining research knowledge graph for Claude Code + Obsidian | [SAFE](https://agentskillshub.top/skill/trapoom555/claude-paperloom/) |
| [zzybrim/douyin-obsidian](https://github.com/zzybrim/douyin-obsidian) | 92 | 抖音内容提取与归档工具（视频 + 图文），专为 Obsidian 知识库设计。 | [CAUTION](https://agentskillshub.top/skill/zzybrim/douyin-obsidian/) |
| [MarioPadilla/claude-vault](https://github.com/MarioPadilla/claude-vault) | 91 | Claude Vault is a command-line tool that syncs your Claude AI conversations & Claude Code into beautifully formatted Markdown files that integrate se… | [SAFE](https://agentskillshub.top/skill/MarioPadilla/claude-vault/) |
| [letta-ai/letta-obsidian](https://github.com/letta-ai/letta-obsidian) | 85 | A powerful Obsidian plugin that integrates with Letta to provide a stateful AI agent that knows your vault contents and remembers your conversations | [SAFE](https://agentskillshub.top/skill/letta-ai/letta-obsidian/) |
| [ksanderer/claude-vault](https://github.com/ksanderer/claude-vault) | 73 | Claude Code + Obsidian = ♥️ | [SAFE](https://agentskillshub.top/skill/ksanderer/claude-vault/) |
| [GuppyTheCat/obsidian-clipper-template-creator](https://github.com/GuppyTheCat/obsidian-clipper-template-creator) | 72 | Agent Skill that enables AI agents (Claude Code, Cursor, Gemini CLI, etc.) to help you create importable JSON templates for the Obsidian Web Clipper. | [SAFE](https://agentskillshub.top/skill/GuppyTheCat/obsidian-clipper-template-creator/) |
| [howdeploy/ObsidianDataWeave](https://github.com/howdeploy/ObsidianDataWeave) | 63 | A toolkit of Claude skills and user guides that turns NotebookLM notes into an Obsidian MOC + Zettelkasten knowledge system. | [SAFE](https://agentskillshub.top/skill/howdeploy/ObsidianDataWeave/) |
| [duolahypercho/codex-knowledge-llm](https://github.com/duolahypercho/codex-knowledge-llm) | 29 | Codex plugin and Obsidian vault kit for turning anything into a knowledge system. | [SAFE](https://agentskillshub.top/skill/duolahypercho/codex-knowledge-llm/) |
| [eliColussi/obsidian-ai-vault-kit](https://github.com/eliColussi/obsidian-ai-vault-kit) | 9 | Turn any folder into a self-documenting Obsidian vault. Claude Code hooks auto-capture every prompt, every answer, and every file edit into your Dail… | [SAFE](https://agentskillshub.top/skill/eliColussi/obsidian-ai-vault-kit/) |
| [a-funk/image2obsidian](https://github.com/a-funk/image2obsidian) | 7 | AirDropped iPhone photos into your Obsidian vault — OCR, classify, route via Claude vision. CLI + Claude Code skill. | [SAFE](https://agentskillshub.top/skill/a-funk/image2obsidian/) |
| [qisehong/wechat-to-obsidian-skill](https://github.com/qisehong/wechat-to-obsidian-skill) | 7 | Save WeChat articles to Obsidian vault -- portable Agent Skills compatible skill | [SAFE](https://agentskillshub.top/skill/qisehong/wechat-to-obsidian-skill/) |
| [lemoncloud-io/doki](https://github.com/lemoncloud-io/doki) | 6 | AI second brain vault for Obsidian — an agent compiles web clippings into a cited Markdown wiki. Claude Code + Git, model-neutral. 옵시디언 기반 AI 지식관리(PK… | [SAFE](https://agentskillshub.top/skill/lemoncloud-io/doki/) |

**Security** is the grade of the repo's README and install steps on AgentSkillsHub. *pending* means the catalog has not graded it yet.

Preview images are reduced copies of pictures from each project's own README, included only for projects under a permissive license. Sources and licenses: [assets/previews/NOTICE.md](assets/previews/NOTICE.md). Open an issue to have one removed.

## Related collections

- [zhuyansen/awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills), [zhuyansen/awesome-codex-ppt-skills](https://github.com/zhuyansen/awesome-codex-ppt-skills) — lists built the same way.

## Add a repo

Open an issue with the GitHub URL. It goes through the same review as every entry; the rules above decide, stars do not.

---

Machine-readable copy: [`data/skills.json`](data/skills.json). Generated 2027-01-01.
