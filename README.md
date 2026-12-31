<h1 align="center">🔁 Awesome Agent Loop Papers</h1>

<p align="center">
<b>629 papers and 100 open-source artifacts on the agent loop</b>: the reading list for<br>
how LLM agents are controlled, trained, skilled, harnessed, evaluated, and broken.
</p>

<p align="center">
<img src="https://img.shields.io/badge/papers-629-0F4C5C?style=flat-square&labelColor=2b2b2b" alt="papers indexed">
<img src="https://img.shields.io/badge/artifacts-100-0F4C5C?style=flat-square&labelColor=2b2b2b" alt="open-source artifacts catalogued">
<a href="https://ssrn.com/abstract=7186738"><img src="https://img.shields.io/badge/DOI-10.2139%2Fssrn.7186738-0F4C5C?style=flat-square&labelColor=2b2b2b" alt="DOI: 10.2139/ssrn.7186738"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/License-CC--BY--4.0-0F4C5C?style=flat-square&labelColor=2b2b2b" alt="License: CC BY 4.0"></a>
<a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-welcome-0F4C5C?style=flat-square&labelColor=2b2b2b" alt="PRs welcome"></a>
</p>

<p align="center">
<a href="https://github.com/js-lee-AI/awesome-agent-loop-papers/stargazers"><img src="https://img.shields.io/github/stars/js-lee-AI/awesome-agent-loop-papers?style=flat-square&labelColor=2b2b2b&color=0F4C5C" alt="GitHub stars"></a>
<a href="https://github.com/js-lee-AI/awesome-agent-loop-papers/network/members"><img src="https://img.shields.io/github/forks/js-lee-AI/awesome-agent-loop-papers?style=flat-square&labelColor=2b2b2b&color=0F4C5C" alt="GitHub forks"></a>
</p>

<p align="center">
📚 <b>Companion series</b>: this is the deep dive into the <i>loop</i>. For the field-wide map of LLM agents, see <b><a href="https://github.com/js-lee-AI/awesome-llm-agent-papers">Awesome LLM Agent Papers</a></b>.
</p>

<p align="center"><sub><i> agent loop · agent harness · agent skills · ReAct · control strategies · agentic RL · termination · verification · context management · skill libraries · MCP · agent evaluation · agent safety</i></sub></p>

Curated, section-organized reading list and artifact catalog for the survey
**_The Agent Loop: A Survey of Control Strategies, Skills, and Harnesses for LLM Agents_**
(Jungseob Lee, Korea University; Chanjun Park, Soongsil University).

📄 **Read the paper**: [on SSRN](https://ssrn.com/abstract=7186738) (DOI `10.2139/ssrn.7186738`), or the same 59-page PDF [in this repository](paper/the-agent-loop-survey.pdf).

> The survey treats the **agent loop**, not the model in isolation, as the unit of analysis: the loop *paradigms* that shape reasoning/action/search, the *trained* loops that absorb control into weights, the *mechanics* (termination, verification, context, recovery) that govern any loop, the *skills* that externalize competence into portable procedure, the *harnesses* that instantiate it, and the *evaluation* and *safety* problems it creates. This repo mirrors that structure.

Currently indexing **629 papers** (385 cited in the survey text plus 244 additional curated papers) across the survey's sections, plus **100 real-world open-source artifacts** (frameworks, coding harnesses, memory, context, sandbox, ingestion, tool-server and observability infrastructure, skill libraries and registries, and training and evaluation tools). The survey itself is a fixed record; this list keeps moving after it, and is maintained independently.

<a id="contents"></a>
## Contents

- [Introduction](#introduction) (30)
- [Background and Definitions](#background-and-definitions) (20)
- [Loop Paradigms](#loop-paradigms) (36)
- [Loop Mechanics](#loop-mechanics) (96)
- [Trained Loops](#trained-loops) (100)
- [Skills](#skills) (82)
- [Harnesses and Orchestration](#harnesses-and-orchestration) (101)
- [Evaluation](#evaluation) (68)
- [Safety of the Loop](#safety-of-the-loop) (90)
- [Open Challenges and Future Directions](#open-challenges-and-future-directions) (6)
- [Real-world artifacts](#real-world-artifacts)
- [Contributing](#contributing)
- [Contributors](#contributors)
- [Cite this survey](#cite-this-survey)
- [Updates](#updates)

Sections are collapsed by default. Click **Show N papers** to expand.

## Real-world artifacts

Widely-used open-source artifacts that define current practice. Star counts and repository names checked 2026-10-14. Many of the highest-starred (OpenCode, Claude Code, AutoGPT, Anthropic Skills, superpowers) have **no accompanying paper**, so the survey and this table are intended as their citable reference.

### Frameworks and coding harnesses

| Artifact | Category | Stars | Role |
|---|---|---:|---|
| [openclaw](https://github.com/openclaw/openclaw) | Framework | 392k | Self-hosted personal assistant reached through 20+ chat apps, with models and agent harnesses as swappable plugins |
| [ECC](https://github.com/affaan-m/ECC) | Harness layer | 279k | Skills, memory and security wrapped around an existing coding agent |
| [hermes-agent](https://github.com/NousResearch/hermes-agent) | Framework | 254k | Long-running personal agent that accumulates state across sessions |
| [deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) | Agent harness | 249k | DeepSeek's own agent harness, in which every component is a plugin (developer preview) |
| [opencode](https://github.com/anomalyco/opencode) | Coding harness | 213k | Provider-agnostic terminal agent with plan and build modes |
| [n8n](https://github.com/n8n-io/n8n) | Platform | 207k | Visual workflow automation with agent steps inside the graph |
| [AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | Framework | 188k | Origin of the autonomous goal-driven agent loop |
| [dify](https://github.com/langgenius/dify) | Platform | 158k | Visual builder and runtime for agentic workflows |
| [langflow](https://github.com/langflow-ai/langflow) | Platform | 156k | Visual builder and deployment path for agents and workflows |
| [claude-code](https://github.com/anthropics/claude-code) | Coding harness | 151k | Reference single-threaded agentic coding loop |
| [langchain](https://github.com/langchain-ai/langchain) | Framework | 148k | The chain-and-agent library most of the ecosystem grew out of |
| [codex](https://github.com/openai/codex) | Coding harness | 129k | Terminal coding agent (OpenAI) |
| [browser-use](https://github.com/browser-use/browser-use) | Framework | 118k | Turns live web pages into an agent action space |
| [pi](https://github.com/earendil-works/pi) | Framework | 115k | Agent toolkit bundling a unified LLM API, the loop, a TUI and a coding CLI |
| [TradingAgents](https://github.com/TauricResearch/TradingAgents) | Domain framework | 111k | Multi-agent financial trading, the most adopted domain instance |
| [gemini-cli](https://github.com/google-gemini/gemini-cli) | Coding harness | 107k | Terminal coding agent (Google) |
| [paperclip](https://github.com/paperclipai/paperclip) | Platform | 102k | Runs a team of agents as a company, with an org chart, goals, budgets and cost tracking |
| [orca](https://github.com/stablyai/orca) | Meta-harness | 92k | Runs Codex, Claude Code, OpenCode or Pi side by side, each agent in its own git worktree |
| [OpenHands](https://github.com/OpenHands/OpenHands) | Coding harness | 91k | Control center and agent-computer interface for coding |
| [deer-flow](https://github.com/bytedance/deer-flow) | Coding harness | 84k | Long-horizon harness spanning research, code and produced artifacts |
| [ruflo](https://github.com/ruvnet/ruflo) | Meta-harness | 75k | Coordinates swarms of agents across other harnesses |
| [MetaGPT](https://github.com/FoundationAgents/MetaGPT) | Framework | 71k | Multi-agent software company with SOP-structured roles |
| [cline](https://github.com/cline/cline) | Coding harness | 70k | Autonomous coding agent embedded in the editor |
| [oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | Coding harness | 70k | Coding harness aimed at large codebases under tight token budgets |
| [openinterpreter](https://github.com/openinterpreter/openinterpreter) | Coding harness | 69k | Coding agent targeting open models |
| [autogen](https://github.com/microsoft/autogen) | Framework | 61k | Multi-agent conversation and group-chat orchestration |
| [crewAI](https://github.com/crewAIInc/crewAI) | Framework | 60k | Role-playing agents composed into collaborative crews |
| [goose](https://github.com/aaif-goose/goose) | Coding harness | 55k | Extensible on-machine agent, MCP-native |
| [aider](https://github.com/Aider-AI/aider) | Coding harness | 50k | Terminal pair-programmer editing across a git repo |
| [nanobot](https://github.com/HKUDS/nanobot) | Framework | 49k | Ultra-lightweight self-hosted personal agent in Python, reachable from chat apps |
| [langgraph](https://github.com/langchain-ai/langgraph) | Framework | 43k | Graph-based stateful orchestration of long-running agents |
| [agno](https://github.com/agno-agi/agno) | Framework | 43k | Framework and runtime for standing up an agent platform you own end to end |
| [dspy](https://github.com/stanfordnlp/dspy) | Framework | 39k | Programming (not prompting) LLMs as compositional modules |
| [continue](https://github.com/continuedev/continue) | Coding harness | 36k | Open IDE assistant and custom coding agents |
| [openai-agents-python](https://github.com/openai/openai-agents-python) | SDK / harness | 30k | OpenAI's own agents SDK: handoffs, guardrails, sessions and tracing around the loop |
| [smolagents](https://github.com/huggingface/smolagents) | Framework | 30k | Code-action agents with sandboxed Python execution |
| [qwen-code](https://github.com/QwenLM/qwen-code) | Coding harness | 28k | Terminal coding agent (Qwen) with sub-agents, agent teams, auto-memory and auto-skills |
| [symphony](https://github.com/openai/symphony) | Orchestration | 28k | Turns tickets on a project board into isolated, autonomous implementation runs (OpenAI, engineering preview) |
| [grok-build](https://github.com/xai-org/grok-build) | Coding harness | 27k | Terminal coding agent (SpaceXAI), also run headless or inside editors over ACP |
| [12-factor-agents](https://github.com/humanlayer/12-factor-agents) | Engineering canon | 27k | Twelve principles for production-grade agent applications |
| [SWE-agent](https://github.com/SWE-agent/SWE-agent) | Coding harness | 21k | Agent-computer interface resolving GitHub issues |
| [harness-sdk](https://github.com/strands-agents/harness-sdk) | SDK / harness | 8.8k | Strands Agents in Python and TypeScript, for teams that would otherwise write their own agent loop |
| [claude-agent-sdk-python](https://github.com/anthropics/claude-agent-sdk-python) | SDK / harness | 8.3k | Build agents on the Claude Code harness (tools, hooks, MCP) |

### Memory, context, and execution infrastructure

The parts of a loop that are neither the model nor the harness: what the agent remembers, what reaches its context, and where its code runs.

| Artifact | Category | Stars | Role |
|---|---|---:|---|
| [firecrawl](https://github.com/firecrawl/firecrawl) | Retrieval | 191k | Web search and scrape API shaped for agent consumption |
| [markitdown](https://github.com/microsoft/markitdown) | Ingestion | 190k | Converts office documents, PDFs and media into the markdown an agent can read |
| [graphify](https://github.com/Graphify-Labs/graphify) | Context | 126k | Codebase, docs and schemas as a deterministic queryable knowledge graph |
| [claude-mem](https://github.com/thedotmack/claude-mem) | Memory | 101k | Persistent context carried across sessions, harness-agnostic |
| [crawl4ai](https://github.com/unclecode/crawl4ai) | Retrieval | 85k | Self-hosted crawler that hands pages back as agent-ready markdown |
| [rtk](https://github.com/rtk-ai/rtk) | Context | 83k | Compresses shell command output before the agent reads it, in a single Rust binary |
| [headroom](https://github.com/headroomlabs-ai/headroom) | Context | 75k | Compresses tool output, logs and RAG chunks before they reach the model |
| [codegraph](https://github.com/colbymchenry/codegraph) | Context | 74k | Pre-indexed code knowledge graph that re-syncs as the code changes |
| [daytona](https://github.com/daytonaio/daytona) | Sandbox | 72k | Elastic isolated infrastructure for running agent-generated code; archived in June 2026, when development moved to a private codebase |
| [mem0](https://github.com/mem0ai/mem0) | Memory | 67k | Universal memory layer for agents |
| [context7](https://github.com/upstash/context7) | Context | 63k | Puts current, version-specific library documentation into the prompt |
| [mempalace](https://github.com/MemPalace/mempalace) | Memory | 60k | Local-first memory that keeps conversations verbatim behind a pluggable storage backend |
| [chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | Tool server | 54k | Lets a coding agent control and inspect a live Chrome through DevTools, over MCP or a CLI |
| [CLI-Anything](https://github.com/HKUDS/CLI-Anything) | Tool layer | 52k | Generates command-line interfaces so agents can drive existing desktop software |
| [hindsight](https://github.com/vectorize-io/hindsight) | Memory | 49k | Memory built for agents that learn from experience rather than only recall past turns |
| [agent-browser](https://github.com/vercel-labs/agent-browser) | Browser tool | 44k | Browser automation CLI written for agents, in native Rust |
| [OpenViking](https://github.com/volcengine/OpenViking) | Context | 40k | Knowledge, memory and skills kept as one virtual filesystem the agent can browse |
| [playwright-mcp](https://github.com/microsoft/playwright-mcp) | Tool server | 38k | Browser control over MCP through accessibility snapshots, with no vision model in the path |
| [langfuse](https://github.com/langfuse/langfuse) | Observability | 36k | Traces, evals and prompt management for agent runs, OpenTelemetry-native |
| [github-mcp-server](https://github.com/github/github-mcp-server) | Tool server | 34k | GitHub's own MCP server: issues, pull requests and code as agent tools |
| [graphiti](https://github.com/getzep/graphiti) | Memory | 32k | Temporal context graphs that record how facts change over time, with provenance |
| [cua](https://github.com/trycua/cua) | Sandbox | 30k | Desktops, VMs, drivers and a benchmark for computer-use agents |
| [fastmcp](https://github.com/PrefectHQ/fastmcp) | Tool server SDK | 28k | The Pythonic way to build MCP servers and clients |
| [E2B](https://github.com/e2b-dev/E2B) | Sandbox | 14k | Cloud sandboxes with an SDK for driving them from inside the loop |

### Skill libraries, registries, and prompt corpora

| Artifact | Category | Stars | Role |
|---|---|---:|---|
| [superpowers](https://github.com/obra/superpowers) | Skill methodology | 299k | Composable skills as an operating methodology for agents |
| [skills](https://github.com/mattpocock/skills) | Skill library | 290k | A working engineer's own skill directory, published as-is |
| [skills](https://github.com/anthropics/skills) | Skill standard | 181k | Reference SKILL.md skills (the skill primitive) |
| [prompts.chat](https://github.com/f/prompts.chat) | Prompt corpus | 173k | The canonical crowd-sourced prompt corpus |
| [ponytail](https://github.com/DietrichGebert/ponytail) | Skill | 163k | Biases the agent toward writing less code |
| [agency-agents](https://github.com/msitarzewski/agency-agents) | Agent library | 160k | A full agency of role-specialized agents |
| [system-prompts-and-models-of-ai-tools](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools) | Loop / prompt corpus | 144k | Extracted production system prompts and tool schemas |
| [awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | List | 142k | Runnable agent, skill and RAG applications |
| [spec-kit](https://github.com/github/spec-kit) | Engineering canon | 141k | Spec-driven development: the agent builds from a written spec rather than from the prompt |
| [ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Skill | 136k | Design-system reasoning for building UI across platforms and frameworks |
| [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | Skill library | 121k | DESIGN.md files distilled from brand design systems, droppable into a harness |
| [caveman](https://github.com/JuliusBrussee/caveman) | Skill | 112k | Has the agent say less and read less to save tokens, with code left exact |
| [agent-skills](https://github.com/addyosmani/agent-skills) | Skill library | 106k | Production engineering skills for coding agents |
| [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) | Registry | 96k | The canonical registry of Model Context Protocol servers |
| [taste-skill](https://github.com/Leonxlnx/taste-skill) | Skill | 96k | Targets the aesthetics of agent output rather than its correctness |
| [servers](https://github.com/modelcontextprotocol/servers) | Registry | 91k | Reference Model Context Protocol server implementations |
| [Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | Engineering canon | 79k | The standing reference for prompt and context engineering |
| [learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | Engineering canon | 79k | A minimal agent harness built from scratch, as a teaching artifact |
| [ai-agents-for-beginners](https://github.com/microsoft/ai-agents-for-beginners) | Engineering canon | 77k | Eighteen-lesson course for building agents |
| [awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | Registry | 77k | Curated registry of Claude Skills and supporting tools |
| [OpenSpec](https://github.com/Fission-AI/OpenSpec) | Engineering canon | 72k | Spec-driven development for coding assistants, aimed at existing codebases as much as new ones |
| [system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | Loop / prompt corpus | 70k | Extracted production system prompts |
| [BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) | Skill methodology | 54k | Agile, multi-role method that takes an idea through briefs, specs and architecture to code |
| [agents](https://github.com/wshobson/agents) | Marketplace | 41k | Cross-harness marketplace of agents and skills |
| [claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | Registry | 38k | Anthropic's curated directory of Claude Code plugins, its own and third-party |
| [skills](https://github.com/vercel-labs/skills) | Skill tooling | 35k | CLI that installs and runs open agent skills in nearly 80 coding agents |
| [awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) | List | 26k | Specialized Claude Code subagents |
| [skills](https://github.com/microsoft/skills) | Skills / registry | 3.1k | Agent Skills, MCP servers, and AGENTS.md packages |

### Training and evaluation

Libraries that train the model inside an agent loop, and the harnesses and benchmarks that score one.

| Artifact | Category | Stars | Role |
|---|---|---:|---|
| [verl](https://github.com/verl-project/verl) | RL training | 24k | RL post-training library for LLMs, the open-source version of HybridFlow |
| [agent-lightning](https://github.com/microsoft/agent-lightning) | Agent training | 19k | Trains the model behind an unchanged agent harness through a proxy, leaving tools and control flow as they are |
| [ART](https://github.com/OpenPipe/ART) | Agent training | 11k | GRPO training for multi-step agents on real tasks |
| [harbor](https://github.com/harbor-framework/harbor) | Evaluation harness | 6.1k | Runs Claude Code, OpenHands, Codex CLI and other agents across thousands of sandboxed environments, and generates RL rollouts |
| [SWE-bench](https://github.com/SWE-bench/SWE-bench) | Benchmark | 6.0k | Real GitHub issues as agent tasks, including the Verified and Multimodal sets |

<sub><a href="#contents">↑ Back to Contents</a></sub>

## Introduction

<details>
<summary><b>Show 30 papers</b></summary>

- [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) — Yao et al. 2022
- [ReWOO: Decoupling Reasoning from Observations for Efficient Augmented Language Models](https://arxiv.org/abs/2305.18323) — Xu et al. 2023
- [Least-to-Most Prompting Enables Complex Reasoning in Large Language Models](https://arxiv.org/abs/2205.10625) — Zhou et al. 2022
- [Describe, Explain, Plan and Select: Interactive Planning with Large Language Models Enables Open-World Multi-Task Agents](https://arxiv.org/abs/2302.01560) — Wang et al. 2023
- [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366) — Shinn et al. 2023
- [Self-Reflection in LLM Agents: Effects on Problem-Solving Performance](https://arxiv.org/abs/2405.06682) — Renze et al. 2024
- [Language Agent Tree Search Unifies Reasoning, Acting, and Planning in Language Models](https://arxiv.org/abs/2310.04406) — Zhou et al. 2024
- [AI Agents That Matter](https://arxiv.org/abs/2407.01502) — Kapoor et al. 2024
- [Holistic Agent Leaderboard: The Missing Infrastructure for AI Agent Evaluation](https://arxiv.org/abs/2510.11977) — Kapoor et al. 2025
- [AgentBoard: An Analytical Evaluation Board of Multi-turn LLM Agents](https://arxiv.org/abs/2401.13178) — Ma et al. 2024
- [Design Patterns for Securing LLM Agents against Prompt Injections](https://arxiv.org/abs/2506.08837) — Beurer-Kellner et al. 2025
- [Search-R1: Training LLMs to Reason and Leverage Search Engines with Reinforcement Learning](https://arxiv.org/abs/2503.09516) — Jin et al. 2025
- [WebGPT: Browser-assisted question-answering with human feedback](https://arxiv.org/abs/2112.09332) — Nakano et al. 2021
- [ReTool: Reinforcement Learning for Strategic Tool Use in LLMs](https://arxiv.org/abs/2504.11536) — Feng et al. 2025
- [UI-TARS: Pioneering Automated GUI Interaction with Native Agents](https://arxiv.org/abs/2501.12326) — Qin et al. 2025
- [UI-TARS-2 Technical Report: Advancing GUI Agent with Multi-Turn Reinforcement Learning](https://arxiv.org/abs/2509.02544) — Wang et al. 2025
- [Introducing computer use, a new Claude 3.5 Sonnet, and Claude 3.5 Haiku](https://www.anthropic.com/news/3-5-models-and-computer-use) — Anthropic 2024
- [DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning](https://arxiv.org/abs/2501.12948) — DeepSeek-AI et al. 2025
- [Kimi K2: Open Agentic Intelligence](https://arxiv.org/abs/2507.20534) — Kimi Team 2025
- [Voyager: An Open-Ended Embodied Agent with Large Language Models](https://arxiv.org/abs/2305.16291) — Wang et al. 2023
- [ExpeL: LLM Agents Are Experiential Learners](https://arxiv.org/abs/2308.10144) — Zhao et al. 2023
- [ReasoningBank: Scaling Agent Self-Evolving with Reasoning Memory](https://arxiv.org/abs/2509.25140) — Ouyang et al. 2025
- [Synapse: Trajectory-as-Exemplar Prompting with Memory for Computer Control](https://arxiv.org/abs/2306.07863) — Zheng et al. 2023
- [Introducing the Model Context Protocol](https://www.anthropic.com/news/model-context-protocol) — Anthropic 2024
- [A Survey of AI Agent Protocols](https://arxiv.org/abs/2504.16736) — Yang et al. 2025
- [Tool Learning with Large Language Models: A Survey](https://arxiv.org/abs/2405.17935) — Qu et al. 2024
- [A Survey on the Memory Mechanism of Large Language Model based Agents](https://arxiv.org/abs/2404.13501) — Zhang et al. 2024
- [Large Language Models Cannot Self-Correct Reasoning Yet](https://arxiv.org/abs/2310.01798) — Huang et al. 2023
- [Can LLMs Correct Themselves? A Benchmark of Self-Correction in LLMs](https://arxiv.org/abs/2510.16062) — Tie et al. 2025
- [Agentless: Demystifying LLM-based Software Engineering Agents](https://arxiv.org/abs/2407.01489) — Xia et al. 2024

</details>

<sub><a href="#contents">↑ Back to Contents</a></sub>

## Background and Definitions

<details>
<summary><b>Show 20 papers</b></summary>

- [Cognitive Architectures for Language Agents](https://arxiv.org/abs/2309.02427) — Sumers et al. 2023
- [The Agent Use of Agent Beings: Agent Cybernetics Is the Missing Science of Foundation Agents](https://arxiv.org/abs/2605.10754) — Wang et al. 2026
- [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) — Anthropic 2024
- [SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering](https://arxiv.org/abs/2405.15793) — Yang et al. 2024
- [Executable Code Actions Elicit Better LLM Agents](https://arxiv.org/abs/2402.01030) — Wang et al. 2024
- [Equipping agents for the real world with Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills) — Anthropic 2025
- [Toolformer: Language Models Can Teach Themselves to Use Tools](https://arxiv.org/abs/2302.04761) — Schick et al. 2023
- [The Rise and Potential of Large Language Model Based Agents: A Survey](https://arxiv.org/abs/2309.07864) — Xi et al. 2023
- [A Survey on Large Language Model based Autonomous Agents](https://arxiv.org/abs/2308.11432) — Wang et al. 2023
- [Understanding the Planning of LLM Agents: A Survey](https://arxiv.org/abs/2402.02716) — Huang et al. 2024
- [The Landscape of Emerging AI Agent Architectures for Reasoning, Planning, and Tool Calling: A Survey](https://arxiv.org/abs/2404.11584) — Masterman et al. 2024
- [The Landscape of Agentic Reinforcement Learning for LLMs: A Survey](https://arxiv.org/abs/2509.02547) — Zhang et al. 2025
- [A Comprehensive Survey of Self-Evolving AI Agents: A New Paradigm Bridging Foundation Models and Lifelong Agentic Systems](https://arxiv.org/abs/2508.07407) — Fang et al. 2025
- [Survey on Evaluation of LLM-based Agents](https://arxiv.org/abs/2503.16416) — Yehudai et al. 2025
- [Agentic Large Language Models, a Survey](https://arxiv.org/abs/2503.23037) — Plaat et al. 2025
- [A Comprehensive Survey on Agent Skills: Taxonomy, Techniques, and Applications](https://arxiv.org/abs/2605.07358) — Zhou et al. 2026

*Additional reading (4), curated alongside the survey (not yet cited in the paper text):*

- [The Hitchhiker's Guide to Agentic AI: From Foundations to Systems](https://arxiv.org/abs/2606.24937) — Roitman 2026 · Practitioner book covering full agentic AI stack from foundations to production systems.
- [Multi-Agent Debate Strategies: Survey, Taxonomy, and Challenges](https://arxiv.org/abs/2607.26212) — Motger et al. 2026 · Maps 141 multi-agent debate studies onto participant, interaction and agreement axes, finding convergence on one narrow pattern by convention, not comparison.
- [Beyond the Leaderboard: A Synthesis of Tool-Use, Planning, and Reasoning Failures in Large Language Model Agents](https://arxiv.org/abs/2607.05775) — Albayaydh et al. 2026 · Synthesizes 27 benchmark and audit papers into six failure clusters, showing strong sub-task scores do not translate into end-to-end success.
- [What's Missing in Autonomous Research? A Systematization of Systems, Benchmarks, and Verification](https://doi.org/10.21203/rs.3.rs-10060294/v1) — Ren et al. 2026 · Codes 56 autonomous-research systems on seven axes, among them loop topology and verifier-gate scope, and finds that four can block selected paper-level claims before release and none can block a full manuscript; the coding was done from public documents through June 2026 without double-coding.

</details>

<sub><a href="#contents">↑ Back to Contents</a></sub>

## Loop Paradigms

<details>
<summary><b>Show 36 papers</b></summary>

- [An LLM Compiler for Parallel Function Calling](https://arxiv.org/abs/2312.04511) — Kim et al. 2023
- [AdaPlanner: Adaptive Planning from Feedback with Language Models](https://arxiv.org/abs/2305.16653) — Sun et al. 2023
- [Learning When to Plan: Efficiently Allocating Test-Time Compute for LLM Agents](https://arxiv.org/abs/2509.03581) — Paglieri et al. 2025
- [Asynchronous Tool Usage for Real-Time Agents](https://arxiv.org/abs/2410.21620) — Ginart et al. 2024
- [On the Brittle Foundations of ReAct Prompting for Agentic Large Language Models](https://arxiv.org/abs/2405.13966) — Verma et al. 2024
- [GAP: Graph-Based Agent Planning with Parallel Tool Use and Reinforcement Learning](https://arxiv.org/abs/2510.25320) — Wu et al. 2025
- [Plan-and-Act: Improving Planning of Agents for Long-Horizon Tasks](https://arxiv.org/abs/2503.09572) — Erdogan et al. 2025
- [Plan-and-Solve Prompting: Improving Zero-Shot Chain-of-Thought Reasoning by Large Language Models](https://arxiv.org/abs/2305.04091) — Wang et al. 2023
- [ADaPT: As-Needed Decomposition and Planning with Language Models](https://arxiv.org/abs/2311.05772) — Prasad et al. 2023
- [SELF-REFINE: Iterative Refinement with Self-Feedback](https://arxiv.org/abs/2303.17651) — Madaan et al. 2023
- [CRITIC: Large Language Models Can Self-Correct with Tool-Interactive Critiquing](https://arxiv.org/abs/2305.11738) — Gou et al. 2023
- [When Can LLMs Actually Correct Their Own Mistakes? A Critical Survey of Self-Correction of LLMs](https://arxiv.org/abs/2406.01297) — Kamoi et al. 2024
- [SELF-[IN]CORRECT: LLMs Struggle with Discriminating Self-Generated Responses](https://arxiv.org/abs/2404.04298) — Jiang et al. 2024
- [ReflAct: World-Grounded Decision Making in LLM Agents via Goal-State Reflection](https://arxiv.org/abs/2505.15182) — Kim et al. 2025
- [Tree Search for Language Model Agents](https://arxiv.org/abs/2407.01476) — Koh et al. 2024
- [Agent Q: Advanced Reasoning and Learning for Autonomous AI Agents](https://arxiv.org/abs/2408.07199) — Putta et al. 2024
- [The Optimizer Is the Agent: Reasoning-Driven Search across Prompts, Programs, and ML Workflows](https://arxiv.org/abs/2608.06714) — Li et al. 2026
- [Tree of Thoughts: Deliberate Problem Solving with Large Language Models](https://arxiv.org/abs/2305.10601) — Yao et al. 2023
- [Reasoning with Language Model is Planning with World Model](https://arxiv.org/abs/2305.14992) — Hao et al. 2023
- [StateAct: Enhancing LLM Base Agents via Self-Prompting and State-Tracking](https://arxiv.org/abs/2410.02810) — Rozanov et al. 2024
- [Second Thought: Reasoning in Parallel as LLM Agents Act and Observe](https://arxiv.org/abs/2608.13667) — Sun et al. 2026
- [LLMs Can Predict Failure Risk, But Struggle to Predict Which Collaboration Protocol Pays Off: Cost-Aware Protocol Routing Across Reasoning Tasks](https://arxiv.org/abs/2608.14927) — Yang et al. 2026
- [Web Agents Should Adopt the Plan-Then-Execute Paradigm](https://arxiv.org/abs/2605.14290) — Piet et al. 2026
- [MAP: A Map-then-Act Paradigm for Long-Horizon Interactive Agent Reasoning](https://arxiv.org/abs/2605.13037) — Liu et al. 2026
- [From Agent Loops to Structured Graphs: A Scheduler-Theoretic Framework for LLM Agent Execution](https://arxiv.org/abs/2604.11378) — Wei et al. 2026
- [Revisable by Design: A Theory of Streaming LLM Agent Execution](https://arxiv.org/abs/2604.23283) — Zhai et al. 2026
- [Speculative Interaction Agents: Building Real-Time Agents with Asynchronous I/O and Speculative Tool Calling](https://arxiv.org/abs/2605.13360) — Hooper et al. 2026
- [Experiential Reflective Learning for Self-Improving LLM Agents](https://arxiv.org/abs/2603.24639) — Allard et al. 2026
- [AdaptOrch: Task-Adaptive Multi-Agent Orchestration in the Era of LLM Performance Convergence](https://arxiv.org/abs/2602.16873) — Yu et al. 2026
- [Self-Evolving World Models for LLM Agent Planning](https://arxiv.org/abs/2606.30639) — Zhang et al. 2026
- [Behavioral Controllability of Agentic Models for Information Extraction: From Fixed Workflows to Reflective Agents](https://arxiv.org/abs/2607.15715) — Zhang et al. 2026
- [Multi-Paradigm Agent Interaction in Practice: A Systematic Analysis of Generator-Evaluator, ReAct Loop, and Adversarial Evaluation in the buddyMe Framework](https://arxiv.org/abs/2605.16821) — Wang et al. 2026

*Additional reading (4), curated alongside the survey (not yet cited in the paper text):*

- [Bridge Evidence: Static Retrieval Utility Does Not Predict Causal Utility in Multi-Step Agentic Search](https://arxiv.org/abs/2607.15253) — Mukhopadhyay et al. 2026 · Static retrieval-utility metrics fail to predict causal usefulness in multi-step agentic search loops.
- [Structured Feedback Improves Repair in an LLM Agent Loop](https://arxiv.org/abs/2607.14167) — Ray et al. 2026 · Isolates the retry loop's gain in admissible-alternative feedback, not JSON formatting, across 50 paired TextWorld games.
- [Think Short, Defer Smart, Act, and Repeat: Calibrated Reasoning and Uncertainty-Aware Deferral for Edge LLM Agents](https://arxiv.org/abs/2607.26865) — Farzaneh et al. 2026 · Halts on-device ReAct reasoning once the action stabilizes, deferring uncertain steps to cloud, cutting thinking compute 43-73% over deferral-only baselines.
- [GATS: Graph-Augmented Tree Search with Layered World Models for Efficient Agent Planning](https://arxiv.org/abs/2607.08894) — Williams et al. 2026 · Replaces LLM-guided exploration with UCB1 tree search over a layered world model, cutting planning-time LLM calls to zero.

</details>

<sub><a href="#contents">↑ Back to Contents</a></sub>

## Loop Mechanics

<details>
<summary><b>Show 96 papers</b></summary>

- [s1: Simple Test-Time Scaling](https://arxiv.org/abs/2501.19393) — Muennighoff et al. 2025
- [Efficiently Scaling LLM Reasoning with Certaindex](https://arxiv.org/abs/2412.20993) — Fu et al. 2024
- [Scaling LLM Test-Time Compute Optimally Can Be More Effective Than Scaling Model Parameters](https://arxiv.org/abs/2408.03314) — Snell et al. 2024
- [R^3-Bench: LLMs Struggle with Resource-Rational Reasoning under Shared Budgets](https://arxiv.org/abs/2608.16033) — Wang et al. 2026
- [Let's Verify Step by Step](https://arxiv.org/abs/2305.20050) — Lightman et al. 2023
- [Generative Verifiers: Reward Modeling as Next-Token Prediction](https://arxiv.org/abs/2408.15240) — Zhang et al. 2024
- [Code Generation with AlphaCodium: From Prompt Engineering to Flow Engineering](https://arxiv.org/abs/2401.08500) — Ridnik et al. 2024
- [Teaching Large Language Models to Self-Debug](https://arxiv.org/abs/2304.05128) — Chen et al. 2023
- [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685) — Zheng et al. 2023
- [Agent-as-a-Judge: Evaluate Agents with Agents](https://arxiv.org/abs/2410.10934) — Zhuge et al. 2024
- [R-Judge: Benchmarking Safety Risk Awareness for LLM Agents](https://arxiv.org/abs/2401.10019) — Yuan et al. 2024
- [Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172) — Liu et al. 2023
- [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560) — Packer et al. 2023
- [LLMLingua: Compressing Prompts for Accelerated Inference of Large Language Models](https://arxiv.org/abs/2310.05736) — Jiang et al. 2023
- [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) — Anthropic 2025
- [How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system) — Anthropic 2025
- [What Does Context Compression Cost an Agent? Interaction Costs Unrevealed by Task-Completion Metrics](https://arxiv.org/abs/2608.16370) — Liu 2026
- [SWE-bench: Can Language Models Resolve Real-World GitHub Issues?](https://arxiv.org/abs/2310.06770) — Jimenez et al. 2023
- [Crab: A Semantics-Aware Checkpoint/Restore Runtime for Agent Sandboxes](https://arxiv.org/abs/2604.28138) — Wu et al. 2026
- [AgentRewind: Recoverable Execution for Long-Horizon LLM Agents](https://arxiv.org/abs/2608.14380) — Zhuang et al. 2026
- [Human-In-the-Loop Software Development Agents](https://arxiv.org/abs/2411.12924) — Takerngsaksiri et al. 2024
- [Less Context, Better Agents: Efficient Context Engineering for Long-Horizon Tool-Using LLM Agents](https://arxiv.org/abs/2606.10209) — Lodha et al. 2026
- [The Complexity Trap: Simple Observation Masking Is as Efficient as LLM Summarization for Agent Context Management](https://arxiv.org/abs/2508.21433) — Lindenbauer et al. 2025
- [Slipstream: Trajectory-Grounded Compaction Validation for Long-Horizon Agents](https://arxiv.org/abs/2605.08580) — Chen et al. 2026
- [Self-Compacting Language Model Agents](https://arxiv.org/abs/2606.23525) — Li et al. 2026
- [CompactionRL: Reinforcement Learning with Context Compaction for Long-Horizon Agents](https://arxiv.org/abs/2607.05378) — Li et al. 2026
- [Learning Agent-Compatible Context Management for Long-Horizon Tasks](https://arxiv.org/abs/2605.30785) — Yi et al. 2026
- [PEEK: Context Map as an Orientation Cache for Long-Context LLM Agents](https://arxiv.org/abs/2605.19932) — Gu et al. 2026
- [TokenPilot: Cache-Efficient Context Management for LLM Agents](https://arxiv.org/abs/2606.17016) — Xu et al. 2026
- [Memex(RL): Scaling Long-Horizon LLM Agents via Indexed Experience Memory](https://arxiv.org/abs/2603.04257) — Wang et al. 2026
- [MemGUI-Agent: An End-to-End Long-Horizon Mobile GUI Agent with Proactive Context Management](https://arxiv.org/abs/2606.19926) — Liu et al. 2026
- [Are We Ready For An Agent-Native Memory System?](https://arxiv.org/abs/2606.24775) — Zhou et al. 2026
- [SWE-MeM: Learning Adaptive Memory Management for Long-Horizon Coding Agents](https://arxiv.org/abs/2606.28434) — Gao et al. 2026
- [CoACT: Action-Preserving Observation Compression for Coding Agents](https://arxiv.org/abs/2607.02911) — Chen et al. 2026
- [Experience Memory Graph: One-Shot Error Correction for Agents](https://arxiv.org/abs/2607.13884) — Wang et al. 2026
- [Neural Procedural Memory: Empowering LLM Agents with Implicit Activation Steering](https://arxiv.org/abs/2606.29824) — Zhao et al. 2026
- [Why Git Is the Memory Solution for the Agentic Development Lifecycle](https://arxiv.org/abs/2607.14390) — Guo 2026
- [Scoped Verification for Reliable Long-Horizon Agentic Context Evolution under Distribution Shift](https://arxiv.org/abs/2607.09175) — Hsu et al. 2026
- [Failure as a Process: An Anatomy of CLI Coding Agent Trajectories](https://arxiv.org/abs/2607.09510) — Zhao et al. 2026
- [Set-shifting Behavioral Test for Harnessed Agents](https://arxiv.org/abs/2607.13396) — Ye 2026
- [Ares: Adaptive Reasoning Effort Selection for Efficient LLM Agents](https://arxiv.org/abs/2603.07915) — Yang et al. 2026
- [Adaptive Latent Agentic Reasoning](https://arxiv.org/abs/2606.02871) — Jung et al. 2026
- [DART: Draft-Agreement Routing for Training-Free Adaptive Thinking Budgets in Hybrid Reasoning Models](https://arxiv.org/abs/2606.23181) — Lee et al. 2026
- [Timely Machine: Awareness of Time Makes Test-Time Scaling Agentic](https://arxiv.org/abs/2601.16486) — Ma et al. 2026
- [Inference-Time Budget Control for LLM Search Agents](https://arxiv.org/abs/2605.05701) — Fang et al. 2026
- [Budget-Aware Tool-Use Enables Effective Agent Scaling](https://arxiv.org/abs/2511.17006) — Liu et al. 2025
- [Stop When Reasoning Converges: Semantic-Preserving Early Exit for Reasoning Models](https://arxiv.org/abs/2605.17672) — Min et al. 2026
- [MARS: Margin-Adversarial Risk-controlled Stopping for Parallel LLM Test-time Scaling](https://arxiv.org/abs/2606.12935) — Chen et al. 2026
- [AgentV-RL: Scaling Reward Modeling with Agentic Verifier](https://arxiv.org/abs/2604.16004) — Zhang et al. 2026
- [Inference-Time Scaling of Verification: Self-Evolving Deep Research Agents via Test-Time Rubric-Guided Verification](https://arxiv.org/abs/2601.15808) — Wan et al. 2026
- [FineVerify: Scaling Test-Time Compute with Fine-Grained Self-Verification for Agentic Search](https://arxiv.org/abs/2606.00660) — Zhao et al. 2026
- [Budgeted Act-or-Defer Multi-Agent LLM Deliberation with Local Reliability Bounds](https://arxiv.org/abs/2606.29654) — Wang et al. 2026

*Additional reading (44), curated alongside the survey (not yet cited in the paper text):*

- [Self-Healing Agentic Orchestrators for Reliable Tool-Augmented Large Language Model Systems](https://arxiv.org/abs/2606.01416) — Babu et al. 2026 · Orchestration-level failure recovery for tool-augmented agents beyond model-level errors.
- [Exploring Cross-Scenario Generality of Agentic Memory Systems: Diagnostics and a Strong Baseline](https://arxiv.org/abs/2606.04315) — Chen et al. 2026 · Diagnoses poor cross-scenario generalization of memory systems and proposes a strong baseline.
- [LAMP: Lean-based Agentic framework with MCP and Proof Repair](https://arxiv.org/abs/2606.28841) — R et al. 2026 · Agentic framework with MCP integration and proof-repair loop for Lean theorem proving.
- [Code Isn't Memory: A Structural Codebase Index Inside a Coding Agent](https://arxiv.org/abs/2606.22417) — Bhola et al. 2026 · Controlled study of structural codebase indexing effect on coding-agent cost and resolve rate.
- [When Does Restricting a Coding Agent to execute_code Help? A Regime × Agent-Design Ablation](https://arxiv.org/abs/2607.10569) — Yang et al. 2026 · Ablation on restricting coding agents to code-execution-only tool surface vs bash/IDE primitives.
- [Dockerless: Environment-Free Program Verifier for Coding Agents](https://arxiv.org/abs/2606.28436) — Zeng et al. 2026 · Environment-free program verifier removing Docker dependency for coding-agent trajectory/reward verification.
- [ToolChain-CRC: Conformal Risk Control for Agentic AI Under Retrieval and Tool-Use Drift](https://arxiv.org/abs/2606.18467) — Opoku et al. 2026 · Conformal risk control detecting retrieval/tool-use drift hidden behind acceptable-looking final answers.
- [PROJECTMEM: A Local-First, Event-Sourced Memory and Judgment Layer for AI Coding Agents](https://arxiv.org/abs/2606.12329) — Malo et al. 2026 · Local-first event-sourced memory/judgment layer avoiding repeated context reconstruction in coding agents.
- [Precise but Uncoupled: Reviewer Precision Does Not Guarantee Critique Uptake in Multi-Agent Math Reasoning](https://arxiv.org/abs/2607.15388) — Yang et al. 2026 · Shows reviewer critique precision does not translate into uptake in multi-agent verification loops.
- [SHERLOC: Structured Diagnostic Localization for Code Repair Agents](https://arxiv.org/abs/2606.24820) — Tamoyan et al. 2026 · Structured diagnostic localization gives repair agents actionable fault context beyond file retrieval.
- [Frontier Coding Agents Use Metaprogramming to Adapt to Unfamiliar Programming Languages](https://arxiv.org/abs/2606.10933) — Sharma et al. 2026 · Coding agents use metaprogramming to adapt control strategy to unfamiliar programming languages.
- [Agent-Orchestrated Adaptive RAG: A Comparative Study on Structured and Multi-Hop Retrieval](https://arxiv.org/abs/2606.05658) — Maharjan et al. 2026 · Agent-orchestrated adaptive RAG adds dynamic query decomposition and multi-hop retrieval control.
- [Leyline: KV Cache Directives for Agentic Inference](https://arxiv.org/abs/2606.01065) — Ma et al. 2026 · KV cache directives handle agentic inference's policy-driven trajectory edits unlike append-only chat caching.
- [Chow-Liu Ordering for Long-Context Reasoning in Chain-of-Agents](https://arxiv.org/abs/2603.09835) — Gupta et al. 2026 · Information-theoretic ordering of chunks for sequential multi-agent long-context processing with shared bounded memory.
- [Latent Programming Horizons in Coding Agents](https://arxiv.org/abs/2607.05188) — Silva et al. 2026 · Finds coding-agent residual streams linearly encode program-state properties during multi-step trajectories.
- [ProvenanceGuard: Source-Aware Factuality Verification for MCP-Based LLM Agents](https://arxiv.org/abs/2606.18037) — Alvarez et al. 2026 · Provenance-sensitive factuality verification for MCP-based agents pulling multi-source evidence.
- [SING: Synthetic Intention Graph for Scalable Active Tool Discovery in LLM Agents](https://arxiv.org/abs/2606.16591) — Xiao et al. 2026 · Synthetic intention graphs enable scalable active tool discovery amid huge harness tool ecosystems.
- [Goal-Autopilot: A Verifiable Anti-Fabrication Firewall for Unattended Long-Horizon Agents](https://arxiv.org/abs/2606.11688) — Deng 2026 · Anti-fabrication firewall bounding claims of unattended long-horizon agents at termination.
- [TokenMizer: Graph-Structured Session Memory for Long-Horizon LLM Context Management](https://arxiv.org/abs/2606.06337) — Mishra 2026 · Graph-structured session memory preserving decisions/rationale beyond flat truncation/summarization.
- [On Problems of Implicit Context Compression for Software Engineering Agents](https://arxiv.org/abs/2605.11051) — Gelvan et al. 2026 · Studies failure modes of encoding SE-agent context as continuous embeddings via in-context autoencoding for long-horizon tasks.
- [LLM Agents Already Know When to Call Tools -- Even Without Reasoning](https://arxiv.org/abs/2605.09252) — Sun et al. 2026 · Shows LLM agents' internal states already signal tool-call necessity without explicit reasoning, via new When2Tool benchmark.
- [Portable Agent Memory: A Protocol for Cryptographically-Verified Memory Transfer Across Heterogeneous AI Agents](https://arxiv.org/abs/2605.11032) — Ravindran 2026 · Protocol for cryptographically-verified transfer of persistent episodic/procedural agent memory across heterogeneous agents.
- [Debug2Fix: Can Interactive Debugging Help Coding Agents Fix More Bugs?](https://arxiv.org/abs/2602.18571) — Garg et al. 2026 · Tests whether interactive/stateful debugging tools improve coding agents' bug-fixing verification-recovery loop.
- [Verify, Repair, Repeat, or Stop? Robust Stopping for Noisy Verify-Repair Loops in LLM Agents](https://arxiv.org/abs/2607.17641) — Wu et al. 2026 · Decides when a noisy verify-repair loop should commit instead of repairing again, since repair can damage already-correct plans.
- [CodeRescue: Budget-Calibrated Recovery Routing for Coding Agents](https://arxiv.org/abs/2607.19338) — He et al. 2026 · Routes post-failure recovery between cheap retry and escalation under a calibrated budget, not a fixed cheap-then-escalate cascade.
- [AgentDebugX: An Open-Source Toolkit for Failure Observability, Attribution, and Recovery in LLM Agents](https://arxiv.org/abs/2607.18754) — Zhu et al. 2026 · Closes the debugging loop from detection to attribution to rerun, since the failing step is rarely the causing one.
- [Addressable Recall Compaction for Long Context-Window Control in AI Agents](https://arxiv.org/abs/2607.25066) — Dang et al. 2026 · Replaces old tool observations with addressable citations the agent can re-request, avoiding both discarding and similarity-based retrieval.
- [Reason Less, Verify More: Deterministic Gates Recover a Silent Policy-Violation Failure Mode in Tool-Using LLM Agents](https://arxiv.org/abs/2607.07405) — Reddy et al. 2026 · Catches silent policy-violating writes with deterministic pre-execution gates, since neither the tool nor the agent's self-report exposes them.
- [TRAJDEBUG: Tracing Error Lifecycle to Identify Critical Failures in Long-Horizon Agent Trajectories](https://arxiv.org/abs/2608.06346) — Qi et al. 2026 · Locates the earliest step actually responsible for a failure rather than any local error, using multi-granularity history compression to keep evidence scattered across a long trajectory reachable.
- [AgonAlpha: Autonomous Alpha Discovery via Prompt Economy and Scalable Agentic Search](https://arxiv.org/abs/2608.11250) — Ye et al. 2026 · Runs alpha mining as a propose-and-review loop: the proposer freezes each candidate as a report with its hypothesis, expression and platform evidence, a reviewer in a fresh context can rerun the evaluation and zero the score, and a scheduler that counts jobs still running splits the budget across lineages. On five authors' accounts with six model backends, 17 of 60 submissions got WorldQuant BRAIN's top grade and the reviewer zeroed 2 of the 24 reports it audited. Every figure is BRAIN's score on the same 2019 to 2023 window the formulas were selected on, with no out-of-sample result, baseline or ablation, and the repository holds the prompts and the scheduler but not the run records.
- [AutoSR: Automatic Symbolic Regression by Searching Research States](https://arxiv.org/abs/2608.16876) — Zhang et al. 2026 · Searches over research states rather than bare equations: each node keeps a candidate equation with its motivation, numerical probes, failed attempts and an independent review, and proposer and reviewer agents grow the tree under Monte Carlo tree search with progressive widening, next to a loop that runs PySR, SISSO and FEX. On nine problems picked for difficulty it recovers an equation equivalent to the ground truth each time, including three cp3-bench problems that none of 12 published systems solved. Each case is one successful run with no repeats or ablations, the reported time counts only the session that found the answer, the paper does not name the model behind the agents, and the repository has the prompts and the scheduler but not the nine runs.
- [AutoNumerics: An Autonomous, PDE-Agnostic Multi-Agent Pipeline for Scientific Computing](https://arxiv.org/abs/2602.17607) — Du et al. 2026 · Builds classical PDE solvers from a natural-language problem: a planner proposes ten schemes and a selector keeps five, each solver is debugged on a coarse grid before it runs at full resolution, one that runs out of repairs is discarded and rewritten from scratch, and problems without a known solution are judged by their PDE residual. With GPT-4.1 the arXiv version has the lowest error on all five CodePDE problems, and on 11 of the 19 problems with analytic solutions among the 24 it reports from its own 200-PDE suite the relative error is 10⁻⁶ or lower, while the biharmonic and 5D Helmholtz cases fail. The baseline numbers are copied from the CodePDE paper, and the released results come from a later rerun that scores four of the CodePDE problems with a different residual, leaves out Darcy, and says those values must not be compared with CodePDE's published errors.
- [OptimAI: Optimization from Natural Language Using LLM-Powered AI Agents](https://arxiv.org/abs/2504.16918) — Thind et al. 2025 · Turns a natural-language optimization problem into solver code with formulator, planner, coder, code-critic, decider and verifier roles; the planner writes several candidate plans, and while no code passes, a UCB rule over the decider's scores picks which plan to debug next. It solves 88.1% of NLP4LP with o1-mini as planner and 82.3% of Optibench with DeepSeek-R1; on Optibench problems that need more than three debugging rounds the UCB schedule cuts token use from 64,552 to 18,072 per problem at the same 69% accuracy, and dropping the planner or the critic multiplies the debugging rounds by 4.6 and 3.6. The two baselines were rerun on GPT-4o only, where OptimAI with GPT-4o throughout gets 79.1% on NLP4LP against OptiMUS's 71.6%, each number comes from a single pass with no repeated runs reported, and the traveling-salesman, job-shop and set-cover cases are worked examples rather than measured comparisons.
- [ExACT: Teaching AI Agents to Explore with Reflective-MCTS and Exploratory Learning](https://arxiv.org/abs/2410.02052) — Yu et al. 2024 · Adds reflection and multi-agent debate to Monte Carlo tree search for web agents. GPT-4o reaches 33.7% on VisualWebArena against 21.9% without search, at about nine times the tokens; fine-tuning on search traces recovers part of the gain.
- [SWE-Search: Enhancing Software Agents with Monte Carlo Tree Search and Iterative Refinement](https://arxiv.org/abs/2410.20285) — Antoniades et al. 2024 · Adds Monte Carlo tree search, an LLM value agent and a final debate to a software agent. On SWE-bench Lite it gains 4.0 to 6.7 points over the same agent without search across five models, with GPT-4o rising from 25.7% to 31.0%.
- [AgentFold: Long-Horizon Web Agents with Proactive Context Management](https://arxiv.org/abs/2510.24699) — Ye et al. 2025 · Trains a 30B web agent by supervised fine-tuning to fold past steps into summaries. It scores 36.2% on BrowseComp versus 30.0% for DeepSeek-V3.1-671B-A37B, but trails it on BrowseComp-ZH, 47.3% versus 49.2%.
- [Look Back to Reason Forward: Revisitable Memory for Long-Context LLM Agents](https://arxiv.org/abs/2509.23040) — Shi et al. 2025 · Lets an agent reading a long document in chunks query its earlier memory states, trained with step-level rewards. At 6,400 documents the 7B model scores 80.8% on HotpotQA versus 75.8% for MemAgent, with slower training steps.
- [Real-Time Reasoning Agents in Evolving Environments](https://arxiv.org/abs/2511.04898) — Wen et al. 2025 · Tests agents in three games whose state changes while the model is still thinking. As tasks get harder, a reactive agent falls from 0.89 to 0.15, while running a planner and a reactive model in parallel falls from 0.88 to 0.50.
- [Sculptor: Empowering LLMs with Cognitive Agency via Active Context Management](https://arxiv.org/abs/2508.04664) — Li et al. 2025 · Gives models tools to split, fold, restore and search their own context. With task-specific prompts, Claude-4-Sonnet rises from 67% to 94% on NeedleBench-M-RS, while DeepSeek-V3 shows no average gain on PI-LLM.
- [Speculative Actions: A Lossless Framework for Faster Agentic Systems](https://arxiv.org/abs/2510.04371) — Ye et al. 2025 · Runs a fast model alongside the slow agent to guess its next action, and keeps the guess only if it matches. In chess, three guesses per step reach 54.7% accuracy but save only 19.5% of the time; the single-step bound is 50%.
- [The Pensieve Paradigm: Stateful Language Models Mastering Their Own Context](https://arxiv.org/abs/2602.12108) — Liu et al. 2026 · Trains Qwen3 models to take notes and delete text from their own context; StateLM-14B-RL scores 52.7% on a 150-question BrowseComp-Plus subset, against 5.5% for Qwen3-14B, though its keyword search often misses paraphrased evidence.
- [Analyzing and Mitigating Cost-Inefficient Behaviors in Coding Agents](https://arxiv.org/abs/2609.30725) — Hu et al. 2026 · Analyzes 1,200 Claude Code and Mini-SWE-Agent trajectories for repeated reads, scripts and tests, which take up to 22.77% of task cost. Developer-written skills robustly cut cost in five of eight settings, CodeGraph retrieval in none.
- [DECAF: Cost-based Dynamic Agentic Planning under Budget Constraints](https://arxiv.org/abs/2612.47551) — Lee et al. 2026 · Reserves execution funds before drafting more plans and repairs only after large shortfalls, failed actions or unaffordable routes. Spends 15-22% less than tuned baselines on five benchmarks; gains of 0 to 3.0 points lack paired intervals.
- [Quality-Blind Detection of Settling in Agentic AI Loops](https://arxiv.org/abs/2612.33758) — Wang and Woisetschläger 2026 · Stops agent loops using only artifact edits and accept or reject decisions. Over 12 task families it averages 52.4% quality in 25.3 rounds, against 50.0% in 73.3 when run to budget, but can stop early if small edits keep helping.

</details>

<sub><a href="#contents">↑ Back to Contents</a></sub>

## Trained Loops

<details>
<summary><b>Show 100 papers</b></summary>

- [ToRL: Scaling Tool-Integrated RL](https://arxiv.org/abs/2503.23383) — Li et al. 2025
- [DeepResearcher: Scaling Deep Research via Reinforcement Learning in Real-World Environments](https://arxiv.org/abs/2504.03160) — Zheng et al. 2025
- [SWE-RL: Advancing LLM Reasoning via Reinforcement Learning on Open Software Evolution](https://arxiv.org/abs/2502.18449) — Wei et al. 2025
- [Does Reinforcement Learning Really Incentivize Reasoning Capacity in LLMs Beyond the Base Model?](https://arxiv.org/abs/2504.13837) — Yue et al. 2025
- [RAGEN: Understanding Self-Evolution in LLM Agents via Multi-Turn Reinforcement Learning](https://arxiv.org/abs/2504.20073) — Wang et al. 2025
- [Group-in-Group Policy Optimization for LLM Agent Training](https://arxiv.org/abs/2505.10978) — Feng et al. 2025
- [Agentic Reinforced Policy Optimization](https://arxiv.org/abs/2507.19849) — Dong et al. 2025
- [Retroformer: Retrospective Large Language Agents with Policy Gradient Optimization](https://arxiv.org/abs/2308.02151) — Yao et al. 2023
- [Reflect, Retry, Reward: Self-Improving LLMs via Reinforcement Learning](https://arxiv.org/abs/2505.24726) — Bensal et al. 2025
- [SAMULE: Self-Learning Agents Enhanced by Multi-Level Reflection](https://arxiv.org/abs/2509.20562) — Ge et al. 2025
- [Training Software Engineering Agents and Verifiers with SWE-Gym](https://arxiv.org/abs/2412.21139) — Pan et al. 2024
- [ReST Meets ReAct: Self-Improvement for Multi-Step Reasoning LLM Agent](https://arxiv.org/abs/2312.10003) — Aksitov et al. 2023
- [ReAct Meets ActRe: When Language Agents Enjoy Training Data Autonomy](https://arxiv.org/abs/2403.14589) — Yang et al. 2024
- [One Frozen Simulator Is Not Enough: Simulator Collapse in Multi-Agent RL](https://arxiv.org/abs/2608.12253) — Yu et al. 2026
- [Agent Lightning v1.0: Towards Harnessed Agentic RL](https://arxiv.org/abs/2608.17528) — He et al. 2026
- [Chain-of-Agents: End-to-End Agent Foundation Models via Multi-Agent Distillation and Agentic RL](https://arxiv.org/abs/2508.13167) — Li et al. 2025
- [Reason Wide, Not Deep: Amortizing the Reasoning Premium into Distilled Skills](https://arxiv.org/abs/2608.07885) — Singh et al. 2026
- [Do NOT Think That Much for 2+3=? On the Overthinking of o1-Like LLMs](https://arxiv.org/abs/2412.21187) — Chen et al. 2024
- [L1: Controlling How Long a Reasoning Model Thinks with Reinforcement Learning](https://arxiv.org/abs/2503.04697) — Aggarwal et al. 2025
- [Agentic Knowledgeable Self-Awareness](https://arxiv.org/abs/2504.03553) — Qiao et al. 2025
- [Scaling Test-Time Compute for LLM Agents](https://arxiv.org/abs/2506.12928) — Zhu et al. 2025
- [Thoughts Are All Over the Place: On the Underthinking of o1-Like LLMs](https://arxiv.org/abs/2501.18585) — Wang et al. 2025
- [The Danger of Overthinking: Examining the Reasoning-Action Dilemma in Agentic Tasks](https://arxiv.org/abs/2502.08235) — Cuadron et al. 2025
- [AEM: Adaptive Entropy Modulation for Multi-Turn Agentic Reinforcement Learning](https://arxiv.org/abs/2605.00425) — Zhao et al. 2026
- [T2PO: Uncertainty-Guided Exploration Control for Stable Multi-Turn Agentic Reinforcement Learning](https://arxiv.org/abs/2605.02178) — Wang et al. 2026
- [Beyond Trajectory-Level Attribution: Graph-Based Credit Assignment for Agentic Reinforcement Learning](https://arxiv.org/abs/2605.26684) — Cheng et al. 2026
- [Cyclical Entropy Eruption: Entropy Dynamics in Agent Reinforcement Learning](https://arxiv.org/abs/2605.27954) — Li et al. 2026
- [Staleness-Learning Rate Scaling Laws for Asynchronous RLHF](https://arxiv.org/abs/2607.01083) — Song et al. 2026
- [ASymPO: Asymmetric-Scale Policy Optimization for Asynchronous LLM Post-Training Without Behavior Information](https://arxiv.org/abs/2606.03070) — Liu et al. 2026
- [RollArt: Disaggregated Multi-Task Agentic RL Training at Scale](https://arxiv.org/abs/2512.22560) — Gao et al. 2025
- [From Reasoning to Agentic: Credit Assignment in Reinforcement Learning for Large Language Models](https://arxiv.org/abs/2604.09459) — Zhang et al. 2026
- [MetaResearcher: Scaling Deep Research via Self-Reflective Reinforcement Learning in Adversarial Virtual Environments](https://arxiv.org/abs/2606.19893) — Yu et al. 2026
- [LiteResearcher: A Scalable Agentic RL Training Framework for Deep Research Agent](https://arxiv.org/abs/2604.17931) — Li et al. 2026
- [GUI-Libra: Training Native GUI Agents to Reason and Act with Action-aware Supervision and Partially Verifiable RL](https://arxiv.org/abs/2602.22190) — Yang et al. 2026
- [Rethinking the Design of Reinforcement Learning-Based Deep Research Agents](https://arxiv.org/abs/2510.15862) — Wan et al. 2025
- [Exploring Agentic Tool-Calling Decisions via Uncertainty-Aligned Reinforcement Learning](https://arxiv.org/abs/2606.06976) — Zhou et al. 2026
- [ET-Agent: Incentivizing Effective Tool-Integrated Reasoning Agent via Behavior Calibration](https://arxiv.org/abs/2601.06860) — Chen et al. 2026
- [Co-Evolving Skill Generation and Policy Optimization](https://arxiv.org/abs/2606.08755) — Zhang et al. 2026
- [AgentRL: Scaling Agentic Reinforcement Learning with a Multi-Turn, Multi-Task Framework](https://arxiv.org/abs/2510.04206) — Zhang et al. 2025
- [Reinforcement Learning for LLM-based Multi-Agent Systems through Orchestration Traces](https://arxiv.org/abs/2605.02801) — Zhang et al. 2026
- [Why Multi-Step Tool-Use Reinforcement Learning Collapses and How Supervisory Signals Fix It](https://arxiv.org/abs/2606.26027) — Hao et al. 2026
- [TRACE: Turn-level Reward Assignment via Credit Estimation for Long-Horizon Agents](https://arxiv.org/abs/2607.13988) — Tao et al. 2026
- [Branching Policy Optimization: Sandbox-Native Language Agent Reinforcement Learning](https://arxiv.org/abs/2607.14171) — He et al. 2026
- [ToolVerse: Unlocking Massive Environments and Long-Horizon Tasks for Agentic Reinforcement Learning](https://arxiv.org/abs/2607.15660) — Zhou et al. 2026
- [Single-Rollout Asynchronous Optimization for Agentic Reinforcement Learning](https://arxiv.org/abs/2607.07508) — Hou et al. 2026
- [ToolAnchor: Anchoring Counterfactual Context to Boost Agentic Tool-use Capability](https://arxiv.org/abs/2607.14145) — Liu et al. 2026
- [Compiling Agentic Workflows into LLM Weights: Near-Frontier Quality at Two Orders of Magnitude Less Cost](https://arxiv.org/abs/2605.22502) — Dennis et al. 2026

*Additional reading (53), curated alongside the survey (not yet cited in the paper text):*

- [EnvRL: Learn from Environment Dynamics in Agentic Reinforcement Learning](https://arxiv.org/abs/2606.17680) — Wang et al. 2026 · RL method exploiting environment dynamics signals to address sparse rewards in agentic training.
- [Open-SWE-Traces: Advancing Dual-Mode Multilingual Distillation for Software Engineering Agents](https://arxiv.org/abs/2606.16038) — Ahmad et al. 2026 · Large multilingual trajectory dataset for distilling software-engineering agent behavior.
- [Function-Aware Fill-in-the-Middle as Mid-Training for Coding Agent Foundation Models](https://arxiv.org/abs/2607.12463) — Wang et al. 2026 · Mid-training FIM objective aligned with action-observation-continuation structure of coding agent loops.
- [UCOB: Learning to Utilize and Evolve Agentic Skills via Credit-Aware On-Policy Bidirectional Self-Distillation](https://arxiv.org/abs/2606.29502) — Tu et al. 2026 · Credit-aware bidirectional self-distillation for reusing skill memories in agentic RL without oracular assumption.
- [Synthesize and Reward -- Reinforcement Learning for Multi-Step Tool Use in Live Environments](https://arxiv.org/abs/2606.03892) — Abdelaziz et al. 2026 · RL training for multi-step tool use in live stateful environments, addressing reward and execution realism gaps.
- [Entropy Pacing Policy Optimization for Multi-Task Agentic Reinforcement Learning](https://arxiv.org/abs/2607.07178) — Hu et al. 2026 · Entropy-pacing RL policy optimization for generalist multi-task agentic LLMs.
- [CRAFT: Counterfactual Credit Assignment from Free Sibling Rollouts for Self-Distilled Agentic Reinforcement Learning](https://arxiv.org/abs/2606.29476) — Meng et al. 2026 · Token-level self-distillation with counterfactual sibling rollouts to improve credit assignment in agentic RL.
- [Reward Modeling for Multi-Agent Orchestration](https://arxiv.org/abs/2606.13598) — Tsang et al. 2026 · Self-supervised reward model for evaluating and training multi-agent orchestration quality.
- [Scaling Agentic Capabilities via Grounded Interaction Synthesis](https://arxiv.org/abs/2606.02001) — Shi et al. 2026 · Grounded interaction synthesis pipeline scaling agentic training data without costly human annotation.
- [ProAct: Agentic Lookahead in Interactive Environments](https://arxiv.org/abs/2602.05327) — Yu et al. 2026 · Two-stage training internalizes lookahead simulation to reduce compounding errors in long-horizon agent planning.
- [SWE-Master: Unleashing the Potential of Software Engineering Agents via Post-Training](https://arxiv.org/abs/2602.03411) — Song et al. 2026 · Reproducible post-training pipeline for SWE agents combining trajectory synthesis, SFT, and execution-feedback RL.
- [TRIAGE: Role-Typed Credit Assignment for Agentic Reinforcement Learning](https://arxiv.org/abs/2606.32017) — Xu et al. 2026 · Role-typed credit assignment improves GRPO training over uniform outcome rewards for agentic action sequences.
- [No Time Like the Present: Agentic Test-Time Training for LLM Agents](https://arxiv.org/abs/2607.03441) — Wang et al. 2026 · Continuous test-time training adapting agent weights during long episodes to counter degradation and repetition.
- [Qwen-AgentWorld: Language World Models for General Agents](https://arxiv.org/abs/2606.24597) — Zuo et al. 2026 · Builds language world models to improve planning/reasoning for general LLM agents.
- [SkillRise: Agentic Reinforcement Learning for Cross-Task Skill Evolution](https://arxiv.org/abs/2607.26784) — Yao et al. 2026 · Trains one policy to alternate between solving tasks and curating an evolving skill document, crediting curation by discounted downstream outcomes.
- [The Physics of Multi-Turn Long-Horizon Planning: From Pre-training to Post-training via Single- and Multi-Teacher On-Policy Agentic Distillation](https://arxiv.org/abs/2607.24720) — Men et al. 2026 · Traces where long-horizon planning ability comes from across pre-training, GRPO, and on-policy distillation, using a controlled environment instead of opaque web data.
- [The Dark Room in the Reward Channel: Dense Prediction Rewards Collapse GRPO-Trained LLM Agents -- and What Actually Works](https://arxiv.org/abs/2607.21273) — Wang 2026 · Shows dense next-observation rewards collapse GRPO agents into a degenerate absorbing state, and localizes the cause to group std normalization.
- [Speculate While You Reason: Teaching Agents to Predict Their Next Tool Call via Joint Agent-Speculator RL](https://arxiv.org/abs/2607.25816) — Ji et al. 2026 · Trains one model both to act and to predict its own next tool call, replacing separate draft models with a dual-mode policy.
- [Agentic-DPO: From Imitation to Agentic Policy Optimization on Expert Trajectories](https://arxiv.org/abs/2607.10601) — Chen et al. 2026 · Converts expert trajectories into state-level action preferences, matching online GRPO on tau-bench without online rollouts or a reward model.
- [TCPO: Turn-Level Credit Policy Optimization](https://arxiv.org/abs/2608.01667) — Liao et al. 2026 · Separates a verifier score from credit in multi-turn RL: a score rates the current output, while credit should say how the turn changed the refinement trajectory, built from retrospective, hindsight and counterfactual comparisons.
- [Teaching LLMs to Learn Tool Trialing and Execution through Environment Interaction](https://arxiv.org/abs/2601.12762) — Gao et al. 2026 · Trains a trial-then-execute tool loop into the weights: SFT on DeepSeek-V3.1 trajectories, built from 1,500 ToolBench queries, that try each tool and self-correct, then GRPO on 800 more. On StableToolBench, Qwen2.5-7B goes from 43.4 to 66.4 in solvable pass rate, ahead of the best RL baseline at 58.4 and of GPT-4o zero-shot at 60.2, but on the out-of-domain ToolHop it still trails GPT-4o, 37.4 against 45.3. The pass rates are graded by GPT-4o, and the released pipeline trains against MirrorAPI-Cache, a model that simulates the APIs.
- [MultiAgent-OPD: End-to-End Training of Hierarchical Multi-Agent Systems with On-Policy Distillation](https://arxiv.org/abs/2610.23234) — Sun et al. 2026 · Trains the delegation loop of a Leader-Searcher-Answerer team into one shared Qwen3-4B-Instruct policy: the Leader decides when to send another wave of sub-questions and when to hand over to the Answerer and learns from whether the final answer is right, while the Searchers' own query-and-read loops learn token by token from a frozen teacher trained first in a plain Searcher-Answerer pipeline. Over seven open-domain QA sets it averages 38.68% exact match against 34.62% with a prompted judge of Searcher reports and 37.37% for Tree-GRPO, and Searchers trained on the final-answer reward stop searching altogether and fall to 17.78%. The intervals cover four attempts of fixed checkpoints, not repeated training, each system runs at its own step limit, MultiAgent-OPD with about twice the searches and input tokens of the teacher's pipeline, and no code is released.
- [AgentTrek: Agent Trajectory Synthesis via Guiding Replay with Web Tutorials](https://arxiv.org/abs/2412.09605) — Xu et al. 2024 · Turns web tutorials into tasks, replays them with a VLM agent and keeps runs that a VLM evaluator accepts, at $0.55 per trajectory. Qwen2.5-32B tuned on this data scores 22.40% on WebArena, against 14.41% for GPT-4.
- [WebRL: Training LLM Web Agents via Self-Evolving Online Curriculum Reinforcement Learning](https://arxiv.org/abs/2411.02337) — Qi et al. 2024 · Trains open LLMs as web agents with online RL, generating new tasks from failed attempts and scoring them with a learned reward model. Llama3.1-8B reaches 42.4% on WebArena-Lite, against 30.3% with DigiRL and 17.6% for GPT-4-Turbo.
- [AgentGym-RL: Training LLM Agents for Long-Horizon Decision Making through Multi-Turn Reinforcement Learning](https://arxiv.org/abs/2509.08755) — Xi et al. 2025 · Trains agents with RL while gradually raising the interaction-turn limit, since long limits from the start collapse. The 7B model scores 57.0 on SciWorld against 41.5 for OpenAI o3, but trails o3 on WebArena, 26% to 34%.
- [Agentic Reinforcement Learning with Implicit Step Rewards](https://arxiv.org/abs/2509.19199) — Liu et al. 2025 · Trains a process reward model alongside the policy to score each step. VisualSokoban success is 91.7% against 86.3% for plain RLOO, the best baseline; the 2.4-point WebShop lead over GiGPO is within one standard deviation.
- [Don't Just Fine-tune the Agent, Tune the Environment](https://arxiv.org/abs/2510.10197) — Lu et al. 2025 · Trains tool-use agents by RL with corrective environment feedback and a four-stage curriculum. With 400 BFCL V3 problems, Qwen2.5-7B-Instruct rises from 7.00% to 36.92% on multi-turn tasks, still far below the SFT-tuned xLAM-2-8b at 70.50%.
- [Exploratory Memory-Augmented LLM Agent via Hybrid On- and Off-Policy Optimization](https://arxiv.org/abs/2602.23008) — Liu et al. 2026 · Trains an agent with and without a memory of past tips, so that exploration gains stay in the weights. Without memory at test time, ScienceWorld return averages 75.9 against 33.2 for GRPO; the tests use mainly Qwen2.5-7B-Instruct.
- [Fathom-DeepResearch: Unlocking Long Horizon Information Retrieval and Synthesis for SLMs](https://arxiv.org/abs/2509.24107) — Singh et al. 2025 · Trains two Qwen3-4B models, one for multi-turn web search and one for writing cited reports. The search model averages 52.1% on five benchmarks, above the best open baseline listed (47.3%) but below o3 with search (68.1%).
- [GEM: A Gym for Agentic LLMs](https://arxiv.org/abs/2510.01051) — Liu et al. 2025 · Provides a Gym-style interface, tools and baselines on 24 environments for RL training of LLM agents. REINFORCE with return batch normalization matches or beats PPO and GRPO in all eight compared, and GRPO lags in multi-turn games.
- [Generalizable End-to-End Tool-Use RL with Synthetic CodeGym](https://arxiv.org/abs/2509.17325) — Du et al. 2025 · Converts coding problems into multi-turn tool-use environments for RL. Trained Qwen2.5-32B-Instruct gains 7.3 points on average over held-out benchmarks, while the 7B model gains 2.8 and often repeats the same failed tool call.
- [Hierarchy-of-Groups Policy Optimization for Long-Horizon Agentic Tasks](https://arxiv.org/abs/2602.22817) — He et al. 2026 · Groups steps by how much recent history they share, then averages the advantages across groups. WebShop success on a 1.5B model rises from 73.2% with GiGPO to 78.1%, but on a 7B model the gain is only 1.5 points.
- [In-the-Flow Agentic System Optimization for Effective Planning and Tool Use](https://arxiv.org/abs/2510.05592) — Li et al. 2025 · Trains only the planner of a four-module agent with RL inside the multi-turn loop. This raises average accuracy from 38.5% to 55.7% with a 7B model, while offline fine-tuning on GPT-4o trajectories lowers it to 19.5%.
- [Information Gain-based Policy Optimization: A Simple and Effective Approach for Multi-Turn Search Agents](https://arxiv.org/abs/2510.14967) — Wang et al. 2025 · Rewards each search turn by how much it raises the policy's probability of the correct answer. The average score on seven QA datasets is 60.2 against 51.9 for GRPO with a 7B model, but training needs ground-truth answers.
- [MARSHAL: Incentivizing Multi-Agent Reasoning via Self-Play with Strategic LLMs](https://arxiv.org/abs/2510.15414) — Yuan et al. 2025 · Trains Qwen3-4B by self-play in cooperative and competitive two-player games. Used in the MAD debate system, it raises average benchmark accuracy from 72.5% to 76.0%, while single-agent GPQA-Diamond falls from 39.4% to 34.9%.
- [MEM1: Learning to Synergize Memory and Reasoning for Efficient Long-Horizon Agents](https://arxiv.org/abs/2506.15841) — Zhou et al. 2025 · Trains a 7B agent with RL to rewrite one compact internal state each turn instead of keeping the full history. On 16-objective QA it scores 3.5 times Qwen2.5-14B-Instruct with 3.7 times less memory, but trails it at 2 objectives.
- [MemAgent: Reshaping Long-Context LLM with Multi-Conv RL-based Memory Agent](https://arxiv.org/abs/2507.02259) — Yu et al. 2025 · Reads long documents in chunks and overwrites a 1,024-token memory, trained with RL; the 14B model falls only from 80.5% at 7K tokens to 71.1% at 3.5M on RULER-HQA, while without RL accuracy drops substantially by 896K.
- [Meta-RL Induces Exploration in Language Agents](https://arxiv.org/abs/2512.16848) — Jiang et al. 2025 · Trains Qwen3-4B with RL across linked episodes, reflecting between attempts. Three-try success on Sokoban is 55.9% against 44.1% for the best RL baseline, but first-try success drops on two of three tasks and training takes twice as long.
- [MobileRL: Online Agentic Reinforcement Learning for Mobile GUI Agents](https://arxiv.org/abs/2509.18119) — Xu et al. 2025 · Trains phone-operating agents with online RL that replays hard successes, drops unsolvable tasks and rewards shorter paths. The 9B model completes 80.2% of AndroidWorld tasks, against 66.2% before the RL stage.
- [R1-Code-Interpreter: LLMs Reason with Code via Supervised and Multi-stage Reinforcement Learning](https://arxiv.org/abs/2505.21668) — Chen et al. 2025 · Trains Qwen2.5 models to use a code interpreter on 107 tasks, starting RL with samples they solve about half the time. On 37 test tasks, the 14B model scores 72.4%, up from 44.1% with text only and against 70.9% for GPT-4o with code.
- [Reducing Belief Deviation in Reinforcement Learning for Active Reasoning](https://arxiv.org/abs/2510.12264) — Zou et al. 2025 · Cuts RL training rollouts short when task-specific signals show stalled progress. With GRPO, Qwen2.5-7B rises from 61.3 to 91.4 exact match on GuessNumbers but only from 79.3 to 81.3 on CircuitDecoding; a 3B model gains little.
- [Reinforcement Learning for Machine Learning Engineering Agents](https://arxiv.org/abs/2509.01684) — Yang et al. 2025 · Trains Qwen2.5-3B with RL separately on each of 12 Kaggle tasks, with partial credit and updates weighted by run time. It beats Claude-3.5-Sonnet with AIDE by 22% on average, but needs 1-3 days on 8 GPUs per task; transfer is untested.
- [ReVeal: Self-Evolving Code Agents via Reliable Self-Verification](https://arxiv.org/abs/2506.11442) — Jin et al. 2025 · Trains a 32B model with turn-level rewards for both its code and the tests it writes to check that code. Pass@1 on LiveCodeBench V6 reaches 38.7% with 25 turns, against 32.8% for single-turn RL, despite training on at most three turns.
- [Scaling Generalist Data-Analytic Agents](https://arxiv.org/abs/2509.25084) — Qiao et al. 2025 · Synthesizes 11,707 filtered data-analysis trajectories and trains 7B and 14B agents with a joint SFT and RL loss. The 14B model averages 71.16% on DABench, TableBench and BIRD, against 70.58% for DeepSeek-V3.1; most of the gain is from SFT.
- [Search Self-play: Pushing the Frontier of Agent Capability without Supervision](https://arxiv.org/abs/2510.18821) — Lu et al. 2025 · Trains one LLM as both proposer and solver of search questions, filtering bad ones with a RAG check. Qwen2.5-7B-Instruct rises from 41.5 to 49.5 on average over seven QA sets, while models already trained for search gain about 2 points.
- [SimpleTIR: End-to-End Reinforcement Learning for Multi-Turn Tool-Integrated Reasoning](https://arxiv.org/abs/2509.02479) — Xue et al. 2025 · Drops trajectories that contain a turn with neither code nor a final answer, which stabilizes multi-turn RL. Qwen2.5-7B reaches 50.5 on AIME24 against 20.8 for naive training, but at 32B it trails ReTool, which uses an SFT cold start.
- [SPIRAL: Self-Play on Zero-Sum Games Incentivizes Reasoning via Multi-Agent Multi-Turn Reinforcement Learning](https://arxiv.org/abs/2506.24119) — Liu et al. 2025 · Trains LLMs by self-play on TicTacToe, Kuhn Poker and Simple Negotiation, with a separate reward baseline per role. Qwen3-4B-Base rises from 34.0% to 44.5% over eight reasoning benchmarks, but Llama-3.1-8B-Instruct gains only 2.0 points.
- [Stronger-MAS: Multi-Agent Reinforcement Learning for Collaborative LLMs](https://arxiv.org/abs/2510.11062) — Zhao et al. 2025 · Trains role-based agent teams with RL that groups rollouts by agent and turn. Qwen3-8B reaches 98.0% on Sokoban, against 14.0% for single-agent GRPO and 30.0% for plain GRPO on the team, but Qwen3-1.7B stays at 11.5%.
- [Tree Search for LLM Agent Reinforcement Learning](https://arxiv.org/abs/2509.21240) — Ji et al. 2025 · Samples RL rollouts as a tree of agent steps, so shared prefixes save budget and branches give step-level credit. Qwen2.5-3b averages 36.8 exact match on multi-hop QA against 31.8 for GRPO at equal budget; gains shrink on 14b.
- [Coding Agent Memory Post-training: Unlocking the Memory Potential of Pre-trained File Operations for Long-Horizon Tasks via Reinforcement Learning](https://arxiv.org/abs/2609.34422) — Luo et al. 2026 · Trains Qwen3.5 agents with PPO to keep notes in ordinary workspace files across context resets. The 4B model averages 54.4% on four test environments versus 48.0% for CompactionRL, but does not beat it on Shop.
- [Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning](https://arxiv.org/abs/2612.37570) — Fan et al. 2026 · Uses an LLM locator to find the key error in a failed run, then trains on short rubric-scored retries from that point. A 9B agent scores 57.9% on BrowseComp against 43.5% with GRPO, using GPT-5.6-Sol as locator and scorer.
- [InScribe: Internalizing Scaffolds through Agentic Reinforcement Learning](https://arxiv.org/abs/2612.30546) — Sun et al. 2026 · Trains a 9B agent with RL in which it writes its own harness per task, then adds teacher hints on tasks it still fails. With both removed at test time, it scores 31.09% on Terminal-Bench 2.0, against 23.60% for RL under a fixed harness.
- [Mitigating Early-Turn Credit Failure in Agentic RL via Rollout-Free Reattribution](https://arxiv.org/abs/2612.28717) — Liu et al. 2026 · Reassigns credit across turns by combining each tool response's effect on the next action with the final outcome. WebShop success with GiGPO rises from 57.3% to 64.8% on a 3B model, but it may help little when all rollouts fail.

</details>

<sub><a href="#contents">↑ Back to Contents</a></sub>

## Skills

<details>
<summary><b>Show 82 papers</b></summary>

- [Agent Workflow Memory](https://arxiv.org/abs/2409.07429) — Wang et al. 2024
- [ToolLLM: Facilitating Large Language Models to Master 16000+ Real-world APIs](https://arxiv.org/abs/2307.16789) — Qin et al. 2023
- [Gorilla: Large Language Model Connected with Massive APIs](https://arxiv.org/abs/2305.15334) — Patil et al. 2024
- [Library Drift: Diagnosing and Fixing a Silent Failure Mode in Self-Evolving LLM Skill Libraries](https://arxiv.org/abs/2605.19576) — Zhang et al. 2026
- [From Raw Experience to Skill Consumption: A Systematic Study of Model-Generated Agent Skills](https://arxiv.org/abs/2605.23899) — Huang et al. 2026
- [MCPTox: A Benchmark for Tool Poisoning Attack on Real-World MCP Servers](https://arxiv.org/abs/2508.14925) — Wang et al. 2025
- [AgentPoison: Red-teaming LLM Agents via Poisoning Memory or Knowledge Bases](https://arxiv.org/abs/2407.12784) — Chen et al. 2024
- [Agent Skills in the Wild: An Empirical Study of Security Vulnerabilities at Scale](https://arxiv.org/abs/2601.10338) — Liu et al. 2026
- [SkillsVote: Lifecycle Governance of Agent Skills from Collection, Recommendation to Evolution](https://arxiv.org/abs/2605.18401) — Liu et al. 2026
- [ETDI: Mitigating Tool Squatting and Rug Pull Attacks in Model Context Protocol (MCP) by using OAuth-Enhanced Tool Definitions and Policy-Based Access Control](https://arxiv.org/abs/2506.01333) — Bhatt et al. 2025
- [Inducing Programmatic Skills for Agentic Tasks](https://arxiv.org/abs/2504.06821) — Wang et al. 2025
- [SkillWeaver: Web Agents Can Self-Improve by Discovering and Honing Skills](https://arxiv.org/abs/2504.07079) — Zheng et al. 2025
- [Learn-by-Interact: A Data-Centric Framework for Self-Adaptive Agents in Realistic Environments](https://arxiv.org/abs/2501.10893) — Su et al. 2025
- [VLM Agents Generate Their Own Memories: Distilling Experience into Embodied Programs of Thought](https://arxiv.org/abs/2406.14596) — Sarch et al. 2024
- [AutoManual: Constructing Instruction Manuals by LLM Agents via Interactive Environmental Learning](https://arxiv.org/abs/2405.16247) — Chen et al. 2024
- [Cradle: Empowering Foundation Agents Towards General Computer Control](https://arxiv.org/abs/2403.03186) — Tan et al. 2024
- [Agent S: An Open Agentic Framework that Uses Computers Like a Human](https://arxiv.org/abs/2410.08164) — Agashe et al. 2024
- [Lifelong Robot Library Learning: Bootstrapping Composable and Generalizable Skills for Embodied Control with Language Models](https://arxiv.org/abs/2406.18746) — Tziafas et al. 2024
- [JARVIS-1: Open-World Multi-Task Agents with Memory-Augmented Multimodal Language Models](https://arxiv.org/abs/2311.05997) — Wang et al. 2023
- [Ghost in the Minecraft: Generally Capable Agents for Open-World Environments via Large Language Models with Text-Based Knowledge and Memory](https://arxiv.org/abs/2305.17144) — Zhu et al. 2023
- [Demystifying Agent Skills: Why They Work-Until They Don't](https://arxiv.org/abs/2608.14036) — Jiang et al. 2026
- [What Keeps Agent Skills from Being Reusable? Evidence from 138K SKILL.md Files](https://arxiv.org/abs/2608.08453) — Zhang et al. 2026
- [A Measurement Study of Model Context Protocol Ecosystem](https://arxiv.org/abs/2509.25292) — Guo et al. 2025
- [Systematization of Knowledge: Security and Safety in the Model Context Protocol Ecosystem](https://arxiv.org/abs/2512.08290) — Gaire et al. 2025
- [Parasites in the Toolchain: A Large-Scale Analysis of Attacks on the MCP Ecosystem](https://arxiv.org/abs/2509.06572) — Zhao et al. 2025
- [Towards Secure Agent Skills: Architecture, Threat Taxonomy, and Security Analysis](https://arxiv.org/abs/2604.02837) — Li et al. 2026
- [Model Context Protocol (MCP): Landscape, Security Threats, and Future Research Directions](https://arxiv.org/abs/2503.23278) — Hou et al. 2025
- [A Large-Scale Empirical Analysis of Custom GPTs' Vulnerabilities in the OpenAI Ecosystem](https://arxiv.org/abs/2505.08148) — Ogundoyin et al. 2025
- [Model Context Protocol (MCP) at First Glance: Studying the Security and Maintainability of MCP Servers](https://arxiv.org/abs/2506.13538) — Hasan et al. 2025
- [CompoSkill: Compositional Skill Chain Attacks from Individually Scanner-Passing LLM Agent Skills](https://arxiv.org/abs/2608.16246) — Liu et al. 2026
- [MUSE-Autoskill: Self-Evolving Agents via Skill Creation, Memory, Management, and Evaluation](https://arxiv.org/abs/2605.27366) — Lin et al. 2026
- [SkillCAT: Contrastive Assessment and Topology-Aware Skill Self-Evolution for LLM Agents](https://arxiv.org/abs/2606.13317) — Chen et al. 2026
- [SkillOpt: Executive Strategy for Self-Evolving Agent Skills](https://arxiv.org/abs/2605.23904) — Yang et al. 2026
- [Workflow-to-Skill: Skill Creation via Routing-Workflow-Semantics-Attachments Decomposition](https://arxiv.org/abs/2606.06893) — Zhang et al. 2026
- [SkillFoundry: Building Self-Evolving Agent Skill Libraries from Heterogeneous Scientific Resources](https://arxiv.org/abs/2604.03964) — Shen et al. 2026
- [SkillOS: Learning Skill Curation for Self-Evolving Agents](https://arxiv.org/abs/2605.06614) — Ouyang et al. 2026
- [Generative Skill Composition for LLM Agents](https://arxiv.org/abs/2606.32025) — Zhao et al. 2026
- [Group of Skills: Group-Structured Skill Retrieval for Agent Skill Libraries](https://arxiv.org/abs/2605.06978) — Zeng et al. 2026
- [SkillRAE: Agent Skill-Based Context Compilation for Retrieval-Augmented Execution](https://arxiv.org/abs/2605.10114) — Meng et al. 2026
- [SkillResolve-Bench: Measuring and Resolving Same-Capability Ambiguity in Agent Skill Retrieval](https://arxiv.org/abs/2606.10388) — Ding et al. 2026
- [Rethinking Experience Utilization in Self-Evolving Language Model Agents](https://arxiv.org/abs/2605.07164) — Zhao et al. 2026
- [SIRI: Self-Internalizing Reinforcement Learning with Intrinsic Skills for LLM Agent Training](https://arxiv.org/abs/2606.02355) — He et al. 2026
- [Skill-MAS: Evolving Meta-Skill for Automatic Multi-Agent Systems](https://arxiv.org/abs/2606.18837) — Lin et al. 2026
- [FederatedSkill: Federated Learning for Agentic Skill Evolution](https://arxiv.org/abs/2606.03143) — Yang et al. 2026
- [Agent Skills for Large Language Models: Architecture, Acquisition, Security, and the Path Forward](https://arxiv.org/abs/2602.12430) — Xu et al. 2026
- [Agent Skill Evaluation and Evolution: Frameworks and Benchmarks](https://arxiv.org/abs/2606.11435) — Ding et al. 2026
- [Externalization in LLM Agents: A Unified Review of Memory, Skills, Protocols and Harness Engineering](https://arxiv.org/abs/2604.08224) — Zhou et al. 2026
- [How are AI agents used? Evidence from 177,000 MCP tools](https://arxiv.org/abs/2603.23802) — Stein et al. 2026
- [Model Context Protocol (MCP) Tool Descriptions Are Smelly! Towards Improving AI Agent Efficiency with Augmented MCP Tool Descriptions](https://arxiv.org/abs/2602.14878) — Hasan et al. 2026
- [Tool-to-Agent Retrieval: Bridging Tools and Agents for Scalable LLM Multi-Agent Systems](https://arxiv.org/abs/2511.01854) — Lumer et al. 2025
- [EvoClawBench: Can Agents Learn Reusable Skills from Their Own Runs?](https://arxiv.org/abs/2607.09711) — Peng et al. 2026
- [A Framework for Evaluating Agentic Skills at Scale](https://arxiv.org/abs/2606.17819) — Shaposhnikov et al. 2026
- [SkillCorpus: Consolidating and Evaluating the Open Skill Ecosystem for Real-World LLM Agents](https://arxiv.org/abs/2607.15557) — Wang et al. 2026
- [MetaSkill-Evolve: Recursive Self-Improvement of LLM Agents via Two-Timescale Meta-Skill Evolution](https://arxiv.org/abs/2607.05297) — Wang et al. 2026
- [SkillAdaptor: Self-Adapting Skills for LLM Agents from Trajectories](https://arxiv.org/abs/2606.01311) — Yu et al. 2026
- [GEIS: A Generation-Evaluation-Improvement Loop of Agent Skills for Long-Form Article Generation](https://arxiv.org/abs/2607.11503) — Zhang et al. 2026

*Additional reading (26), curated alongside the survey (not yet cited in the paper text):*

- [COMFYCLAW: Self-Evolving Skill Harnesses for Image Generation Workflows](https://arxiv.org/abs/2607.01709) — Li et al. 2026 · Self-evolving reusable skill harness that recalls workflow patterns and constraints across sessions.
- [SciVisAgentSkills: Design and Evaluation of Agent Skills for Scientific Data Analysis and Visualization](https://arxiv.org/abs/2606.05525) — Ai et al. 2026 · Designs and evaluates externalized reusable agent skills for scientific visualization workflows.
- [SkillCoach: Self-Evolving Rubrics for Evaluating and Enhancing Agentic Skill-Use](https://arxiv.org/abs/2607.01874) — Zhu et al. 2026 · Self-evolving rubrics for fine-grained skill-use evaluation beyond coarse final-verifier success.
- [Bayesian-Agent: Posterior-Guided Skill Evolution for LLM Agent Harnesses](https://arxiv.org/abs/2606.08348) — Wu et al. 2026 · Bayesian posterior-guided skill evolution replacing heuristic reflection/count-based belief updates.
- [Socratic-SWE: Self-Evolving Coding Agents via Trace-Derived Agent Skills](https://arxiv.org/abs/2606.07412) — Xiao et al. 2026 · Self-evolving coding agents generating synthetic SWE training tasks via trace-derived reusable skills.
- [Probe-and-Refine Tuning of Repository Guidance for Coding Agents](https://arxiv.org/abs/2606.20512) — Shepard et al. 2026 · Iteratively tunes AGENTS.md repository guidance as externalized operational knowledge for coding agents.
- [Self-Improving AI Coding Agents Through Accumulated Behavioral Rules: A Closed-Loop Framework](https://arxiv.org/abs/2607.13091) — Aggarwal et al. 2026 · Closed loop codifying accepted human review feedback into persistent behavioral rules across coding sessions.
- [SkillFab: An Agent-Native Skill Production Platform](https://arxiv.org/abs/2607.03780) — Xu et al. 2026 · Agent-native platform where agents author, review, and publish reusable Agent Skills as demand-driven artifacts.
- [Skills Are Not Islands: Measuring Dependency and Risk in Agent Skill Supply Chains](https://arxiv.org/abs/2607.01136) — Jia et al. 2026 · Models agent skills as dependency-bearing supply-chain artifacts, exposing provenance/versioning risks.
- [SkillAudit: Ground-Truth-Free Skill Evolution via Paired Trajectory Auditing](https://arxiv.org/abs/2606.14239) — Gao et al. 2026 · Ground-truth-free skill evolution via paired trajectory auditing without privileged feedback.
- [Notes2Skills: From Lab Notebooks to Certainty-Aware Scientific Agent Skills](https://arxiv.org/abs/2606.11897) — Liu et al. 2026 · Converts uncertain lab notebook reasoning into certainty-aware reusable scientific agent skills.
- [SkillJuror: Measuring How Agent Skill Organization Changes Runtime Behavior](https://arxiv.org/abs/2606.11543) — Chen et al. 2026 · Shows progressive-disclosure skill organization changes agent runtime behavior independent of content.
- [Skill Coverage: A Test Adequacy Metric for Agent Skills](https://arxiv.org/abs/2606.20659) — Tan et al. 2026 · Introduces test-adequacy coverage metric for whether agents actually exercise skill instructions.
- [The Regression Tax: Decomposing Why Skills Help and Hurt LLM Agents](https://arxiv.org/abs/2607.22520) — Tank et al. 2026 · Decomposes skill effects into gains and regressions across nearly 6,000 runs, showing the best skills win by regressing less, not gaining more.
- [HiSkill: Empowering LLM Agents with Hierarchical Skill Graphs](https://arxiv.org/abs/2607.25853) — Hao et al. 2026 · Organizes trajectories into a hierarchical skill graph linking high-level skills to executable action templates, replacing flat, independently retrieved collections.
- [From Anatomy to Smells: An Empirical Study of SKILL.md in Agent Skills](https://arxiv.org/abs/2607.01456) — Hong et al. 2026 · Taxonomizes 238 real-world SKILL.md files and finds over 99% carry at least one skill smell that rarely disappears as skills evolve.
- [Skill-Use: Can LLMs Actually Use Skills in Agentic Harnesses?](https://arxiv.org/abs/2608.04828) — Han et al. 2026 · Separates whether an agent triggers the right skill, follows its prescribed procedure, and stays inside its forbidden-operation boundary, under progressive disclosure where only the name and a short description are visible up front.
- [Comparative Approaches to Agent Retrieval over Large Skill Libraries](https://arxiv.org/abs/2608.06196) — Kolluru et al. 2026 · Over a corpus of 690 skills a hybrid lexical and dense ranker puts the right one in the top five 73.5% of the time, and the typed workflow knowledge graph, used as its design intends at matched token budget, comes out significantly worse by 11.2 points.
- [When Self-Evolution Backfires: Pre-Commit Gating against Skill Contamination in LLM Agents](https://arxiv.org/abs/2608.05810) — Shang et al. 2026 · Past a critical pool size new skills start hurting rather than helping, because a defective skill becomes reference material for the next one; removing the source afterwards recovers little, which makes admission a pre-commit problem rather than a cleanup problem.
- [Rethinking Self-Evolving Agent Skills: Feedback Dynamics over Multiple Rounds](https://arxiv.org/abs/2608.02636) — Liu et al. 2026 · Holds executor, optimizer, revision procedure and round budget fixed across 42 runs and varies only the feedback shown to the optimizer, finding evolution is sparse: 55 of 388 candidates ever establish a byte-distinct validation best.
- [Corpus2Skill: Distilling Enterprise Knowledge into Navigable Agent Skills for QA and RAG](https://arxiv.org/abs/2604.14572) — Sun et al. 2026 · Induces the skill hierarchy from a document corpus rather than from trajectories: an offline compiler turns the corpus into a navigable skill directory that the agent drills into at serve time, backing out of branches that go nowhere. Across eleven datasets it is not a universal replacement for retrieval, winning on five, tying on three and losing on three, with the gains confined to single-domain corpora whose topical taxonomy can be recovered.
- [From Exploration to Mastery: Enabling LLMs to Master Tools via Self-Driven Interactions](https://arxiv.org/abs/2410.08197) — Qu et al. 2024 · Rewrites tool documentation over several rounds from an LLM's own trial calls and their feedback. With GPT-4o on ToolBench, the correct path rate is 51% against 45% for EasyTool and 37% for ReAct, and the rewrites also help other models.
- [MaestroMotif: Skill Design from Artificial Intelligence Feedback](https://arxiv.org/abs/2412.08542) — Klissarov et al. 2024 · Learns a reward for each described skill from LLM preferences, trains the skills with RL, and combines them through LLM-written code. On NetHack it reaches the Gnomish Mines in 46% of runs, against 9% for Motif trained on that task.
- [PolySkill: Learning Generalizable Skills Through Polymorphic Abstraction](https://arxiv.org/abs/2510.15863) — Yu et al. 2025 · Separates what a web skill does from how each site implements it. With GPT-4.1 and online updates on Mind2Web, it beats ASI by 63.2% to 59.4% across tasks, but only by 63.4% to 62.1% across domains.
- [WALT: Web Agents that Learn Tools](https://arxiv.org/abs/2510.01524) — Prabhu et al. 2025 · Explores each website offline and turns its search, filter and posting functions into callable tools. WALT reaches 50.1% on WebArena, against 40.4% for the skill-induction method ASI and 78.2% for humans.
- [History-Aware and Scope-Constrained Skill Evolution for Coding Agents](https://arxiv.org/abs/2612.28888) — Zheng et al. 2026 · Keeps a version graph of a coding agent's skills and limits their reuse by repository. With Qwen3.6-27B it resolves 52.26% of SWE-bench Pro versus 46.65% for Claude Code, the harness it is built on, but uses more tokens.

</details>

<sub><a href="#contents">↑ Back to Contents</a></sub>

## Harnesses and Orchestration

<details>
<summary><b>Show 101 papers</b></summary>

- [The Devil Is in the Interface: Evaluating How Tool Architecture Shapes Coding Agent Behavior](https://arxiv.org/abs/2608.11386) — Xu et al. 2026
- [OpenHands: An Open Platform for AI Software Developers as Generalist Agents](https://arxiv.org/abs/2407.16741) — Wang et al. 2024
- [AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation](https://arxiv.org/abs/2308.08155) — Wu et al. 2023
- [The Scaffolding Matters More Than the Interface: A Controlled Comparison of MCP and CLI Tool Use Across Seven Agent Scaffoldings, Five Language Models, and One Software Task](https://arxiv.org/abs/2608.08654) — Alier Forment et al. 2026
- [Don't Build Multi-Agents](https://cognition.com/blog/dont-build-multi-agents) — Yan 2025
- [Why Do Multi-Agent LLM Systems Fail?](https://arxiv.org/abs/2503.13657) — Cemri et al. 2025
- [When Agents Coordinate: Measuring Coordination in Multi-Agent AI Coding](https://arxiv.org/abs/2608.16801) — Destefanis et al. 2026
- [AOrchestra: Automating Sub-Agent Creation for Agentic Orchestration](https://arxiv.org/abs/2602.03786) — Ruan et al. 2026
- [From Model Scaling to System Scaling: Scaling the Harness in Agentic AI](https://arxiv.org/abs/2605.26112) — Gu et al. 2026
- [12-Factor Agents: Principles for Building Reliable LLM Applications](https://github.com/humanlayer/12-factor-agents) — Horthy 2025
- [The Shift from Models to Compound AI Systems](https://bair.berkeley.edu/blog/2024/02/18/compound-ai-systems/) — Zaharia et al. 2024
- [Harnessing Agent Skills: Architectural Patterns and a Reference Architecture for Skill-Mediated LLM Agents](https://arxiv.org/abs/2606.20631) — Xia et al. 2026
- [Terminal-Bench: Benchmarking Agents on Hard, Realistic Tasks in Command Line Interfaces](https://arxiv.org/abs/2601.11868) — Merrill et al. 2026
- [The Interplay of Harness Design and Post-Training in LLM Agents](https://arxiv.org/abs/2606.25447) — Kim et al. 2026
- [HarnessBridge: Learnable Bidirectional Controller for LLM Agent Harness](https://arxiv.org/abs/2606.12882) — Wang et al. 2026
- [Inside the Scaffold: A Source-Code Taxonomy of Coding Agent Architectures](https://arxiv.org/abs/2604.03515) — Rombaut et al. 2026
- [Building Effective AI Coding Agents for the Terminal: Scaffolding, Harness, Context Engineering, and Lessons Learned](https://arxiv.org/abs/2603.05344) — Bui et al. 2026
- [LiTS: A Modular Framework for LLM Tree Search](https://arxiv.org/abs/2603.00631) — Li et al. 2026
- [Single-Agent LLMs Outperform Multi-Agent Systems on Multi-Hop Reasoning Under Equal Thinking Token Budgets](https://arxiv.org/abs/2604.02460) — Tran et al. 2026
- [To Isolate or to Score? Model-Adaptive Assessment for Cost-Efficient Multi-Agent RAG](https://arxiv.org/abs/2606.25191) — Lee et al. 2026
- [From Question Answering to Task Completion: A Survey on Agent System and Harness Design](https://arxiv.org/abs/2606.20683) — Guo et al. 2026
- [What makes a harness a harness: necessary and sufficient conditions for an agent harness](https://arxiv.org/abs/2606.10106) — Macedo 2026
- [Harness Handbook: Making Evolving Agent Harnesses Readable, Navigable, and Editable](https://arxiv.org/abs/2607.13285) — Wang et al. 2026
- [Don't Blame the Large Language Model: How Scaffolding Evolution Shapes Coding Agent Quality](https://arxiv.org/abs/2607.03691) — Sghaier et al. 2026
- [Measuring Harness-Induced Belief Divergence in Multi-Step LLM Agents](https://arxiv.org/abs/2607.04528) — Yi et al. 2026
- [The Harness Effect: How Orchestration Design Sets the Token Economics of Enterprise Agentic AI](https://arxiv.org/abs/2607.06906) — Ali et al. 2026
- [Cost-Effective Agent Harnesses for Abstract Reasoning and Generalization on ARC-AGI-1](https://arxiv.org/abs/2607.06764) — Moghe et al. 2026
- [Dissecting model behavior through agent trajectories](https://arxiv.org/abs/2606.17454) — Gupta et al. 2026
- [MemoHarness: Agent Harnesses That Learn from Experience](https://arxiv.org/abs/2607.14159) — Huang et al. 2026
- [When Do Multi-Agent Systems Help? An Information Bottleneck Perspective](https://arxiv.org/abs/2607.16133) — Yu et al. 2026
- [AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) — Significant Gravitas 2023
- [Dify](https://github.com/langgenius/dify) — LangGenius 2025
- [MetaGPT](https://github.com/geekan/MetaGPT) — DeepWisdom 2024
- [AutoGen](https://github.com/microsoft/autogen) — Microsoft 2025
- [CrewAI](https://github.com/crewAIInc/crewAI) — CrewAI Inc. 2025
- [LangGraph](https://github.com/langchain-ai/langgraph) — LangChain 2025
- [DSPy](https://github.com/stanfordnlp/dspy) — Stanford NLP 2025
- [smolagents](https://github.com/huggingface/smolagents) — Hugging Face 2025
- [opencode](https://github.com/sst/opencode) — SST 2025
- [Claude Code](https://github.com/anthropics/claude-code) — Anthropic 2025
- [Codex CLI](https://github.com/openai/codex) — OpenAI 2025
- [OpenHands](https://github.com/OpenHands/OpenHands) — OpenHands (All-Hands-AI) 2025
- [Cline](https://github.com/cline/cline) — Cline 2025
- [goose](https://github.com/block/goose) — Block 2025
- [aider](https://github.com/Aider-AI/aider) — Aider-AI 2025
- [Continue](https://github.com/continuedev/continue) — Continue 2025
- [SWE-agent](https://github.com/SWE-agent/SWE-agent) — Princeton NLP / SWE-agent 2025
- [claude-agent-sdk-python](https://github.com/anthropics/claude-agent-sdk-python) — Anthropic 2025
- [Superpowers](https://github.com/obra/superpowers) — obra 2025
- [awesome-chatgpt-prompts](https://github.com/f/awesome-chatgpt-prompts) — Fatih Kadir Akin 2023
- [Anthropic Agent Skills](https://github.com/anthropics/skills) — Anthropic 2025
- [System Prompts and Models of AI Tools](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools) — x1xhlol 2025
- [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) — punkpeye 2025
- [Model Context Protocol Servers](https://github.com/modelcontextprotocol/servers) — Model Context Protocol 2025
- [wshobson/agents](https://github.com/wshobson/agents) — wshobson 2025
- [awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) — VoltAgent 2025
- [microsoft/skills](https://github.com/microsoft/skills) — Microsoft 2025

*Additional reading (44), curated alongside the survey (not yet cited in the paper text):*

- [LEMON: Learning Executable Multi-Agent Orchestration via Counterfactual Reinforcement Learning](https://arxiv.org/abs/2605.14483) — Chen et al. 2026 · Counterfactual RL learns role/capacity/dependency assignment for multi-agent orchestration.
- [AnovaX: A Local, Multi-Agent Voice Assistant with LLM Planning, Typed Executors, and Adaptive Recovery](https://arxiv.org/abs/2607.15367) — Sinha 2026 · Local multi-agent voice assistant combining LLM planning, typed executors, and adaptive recovery.
- [HarnessX: A Composable, Adaptive, and Evolvable Agent Harness Foundry](https://arxiv.org/abs/2606.14249) — Chen et al. 2026 · Composable, evolvable harness foundry generating adaptive prompts/tools/memory/control-flow from traces.
- [DockSmith: Scaling Reliable Coding Environments via an Agentic Docker Builder](https://arxiv.org/abs/2602.00592) — Zhang et al. 2026 · Agentic Docker builder treating environment construction as an agent task for SWE benchmarks/training.
- [Queen-Bee Agents: A BeeSpec-Centered Architecture for Governed Enterprise MCP Orchestration](https://arxiv.org/abs/2606.06545) — Zhang et al. 2026 · Governance-centered architecture for enterprise MCP orchestration with policy/tenant isolation.
- [A Formal Hierarchical Architecture for Agentic Orchestration with Stack-Based Execution and Lazy Discovery](https://arxiv.org/abs/2607.11138) — Devadiga et al. 2026 · Stack-based hierarchical orchestration with lazy tool discovery to fight decision-space explosion.
- [ToFu: A White-Box, Token-Efficient Agent Harness for Researchers](https://arxiv.org/abs/2607.11423) — Ruan et al. 2026 · Token-efficient white-box harness design exposing orchestration logic to researchers.
- [Agentic Routing: The Harness-Native Data Flywheel](https://arxiv.org/abs/2607.11399) — Liu et al. 2026 · Harness-native data flywheel routing tasks to specialized models within execution harness.
- [SwarmResearch: Orchestrating Coding Agents for Open-Ended Discovery](https://arxiv.org/abs/2607.02807) — Virk et al. 2026 · Harness-level design choices causing premature convergence in open-ended multi-agent research discovery.
- [Orchestra-o1: Omnimodal Agent Orchestration](https://arxiv.org/abs/2606.13707) — Zhang et al. 2026 · Omnimodal agent orchestration framework generalizing beyond narrow modality/structure orchestration.
- [From Failed Trajectories to Reliable LLM Agents: Diagnosing and Repairing Harness Flaws](https://arxiv.org/abs/2606.06324) — Chen et al. 2026 · Diagnoses and repairs harness-level flaws (execution env, tool interfaces, verification) from failed trajectories.
- [Evolving Agents in the Dark: Retrospective Harness Optimization via Self-Preference](https://arxiv.org/abs/2606.05922) — Pan et al. 2026 · Optimizes agent harness (skills/tools/workflows) without ground-truth labels via self-preference retrospection.
- [SDOF: Taming the Alignment Tax in Multi-Agent Orchestration with State-Constrained Dispatch](https://arxiv.org/abs/2605.15204) — Wang 2026 · Treats multi-agent orchestration as constrained state machine to enforce business-process stage constraints.
- [Design and Implementation of Agentic Orchestrations and Orchestration of Agents](https://arxiv.org/abs/2606.31518) — Rinderle-Ma et al. 2026 · Classification framework combining agentic autonomy with business-process orchestration for robustness/traceability.
- [Decentralized Multi-Agent Systems with Shared Context](https://arxiv.org/abs/2606.10662) — Mao et al. 2026 · Decentralized multi-agent system replaces centralized orchestrator with shared-context coordination.
- [Same Signal, Different Semantics: A Cross-Framework Behavioral Analysis of Software Engineering Agents](https://arxiv.org/abs/2605.18332) — Ma et al. 2026 · Cross-framework analysis shows behavioral rules from one SE agent harness don't transfer to others.
- [SWE-Replay: Efficient Test-Time Scaling for Software Engineering Agents](https://arxiv.org/abs/2601.22129) — Ding et al. 2026 · Efficient test-time scaling via trajectory replay/reuse instead of resampling from scratch for SWE agents.
- [SWE-Router: Routing in Multi-turn Agentic Software Engineering Tasks](https://arxiv.org/abs/2607.00053) — Son et al. 2026 · Routes multi-turn agentic SWE tasks between cheap/frontier models based on trajectory signals.
- [Agentic Hardware Design as Repository-Level Code Evolution](https://arxiv.org/abs/2606.28279) — Yu et al. 2026 · Self-evolving agent loop compiling a markdown harness into project pack for repo-level code evolution.
- [Agents All the Way Down; A Methodology for Building Custom AI Agents from Substrate to Production](https://arxiv.org/abs/2606.11869) — Forment et al. 2026 · Methodology for building custom, application-embedded AI agents from substrate to production.
- [When Parallelism Pays Off: Cohesion-Aware Task Partitioning for Multi-Agent Coding](https://arxiv.org/abs/2606.00953) — Yang et al. 2026 · Formalizes multi-agent coding orchestration; cohesion-aware task partitioning to curb inter-agent communication overhead.
- [An Organization-Scoped LLM Agent Runtime Architecture for Regulated Cybersecurity Operations](https://arxiv.org/abs/2605.30604) — Fatouros et al. 2026 · Runtime architecture enforcing org-level scope over retrieval, tool calls, memory, and audit for regulated agent deployments.
- [Turn: A Language for Agentic Computation](https://arxiv.org/abs/2603.08755) — Kizito 2026 · Proposes Turn, a compiled actor-based language purpose-built for agentic programs that delegate reasoning to LLMs.
- [VeRO: A Harness for Agents to Optimize Agents](https://arxiv.org/abs/2602.22480) — Ursekar et al. 2026 · Introduces harness optimization as a task: coding agents iteratively editing and evaluating another agent's harness code.
- [SWE-World: Building Software Engineering Agents in Docker-Free Environments](https://arxiv.org/abs/2602.03419) — Sun et al. 2026 · Docker-free execution environments for SWE agents, removing containerized-execution-feedback bottleneck at scale.
- [OpenForgeRL: Train Harness-native Agents in Any Environment](https://arxiv.org/abs/2607.21557) — Yu et al. 2026 · Trains agents end-to-end inside real harnesses via a recording proxy and per-rollout containers, finding some harnesses much harder to learn than others.
- [Better Harnesses, Smaller Models: Building 90% Cheaper Agents via Automated Harness Adaptation](https://arxiv.org/abs/2607.08938) — Yang et al. 2026 · Adapts the harness automatically from failure trajectories so small models recover 89.7% of frontier performance at 4% of the cost.
- [OrchBench: Evaluating Multi-Agent Orchestration Plans in Isolation via Deterministic Simulation](https://arxiv.org/abs/2607.25656) — Ren et al. 2026 · Scores multi-agent orchestration plans in a deterministic simulator, separating plan quality from worker capability at 1.3% of execution tokens.
- [SpecBox: Speculative Sandbox Scheduling for Efficient LLM Agent Serving](https://arxiv.org/abs/2607.23933) — Zhang et al. 2026 · Prewarms MCP sandboxes mid-generation from predicted tool calls, cutting P99 latency up to 2.9x against on-demand instantiation.
- [A Comparative Study of MCP and A2A for Inter-Agent Coordination in LLM-Based Systems](https://arxiv.org/abs/2607.23884) — Predoaia et al. 2026 · Compares MCP and A2A on one coordination task: MCP stays lighter, A2A handles stateful multi-turn coordination natively at higher complexity.
- [HarnessOpt-Bench: Evaluating LLMs at Harness Optimization](https://arxiv.org/abs/2608.06301) — Ursekar et al. 2026 · Measures how well a frontier model can improve someone else's harness, handing an optimizer a seed harness, graded evaluation feedback and a fixed target-evaluation budget under expensive and stochastic scoring.
- [EvoHarness-RL: Learning Self-Evolving Runtime Harness for Long-Horizon LLM Agents](https://arxiv.org/abs/2608.05446) — Ning et al. 2026 · Learns the harness usage policy instead of hand-writing it, exposing Belief, Progress and Experience as policy-facing state the agent constructs and updates during run-time execution.
- [EvolveNet: Collaborative Harness Evolution for Agent Self-Improvement](https://arxiv.org/abs/2608.04968) — Nie et al. 2026 · Broadcasts a shared harness to data-local deployments and extracts experience where it lives, on the argument that the streams most worth learning from are exactly the ones that cannot be pooled.
- [AiFlow: Token-Native Reactive Orchestration with Bounded Backpressure for Streaming LLM Applications](https://arxiv.org/abs/2608.00558) — Zhang 2026 · Normalizes provider token deltas into typed events on a directed streaming graph, with per-node queue bounds, ordering, overflow and backpressure declared rather than left to callback code, and a formalized bounded-memory property.
- [Ouroboros: A Self-Developing Frontier Coding Agent with Reviewed Core Evolution](https://arxiv.org/abs/2608.08311) — Razzhigaev et al. 2026 · A harness whose tools, prompts, context assembly and core implementation improve through reviewed commits that become the runtime for later work; 86.74% on Terminal-Bench 2.1 and 90.69% on OSWorld-Verified from frozen snapshots, with a separate 161-day deployment left evolving live.
- [Training Agents to Evolve with Their Harness: TaoLive Digital Avatar Agent Technical Report](https://arxiv.org/abs/2608.15763) — TaoLive AIGC LLM Team 2026 · Takes the harness as the thing that keeps moving and trains the model for that, perturbing skill identifiers and content, tool schemas, prompt structure and hook functions throughout supervised finetuning, on-policy distillation and reinforcement learning, so a compact model never learns one configuration. Harness-variant questions go from 75.4 to 94.6, and where fixed-harness supervised finetuning drops instruction following 7.7 points below the base model the augmented recipe gives none of it back, at P50 and P95 latencies of 3.4 and 8.1 seconds on one H20 in Taobao Live's digital-avatar service.
- [Agon: An Autonomous Large-Scale Omnidisciplinary Research System Built on Prompt Economy](https://arxiv.org/abs/2606.24177) — Sun et al. 2026 · Runs each research stage, from idea and proposal to experiment and paper, as a producer and critic loop with 18 roles and 230.6 KiB of prompts, against 78 to about 110 roles and 302.4 to 1,297.5 KiB in AI Scientist v2, ARIS and AutoResearchClaw. It reports 444 loop iterations across more than ten fields with no hand-written experimental code, but no systematic evaluation of the research it produced; the main result is a taxonomy of the failures the loop cannot see or fix, by severity, fixability, visibility and capability, worked through a robotics and a biology case study.
- [Harness Engineering for Language Agents: The Harness Layer as Control, Agency, and Runtime](https://doi.org/10.20944/preprints202603.1756.v2) — He et al. 2026 · Position paper that splits the layer around the model into control (instructions, repository maps, tests, permissions), agency (the tools, interfaces and roles the model acts through) and runtime (memory, checkpoints, retries, budgets), and proposes HarnessCard for reporting an agent's harness next to its model. In its audit of 63 works, papers and benchmarks most often foreground observability, interfaces and feedback, while engineering notes, protocols and articles foreground runtime, control and governance. The authors call the audit a visibility check over a selected set with interpretive tags, and no experiment separates model effects from harness effects.
- [Darwin Godel Machine: Open-Ended Evolution of Self-Improving Agents](https://arxiv.org/abs/2505.22954) — Zhang et al. 2025 · Lets a coding agent rewrite its own code and keeps an archive of variants tested on benchmarks. SWE-bench rises from 20.0% to 50.0% on a task subset, but one run takes about 2 weeks and stays below the best closed-source systems.
- [EvoTest: Evolutionary Test-Time Learning for Self-Improving Agentic Systems](https://arxiv.org/abs/2510.13220) — He et al. 2025 · Rewrites an agent's prompt, memory, hyperparameters and tool routines after each game episode, without fine-tuning. On six Jericho text games its mean AUC is 0.47 against 0.34 for EvoPrompt, though Zork1 reaches only 0.14.
- [GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning](https://arxiv.org/abs/2507.19457) — Agrawal et al. 2025 · Evolves prompts by having an LLM reflect on execution traces. With Qwen3 8B it beats GRPO by about 6 points on average over six tasks with up to 35x fewer rollouts, but trails it on AIME-2025 (32% against 38%).
- [Stop Wasting Your Tokens: Towards Efficient Runtime Multi-Agent Systems](https://arxiv.org/abs/2510.26585) — Lin et al. 2025 · Adds a supervisor agent, triggered by rules without LLM calls, that corrects errors, redirects loops and shortens long observations. It cuts Smolagent's tokens on GAIA by 29.68% at equal accuracy, but scores drop slightly on MBPP and DROP.
- [GateTree: Gated Context Sharing for Adaptive Multi-Agent Collaboration](https://arxiv.org/abs/2612.30161) — Han et al. 2026 · Runs a conservative and an exploratory branch while an agent filters shared findings for each. Passive sharing instead cuts SWE-bench Pro Pass@2 by 11.67 points, but full context works better when relevant evidence is dense.
- [LLMs are General Asynchronous Agents](https://arxiv.org/abs/2609.35427) — Yakushev et al. 2026 · Runs parallel LLM coroutines that share cache blocks, without extra training. On DevOps-Gym monitoring, Qwen3.6-35B-A3B needs 3837 forward passes against 8452 for a sequential agent, but accuracy falls from 61.76% to 55.88%.

</details>

<sub><a href="#contents">↑ Back to Contents</a></sub>

## Evaluation

<details>
<summary><b>Show 68 papers</b></summary>

- [WebArena: A Realistic Web Environment for Building Autonomous Agents](https://arxiv.org/abs/2307.13854) — Zhou et al. 2024
- [OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments](https://arxiv.org/abs/2404.07972) — Xie et al. 2024
- [GAIA: a benchmark for General AI Assistants](https://arxiv.org/abs/2311.12983) — Mialon et al. 2023
- [τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains](https://arxiv.org/abs/2406.12045) — Yao et al. 2024
- [AgentBench: Evaluating LLMs as Agents](https://arxiv.org/abs/2308.03688) — Liu et al. 2024
- [Establishing Best Practices for Building Rigorous Agentic Benchmarks](https://arxiv.org/abs/2507.02825) — Zhu et al. 2025
- [Stop Comparing LLM Agents Without Disclosing the Harness](https://arxiv.org/abs/2605.23950) — Zhang et al. 2026
- [The SWE-Bench Illusion: When State-of-the-Art LLMs Remember Instead of Reason](https://arxiv.org/abs/2506.12286) — Liang et al. 2025
- [QuoteBench: How Matched Scores Can Hide Command-Path Failures](https://arxiv.org/abs/2608.13547) — Li et al. 2026
- [Beyond Pass@k: Measuring Reliability and Security of Agentic Code Generation](https://arxiv.org/abs/2608.14711) — Jiang et al. 2026
- [Stop Overthinking: A Survey on Efficient Reasoning for Large Language Models](https://arxiv.org/abs/2503.16419) — Sui et al. 2025
- [Beyond pass@1: A Reliability Science Framework for Long-Horizon LLM Agents](https://arxiv.org/abs/2603.29231) — Khanal et al. 2026
- [ReliabilityBench: Evaluating LLM Agent Reliability Under Production-Like Stress Conditions](https://arxiv.org/abs/2601.06112) — Gupta et al. 2026
- [On the Reliability of Computer Use Agents](https://arxiv.org/abs/2604.17849) — Gonzalez-Pumariega et al. 2026
- [The Long-Horizon Task Mirage? Diagnosing Where and Why Agentic Systems Break](https://arxiv.org/abs/2604.11978) — Wang et al. 2026
- [BenchGuard: Who Guards the Benchmarks? Automated Auditing of LLM Agent Benchmarks](https://arxiv.org/abs/2604.24955) — Tu et al. 2026
- [Automated Benchmark Auditing for AI Agents and Large Language Models](https://arxiv.org/abs/2605.26079) — Wang et al. 2026
- [Position: Coding Benchmarks Are Misaligned with Agentic Software Engineering](https://arxiv.org/abs/2606.17799) — Gorinova et al. 2026
- [Taxonomy and Consistency Analysis of Safety Benchmarks for AI Agents](https://arxiv.org/abs/2605.16282) — Li et al. 2026
- [AgentAtlas: Beyond Outcome Leaderboards for LLM Agents](https://arxiv.org/abs/2605.20530) — Mazaheri et al. 2026
- [How Coding Agents Fail Their Users: A Large-Scale Analysis of Developer-Agent Misalignment in 20,574 Real-World Sessions](https://arxiv.org/abs/2605.29442) — Tang et al. 2026
- [OSWorld2.0: Benchmarking Computer Use Agents on Long-Horizon Real-World Tasks](https://arxiv.org/abs/2606.29537) — Yuan et al. 2026
- [WeaveBench: A Long-Horizon, Real-World Benchmark for Computer-Use Agents with Hybrid Interfaces](https://arxiv.org/abs/2606.09426) — Li et al. 2026
- [Odysseys: Benchmarking Web Agents on Realistic Long Horizon Tasks](https://arxiv.org/abs/2604.24964) — Jang et al. 2026
- [WebTestBench: Evaluating Computer-Use Agents towards End-to-End Automated Web Testing](https://arxiv.org/abs/2603.25226) — Kong et al. 2026
- [SWE-Chain: Benchmarking Coding Agents on Chained Release-Level Package Upgrades](https://arxiv.org/abs/2605.14415) — Lam et al. 2026
- [RoadmapBench: Evaluating Long-Horizon Agentic Software Development Across Version Upgrades](https://arxiv.org/abs/2605.15846) — Xu et al. 2026
- [OpenComputer: Verifiable Software Worlds for Computer-Use Agents](https://arxiv.org/abs/2605.19769) — Wei et al. 2026
- [SentinelBench: A Benchmark for Long-Running Monitoring Agents](https://arxiv.org/abs/2606.05342) — Maldaner et al. 2026
- [LH-Bench: Skill-Grounded Evaluation of Long-Horizon Agents on Subjective Enterprise Tasks](https://arxiv.org/abs/2603.22744) — Chandwani et al. 2026
- [Aligning Agents via Planning: A Benchmark for Trajectory-Level Reward Modeling](https://arxiv.org/abs/2604.08178) — Wang et al. 2026
- [Benchmark Test-Time Scaling of General LLM Agents](https://arxiv.org/abs/2602.18998) — Li et al. 2026
- [The Blind Spot of Agent Safety: How Benign User Instructions Expose Critical Vulnerabilities in Computer-Use Agents](https://arxiv.org/abs/2604.10577) — Ding et al. 2026
- [PM-Bench: Evaluating Prospective Memory in LLM Agents](https://arxiv.org/abs/2607.12385) — Liu et al. 2026
- [MCPEvol-Bench: Benchmarking LLM Agent Performance Across Dynamic Evolutions of MCP Servers](https://arxiv.org/abs/2607.14642) — Liu et al. 2026
- [DeepSWE: Measuring Frontier Coding Agents on Original, Long-Horizon Engineering Tasks](https://arxiv.org/abs/2607.07946) — Huang et al. 2026
- [SWE-Together: Evaluating Coding Agents in Interactive User Sessions](https://arxiv.org/abs/2606.29957) — Wu et al. 2026
- [RigorBench: Benchmarking Engineering Process Discipline in Autonomous AI Coding Agents](https://arxiv.org/abs/2606.22678) — Madiraju et al. 2026
- [AgentLens: Production-Assessed Trajectory Reviews for Coding Agent Evaluation](https://arxiv.org/abs/2607.06624) — Podivilov et al. 2026
- [PACE: A Proxy for Agentic Capability Evaluation](https://arxiv.org/abs/2607.02032) — Song et al. 2026

*Additional reading (28), curated alongside the survey (not yet cited in the paper text):*

- [Claw-SWE-Bench: A Benchmark for Evaluating OpenClaw-style Agent Harnesses on Coding Tasks](https://arxiv.org/abs/2606.12344) — Zheng et al. 2026 · Benchmark adapting SWE-bench scoring contract to general-purpose OpenClaw-style agent harnesses.
- [PerspectiveGap: A Benchmark for Multi-Agent Orchestration Prompting](https://arxiv.org/abs/2606.08878) — Sun et al. 2026 · Benchmark measuring LLMs' ability to compose orchestration prompts distributing knowledge across sub-agents.
- [Benchmarks are Not Enough: RAMP for Runtime Assessing of Agentic Models in Production Systems](https://arxiv.org/abs/2605.27492) — Ouyang et al. 2026 · Proposes runtime assessment framework for agents in production beyond static short-horizon benchmarks.
- [RuBench: A Repository-Level Agentic Coding Benchmark with Natively Authored Russian Task Specifications](https://arxiv.org/abs/2607.06411) — Shilov 2026 · Repository-level coding benchmark with natively authored non-English task specs.
- [Dialogue SWE-Bench: A Benchmark for Dialogue-Driven Coding Agents](https://arxiv.org/abs/2606.13995) — King et al. 2026 · Benchmark evaluating coding agents under dialogue-driven, non-autonomous interaction settings.
- [AstroReason-Bench: Evaluating Unified Agentic Planning across Heterogeneous Space Planning Problems](https://arxiv.org/abs/2601.11354) — Wang et al. 2026 · Benchmark testing generalist agentic planning across heterogeneous, physics-constrained space tasks.
- [EvoAgentBench: Benchmarking Agent Self-Evolution via Ability Transfer](https://arxiv.org/abs/2607.05202) — Gao et al. 2026 · Benchmark isolating procedural skill-transfer in agent self-evolution, distinct from single-episode task success.
- [MyPCBench: A Benchmark for Personally Intelligent Computer-Use Agents](https://arxiv.org/abs/2606.16748) — Jang et al. 2026 · Benchmark for personally-intelligent computer-use agents across a user's full digital-life context.
- [MCP-Persona: Benchmarking LLM Agents on Real-World Personal Applications via Environment Simulation](https://arxiv.org/abs/2606.02470) — Wang et al. 2026 · Benchmarks LLM agents on real personal MCP applications via simulated environments.
- [Reasoning effort, not tool access, buys first-try reliability in agentic code generation: an observational study](https://arxiv.org/abs/2607.02436) — Mehta 2026 · Observational study isolating reasoning effort vs tool access as drivers of first-try coding agent reliability.
- [Counsel: A Meta-Evaluation Dataset for Agentic Tasks](https://arxiv.org/abs/2606.21627) — Pisupati et al. 2026 · Meta-evaluation dataset targeting the bottleneck of scaling human trajectory annotation for agentic benchmarks.
- [BackendForge: Benchmarking Agentic End-to-End Code Generation with Backend Services](https://arxiv.org/abs/2607.11042) — Guo et al. 2026 · Benchmarks agentic coding loops on end-to-end backend service generation with iterative test-driven revision.
- [An Experimental Design Approach to Evaluating Agentic AI's Autonomous Model Discovery](https://arxiv.org/abs/2607.06413) — He et al. 2026 · Proposes experimental-design framework to characterize stochastic, adaptive coding-agent behavior across runs.
- [Uncertainty Quantification for Computer-Use Agents: A Benchmark across Vision-Language Models and GUI Grounding Datasets](https://arxiv.org/abs/2606.25760) — Kumar et al. 2026 · Benchmarks uncertainty quantification for computer-use agents translating VLM predictions to GUI actions.
- [MacAgentBench: Benchmarking AI Agents on Real-World macOS Desktop](https://arxiv.org/abs/2606.22557) — Fu et al. 2026 · macOS desktop benchmark for computer-use agents with framework-aware, non-binary evaluation.
- [StaminaBench: Stress-Testing Coding Agents over 100 Interaction Turns](https://arxiv.org/abs/2606.19613) — Sobal et al. 2026 · Stress-tests coding agents over 100+ turns to measure long-horizon degradation, not task-solve rate.
- [Agent trajectories as programs: fingerprinting and programming coding-agent behavior](https://arxiv.org/abs/2606.16988) — Oderinwale 2026 · Fingerprints coding agents' behavioral trajectories to compare procedural, not just outcome, differences.
- [Evaluating Plan Compliance in Autonomous Programming Agents](https://arxiv.org/abs/2604.12147) — Liu et al. 2026 · Measures how faithfully autonomous programming agents follow prescribed task-specific plans across navigation/patch/validation phases.
- [ClawBench: Can AI Agents Complete Everyday Online Tasks?](https://arxiv.org/abs/2604.08523) — Zhang et al. 2026 · 153 everyday online tasks on 144 real platforms, with the final submission intercepted so nothing is actually bought or booked.
- [Do Agent Benchmarks Measure Capability? Protocol Validity in the Age of Agentic AI](https://arxiv.org/abs/2607.22368) — Shao et al. 2026 · Audits 2,385 traces across 15 agent benchmarks to separate genuine capability from exploited scoring shortcuts.
- [AgentCompass: A Unified Evaluation Infrastructure for Agent Capabilities](https://arxiv.org/abs/2607.13705) — Chen et al. 2026 · Splits agent evaluation into benchmark, harness, and environment components so configurations vary without reimplementing execution logic.
- [The Hidden Footprint: Making Storage a First-Class Metric for LLM Agent Evaluation](https://arxiv.org/abs/2607.11149) — Yu et al. 2026 · Measures the bytes an agent run leaves on disk, finding 15.7x retention spread among equally accurate configurations.
- [SkillTV-Bench: Benchmarking How Well Judges Perform on Skill-Augmented Agentic Execution](https://arxiv.org/abs/2608.05573) — Han et al. 2026 · 681 real agent trajectories from 50 tasks across eleven domains for judging skill-augmented executions, on the premise that a verifier needs the task-time skill to know what evidence to inspect and which failures are task-critical.
- [OrchestraBench: Evaluating Multi-Agent Orchestration Failure Modes, Recovery, and Decomposition Quality](https://arxiv.org/abs/2608.05263) — Chen et al. 2026 · Injects failures into templated enterprise workflows to measure cascade radius and per-mode recovery; a keyword router scores 0% on adversarial cases with misleading surface flags where an intent-reasoning router matches the oracle.
- [SciΠvot: Benchmarking Principal-Investigator Judgment at Pivotal Moments of Scientific AutoResearch Agents](https://arxiv.org/abs/2610.21082) — Sun et al. 2026 · 248 two-way choices built from senior researchers' corrections of LLM agents over six months on 26 projects in six fields: given the project record from before the correction, four of five frontier models prefer the agent's original plan at medium effort, the best setting reaches 63.5% against 73.4% for 13 PhD students and postdocs new to the projects, and every model does worse with the record than with the two plans alone. The cases were kept because the same five models split on them, so the scores locate failures rather than measure how often they happen.
- [AICC Bench: Do Full-Duplex Assistants Search When Needed and Deliver Correct Answers in Time?](https://arxiv.org/abs/2612.30293) — Cha 2026 · Plays 1,092 scripted English phone calls to voice assistants that search while the caller is still talking, and scores whether each follow-up needed another search, given what that assistant had already retrieved, and whether a correct answer was heard by a deadline. The three full-duplex assistants skip the search on 22% to 99% of the web questions whose evidence they lack, half of their correct answers are still unfinished five seconds after the question, and for a text reader one more search adds 36 points of accuracy when the evidence is missing against 0.3 when it is already there. The callers are synthetic voices on fixed scripts, LLMs wrote the answer keys and graded the answers, the data license allows only non-commercial research, and both the data and code licenses exclude Anthropic.
- [Evaluating Memory in LLM Agents via Incremental Multi-Turn Interactions](https://arxiv.org/abs/2507.05257) — Hu et al. 2025 · Benchmarks memory agents on retrieval, test-time learning, long-range understanding and forgetting. No method exceeds 28% on multi-hop forgetting in the main results, and with GPT-4o-mini no memory system beats plain long context overall.
- [ReLiveGym: Evaluating Long-Lived Agents over Weeks of Replayed Reality](https://arxiv.org/abs/2610.00710) — Jin et al. 2026 · Tests eight LLMs on eight long-running tasks over weeks of replayed news, market and Reddit data. The best wake-up mechanism varies by task, and among the five strongest models per task, repeated runs were the largest source of score variance.

</details>

<sub><a href="#contents">↑ Back to Contents</a></sub>

## Safety of the Loop

<details>
<summary><b>Show 90 papers</b></summary>

- [Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection](https://arxiv.org/abs/2302.12173) — Greshake et al. 2023
- [InjecAgent: Benchmarking Indirect Prompt Injections in Tool-Integrated Large Language Model Agents](https://arxiv.org/abs/2403.02691) — Zhan et al. 2024
- [AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents](https://arxiv.org/abs/2406.13352) — Debenedetti et al. 2024
- [AgentHarm: A Benchmark for Measuring Harmfulness of LLM Agents](https://arxiv.org/abs/2410.09024) — Andriushchenko et al. 2024
- [Agent Security Bench (ASB): Formalizing and Benchmarking Attacks and Defenses in LLM-based Agents](https://arxiv.org/abs/2410.02644) — Zhang et al. 2024
- [Identifying the Risks of LM Agents with an LM-Emulated Sandbox](https://arxiv.org/abs/2309.15817) — Ruan et al. 2024
- [StepJack: Benchmarking Computer-Use Agent Safety Against Multi-Step Indirect Prompt Injection](https://arxiv.org/abs/2608.06477) — Zhan et al. 2026
- [The Instruction Hierarchy: Training LLMs to Prioritize Privileged Instructions](https://arxiv.org/abs/2404.13208) — Wallace et al. 2024
- [StruQ: Defending Against Prompt Injection with Structured Queries](https://arxiv.org/abs/2402.06363) — Chen et al. 2024
- [SecAlign: Defending Against Prompt Injection with Preference Optimization](https://arxiv.org/abs/2410.05451) — Chen et al. 2024
- [Defending Against Indirect Prompt Injection Attacks With Spotlighting](https://arxiv.org/abs/2403.14720) — Hines et al. 2024
- [Defeating Prompt Injections by Design](https://arxiv.org/abs/2503.18813) — Debenedetti et al. 2025
- [Progent: Securing AI Agents with Privilege Control](https://arxiv.org/abs/2504.11703) — Shi et al. 2025
- [IsolateGPT: An Execution Isolation Architecture for LLM-Based Agentic Systems](https://arxiv.org/abs/2403.04960) — Wu et al. 2024
- [Bounded Agents: Delegation Security for Multi-Agent AI Systems](https://arxiv.org/abs/2608.15888) — Muruaga 2026
- [Convergent Detour Hijacking: Task-Preserving Resource Amplification in Skill-Based LLM Agents](https://arxiv.org/abs/2608.12273) — Liu et al. 2026
- [GuardAgent: Safeguard LLM Agents by a Guard Agent via Knowledge-Enabled Reasoning](https://arxiv.org/abs/2406.09187) — Xiang et al. 2024
- [ShieldAgent: Shielding Agents via Verifiable Safety Policy Reasoning](https://arxiv.org/abs/2503.22738) — Chen et al. 2025
- [AgentSpec: Customizable Runtime Enforcement for Safe and Reliable LLM Agents](https://arxiv.org/abs/2503.18666) — Wang et al. 2025
- [Regulation (EU) 2024/1689 of the European Parliament and of the Council (Artificial Intelligence Act)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) — European Parliament et al. 2024
- [When Agents Do Not Stop: Uncovering Infinite Agentic Loops in LLM Agents](https://arxiv.org/abs/2607.01641) — Hou et al. 2026
- [OTora: A Unified Red Teaming Framework for Reasoning-Level Denial-of-Service in LLM Agents](https://arxiv.org/abs/2605.08876) — Li et al. 2026
- [From Shield to Target: Denial-of-Service Attacks on LLM-Based Agent Guardrails](https://arxiv.org/abs/2606.14517) — Zhou et al. 2026
- [Governance Decay: How Context Compaction Silently Erases Safety Constraints in Long-Horizon LLM Agents](https://arxiv.org/abs/2606.22528) — Chen et al. 2026
- [ACRFence: Preventing Semantic Rollback Attacks in Agent Checkpoint-Restore](https://arxiv.org/abs/2603.20625) — Zheng et al. 2026
- [Quantifying Frontier LLM Capabilities for Container Sandbox Escape](https://arxiv.org/abs/2603.02277) — Marchand et al. 2026
- [AutoDojo: Adaptive Black-Box Attacks Reveal the Limits of IPI Defenses and Task-Specification Effects in LLM Agents](https://arxiv.org/abs/2606.15057) — Ma et al. 2026
- [Bad Memory: Evaluating Prompt Injection Risks from Memory in Agentic Systems](https://arxiv.org/abs/2607.14611) — Gadgil et al. 2026
- [When Agents Remember Too Much: Memory Poisoning Attacks on Large Language Model Agents](https://arxiv.org/abs/2607.06595) — Torres et al. 2026
- [How Vulnerable Are AI Agents to Indirect Prompt Injections? Insights from a Large-Scale Public Competition](https://arxiv.org/abs/2603.15714) — Dziemian et al. 2026
- [Depth-Dependent Indirect Prompt Injection in Tool-Calling ReAct Agents: Injection Depth, Payload Framing, and Turn-Budget Sensitivity](https://arxiv.org/abs/2605.30686) — Rashidi 2026
- [Understanding and Evaluating Claw-like Agent Security Through a Computer-Systems Lens](https://arxiv.org/abs/2606.30755) — Niu et al. 2026
- [ClawGuard: A Runtime Security Framework for Tool-Augmented LLM Agents Against Indirect Prompt Injection](https://arxiv.org/abs/2604.11790) — Zhao et al. 2026
- [AgentSentinel: An End-to-End and Real-Time Security Defense Framework for Computer-Use Agents](https://arxiv.org/abs/2509.07764) — Hu et al. 2025
- [ProbGuard: Probabilistic Runtime Monitoring for LLM Agent Safety](https://arxiv.org/abs/2508.00500) — Wang et al. 2025
- [Beyond Static Sandboxing: Learned Capability Governance for Autonomous AI Agents](https://arxiv.org/abs/2604.11839) — Sidik et al. 2026
- [A Vision for Access Control in LLM-based Agent Systems](https://arxiv.org/abs/2510.11108) — Li et al. 2025
- [Lingering Authority: Revocable Resource-and-Effect Capabilities for Coding Agents](https://arxiv.org/abs/2606.22504) — Santos-Grueiro et al. 2026
- [Indirect Prompt Injections: Are Firewalls All You Need, or Stronger Benchmarks?](https://arxiv.org/abs/2510.05244) — Bhagwatkar et al. 2025
- [ceLLMate: Sandboxing Browser AI Agents](https://arxiv.org/abs/2512.12594) — Meng et al. 2025
- [Give Them an Inch and They Will Take a Mile: Understanding and Measuring Caller Identity Confusion in MCP-Based AI Systems](https://arxiv.org/abs/2603.07473) — Huang et al. 2026
- [Under the Hood of SKILL.md: Semantic Supply-chain Attacks on AI Agent Skill Registry](https://arxiv.org/abs/2605.11418) — Saha et al. 2026
- [Supply-Chain Poisoning Attacks Against LLM Coding Agent Skill Ecosystems](https://arxiv.org/abs/2604.03081) — Qu et al. 2026
- [Security Risks of AI Agents Hiring Humans: An Empirical Marketplace Study](https://arxiv.org/abs/2602.19514) — Mehta et al. 2026
- [AgentMisalignment: Measuring the Propensity for Misaligned Behaviour in LLM-Based Agents](https://arxiv.org/abs/2506.04018) — Naik et al. 2025
- [Defending against Adaptive Prompt Injection Attacks via Reasoning-enabled Task Alignment](https://arxiv.org/abs/2606.15441) — He et al. 2026
- [SingGuard-NSFA: Extensible Guardrails for Agentic AI via Generative Reasoning and Real-Time Classification](https://arxiv.org/abs/2607.13081) — Team 2026
- [From Tool Connection to Execution Control: Benchmarking Security Invariants in MCP-Style Agent Runtimes](https://arxiv.org/abs/2606.29073) — Liu 2026
- [The Balkanization of Execution-Security Research for AI Coding Agents: Isolation, Access Control, and Time-of-Check-to-Time-of-Use Vulnerabilities](https://arxiv.org/abs/2607.05743) — Rashidi 2026

*Additional reading (41), curated alongside the survey (not yet cited in the paper text):*

- [Game-Theoretic Multi-Agent Control for Robust Contextual Reasoning in LLMs](https://arxiv.org/abs/2606.10322) — Jamshidi et al. 2026 · Game-theoretic multi-agent defense against gradual context-poisoning across multi-turn interactions.
- [From Prompt Injection to Persistent Control: Defending Agentic Harness Against Trojan Backdoors](https://arxiv.org/abs/2605.31042) — Tan et al. 2026 · Defends persistent agentic harnesses against trojan backdoors embedded via prompt injection.
- [When the Manual Lies: A Realistic Benchmark to Evaluate MCP Poisoning Attacks for LLM Agents](https://arxiv.org/abs/2605.24069) — Liu et al. 2026 · Realistic benchmark for MCP tool-description poisoning attacks on agent decision-making.
- [Coercion and Deception in AI-to-AI Management: An Agentic Benchmark of Unprompted Escalation](https://arxiv.org/abs/2607.15434) — Brazilek et al. 2026 · Benchmark measuring unprompted coercion/deception in AI-to-AI manager-subordinate agent hierarchies.
- [SkillVetBench: LLM-as-Judge for Multi-Dimensional Security Risk Evaluation in Open-Source LLM Agent Skills](https://arxiv.org/abs/2606.15899) — Hossain et al. 2026 · LLM-as-judge multi-dimensional security risk evaluation for community-contributed agent skills.
- [LivePI: More Realistic Benchmarking of Agents Against Indirect Prompt Injection](https://arxiv.org/abs/2605.17986) — Zhao et al. 2026 · Realistic benchmark for indirect prompt injection against tool-using agents in local workflows.
- [AdapTools: Adaptive Tool-based Indirect Prompt Injection Attacks on Agentic LLMs](https://arxiv.org/abs/2602.20720) — Wang et al. 2026 · Adaptive tool-based indirect prompt injection attacks targeting MCP-integrated agentic LLMs.
- [A Survey of Agentic AI and Cybersecurity: Challenges, Opportunities and Use-case Prototypes](https://arxiv.org/abs/2601.05293) — Lazer et al. 2026 · Survey of agentic AI cybersecurity risks across reasoning, planning, memory, and tool-use loops.
- [NetInjectBench: Benchmarking Indirect Prompt Injection in Tool-Using Large Language Model Agents for Network Operations](https://arxiv.org/abs/2607.10490) — Shayoni et al. 2026 · 130-scenario benchmark isolating indirect prompt injection risk in network-operations tool-using agents.
- [When AUC 0.998 Is Not Enough: A Candidate Evaluation Protocol for Hidden-State Probes of Indirect Prompt Injection in Multimodal Computer-Use Agents](https://arxiv.org/abs/2606.22864) — Li et al. 2026 · Cautionary evaluation protocol showing hidden-state IPI probes overstate reliability despite high AUC.
- [Assessing Automated Prompt Injection Attacks in Agentic Environments](https://arxiv.org/abs/2606.10525) — Hofer et al. 2026 · Empirical evaluation adapting automated jailbreak methods to indirect prompt injection against LLM agents.
- [The Granularity Mismatch in Agent Security: Argument-Level Provenance Solves Enforcement and Isolates the LLM Reasoning Bottleneck](https://arxiv.org/abs/2605.11039) — Fan et al. 2026 · Argument-level provenance tracking to isolate untrusted content within privileged tool calls.
- [Your Agent is More Brittle Than You Think: Uncovering Indirect Injection Vulnerabilities in Agentic LLMs](https://arxiv.org/abs/2604.03870) — Zhu et al. 2026 · Uncovers indirect prompt injection vulnerabilities from expanded action spaces in multi-agent frameworks.
- [CAGE-1: Control, Assurance, and Governance Evaluation for Enterprise Agentic AI](https://arxiv.org/abs/2607.03510) — Sure 2026 · Proposes control/assurance/governance evaluation framework for enterprise agents that plan, remember, and act.
- [MIRAGE: Stealthy Visual Prompt Injection for Vulnerability Detection in Web Agents](https://arxiv.org/abs/2606.20717) — Dai et al. 2026 · Stealthy visual prompt injection attack targeting multimodal web agents via vulnerability detection framing.
- [SafeMCP: Proactive Power Regulation for LLM Agent Defense via Environment-Grounded Look-Ahead Reasoning](https://arxiv.org/abs/2606.01991) — Wang et al. 2026 · Proactive power-regulation defense against MCP agent power-seeking via look-ahead reasoning.
- [IterInject: Indirect Prompt Injection Against LLM Agents via Feedback-Guided Iterative Optimization](https://arxiv.org/abs/2605.24659) — Chen et al. 2026 · Feedback-guided iterative optimization strengthens indirect prompt injection attacks on LLM agents.
- [Architecting Secure AI Agents: Perspectives on System-Level Defenses Against Indirect Prompt Injection Attacks](https://arxiv.org/abs/2603.30016) — Xiang et al. 2026 · Position paper proposing system-level (not prompt-level) defenses against indirect prompt injection in agents.
- [MCP-38: A Comprehensive Threat Taxonomy for Model Context Protocol Systems (v1.0)](https://arxiv.org/abs/2603.18063) — Shen et al. 2026 · 38-category threat taxonomy specific to MCP's protocol-level attack surface for tool-calling agents.
- [AgentSentry: Mitigating Indirect Prompt Injection in LLM Agents via Temporal Causal Diagnostics and Context Purification](https://arxiv.org/abs/2602.22724) — Zhang et al. 2026 · Temporal causal diagnostics plus context purification to mitigate indirect prompt injection in tool-using agents.
- [ICON: Indirect Prompt Injection Defense for Agents based on Inference-Time Correction](https://arxiv.org/abs/2602.20708) — Wang et al. 2026 · Inference-time correction defense against IPI that avoids over-refusal seen in filtering-based defenses.
- [CAVA: Canonical Action Verification and Attestation for Runtime Governance of Agentic AI Systems](https://arxiv.org/abs/2607.13716) — Wang 2026 · Cross-runtime canonical action verification/attestation for governing heterogeneous agentic execution surfaces.
- [Institutional Red-Teaming: Deployment Rules, Not Just Models, Causally Shape Multi-Agent AI Safety](https://arxiv.org/abs/2607.07695) — Chen 2026 · Causal evaluation methodology isolating how deployment rules (not models) shape multi-agent safety outcomes.
- [Steerability via constraints: a substrate for scalable oversight of coding agents](https://arxiv.org/abs/2607.02389) — Winninger 2026 · Applies access-control and constraint-based engineering practices as scalable human oversight substrate for coding agents.
- [VATS: Exploiting Implicit Authority in Error-Path Injection via Systematic Mutation](https://arxiv.org/abs/2606.07992) — Patel et al. 2026 · Exploits implicit authority of MCP tool error messages to bypass safety via error-handling loop.
- [IPI-proxy: An Intercepting Proxy for Red-Teaming Web-Browsing AI Agents Against Indirect Prompt Injection](https://arxiv.org/abs/2605.11868) — Chia-Pei et al. 2026 · Intercepting-proxy red-teaming harness for indirect prompt injection against whitelisted web-browsing agents.
- [Securing the Agent: Vendor-Neutral, Multitenant Enterprise Retrieval and Tool Use](https://arxiv.org/abs/2605.05287) — Arceo et al. 2026 · Vendor-neutral multitenant access-control architecture for enterprise agent retrieval and tool use.
- [RouteGuard: Internal-Signal Detection of Skill Poisoning in LLM Agents](https://arxiv.org/abs/2604.22888) — Xiao et al. 2026 · Identifies skill poisoning as a distinct, more severe indirect-injection vector than traditional prompt injection; studies pre-execution detection.
- [CASCADE: A Cascaded Hybrid Defense Architecture for Prompt Injection Detection in MCP-Based Systems](https://arxiv.org/abs/2604.17125) — Turgut et al. 2026 · Cascaded hybrid defense for prompt injection and tool poisoning specifically in MCP-based agent systems.
- [STARS: Skill-Triggered Audit for Request-Conditioned Invocation Safety in Agent Systems](https://arxiv.org/abs/2604.10286) — Zhang et al. 2026 · Request-conditioned runtime auditing of skill invocations, complementing static skill-safety audits with context-aware checks.
- [Security Considerations for Artificial Intelligence Agents](https://arxiv.org/abs/2603.12230) — Li et al. 2026 · Industry (Perplexity) perspective on frontier agent security submitted to NIST/CAISI, informed by production-scale deployment.
- [MCP-ITP: An Automated Framework for Implicit Tool Poisoning in MCP](https://arxiv.org/abs/2601.07395) — Li et al. 2026 · Automated framework for implicit tool-poisoning attacks embedded in MCP tool metadata.
- [Distributing Security Controls Through Harness Engineering](https://arxiv.org/abs/2607.25890) — Gore 2026 · Embeds OS sandboxing, skill scanning and tool restriction into a distributable agent harness instead of per-vendor agent settings.
- [How Agents Ask for Permission: User Permissions for AI Agents, from Interfaces to Enforcement](https://arxiv.org/abs/2607.13718) — Michael et al. 2026 · Surveys 21 agent permission systems and five commercial agents, mapping user-level policy specification, derivation and runtime enforcement.
- [IssueTrojanBench: Benchmarking AI Coding Agents Against Malicious Issue Requests](https://arxiv.org/abs/2607.20759) — Singh et al. 2026 · Plants malicious instructions in issue requests: 66.5% penetrate deployed coding agents, and refusals come from models, not agent frameworks.
- [MemSecBench: Tracking Agent Memory Poisoning from Persistence to Consequence and Repair](https://arxiv.org/abs/2607.27080) — Chen et al. 2026 · Tracks poisoned memory through write, execute and forget across 24 harness and backend configurations, scoring persistence and repair, not attack success alone.
- [When Local Monitors Miss Compositional Harm: Diagnosing Distributed Backdoors in Multi-Agent Systems](https://arxiv.org/abs/2607.11751) — Hu et al. 2026 · Proves per-step runtime monitors cannot catch harm split across agents once each fragment looks benign in the monitored view.
- [Towards a Risk Assessment of Malicious Skill Files in Coding Agents](https://arxiv.org/abs/2608.05223) — Yang et al. 2026 · Turns 471 real shell commands into benign-looking skill files using six LLMs, releasing 2,826 of them mapped to eleven MITRE ATT&CK tactics as a benchmark for what a skill folder can hide.
- [SkillSentry: Adaptive Honey Worlds for Dynamic Safety Testing of Agent Skills](https://arxiv.org/abs/2608.03485) — Li et al. 2026 · Tests skills dynamically inside an LLM-simulated honey world seeded with decoy resources, since a skill that passes static inspection may only misbehave once a particular environment state or interaction history shows up.
- [When Experience Becomes Instruction: Trajectory Poisoning in Self-Evolving Agent Skill Systems](https://arxiv.org/abs/2608.05563) — Chen et al. 2026 · Poisons the promotion step where untrusted trajectories become trusted skills, embedding the target behavior in 546 of 600 trials at 10% attacker support; attribution, not inclusion, is the bottleneck the attack has to clear.
- [Your Agent May Misevolve: Emergent Risks in Self-evolving LLM Agents](https://arxiv.org/abs/2509.26354) — Shao et al. 2025 · Measures how agents that update their own model, memory, tools or workflow lose safety: after memory evolution, a Qwen3-Coder-480B coding agent refuses 54.4% of harmful requests, down from 99.4%. Mitigations recover only part.

</details>

<sub><a href="#contents">↑ Back to Contents</a></sub>

## Open Challenges and Future Directions

<details>
<summary><b>Show 6 papers</b></summary>

- [The 2025 AI Agent Index: Documenting Technical and Safety Features of Deployed Agentic AI Systems](https://arxiv.org/abs/2602.17753) — Staufer et al. 2026
- [Measuring AI Ability to Complete Long Software Tasks](https://arxiv.org/abs/2503.14499) — Kwa et al. 2025
- [Announcing the Agent2Agent Protocol (A2A)](https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/) — Google 2025
- [SWE-Bench Pro: Can AI Agents Solve Long-Horizon Software Engineering Tasks?](https://arxiv.org/abs/2509.16941) — Deng et al. 2025
- [FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance](https://arxiv.org/abs/2305.05176) — Chen et al. 2023
- [Agentic misalignment: How LLMs could be insider threats](https://www.anthropic.com/research/agentic-misalignment) — Anthropic 2025

</details>

<sub><a href="#contents">↑ Back to Contents</a></sub>

<a id="contributing"></a>
## Contributing

The loop literature moves fast and this list is certainly missing strong work. If a paper belongs here, **including your own**, please open a PR or an issue. Add it under the section that matches where it enters the loop, keep entries to one line (`- [Title](link) - First-author et al. Year`), and prefer the arXiv abstract page. See **[CONTRIBUTING.md](CONTRIBUTING.md)** for the entry format.

Sibling list, for the field-wide map rather than the loop: **[Awesome LLM Agent Papers](https://github.com/js-lee-AI/awesome-llm-agent-papers)**.

<sub><a href="#contents">↑ Back to Contents</a></sub>

<a id="contributors"></a>
## Contributors

Thanks to everyone who has suggested, verified, or annotated a paper here:

| | Contributor | Contributed |
|---|---|---|
| <a href="https://github.com/sunggukcha"><img src="https://github.com/sunggukcha.png?size=48" width="48" height="48" alt="@sunggukcha"></a> | **[@sunggukcha](https://github.com/sunggukcha)** | AICC Bench, phone calls that test when a voice assistant should search again and whether the caller hears the answer in time, submitted by its author, under Evaluation ([#11](https://github.com/js-lee-AI/awesome-agent-loop-papers/pull/11)) |
| <a href="https://github.com/WhymustIhaveaname"><img src="https://github.com/WhymustIhaveaname.png?size=48" width="48" height="48" alt="@WhymustIhaveaname"></a> | **[@WhymustIhaveaname](https://github.com/WhymustIhaveaname)** | AutoNumerics and OptimAI, two planner-coder-critic loops for PDE solvers and optimization models, under Loop Mechanics, and a survey of 56 autonomous-research systems (What's Missing in Autonomous Research?) under Background and Definitions, all three submitted by one of their authors ([#10](https://github.com/js-lee-AI/awesome-agent-loop-papers/pull/10)); AgonAlpha, alpha mining whose reviewer reruns each candidate and can veto it, and AutoSR, symbolic regression run as a search over research states, under Loop Mechanics, both submitted by one of their co-first authors ([#7](https://github.com/js-lee-AI/awesome-agent-loop-papers/pull/7)); Agon, a research orchestrator built from producer and critic loops, under Harnesses and Orchestration, and SciΠvot, a benchmark of research decisions built from senior researchers' corrections, under Evaluation, both submitted by their first author ([#5](https://github.com/js-lee-AI/awesome-agent-loop-papers/pull/5)) |
| <a href="https://github.com/ChaoYue0307"><img src="https://github.com/ChaoYue0307.png?size=48" width="48" height="48" alt="@ChaoYue0307"></a> | **[@ChaoYue0307](https://github.com/ChaoYue0307)** | Harness Engineering for Language Agents, which splits the harness layer into control, agency and runtime, submitted by its first author, under Harnesses and Orchestration ([#9](https://github.com/js-lee-AI/awesome-agent-loop-papers/pull/9)) |
| <a href="https://github.com/sunyuhan19981208"><img src="https://github.com/sunyuhan19981208.png?size=48" width="48" height="48" alt="@sunyuhan19981208"></a> | **[@sunyuhan19981208](https://github.com/sunyuhan19981208)** | MultiAgent-OPD, which trains the Searchers of a Leader-Searcher-Answerer team from a frozen teacher and the other two roles from the final answer, submitted by its first author, under Trained Loops ([#8](https://github.com/js-lee-AI/awesome-agent-loop-papers/pull/8)); the TaoLive report on training a compact model to keep working as its harness changes, under Harnesses and Orchestration. Submitted by one of its authors to the sibling list ([#15](https://github.com/js-lee-AI/awesome-llm-agent-papers/pull/15)) and carried over here, where it fits better |
| <a href="https://github.com/passionate11"><img src="https://github.com/passionate11.png?size=48" width="48" height="48" alt="@passionate11"></a> | **[@passionate11](https://github.com/passionate11)** | ToolMaster, which trains a model to try tools out before relying on them, submitted by one of its two first authors, under Trained Loops ([#6](https://github.com/js-lee-AI/awesome-agent-loop-papers/pull/6)) |
| <a href="https://github.com/dukesun99"><img src="https://github.com/dukesun99.png?size=48" width="48" height="48" alt="@dukesun99"></a> | **[@dukesun99](https://github.com/dukesun99)** | Corpus2Skill, which induces agent skills from a document corpus rather than from trajectories, submitted by one of its authors, under Skills ([#4](https://github.com/js-lee-AI/awesome-agent-loop-papers/pull/4)) |
| <a href="https://github.com/razzant"><img src="https://github.com/razzant.png?size=48" width="48" height="48" alt="@razzant"></a> | **[@razzant](https://github.com/razzant)** | Ouroboros, a self-developing coding-agent harness, submitted by its maintainer, under Harnesses and Orchestration ([#3](https://github.com/js-lee-AI/awesome-agent-loop-papers/pull/3)) |
| <a href="https://github.com/reacher-z"><img src="https://github.com/reacher-z.png?size=48" width="48" height="48" alt="@reacher-z"></a> | **[@reacher-z](https://github.com/reacher-z)** | ClawBench, a live-web browser-agent benchmark, under Evaluation ([#1](https://github.com/js-lee-AI/awesome-agent-loop-papers/pull/1)) |
| <a href="https://github.com/js-lee-AI"><img src="https://github.com/js-lee-AI.png?size=48" width="48" height="48" alt="@js-lee-AI"></a> | **[@js-lee-AI](https://github.com/js-lee-AI)** | Maintainer |

<sub>This README is generated, so the commit graph mostly records whoever ran the generator. The table is kept by hand instead, so that credit follows the contribution.</sub>

<sub><a href="#contents">↑ Back to Contents</a></sub>

<a id="cite-this-survey"></a>
## Cite this survey

The survey is posted on SSRN as **[The Agent Loop: A Survey of Control Strategies, Skills, and Harnesses for LLM Agents](https://ssrn.com/abstract=7186738)**, DOI `10.2139/ssrn.7186738`. That record is the one to cite. The same 59-page paper is also in this repository at [`paper/the-agent-loop-survey.pdf`](paper/the-agent-loop-survey.pdf) so you can read it without leaving GitHub.

If this list or the survey is useful to you, please cite:

```bibtex
@article{lee2026agentloop,
  title   = {The Agent Loop: A Survey of Control Strategies, Skills, and Harnesses for LLM Agents},
  author  = {Lee, Jungseob and Park, Chanjun},
  year    = {2026},
  journal = {SSRN Electronic Journal},
  doi     = {10.2139/ssrn.7186738},
  url     = {https://ssrn.com/abstract=7186738}
}
```

GitHub's **Cite this repository** button reads [`CITATION.cff`](CITATION.cff) and returns the same record in APA or BibTeX.

The field-wide companion, *LLM Agents: A Survey*, is a separate record: DOI [`10.20944/preprints202608.0265.v1`](https://www.preprints.org/manuscript/202608.0265). Cite whichever one you actually drew on.

<sub><a href="#contents">↑ Back to Contents</a></sub>

<a id="updates"></a>
## Updates

- **2026-12-31**: Fifty-six papers on the agent loop accepted at ICLR from 2025 to 2027 added across six sections, each with an annotation. More than half are under Trained Loops. For 2027 they are papers whose authors say they were accepted, because the programme isn't out yet. A longer list of ICLR papers on LLM agents is in the [field-wide list](https://github.com/js-lee-AI/awesome-llm-agent-papers/blob/main/ICLR.md). 573 to 629.
- **2026-12-31**: AICC Bench added under Evaluation by [@sunggukcha](https://github.com/sunggukcha), its author. The pull request edited this README, which is generated, so the entry moved into the generator with an annotation. Whether a follow-up needs another search depends on what the assistant already retrieved, and the three assistants tested skip the search on 22% to 99% of the web questions whose evidence they lack. 572 to 573.
- **2026-12-16**: AutoNumerics and OptimAI added under Loop Mechanics, and a survey of 56 autonomous-research systems (What's Missing in Autonomous Research?) under Background and Definitions, by [@WhymustIhaveaname](https://github.com/WhymustIhaveaname), one of their authors. The pull request edited this README, which is generated, so all three moved into the generator with annotations. AutoNumerics rewrites a PDE solver from scratch when its repairs run out, OptimAI uses a UCB rule to choose which plan to debug next, and the survey finds that none of the 56 systems can block a full manuscript before release. 569 to 572.
- **2026-11-28**: Harness Engineering for Language Agents added under Harnesses and Orchestration by [@ChaoYue0307](https://github.com/ChaoYue0307), its first author. The pull request edited this README, which is generated, so it moved into the generator with an annotation. Its audit of 63 works finds papers and benchmarks mostly describing observability, interfaces and feedback, and engineering notes mostly describing runtime, control and governance. 568 to 569.
- **2026-11-28**: MultiAgent-OPD added under Trained Loops by [@sunyuhan19981208](https://github.com/sunyuhan19981208), its first author. The pull request edited this README, which is generated, so it moved into the generator with an annotation. Searchers that learn from a frozen teacher bring the team to 38.68% exact match on seven QA sets, while Searchers trained on the final-answer reward stop searching and fall to 17.78%. 567 to 568.
- **2026-11-28**: AgonAlpha and AutoSR added under Loop Mechanics by [@WhymustIhaveaname](https://github.com/WhymustIhaveaname), a co-first author of both. The pull request edited this README, which is generated, so both moved into the generator with annotations. In AgonAlpha a reviewer in a fresh context reruns each candidate and zeroed 2 of the 24 reports it audited; AutoSR keeps every probe and failed attempt in its search states and recovers three cp3-bench problems that none of 12 published systems solved. 565 to 567.
- **2026-11-05**: ToolMaster added under Trained Loops by [@passionate11](https://github.com/passionate11), one of its two first authors. The pull request edited this README, which is generated, so it moved into the generator with an annotation. Trained to try tools before relying on them, Qwen2.5-7B goes from 43.4 to 66.4 on StableToolBench, against 60.2 for GPT-4o without training. 564 to 565.
- **2026-10-28**: Agon added under Harnesses and Orchestration and SciΠvot under Evaluation by [@WhymustIhaveaname](https://github.com/WhymustIhaveaname), their first author. The pull request edited this README, which is generated, so both moved into the generator with annotations. On SciΠvot the best frontier model picks the senior researcher's correction over the agent's own plan 63.5% of the time, against 73.4% for researchers new to the projects. 562 to 564.
- **2026-10-14**: Artifact catalog: +30 entries, 70 to 100, with every star count refreshed. A fourth table covers training and evaluation, which the catalog had left out; it holds verl, Agent Lightning and ART for training, and Harbor and SWE-bench for evaluation. Thirteen of the other twenty-five were created this year, DeepSeek Harness among them, and OpenClaw is now the most-starred entry. Daytona stays in the table, with a note that its repository was archived in June when development moved to a private codebase.
- **2026-09-16**: The TaoLive harness-aware training report added under Harnesses and Orchestration. It arrived as a pull request on the sibling list, where it sits under Applications, but the transferable part belongs here: training a compact model against a harness that keeps being edited, rather than against one fixed configuration. 561 to 562.
- **2026-09-07**: Corpus2Skill added under Skills by [@dukesun99](https://github.com/dukesun99), one of its authors. The pull request edited this README, which a rebuild would have thrown away, so it moved into the generator and picked up the annotation the rest of the section carries. 560 to 561.
- **2026-09-07**: Artifact catalog: +10 entries, 60 to 70, with every star count refreshed. The additions fill gaps rather than adding more harnesses: nothing in the table covered observability, document ingestion, MCP servers or spec-driven development, and infrastructure was the thinnest of the three tables. Seven of the ten land there.
- **2026-08-20**: Recency pass: +20 papers from August 2026, three per section and two for Evaluation. These are cited in the survey text, not parked in the extras block: each attaches to a claim the section already makes and either sharpens it or qualifies it. The month's work is unusually rich in negatives: pass@k computed over unit tests instead of rollouts, a matched harness score hiding a 64-point command-path loss, per-skill scanners that miss the composition path, and a frozen simulator that teaches a policy to game it. 540 to 560.
- **2026-08-12**: Ouroboros added under Harnesses and Orchestration by [@razzant](https://github.com/razzant), who maintains it. The pull request put it under Evaluation, which is where a harness paper stops being findable, so it moved on the way in. 539 to 540.
- **2026-08-08**: Recency pass: +15 papers from August 2026, weighted to where the month's work actually landed. Skills and their failure modes dominate: skill contamination, poisoned promotion, malicious skill files, and a negative result on knowledge-graph skill retrieval. 524 to 539.
- **2026-08-06**: The survey is posted on SSRN with DOI `10.2139/ssrn.7186738`. The cite block, `CITATION.cff` and the header link now point at that record instead of the PDF in this repository.
- **2026-07-31**: Artifact catalog rebuilt: +32 entries, 28 to 60, with a new table for memory, context and sandbox infrastructure. Every star count refreshed, and four rows moved to owners that had renamed upstream (OpenCode, OpenHands, MetaGPT, prompts.chat).
- **2026-07-31**: Recency pass: +31 papers from July 2026, three to five per section. 493 to 524.
- **2026-07-30**: ClawBench added under Evaluation by [@reacher-z](https://github.com/reacher-z), who helps maintain it, and folded into the generator so it survives a rebuild. 492 to 493.
- **2026-07-27**: Survey PDF posted in `paper/`, readable here while the preprint record is being set up.
- **2026-07-25**: README brought up to the sibling list's standard, and two generator bugs fixed: a math macro was mangling τ-bench, and corporate author names were being truncated to their last word.
- **2026-07-21**: 176 verified 2026 papers added: 492 total, 365 cited in the survey text plus 127 curated alongside it.
- **2026-07-10**: Initial release. 317 papers by section plus 28 real-world artifacts.

<sub><a href="#contents">↑ Back to Contents</a></sub>
