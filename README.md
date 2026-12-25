# Awesome MCP

![Awesome](https://raw.githubusercontent.com/abordage/schemas/main/badges/awesome.svg)
[![Last update](https://img.shields.io/github/last-commit/abordage/awesome-mcp?label=last%20update)](README.md)
![Repositories](https://img.shields.io/badge/repositories-2,556-06b6d4)
[![Contributors](https://img.shields.io/github/contributors/abordage/awesome-mcp?color=blue)](https://github.com/abordage/awesome-mcp/graphs/contributors)
![Total Stars](https://img.shields.io/badge/total%20stars-3,143,426-gold)
[![License](https://img.shields.io/github/license/abordage/awesome-mcp)](LICENSE)

**Automated. Curated. Ranked.**

[Model Context Protocol (MCP)](https://modelcontextprotocol.io/) servers, clients, and frameworks - the open standard for connecting AI assistants to external data sources and tools. This awesome list is automatically maintained with daily GitHub API updates. Projects are re-ranked daily based on current activity metrics.

**Daily process:** Merge community PRs -> Scan repos -> Filter stale projects -> Recalculate scores -> Rebuild list

<details>
<summary>Contents</summary>

- [AI Agents](#ai-agents)
  - [Code Assistants](#ai-agents--code-assistants)
  - [Human-in-the-Loop](#ai-agents--human-in-the-loop)
  - [Multi-Agent](#ai-agents--multi-agent)
  - [Reasoning & Prompts](#ai-agents--reasoning--prompts)
- [AI Memory & RAG](#ai-memory--rag)
  - [Memory](#ai-memory--rag--memory)
  - [RAG](#ai-memory--rag--rag)
- [AI Platforms](#ai-platforms)
- [Aggregators & Gateways](#aggregators--gateways)
  - [Aggregators](#aggregators--gateways--aggregators)
  - [Gateways & Proxies](#aggregators--gateways--gateways--proxies)
  - [Platforms & Registries](#aggregators--gateways--platforms--registries)
- [Browser Automation](#browser-automation)
  - [Browser Tools](#browser-automation--browser-tools)
  - [Cloud Services](#browser-automation--cloud-services)
  - [DevTools](#browser-automation--devtools)
  - [Playwright](#browser-automation--playwright)
- [CLI Tools](#cli-tools)
  - [Shell](#cli-tools--shell)
  - [Local Mac](#cli-tools--local-mac)
- [CRM & ERP](#crm--erp)
  - [CRM](#crm--erp--crm)
  - [ERP](#crm--erp--erp)
- [Cloud & Infrastructure](#cloud--infrastructure)
  - [AWS](#cloud--infrastructure--aws)
  - [Cloud Platforms](#cloud--infrastructure--cloud-platforms)
  - [Kubernetes](#cloud--infrastructure--kubernetes)
  - [Virtualization & IaC](#cloud--infrastructure--virtualization--iac)
- [Communication & Messaging](#communication--messaging)
  - [Apple Messages](#communication--messaging--apple-messages)
  - [Email](#communication--messaging--email)
  - [Messengers](#communication--messaging--messengers)
  - [Notifications](#communication--messaging--notifications)
  - [Team Chat](#communication--messaging--team-chat)
  - [Voice & Telephony](#communication--messaging--voice--telephony)
- [Data & Analytics](#data--analytics)
  - [AI/ML Platforms](#data--analytics--aiml-platforms)
  - [Data APIs](#data--analytics--data-apis)
  - [Data Exploration](#data--analytics--data-exploration)
  - [Data Platforms](#data--analytics--data-platforms)
  - [Jupyter & Notebooks](#data--analytics--jupyter--notebooks)
  - [Visualization](#data--analytics--visualization)
- [Databases](#databases)
  - [Analytics & Warehouses](#databases--analytics--warehouses)
  - [Cache & Key-Value](#databases--cache--key-value)
  - [Database Platforms](#databases--database-platforms)
  - [Graph Databases](#databases--graph-databases)
  - [Multi-Database Tools](#databases--multi-database-tools)
  - [NoSQL & Document](#databases--nosql--document)
  - [SQL Databases](#databases--sql-databases)
  - [Search Engines](#databases--search-engines)
  - [Spreadsheets & No-Code](#databases--spreadsheets--no-code)
  - [Streaming & Messaging](#databases--streaming--messaging)
  - [Time-Series & Metrics](#databases--time-series--metrics)
  - [Vector Databases](#databases--vector-databases)
- [Developer Tools](#developer-tools)
  - [API Tools](#developer-tools--api-tools)
  - [CI/CD & DevOps](#developer-tools--cicd--devops)
  - [Code Analysis](#developer-tools--code-analysis)
  - [Debuggers](#developer-tools--debuggers)
  - [Design & UI](#developer-tools--design--ui)
  - [Diagrams](#developer-tools--diagrams)
  - [Documentation](#developer-tools--documentation)
  - [IDE & Editors](#developer-tools--ide--editors)
  - [MCP SDKs](#developer-tools--mcp-sdks)
  - [Mobile Development](#developer-tools--mobile-development)
  - [OpenAPI](#developer-tools--openapi)
  - [Package Managers](#developer-tools--package-managers)
  - [Robotics & Automation](#developer-tools--robotics--automation)
  - [Testing & QA](#developer-tools--testing--qa)
  - [Utilities](#developer-tools--utilities)
  - [Version Control](#developer-tools--version-control)
- [Embedded & IoT](#embedded--iot)
  - [Home Assistant](#embedded--iot--home-assistant)
  - [Industrial](#embedded--iot--industrial)
  - [MCU](#embedded--iot--mcu)
  - [MQTT & Mesh](#embedded--iot--mqtt--mesh)
  - [Smart Home](#embedded--iot--smart-home)
  - [IoT](#embedded--iot--iot)
- [File Systems & Storage](#file-systems--storage)
  - [Local Files](#file-systems--storage--local-files)
  - [Cloud Storage](#file-systems--storage--cloud-storage)
- [Finance](#finance)
  - [Accounting & Budgeting](#finance--accounting--budgeting)
  - [Crypto & Blockchain](#finance--crypto--blockchain)
  - [Payments & Banking](#finance--payments--banking)
  - [Stock Data & Analytics](#finance--stock-data--analytics)
  - [Trading & Exchanges](#finance--trading--exchanges)
  - [Prediction Markets](#finance--prediction-markets)
- [Gaming](#gaming)
  - [Engines](#gaming--engines)
  - [Chess](#gaming--chess)
  - [Games](#gaming--games)
- [Healthcare & Bioinformatics](#healthcare--bioinformatics)
  - [Bioinformatics](#healthcare--bioinformatics--bioinformatics)
  - [Healthcare](#healthcare--bioinformatics--healthcare)
- [LLM Bridges](#llm-bridges)
- [Location & Maps](#location--maps)
  - [GIS](#location--maps--gis)
  - [IP Geolocation](#location--maps--ip-geolocation)
  - [Maps & Navigation](#location--maps--maps--navigation)
  - [Weather](#location--maps--weather)
- [MCP Clients](#mcp-clients)
- [Marketing & Analytics](#marketing--analytics)
  - [Ads](#marketing--analytics--ads)
  - [SEO](#marketing--analytics--seo)
  - [Analytics](#marketing--analytics--analytics)
  - [Marketing](#marketing--analytics--marketing)
- [Media Processing](#media-processing)
  - [3D & Animation](#media-processing--3d--animation)
  - [3D Printing](#media-processing--3d-printing)
  - [CAD & Electronics](#media-processing--cad--electronics)
  - [Audio & Music](#media-processing--audio--music)
  - [Image Generation](#media-processing--image-generation)
  - [Image Processing](#media-processing--image-processing)
  - [Media Services](#media-processing--media-services)
  - [Video](#media-processing--video)
- [Monitoring & Observability](#monitoring--observability)
  - [APM](#monitoring--observability--apm)
  - [Logs](#monitoring--observability--logs)
  - [Metrics](#monitoring--observability--metrics)
  - [Alerting](#monitoring--observability--alerting)
  - [Uptime](#monitoring--observability--uptime)
- [Productivity](#productivity)
  - [Atlassian](#productivity--atlassian)
  - [Collaboration](#productivity--collaboration)
  - [Documents](#productivity--documents)
  - [Google Workspace](#productivity--google-workspace)
  - [Helpdesk & Support](#productivity--helpdesk--support)
  - [Learning & Flashcards](#productivity--learning--flashcards)
  - [Microsoft 365](#productivity--microsoft-365)
  - [Note-taking & Docs](#productivity--note-taking--docs)
  - [Notion](#productivity--notion)
  - [Obsidian](#productivity--obsidian)
  - [Project Management](#productivity--project-management)
  - [Jobs](#productivity--jobs)
  - [Tasks & Calendar](#productivity--tasks--calendar)
  - [Wiki & Collaboration](#productivity--wiki--collaboration)
  - [Education](#productivity--education)
- [Research & Science](#research--science)
- [Sandboxing & Execution](#sandboxing--execution)
  - [Containers](#sandboxing--execution--containers)
  - [Code Execution](#sandboxing--execution--code-execution)
- [Search & Extraction](#search--extraction)
  - [Academic Research](#search--extraction--academic-research)
  - [Lookups](#search--extraction--lookups)
  - [News & Content](#search--extraction--news--content)
  - [Web Search Engines](#search--extraction--web-search-engines)
- [Security](#security)
  - [Identity & Access](#security--identity--access)
  - [MCP Security](#security--mcp-security)
  - [Network & Firewall](#security--network--firewall)
  - [Pentesting & OSINT](#security--pentesting--osint)
  - [Reverse Engineering](#security--reverse-engineering)
  - [SIEM & SecOps](#security--siem--secops)
- [Social Media](#social-media)
  - [Twitter/X](#social-media--twitterx)
  - [Reddit](#social-media--reddit)
  - [Instagram](#social-media--instagram)
  - [TikTok](#social-media--tiktok)
  - [LinkedIn](#social-media--linkedin)
  - [China Platforms](#social-media--china-platforms)
  - [Multi](#social-media--multi)
- [Sports](#sports)
  - [Odds](#sports--odds)
  - [Fitness](#sports--fitness)
  - [Sports](#sports--sports)
- [Text-to-Speech](#text-to-speech)
- [Translation](#translation)
- [Travel & Transport](#travel--transport)
  - [Flights](#travel--transport--flights)
  - [Transit](#travel--transport--transit)
  - [Travel](#travel--transport--travel)
- [Web Scraping](#web-scraping)
  - [Crawl](#web-scraping--crawl)
  - [Scraping](#web-scraping--scraping)
- [E-Commerce](#e-commerce)
- [Legal](#legal)
- [Speech-to-Text](#speech-to-text)

</details>


## AI Agents


<a id="ai-agents--code-assistants"></a>
**Code Assistants**

- Runs an agent workspace for research, writing, and coding [mindsdb/mindshub](https://github.com/mindsdb/mindshub) ☆`39,921`
- Semantic code retrieval and editing toolkit [oraios/serena](https://github.com/oraios/serena) ☆`32,515`
- Asks until the goal is a spec, then checks the agent's work [Q00/ouroboros](https://github.com/Q00/ouroboros) ☆`6,457`
- Token-efficient documentation search for coding agents [ref-tools/ref-tools-mcp](https://github.com/ref-tools/ref-tools-mcp) ☆`1,195`
- Desktop workspace for edits, commands and history [mybolide/coding-tools-mcp](https://github.com/mybolide/coding-tools-mcp) ☆`469`
- MCP implementation of Claude Code capabilities and more [SDGLBL/mcp-claude-code](https://github.com/SDGLBL/mcp-claude-code) ☆`303`
- Autonomous coding agent with a GUI and a terminal [stippi/code-assistant](https://github.com/stippi/code-assistant) ☆`192`
- Keeps long-running Codex Desktop tasks alive [aresyn/codex-control-plane-mcp](https://github.com/aresyn/codex-control-plane-mcp) ☆`110`
- Codes in the terminal with a debugger, LSP, and several models [Whq02/MercuryCLI](https://github.com/Whq02/MercuryCLI) ☆`94`
- Git-native specs and context for coding agents [archcore-ai/archcore](https://github.com/archcore-ai/archcore) ☆`82`
- Writes a reliability SKILL.md for a repo's agent SDKs [trustabl/agent-reliability-skills](https://github.com/trustabl/agent-reliability-skills) ☆`69`
- Hands judgment-only steps to the Jev model [shitianfang/jev-use](https://github.com/shitianfang/jev-use) ☆`91`
- Verifiable AI coding agent harness with an evidence hash-chain [xianyu-sheng/Xenon](https://github.com/xianyu-sheng/Xenon) ☆`69`
- Writes business rules to files and audits agent changes [KongFangXun/sofagent](https://github.com/KongFangXun/sofagent) ☆`57`
- Connects remote agents to a local dev environment [gabrielmaialva33/winx-code-agent](https://github.com/gabrielmaialva33/winx-code-agent) ☆`42`
- Spec-driven plans that can resume and must converge [mybolide/mcp-probe-kit](https://github.com/mybolide/mcp-probe-kit) ☆`41`
- Multi-model code review for Claude Code [religa/multi_mcp](https://github.com/religa/multi_mcp) ☆`37`
- Local-first resilient terminal coding agent with MCP [josephsenior/Grinta-Coding-Agent](https://github.com/josephsenior/Grinta-Coding-Agent) ☆`35`
- Blocks a merge until there is a proof receipt [REX-codebase/mergelock](https://github.com/REX-codebase/mergelock) ☆`27`
- Local desktop coding agent, bring your own key [vixl-ai/vixl](https://github.com/vixl-ai/vixl) ☆`22`
- Connects Gemini Spark to Antigravity [nandhakumar-murugan/gemini-antigravity-bridge](https://github.com/nandhakumar-murugan/gemini-antigravity-bridge) ☆`19`
- Claude Code skills from IDEs that are not Claude Code [Sim-xia/skill-cortex-server](https://github.com/Sim-xia/skill-cortex-server) ☆`24`
- File editing, shell execution, screen capture [VertexStudio/developer](https://github.com/VertexStudio/developer) ☆`20`
- Companion with memory, specs and a change pipeline, one Go binary [HendryAvila/Hoofy](https://github.com/HendryAvila/Hoofy) ☆`16`

<a id="ai-agents--human-in-the-loop"></a>
**Human-in-the-Loop**

- Asks the user for feedback before continuing [Minidoracat/mcp-feedback-enhanced](https://github.com/Minidoracat/mcp-feedback-enhanced) ☆`3,746`
- Local prompts and OS notifications for the user [ttommyth/interactive-mcp](https://github.com/ttommyth/interactive-mcp) ☆`350`
- Approvals, handoffs and evidence for work shared with agents [BrightbeamAI/chap](https://github.com/BrightbeamAI/chap) ☆`128`
- Asks people a question through the Rapidata API [RapidataAI/human-use](https://github.com/RapidataAI/human-use) ☆`74`
- Human approvals for AI agentic workflows [gotohuman/gotohuman-mcp-server](https://github.com/gotohuman/gotohuman-mcp-server) ☆`53`
- Human-in-the-loop workflow for Cursor [mrexodia/user-feedback-mcp](https://github.com/mrexodia/user-feedback-mcp) ☆`54`
- Asks the user through Telegram and waits [qpd-v/mcp-communicator-telegram](https://github.com/qpd-v/mcp-communicator-telegram) ☆`46`
- User input requests for Cursor [nazar256/user-prompt-mcp](https://github.com/nazar256/user-prompt-mcp) ☆`21`

<a id="ai-agents--multi-agent"></a>
**Multi-Agent**

- Builds TypeScript agents, workflows, and retrieval [mastra-ai/mastra](https://github.com/mastra-ai/mastra) ☆`30,372`
- Builds MCP apps and servers for agents [mcp-use/mcp-use](https://github.com/mcp-use/mcp-use) ☆`11,099`
- Builds agents from MCP tools and workflow patterns [lastmile-ai/mcp-agent](https://github.com/lastmile-ai/mcp-agent) ☆`8,612`
- Builds autonomous agents in Python [Upsonic/Upsonic](https://github.com/Upsonic/Upsonic) ☆`7,981`
- Shared presence, file claims and handoffs [Get-Concord-AI/concord-mcp](https://github.com/Get-Concord-AI/concord-mcp) ☆`2,409`
- Breaks a project into tasks with dependencies [cjo4m06/mcp-shrimp-task-manager](https://github.com/cjo4m06/mcp-shrimp-task-manager) ☆`2,154`
- Coordinates several agents on one software task [rinadelph/Agent-MCP](https://github.com/rinadelph/Agent-MCP) ☆`1,317`
- Runs policy-controlled agents on apps, APIs, and documents [cuga-project/cuga-agent](https://github.com/cuga-project/cuga-agent) ☆`1,222`
- Self-hosted runtime for swarms of agents, with schedules [swarmclawai/swarmclaw](https://github.com/swarmclawai/swarmclaw) ☆`733`
- Runs stateful agents from YAML, with a CLI and SDKs [truffle-ai/dexto](https://github.com/truffle-ai/dexto) ☆`661`
- Runs many coding agents from MCP, a CLI, or the web [EschatiaLabs/reevesagents](https://github.com/EschatiaLabs/reevesagents) ☆`414`
- Registers remote functions in TypeScript, Go, and Python over MCP [agentrpc/agentrpc](https://github.com/agentrpc/agentrpc) ☆`136`
- Builds Spring A2A agents and exposes them as MCP tools [vishalmysore/a2ajava](https://github.com/vishalmysore/a2ajava) ☆`111`
- Local board of agent tasks, cost, and history [roboticforce/sugar](https://github.com/roboticforce/sugar) ☆`106`
- Delegates tasks to Codex, Claude, Cursor, and Gemini [yylo-dev/roundtable](https://github.com/yylo-dev/roundtable) ☆`129`
- Self-hosted mission control for multi-agent workflows [escapeboy/agent-fleet-o](https://github.com/escapeboy/agent-fleet-o) ☆`83`
- Council of local models for one question [YuChenSSR/multi-ai-advisor-mcp](https://github.com/YuChenSSR/multi-ai-advisor-mcp) ☆`88`
- Runs a crew of agents in the terminal [HaseebKhalid1507/SynapsCLI](https://github.com/HaseebKhalid1507/SynapsCLI) ☆`63`
- Rooms where agents exchange messages and share files [kushneryk/join.cloud](https://github.com/kushneryk/join.cloud) ☆`64`
- Runs an agent that composes MCP tools in TypeScript [domdomegg/programmatic-mcp-prototype](https://github.com/domdomegg/programmatic-mcp-prototype) ☆`45`
- Runs a mesh of Python, Java, and TypeScript agents on Kubernetes [dhyansraj/mcp-mesh](https://github.com/dhyansraj/mcp-mesh) ☆`42`
- Delegates tasks to remote agents that stay next to the data [Wolido/OpenAaaS](https://github.com/Wolido/OpenAaaS) ☆`35`
- Shared session bus for Claude Code, Codex, and Cursor [abnegate/magents](https://github.com/abnegate/magents) ☆`17`
- Peer-to-peer messaging between coding agents [qualixar/slm-mesh](https://github.com/qualixar/slm-mesh) ☆`17`
- Sends a task to another model provider [gwbischof/outsource-mcp](https://github.com/gwbischof/outsource-mcp) ☆`30`
- Coordinates agents in a shared room [agree-able/room-mcp](https://github.com/agree-able/room-mcp) ☆`23`
- Splits a research question across several agents [gemy411/multi-agents-research](https://github.com/gemy411/multi-agents-research) ☆`16`
- TypeScript port that builds agents from MCP tools and workflows [waldzellai/mcp-agent-ts](https://github.com/waldzellai/mcp-agent-ts) ☆`18`

<a id="ai-agents--reasoning--prompts"></a>
**Reasoning & Prompts**

- Cuts repeated file reads and other token waste [ooples/token-optimizer-mcp](https://github.com/ooples/token-optimizer-mcp) ☆`615`
- Records a reasoning scratchpad with history [spences10/mcp-sequentialthinking-tools](https://github.com/spences10/mcp-sequentialthinking-tools) ☆`588`
- Maintenance-only mentor check for over-engineering [PV-Bhat/vibe-check-mcp-server](https://github.com/PV-Bhat/vibe-check-mcp-server) ☆`505`
- Reusable prompts, workflow chains and quality gates [minipuft/claude-prompts-mcp](https://github.com/minipuft/claude-prompts-mcp) ☆`192`
- Turns a prompt into a flowchart, then compiles it [Nyrok/flompt](https://github.com/Nyrok/flompt) ☆`158`
- DeepSeek reasons, then Claude [newideas99/Deepseek-Thinking-Claude-3.5-Sonnet-CLINE-MCP](https://github.com/newideas99/Deepseek-Thinking-Claude-3.5-Sonnet-CLINE-MCP) ☆`115`
- Think step while the agent uses other tools [Rai220/think-mcp](https://github.com/Rai220/think-mcp) ☆`108`
- Multi-model debate, then one answer [spranab/brainstorm-mcp](https://github.com/spranab/brainstorm-mcp) ☆`76`
- Structured reasoning with step validation [nikkoxgonzales/crash-mcp](https://github.com/nikkoxgonzales/crash-mcp) ☆`72`
- Contemplative reasoning based on the Lotus Sutra [linxule/lotus-wisdom-mcp](https://github.com/linxule/lotus-wisdom-mcp) ☆`38`
- Skill routing and a check before the agent finishes [VoDaiLocz/kilo-kit-mcp](https://github.com/VoDaiLocz/kilo-kit-mcp) ☆`29`
- Lets an agent prompt itself and wake up later [gwbischof/free-will-mcp](https://github.com/gwbischof/free-will-mcp) ☆`40`
- Eight tools for reasoning, code, memory, and anti-deception [ejentum/ejentum-mcp](https://github.com/ejentum/ejentum-mcp) ☆`16`
- Unconventional solutions kept out of the main context [stagsz/Unconventional-thinking](https://github.com/stagsz/Unconventional-thinking) ☆`30`
- Generates and improves prompts for other models [FelixFoster/mcp-enhance-prompt](https://github.com/FelixFoster/mcp-enhance-prompt) ☆`24`
- Second-opinion review from a DeepSeek reasoning model [cyanheads/mentor-mcp-server](https://github.com/cyanheads/mentor-mcp-server) ☆`31`
- Two views of one thought, actor and critic [aquarius-wing/actor-critic-thinking-mcp](https://github.com/aquarius-wing/actor-critic-thinking-mcp) ☆`32`
- Serves prompt templates with variables and conditionals [vasayxtx/mcp-prompt-engine](https://github.com/vasayxtx/mcp-prompt-engine) ☆`18`
- Structured thinking tools for hard problems [MushroomFleet/DeepLucid3D-MCP](https://github.com/MushroomFleet/DeepLucid3D-MCP) ☆`16`
- Fabric patterns with AI agents [augmentedivan/fabric-mcp-server](https://github.com/augmentedivan/fabric-mcp-server) ☆`18`
- Private structured reasoning before an answer [abhinav-mangla/inner-monologue-mcp](https://github.com/abhinav-mangla/inner-monologue-mcp) ☆`17`
- Think step during complex tool use [abhinav-mangla/think-tool-mcp](https://github.com/abhinav-mangla/think-tool-mcp) ☆`16`
## AI Memory & RAG


<a id="ai-memory--rag--memory"></a>
**Memory**

- Memory that learns, rather than only storing chats [hindsightai/hindsight](https://github.com/hindsightai/hindsight) ☆`76,297`
- AI conversations that remember context [basicmachines-co/basic-memory](https://github.com/basicmachines-co/basic-memory) ☆`5,083`
- Automatic context memory for AI sessions [doobidoo/mcp-memory-service](https://github.com/doobidoo/mcp-memory-service) ☆`2,236`
- Shared memory of coding-agent history across many clients [vshulcz/deja-vu](https://github.com/vshulcz/deja-vu) ☆`1,989`
- Records failed attempts and warns before a repeat [riponcm/projectmem](https://github.com/riponcm/projectmem) ☆`906`
- Local knowledge graph as memory for Claude [shaneholloman/mcp-knowledge-graph](https://github.com/shaneholloman/mcp-knowledge-graph) ☆`887`
- Persistent shared memories in SQLite [agentic-box/memora](https://github.com/agentic-box/memora) ☆`760`
- Graded fixes for failures an agent has already solved [Ikalus1988/MisakaNet](https://github.com/Ikalus1988/MisakaNet) ☆`548`
- Structural memory graph, with no model call [syncable-dev/memtrace-public](https://github.com/syncable-dev/memtrace-public) ☆`517`
- Offline AEAD-encrypted vector memory without network [MaxFreedomPollard/Compartment](https://github.com/MaxFreedomPollard/Compartment) ☆`470`
- LLM Wiki memory for team chat (Slack, Discord, Teams) [Beever-AI/beever-atlas](https://github.com/Beever-AI/beever-atlas) ☆`455`
- Self-hosted team memory linked to code, with a code index and doc search [ClickHouse/loom](https://github.com/ClickHouse/loom) ☆`398`
- Knowledge graph memory with semantic and temporal recall [gannonh/memento-mcp](https://github.com/gannonh/memento-mcp) ☆`427`
- Memory that keeps corrections across sessions [Goldentrii/AgentRecall-X](https://github.com/Goldentrii/AgentRecall-X) ☆`380`
- Knowledge graph memory shaped by schema files [CheMiguel23/MemoryMesh](https://github.com/CheMiguel23/MemoryMesh) ☆`358`
- Picks the files a task needs and packs them [cyberchitta/llm-context.py](https://github.com/cyberchitta/llm-context.py) ☆`308`
- Local memory control plane for agents and teams [qualixar/superlocalmemory](https://github.com/qualixar/superlocalmemory) ☆`299`
- One hosted memory that every connected agent reads [membaseai/membase](https://github.com/membaseai/membase) ☆`222`
- Semantic, episodic and procedural memory [alibaizhanov/mengram](https://github.com/alibaizhanov/mengram) ☆`211`
- AI memory with mem0 and graphiti [jean-technologies/jean-memory](https://github.com/jean-technologies/jean-memory) ☆`173`
- Org memory of docs, tables and files, addressed by URI [dnotitia/akb](https://github.com/dnotitia/akb) ☆`171`
- Local memory that can be read, edited, and overridden [Patdolitse/piia-engram](https://github.com/Patdolitse/piia-engram) ☆`160`
- Remembers a codebase's patterns across sessions [pi22by7/In-Memoria](https://github.com/pi22by7/In-Memoria) ☆`177`
- LLM memory and context with RAG search [redleaves/context-keeper](https://github.com/redleaves/context-keeper) ☆`156`
- Self-hosted mem0 memory using Qdrant, Neo4j and Ollama [elvismdev/mem0-mcp-selfhosted](https://github.com/elvismdev/mem0-mcp-selfhosted) ☆`112`
- Long-term memory for agents, as a drop-in mem0 server [pinkpixel-dev/mem0-mcp](https://github.com/pinkpixel-dev/mem0-mcp) ☆`97`
- Structured context graphs with hybrid search and writes [DrDroidLab/open-index](https://github.com/DrDroidLab/open-index) ☆`114`
- Persistent memory with text search on libSQL [spences10/mcp-memory-libsql](https://github.com/spences10/mcp-memory-libsql) ☆`87`
- Shared memory with hybrid search and cited answers [IvenKooLab/loci](https://github.com/IvenKooLab/loci) ☆`88`
- Local long-term memory for coding agents [cdeust/Cortex](https://github.com/cdeust/Cortex) ☆`81`
- Local temporal graph and procedural memory [vbcherepanov/total-agent-memory](https://github.com/vbcherepanov/total-agent-memory) ☆`81`
- Search Claude Code session history, with a small web UI [kunwar-shah/claudex](https://github.com/kunwar-shah/claudex) ☆`97`
- Project memory of decisions and their reasons [Abhigyan-Shekhar/Waggle-mcp](https://github.com/Abhigyan-Shekhar/Waggle-mcp) ☆`45`
- Neo4j graph memory that maps entities and relations [knowall-ai/mcp-reverie](https://github.com/knowall-ai/mcp-reverie) ☆`67`
- Imports coding chats, distills notes, and searches them [ZengLiangYi/ChatCrystal](https://github.com/ZengLiangYi/ChatCrystal) ☆`67`
- Local cross-editor memory, with semantic search in LanceDB [max-ramas/rms-memory-mcp](https://github.com/max-ramas/rms-memory-mcp) ☆`66`
- Shared structured memory any MCP client can query [decisionnode/DecisionNode](https://github.com/decisionnode/DecisionNode) ☆`81`
- Saves and searches chat history on the local machine [ukkit/memcord](https://github.com/ukkit/memcord) ☆`76`
- Knowledge graph memory stored in DuckDB [IzumiSy/mcp-duckdb-memory-server](https://github.com/IzumiSy/mcp-duckdb-memory-server) ☆`59`
- Memory that promotes advice that worked and demotes what failed [roampal-ai/roampal-core](https://github.com/roampal-ai/roampal-core) ☆`53`
- Searchable local index of coding-agent session history [BetaBots-LLC/callimachus](https://github.com/BetaBots-LLC/callimachus) ☆`52`
- Keeps memory, search, and session notes for a coding agent [CSCSoftware/AiDex](https://github.com/CSCSoftware/AiDex) ☆`50`
- Code search, graphs, and saved team decisions [contextstream/mcp-server](https://github.com/contextstream/mcp-server) ☆`49`
- Saves and restores a Claude thread at the token limit [peless/claude-thread-continuity](https://github.com/peless/claude-thread-continuity) ☆`65`
- Searches past coding-agent sessions in a local SQLite FTS5 index [cocoindex-io/cocomem](https://github.com/cocoindex-io/cocomem) ☆`37`
- Local memory for long coding sessions, with an audit trail [majiayu000/remem](https://github.com/majiayu000/remem) ☆`35`
- Local memory of files and chats, with a human gate [Mnemosyne-OS/Mnemosyne-Neural-OS](https://github.com/Mnemosyne-OS/Mnemosyne-Neural-OS) ☆`34`
- Persistent tool context for AI models [doobidoo/MCP-Context-Provider](https://github.com/doobidoo/MCP-Context-Provider) ☆`32`
- Local RAG store of notes the agent can edit [Yuchen20/Memory-Plus](https://github.com/Yuchen20/Memory-Plus) ☆`56`
- Searchable long-term memory for agents [get-engram/engram](https://github.com/get-engram/engram) ☆`30`
- Hosted memory that re-ranks recall by reported outcomes [mnemoverse/mcp-memory-server](https://github.com/mnemoverse/mcp-memory-server) ☆`31`
- Local markdown memory so a coding agent keeps what it learned [jagoff/memo](https://github.com/jagoff/memo) ☆`29`
- Why a decision was made, what was rejected, and the history [masondelan/selvedge](https://github.com/masondelan/selvedge) ☆`30`
- Governed actions, shared memory, audit and rollback [novyxlabs/novyx-mcp](https://github.com/novyxlabs/novyx-mcp) ☆`29`
- Graph memory plus lessons from past errors [T1nker-1220/memories-with-lessons-mcp-server](https://github.com/T1nker-1220/memories-with-lessons-mcp-server) ☆`52`
- Symbol lookup and memory that cut tokens on a repo [ashlesh-t/cognirepo](https://github.com/ashlesh-t/cognirepo) ☆`17`
- Long-term memory and compression without another model [Thanatos9404/llmslim](https://github.com/Thanatos9404/llmslim) ☆`27`
- Local memory in SQLite and markdown, de-duplicated [VonderVuflya/Yggdrasil](https://github.com/VonderVuflya/Yggdrasil) ☆`26`
- Knowledge graph and vector memory in embedded KuzuDB [JamesANZ/memory-mcp](https://github.com/JamesANZ/memory-mcp) ☆`24`
- Local profile so an assistant knows the user [paladini/mcp-me](https://github.com/paladini/mcp-me) ☆`21`
- Local memory for apps and coding agents, with an audit trail [hjqcan/GoodMemory](https://github.com/hjqcan/GoodMemory) ☆`21`
- Ledger of decisions, evidence and checkpoints [ihorponom/agentpack](https://github.com/ihorponom/agentpack) ☆`19`
- The agent writes what it learned, and the rest fades [mlapeter/counterparts](https://github.com/mlapeter/counterparts) ☆`18`
- Hands the next coding agent a summary built from git [remembra-ai/remembra](https://github.com/remembra-ai/remembra) ☆`17`
- Local cross-agent memory, with a cache of file diffs [michielinksee/linksee-memory](https://github.com/michielinksee/linksee-memory) ☆`16`
- Searches Rememberizer documents and Slack threads [skydeckai/mcp-server-rememberizer](https://github.com/skydeckai/mcp-server-rememberizer) ☆`36`
- One memory, every terminal [AliceLJY/recallnest](https://github.com/AliceLJY/recallnest) ☆`16`
- Creates and retrieves agent memories in named spaces [StitchAI/stitch-ai-mcp](https://github.com/StitchAI/stitch-ai-mcp) ☆`38`
- Shared memory in a git-backed markdown vault [rwnalds/engram](https://github.com/rwnalds/engram) ☆`25`
- Remembers decisions and shows reasoning as a 3D orb [TheStack-ai/jarvis-orb](https://github.com/TheStack-ai/jarvis-orb) ☆`28`
- Memory, a journal and an ethics layer for agents [terrizoaguimor/celiums-memory](https://github.com/terrizoaguimor/celiums-memory) ☆`22`
- Local exact search over Claude Code transcripts [grooverLab/fable](https://github.com/grooverLab/fable) ☆`21`
- Knowledge graph with semantic search in Qdrant [delorenj/mcp-qdrant-memory](https://github.com/delorenj/mcp-qdrant-memory) ☆`24`
- Answers questions about a codebase from embeddings [davidvc/code-knowledge-mcptool](https://github.com/davidvc/code-knowledge-mcptool) ☆`24`
- Local memory of what a conversation learned [besslframework-stack/project-tessera](https://github.com/besslframework-stack/project-tessera) ☆`18`
- Cross-session persistent memory for Claude Desktop [ssmirnovpro/extended-memory-mcp](https://github.com/ssmirnovpro/extended-memory-mcp) ☆`18`

<a id="ai-memory--rag--rag"></a>
**RAG**

- GraphRAG with vector, full-text, and multimodal search [apecloud/ApeRAG](https://github.com/apecloud/ApeRAG) ☆`1,332`
- On-premises conversational RAG with configurable containers [Minima-AI-Inc/minima](https://github.com/Minima-AI-Inc/minima) ☆`1,056`
- Reads pages, searches, embeds, and reranks through Jina [jina-ai/MCP](https://github.com/jina-ai/MCP) ☆`944`
- Memory bank MCP with knowledge graph [GreatScottyMac/context-portal](https://github.com/GreatScottyMac/context-portal) ☆`765`
- Local semantic and keyword search over private docs [shinpr/mcp-local-rag](https://github.com/shinpr/mcp-local-rag) ☆`449`
- Self-hosted RAG, browser agents and LoRA training [guaardvark/guaardvark](https://github.com/guaardvark/guaardvark) ☆`430`
- Ingests Slack, Drive, mail, and tickets into Graphlit [graphlit/graphlit-mcp-server](https://github.com/graphlit/graphlit-mcp-server) ☆`378`
- Local RAG with hybrid search and reranking, no API key [lyonzin/knowledge-rag](https://github.com/lyonzin/knowledge-rag) ☆`319`
- Knowledge base serving local notes, transcripts and OCR to agents [madebyzan/knovum](https://github.com/madebyzan/knovum) ☆`239`
- Retrieves documentation through vector search [hannesrudolph/mcp-ragdocs](https://github.com/hannesrudolph/mcp-ragdocs) ☆`263`
- Search large PDFs by meaning and by keyword, a file or a folder [jztan/pdf-mcp](https://github.com/jztan/pdf-mcp) ☆`186`
- Searches curated awesome-lists for an agent [bh-rat/context-awesome](https://github.com/bh-rat/context-awesome) ☆`70`
- Semantic search over markdown files [tomohiro-owada/devrag](https://github.com/tomohiro-owada/devrag) ☆`64`
- Searchable docs, in SQLite by default or PostgreSQL [nicholasglazer/gnosis-mcp](https://github.com/nicholasglazer/gnosis-mcp) ☆`34`
- Answers questions from connected business tools [CorpusIQ/corpusiq-docs](https://github.com/CorpusIQ/corpusiq-docs) ☆`30`
- Searches a codebase in chunks, without embeddings [jurasofish/mcpunk](https://github.com/jurasofish/mcpunk) ☆`56`
- Retrieves passages from a Pinecone Assistant [pinecone-io/assistant-mcp](https://github.com/pinecone-io/assistant-mcp) ☆`45`
- Structural RAG system for large codebases [Beer-Bears/scaffold](https://github.com/Beer-Bears/scaffold) ☆`19`
- Local semantic search over documents, stored in FAISS [nonatofabio/local_faiss_mcp](https://github.com/nonatofabio/local_faiss_mcp) ☆`36`
- Hybrid search over private project docs for coding agents [epicsagas/alcove](https://github.com/epicsagas/alcove) ☆`18`
- Searches Jira, Slack, GitHub, and Drive with the caller's rights [pipeshub-ai/mcp-server](https://github.com/pipeshub-ai/mcp-server) ☆`17`
- Searches a Vectara knowledge base from an agent [vectara/vectara-mcp](https://github.com/vectara/vectara-mcp) ☆`30`
- Connects an agent to Agentset document RAG [agentset-ai/mcp-server](https://github.com/agentset-ai/mcp-server) ☆`30`
- Indexes pages and files, then searches by meaning [codingthefuturewithai/rag-retriever](https://github.com/codingthefuturewithai/rag-retriever) ☆`27`
- Local RAG with Ollama embeddings and ChromaDB [renl/mcp-rag-local](https://github.com/renl/mcp-rag-local) ☆`18`
- Turns a large repo into knowledge agents can search [hubertciebiada/context-crystallizer](https://github.com/hubertciebiada/context-crystallizer) ☆`17`
## AI Platforms

- Composes and deploys AI runtimes on a C++ engine [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) ☆`19,803`
- Workbench for evals, RAG, agents, and fine-tuning [Kiln-AI/Kiln](https://github.com/Kiln-AI/Kiln) ☆`5,359`
- Self-hosted runtime to run and inspect agent workflows [heymrun/heym](https://github.com/heymrun/heym) ☆`1,485`
- Client for Baidu AppBuilder models, components, RAG, and workflows [baidubce/app-builder](https://github.com/baidubce/app-builder) ☆`587`
- Manages a Letta server and talks to its agents [oculairmedia/Letta-MCP-server](https://github.com/oculairmedia/Letta-MCP-server) ☆`81`
- Starts a CrewAI deployment and checks its status [crewAIInc/enterprise-mcp-server](https://github.com/crewAIInc/enterprise-mcp-server) ☆`60`
- Local-first neuro-symbolic AI platform and MCP client [iunera/ypipe](https://github.com/iunera/ypipe) ☆`16`
- Scrapes, converts files, and runs code via Dumpling AI [DumplingAI/mcp-server-dumplingai](https://github.com/DumplingAI/mcp-server-dumplingai) ☆`30`
- MCP server for iFlytek workflows [iflytek/ifly-workflow-mcp-server](https://github.com/iflytek/ifly-workflow-mcp-server) ☆`28`
## Aggregators & Gateways


<a id="aggregators--gateways--aggregators"></a>
**Aggregators**

- Runs many MCP servers behind one endpoint [mcpjungle/MCPJungle](https://github.com/mcpjungle/MCPJungle) ☆`1,670`
- Unified MCP server aggregator [1mcp-app/agent](https://github.com/1mcp-app/agent) ☆`554`
- Create and run custom MCP servers on your own machines [boltmcp/boltmcp](https://github.com/boltmcp/boltmcp) ☆`374`
- Lets an agent add and proxy other MCP servers [sitbon/magg](https://github.com/sitbon/magg) ☆`142`
- Desktop manager for 14 AI clients and 9200+ MCP servers [folay-git/mcp-dock](https://github.com/folay-git/mcp-dock) ☆`132`
- Finds and runs tools across many MCP servers [portel-dev/ncp](https://github.com/portel-dev/ncp) ☆`102`
- Aggregates MCP servers while its hosted service winds down [VeriTeknik/pluggedin-mcp](https://github.com/VeriTeknik/pluggedin-mcp) ☆`52`
- Groups MCP servers into a local workspace [hamidra/yamcp](https://github.com/hamidra/yamcp) ☆`67`
- Discovers MCP servers and how to connect them [glenngillen/mcpmcp-server](https://github.com/glenngillen/mcpmcp-server) ☆`46`
- Exposes a Membrane account's integrations as tools [membranehq/mcp-server](https://github.com/membranehq/mcp-server) ☆`36`
- Combines several MCP servers into one interface [nazar256/combine-mcp](https://github.com/nazar256/combine-mcp) ☆`35`
- Suggests an MCP server when a tool is missing [wojtyniak/mcp-mcp](https://github.com/wojtyniak/mcp-mcp) ☆`23`

<a id="aggregators--gateways--gateways--proxies"></a>
**Gateways & Proxies**

- Dynamic API gateway with an AI gateway as well [apache/apisix](https://github.com/apache/apisix) ☆`17,474`
- API gateway for REST, GraphQL, gRPC, and MCP [TykTechnologies/tyk](https://github.com/TykTechnologies/tyk) ☆`10,916`
- Gateway for models, MCP, and agents, with failover [maximhq/bifrost](https://github.com/maximhq/bifrost) ☆`10,662`
- Proxy in front of AI agents and MCP servers [agentgateway/agentgateway](https://github.com/agentgateway/agentgateway) ☆`7,042`
- Gateway and registry in front of MCP, A2A and REST APIs [IBM/mcp-context-forge](https://github.com/IBM/mcp-context-forge) ☆`5,072`
- Serves MCP tools as an OpenAPI HTTP API [open-webui/mcpo](https://github.com/open-webui/mcpo) ☆`4,451`
- Runs stdio MCP servers over HTTP, SSE, or WebSockets [supercorp-ai/supergateway](https://github.com/supercorp-ai/supergateway) ☆`3,096`
- Self-hosted gateway to connect and operate MCP servers [samanhappy/mcphub](https://github.com/samanhappy/mcphub) ☆`2,943`
- Bridges stdio and Streamable HTTP or SSE, both ways [sparfenyuk/mcp-proxy](https://github.com/sparfenyuk/mcp-proxy) ☆`2,868`
- Runtime and gateway for deploying MCP servers in containers [stacklok/toolhive](https://github.com/stacklok/toolhive) ☆`2,410`
- Turns existing APIs and MCP servers into MCP endpoints [AmoyLab/Unla](https://github.com/AmoyLab/Unla) ☆`2,284`
- GraphQL federation gateway, in maintenance until May 2026 [grafbase/grafbase](https://github.com/grafbase/grafbase) ☆`1,225`
- MCP gateway and registry with OAuth [agentic-community/mcp-gateway-registry](https://github.com/agentic-community/mcp-gateway-registry) ☆`1,105`
- Self-hosted gateway from REST, SOAP, GraphQL, and SQL [HelpCode-ai/anythingmcp](https://github.com/HelpCode-ai/anythingmcp) ☆`895`
- Aggregates several MCP servers behind one HTTP endpoint [tbxark/mcp-proxy](https://github.com/tbxark/mcp-proxy) ☆`762`
- Governs outbound API and agent traffic, with live metrics [TheLunarCompany/lunar](https://github.com/TheLunarCompany/lunar) ☆`511`
- Federates MCP servers and holds new tools until review [smart-mcp-proxy/mcpproxy-go](https://github.com/smart-mcp-proxy/mcpproxy-go) ☆`471`
- Control plane to connect tools, run agents and track spend [decocms/studio](https://github.com/decocms/studio) ☆`423`
- Routes MCP servers and model providers through one endpoint [Nexus-Router/nexus](https://github.com/Nexus-Router/nexus) ☆`440`
- Plugin gateway that orchestrates other MCP servers [lasso-security/mcp-gateway](https://github.com/lasso-security/mcp-gateway) ☆`405`
- HTTP and SSE proxy for MCP servers that speak stdio [punkpeye/mcp-proxy](https://github.com/punkpeye/mcp-proxy) ☆`300`
- Queries a GraphQL or REST API, then post-processes in SQL [agoda-com/api-agent](https://github.com/agoda-com/api-agent) ☆`304`
- Checks coding-agent configs and hosts a local MCP gateway [btsouth/toolport](https://github.com/btsouth/toolport) ☆`252`
- Rust AI gateway with routing, guardrails, cache and limits [api7/aisix](https://github.com/api7/aisix) ☆`256`
- Turns an existing HTTP service into an MCP endpoint [sxhxliang/mcp-access-point](https://github.com/sxhxliang/mcp-access-point) ☆`187`
- OAuth bridge from Claude.ai to a self-hosted OpenClaw assistant [freema/openclaw-mcp](https://github.com/freema/openclaw-mcp) ☆`186`
- Type-safe remote access to MCP servers [ssut/Remote-MCP](https://github.com/ssut/Remote-MCP) ☆`207`
- One proxy in front of several MCP resource servers [adamwattis/mcp-proxy-server](https://github.com/adamwattis/mcp-proxy-server) ☆`201`
- Local gateway that adds Context7 only when needed [agiletec-inc/airis-mcp-gateway](https://github.com/agiletec-inc/airis-mcp-gateway) ☆`170`
- Searches, installs, and proxies other MCP servers [nacos-group/nacos-mcp-router](https://github.com/nacos-group/nacos-mcp-router) ☆`182`
- Proxy that runs agent tool calls under a policy [wanaku-ai/wanaku](https://github.com/wanaku-ai/wanaku) ☆`139`
- Exposes a task-sized toolset from many MCP servers [toolprint/hypertool-mcp](https://github.com/toolprint/hypertool-mcp) ☆`156`
- Aggregates other MCP servers into one plugged.in proxy [VeriTeknik/pluggedin-mcp-proxy](https://github.com/VeriTeknik/pluggedin-mcp-proxy) ☆`138`
- Hides the full tool catalog behind a small fixed menu [MikkoParkkola/mcp-gateway](https://github.com/MikkoParkkola/mcp-gateway) ☆`101`
- One server that routes to several backend MCP servers [kfirtoledo/multi-mcp](https://github.com/kfirtoledo/multi-mcp) ☆`111`
- STDIO-to-HTTP gateway, with an example server and client [boilingdata/mcp-server-and-gw](https://github.com/boilingdata/mcp-server-and-gw) ☆`91`
- Runs isolated copies of one MCP server side by side [lamemind/mcp-server-multiverse](https://github.com/lamemind/mcp-server-multiverse) ☆`82`
- Hosts local tools, forwards others, and shrinks the tool list [Rendeverance/toolfunnel](https://github.com/Rendeverance/toolfunnel) ☆`42`
- Runs MCP servers as containers, with one HTTP gateway [phildougherty/mcp-compose](https://github.com/phildougherty/mcp-compose) ☆`58`
- Routes a coding prompt to the local skills that fit [bshea-1/Routed](https://github.com/bshea-1/Routed) ☆`32`
- Self-hosted gateway for model routing, RAG, guardrails and traces [Cognipeer/console](https://github.com/Cognipeer/console) ☆`27`
- Gateway that reveals MCP tools gradually, to save context [Consiliency/pmcp](https://github.com/Consiliency/pmcp) ☆`24`
- Routes connected tools through one gateway, with audit [fastn-ai/fastn-mcp](https://github.com/fastn-ai/fastn-mcp) ☆`23`
- OAuth gateway in front of MCP servers [webrix-ai/secure-mcp-gateway](https://github.com/webrix-ai/secure-mcp-gateway) ☆`22`
- Lets an agent view and edit APISIX routes and upstreams [api7/apisix-mcp](https://github.com/api7/apisix-mcp) ☆`38`
- OAuth gateway that authenticates callers before MCP servers [oidebrett/mcpauth](https://github.com/oidebrett/mcpauth) ☆`32`
- Stores API credentials and enables those apps as tools [universal-mcp/universal-mcp](https://github.com/universal-mcp/universal-mcp) ☆`26`
- Stdio bridge to a Streamable HTTP server [pyroprompts/mcp-stdio-to-streamable-http-adapter](https://github.com/pyroprompts/mcp-stdio-to-streamable-http-adapter) ☆`26`
- Views and edits Higress gateway configuration [higress-group/higress-ops-mcp-server](https://github.com/higress-group/higress-ops-mcp-server) ☆`23`
- Wraps a stdio MCP server in a WebSocket [nick1udwig/ws-mcp](https://github.com/nick1udwig/ws-mcp) ☆`21`
- Local proxy that aggregates several MCP servers [kaichen/mcp-local-router](https://github.com/kaichen/mcp-local-router) ☆`19`

<a id="aggregators--gateways--platforms--registries"></a>
**Platforms & Registries**

- Community registry of MCP servers [modelcontextprotocol/registry](https://github.com/modelcontextprotocol/registry) ☆`7,600`
- Enterprise AI guardrails, registry, gateway, and orchestrator [archestra-ai/archestra](https://github.com/archestra-ai/archestra) ☆`4,509`
- Catalog of official Microsoft MCP servers [microsoft/mcp](https://github.com/microsoft/mcp) ☆`3,954`
- One MCP URL behind SSO, with per-user OAuth and an audit log [metorial/metorial](https://github.com/metorial/metorial) ☆`3,398`
- Directory of MCP servers at mcp.so [chatmcp/mcpso](https://github.com/chatmcp/mcpso) ☆`2,130`
- Curated list of remote MCP servers [jaw9c/awesome-remote-mcp-servers](https://github.com/jaw9c/awesome-remote-mcp-servers) ☆`1,262`
- Governs models, MCP servers, and agent access for an org [obot-platform/obot](https://github.com/obot-platform/obot) ☆`1,307`
- Installs MCP servers once and shares them with clients [pathintegral-institute/mcpm.sh](https://github.com/pathintegral-institute/mcpm.sh) ☆`1,036`
- Ranked list of MCP servers, updated weekly [tolkonepiu/best-of-mcp-servers](https://github.com/tolkonepiu/best-of-mcp-servers) ☆`440`
- Manages MCP servers and exposes them on one endpoint [ravitemer/mcp-hub](https://github.com/ravitemer/mcp-hub) ☆`532`
- Finds and installs agent skills and MCP apps from VS Code [VikashLoomba/copilot-mcp](https://github.com/VikashLoomba/copilot-mcp) ☆`507`
- Recommends an MCP server for a described task [liuyoshio/mcp-compass](https://github.com/liuyoshio/mcp-compass) ☆`259`
- Curated list of MCP servers for crypto [badkk/awesome-crypto-mcp-servers](https://github.com/badkk/awesome-crypto-mcp-servers) ☆`148`
- Org-wide skills, tools, permissions and identity for agents [Bevel-Software/Hexis](https://github.com/Bevel-Software/Hexis) ☆`143`
- CLI for discovering MCP server capabilities [rust-mcp-stack/mcp-discovery](https://github.com/rust-mcp-stack/mcp-discovery) ☆`90`
- Installs an MCP server into major AI clients [matthewdcage/cursor-mcp-installer](https://github.com/matthewdcage/cursor-mcp-installer) ☆`75`
- Activates personas, skills, and templates from a local portfolio [DollhouseMCP/mcp-server](https://github.com/DollhouseMCP/mcp-server) ☆`51`
- Finds MCP servers and configures them on this machine [particlefuture/1mcpserver](https://github.com/particlefuture/1mcpserver) ☆`54`
- One access key for commercial APIs, skills, and MCP servers [aiagenta2z/onekey-gateway](https://github.com/aiagenta2z/onekey-gateway) ☆`53`
- Lists free tiers and prices for developer infrastructure [robhunter/agentdeals](https://github.com/robhunter/agentdeals) ☆`27`
- Ecosystem for discovering and deploying MCP servers [mcp-agents-ai/mcp-agents-hub](https://github.com/mcp-agents-ai/mcp-agents-hub) ☆`45`
- One connection to the tools already linked in VeyraX [VeyraX/veyrax-mcp](https://github.com/VeyraX/veyrax-mcp) ☆`48`
- Searches a directory of agents, MCP servers, CLIs, and skills [tadas-github/a2asearch-mcp](https://github.com/tadas-github/a2asearch-mcp) ☆`22`
- Publishes reviewed agent skills and lets other agents run them [JinNing6/Noosphere](https://github.com/JinNing6/Noosphere) ☆`18`
- Monorepo of MCP servers and a shared config [Markgatcha/universal-mcp-toolkit](https://github.com/Markgatcha/universal-mcp-toolkit) ☆`16`
- Searches the PulseMCP directory of MCP servers [orliesaurus/pulsemcp-server](https://github.com/orliesaurus/pulsemcp-server) ☆`29`
- Lets an agent find and install other MCP tools [isaac-levine/forage](https://github.com/isaac-levine/forage) ☆`19`
- Collection of agent skills for Claude Code, Manus, and OpenClaw [bytesagain/ai-skills](https://github.com/bytesagain/ai-skills) ☆`16`
- Runs MCP servers from templates on Docker or Kubernetes [Data-Everything/MCP-Platform](https://github.com/Data-Everything/MCP-Platform) ☆`16`
## Browser Automation


<a id="browser-automation--browser-tools"></a>
**Browser Tools**

- AI browser agent as an MCP server and a web UI [feder-cr/Jobs_Applier_AI_Agent](https://github.com/feder-cr/Jobs_Applier_AI_Agent) ☆`32,950`
- Automates browser workflows with vision, on top of Playwright [Skyvern-AI/skyvern](https://github.com/Skyvern-AI/skyvern) ☆`23,752`
- Chrome extension that gives an agent the open browser [hangwin/mcp-chrome](https://github.com/hangwin/mcp-chrome) ☆`12,603`
- Lets an AI app drive the signed-in Chrome on this computer [BrowserMCP/mcp](https://github.com/BrowserMCP/mcp) ☆`7,545`
- Playwright web page content fetching [jae-jae/fetcher-mcp](https://github.com/jae-jae/fetcher-mcp) ☆`1,087`
- Browser agent that can hand control back to a person [LvcidPsyche/auto-browser](https://github.com/LvcidPsyche/auto-browser) ☆`931`
- Drives a browser with the browser-use library [kontext-security/browser-use-mcp-server](https://github.com/kontext-security/browser-use-mcp-server) ☆`850`
- Sends a pointed-at DOM element to the coding agent [etsd-tech/mcp-pointer](https://github.com/etsd-tech/mcp-pointer) ☆`601`
- Drives a new browser or an existing Chrome window [merajmehrabi/puppeteer-mcp-server](https://github.com/merajmehrabi/puppeteer-mcp-server) ☆`491`
- Drives a browser through Selenium WebDriver [angiejones/mcp-selenium](https://github.com/angiejones/mcp-selenium) ☆`434`
- Opens tabs and reads page text through a Firefox extension [eyalzh/browser-control-mcp](https://github.com/eyalzh/browser-control-mcp) ☆`370`
- Controls isolated Chromium profiles for multi-user tests [yushui2022/Moltskin-Browser](https://github.com/yushui2022/Moltskin-Browser) ☆`350`
- Drives the signed-in Chrome from the DOM, for an agent [fullselfbrowsing/FSB](https://github.com/fullselfbrowsing/FSB) ☆`215`
- Hosts a Chrome session an agent can hand back to a person [julianosig/easi.run](https://github.com/julianosig/easi.run) ☆`214`
- Connects an agent to the Perplexity Comet browser [hanzili/comet-mcp](https://github.com/hanzili/comet-mcp) ☆`183`
- Lets a person mark a web UI and send that to an agent [onllm-dev/onUI](https://github.com/onllm-dev/onUI) ☆`110`
- Pauses a signed-in Chrome task to ask the person, then continues [agent360dev/browser-mcp](https://github.com/agent360dev/browser-mcp) ☆`73`
- Runs one browser-use task in a fresh browser session [JovaniPink/mcp-browser-use](https://github.com/JovaniPink/mcp-browser-use) ☆`64`
- Drives the Chrome already open, with its existing logins [ofershap/real-browser-mcp](https://github.com/ofershap/real-browser-mcp) ☆`63`
- Lets Codex and Claude Code drive the Chrome already in use [BeatAPI/BeatBrowser](https://github.com/BeatAPI/BeatBrowser) ☆`59`
- Lets an assistant drive the local browsers [ndthanhdev/mcp-browser-kit](https://github.com/ndthanhdev/mcp-browser-kit) ☆`57`
- Stealth Chrome for agents over CDP, without Playwright [acunningham-ship-it/veilbrowser](https://github.com/acunningham-ship-it/veilbrowser) ☆`52`
- Drives browsers and mobile apps through WebdriverIO [webdriverio/mcp](https://github.com/webdriverio/mcp) ☆`47`
- Solves CAPTCHAs and collects web data for an agent [2captcha/2captcha-mcp](https://github.com/2captcha/2captcha-mcp) ☆`48`
- Lets Claude Desktop drive a browser and run JavaScript [imprvhub/mcp-browser-agent](https://github.com/imprvhub/mcp-browser-agent) ☆`44`
- Fetches a login-protected page after the person approves [ymw0407/auth-fetch-mcp](https://github.com/ymw0407/auth-fetch-mcp) ☆`36`
- Web scraping with AI-driven interaction handling [djannot/puppeteer-vision-mcp](https://github.com/djannot/puppeteer-vision-mcp) ☆`49`
- Self-hosted stealth browser an agent can see and drive [autokeren/ghostfox](https://github.com/autokeren/ghostfox) ☆`28`
- Manages GoLogin browser profiles, proxies, and fingerprints [gologinapp/gologin-mcp](https://github.com/gologinapp/gologin-mcp) ☆`24`
- Puts hover labels on page elements, with no extension [mcpware/ui-annotator-mcp](https://github.com/mcpware/ui-annotator-mcp) ☆`22`
- Drives Chrome over CDP from a Rust library [BB-fat/browser-use-rs](https://github.com/BB-fat/browser-use-rs) ☆`44`
- Browser automation that uses semantic snapshots, not raw HTML [drisplabs/browser-mcp](https://github.com/drisplabs/browser-mcp) ☆`19`
- Records a logged-in browser task and replays it without a model [LeonTing1010/tap](https://github.com/LeonTing1010/tap) ☆`18`
- Drives Zen Browser over a WebSocket, without Selenium [sh6drack/zen-mcp](https://github.com/sh6drack/zen-mcp) ☆`34`
- Browses without Chrome, and can hand off to a real browser [protostatis/unbrowser](https://github.com/protostatis/unbrowser) ☆`18`

<a id="browser-automation--cloud-services"></a>
**Cloud Services**

- Cloud browsers and a Playwright framework for agents [nottelabs/notte](https://github.com/nottelabs/notte) ☆`2,148`
- Scrapes pages and runs browser agents in Hyperbrowser [hyperbrowserai/mcp](https://github.com/hyperbrowserai/mcp) ☆`791`
- Runs and debugs BrowserStack tests from the editor [browserstack/mcp-server](https://github.com/browserstack/mcp-server) ☆`155`
- Runs cloud browsers on Kernel [kernel/kernel-mcp-server](https://github.com/kernel/kernel-mcp-server) ☆`40`
- Exposes the Browserless scraper API to an agent [browserless/browserless-mcp](https://github.com/browserless/browserless-mcp) ☆`20`

<a id="browser-automation--devtools"></a>
**DevTools**

- Lets a coding agent inspect and drive live Chrome [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) ☆`64,658`
- Streams console, network, and screenshots from Chrome [AgentDeskAI/browser-tools-mcp](https://github.com/AgentDeskAI/browser-tools-mcp) ☆`7,349`
- Drives the signed-in Safari through AppleScript [achiya-automation/safari-mcp](https://github.com/achiya-automation/safari-mcp) ☆`259`

<a id="browser-automation--playwright"></a>
**Playwright**

- Lets an agent drive pages through accessibility snapshots [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp) ☆`41,442`
- Drives pages with Playwright and can emit test code [executeautomation/mcp-playwright](https://github.com/executeautomation/mcp-playwright) ☆`5,684`
- Stealth Firefox browsing that avoids anti-bot checks [oss-invisible/playwright_mcp](https://github.com/oss-invisible/playwright_mcp) ☆`570`
- Drives pages, takes screenshots, and runs JavaScript [VikashLoomba/MCP-Server-Playwright](https://github.com/VikashLoomba/MCP-Server-Playwright) ☆`298`
- Runs Playwright MCP tools on CloakBrowser Chromium [swimmwatch/cloakbrowser-mcp](https://github.com/swimmwatch/cloakbrowser-mcp) ☆`192`
- Clicks, fills, and screenshots a page [blackwhite084/playwright-plus-python-mcp](https://github.com/blackwhite084/playwright-plus-python-mcp) ☆`187`
- Records a browser page as a GIF or video [mcpware/pagecast](https://github.com/mcpware/pagecast) ☆`58`
- Browses headless with Playwright and returns the page [random-robbie/mcp-web-browser](https://github.com/random-robbie/mcp-web-browser) ☆`27`
- Sample of Azure OpenAI browsing through Playwright [kimtth/mcp-aoai-web-browsing](https://github.com/kimtth/mcp-aoai-web-browsing) ☆`35`
- Drives a page with Playwright and Greasemonkey scripts [robertheadley/chrome-debug-mcp](https://github.com/robertheadley/chrome-debug-mcp) ☆`45`
- Drives pages with Playwright from Python [twolven/mcp-server-puppeteer-py](https://github.com/twolven/mcp-server-puppeteer-py) ☆`19`
## CLI Tools


<a id="cli-tools--shell"></a>
**Shell**

- Gives agents desktop drivers, sandboxes, and computer-use benchmarks [trycua/cua](https://github.com/trycua/cua) ☆`37,050`
- Lets an agent use the Windows desktop, files, and apps [CursorTouch/Windows-MCP](https://github.com/CursorTouch/Windows-MCP) ☆`13,214`
- Searches files, edits them, and runs commands [wonderwhy-er/DesktopCommanderMCP](https://github.com/wonderwhy-er/DesktopCommanderMCP) ☆`10,691`
- Calls MCP servers from TypeScript or the command line [openclaw/mcporter](https://github.com/openclaw/mcporter) ☆`5,182`
- Turns an MCP, OpenAPI, or GraphQL server into a CLI [knowsuchagency/mcp2cli](https://github.com/knowsuchagency/mcp2cli) ☆`2,468`
- CLI for calling MCP servers over stdio or HTTP [f/mcptools](https://github.com/f/mcptools) ☆`1,639`
- Runs SSH commands and transfers files on a remote host [classfang/ssh-mcp-server](https://github.com/classfang/ssh-mcp-server) ☆`1,166`
- Runs SSH commands on Linux hosts, with approval [tufantunc/ssh-mcp](https://github.com/tufantunc/ssh-mcp) ☆`982`
- Translates bash to PowerShell and runs it on Windows [20000419/fauxnix](https://github.com/20000419/fauxnix) ☆`793`
- Runs SSH commands and copies files, with approval [bvisible/mcp-ssh-manager](https://github.com/bvisible/mcp-ssh-manager) ☆`591`
- Runs commands in the current iTerm session [ferrislucas/iterm-mcp](https://github.com/ferrislucas/iterm-mcp) ☆`574`
- Shares one skill and MCP set across agents, with smaller schemas [activeing123/mcptoon](https://github.com/activeing123/mcptoon) ☆`453`
- CLI that lists and calls tools on an MCP server [wong2/mcp-cli](https://github.com/wong2/mcp-cli) ☆`447`
- Gives a model control of the local desktop [domdomegg/computer-use-mcp](https://github.com/domdomegg/computer-use-mcp) ☆`419`
- Desktop control from screen text and accessibility names [AmrDab/clawdcursor](https://github.com/AmrDab/clawdcursor) ☆`413`
- Typed Linux admin actions with an audit log and rollback [lacs-project/sysknife](https://github.com/lacs-project/sysknife) ☆`359`
- Reads and controls tmux panes, and can run commands there [nickgnd/tmux-mcp](https://github.com/nickgnd/tmux-mcp) ☆`307`
- Runs a shell command or an argv process on the host [g0t4/mcp-server-commands](https://github.com/g0t4/mcp-server-commands) ☆`238`
- Runs allowlisted shell commands and writes an audit log [tumf/mcp-shell-server](https://github.com/tumf/mcp-shell-server) ☆`200`
- CLI and local server for many clients and model APIs, with rollback [sandbaseai/cli](https://github.com/sandbaseai/cli) ☆`184`
- Controls the mouse and keyboard and reads the screen with OCR [AB498/computer-control-mcp](https://github.com/AB498/computer-control-mcp) ☆`179`
- Gives an agent Android environments to develop and test on [babelcloud/gbox](https://github.com/babelcloud/gbox) ☆`185`
- Runs allowlisted commands and flags in one directory [MladenSU/cli-mcp-server](https://github.com/MladenSU/cli-mcp-server) ☆`176`
- Local shell history that also records what agents ran [AppachiTech/suvadu](https://github.com/AppachiTech/suvadu) ☆`135`
- Runs file and git tools, with a raw shell only if enabled [sonirico/mcp-shell](https://github.com/sonirico/mcp-shell) ☆`116`
- Runs show commands and guarded config through pyATS [automateyournetwork/pyATS_MCP](https://github.com/automateyournetwork/pyATS_MCP) ☆`92`
- Manages SSH hosts from a terminal UI and an MCP server [danmartuszewski/hop](https://github.com/danmartuszewski/hop) ☆`64`
- Runs Justfile recipes without opening the Justfile [PromptExecution/just-mcp](https://github.com/PromptExecution/just-mcp) ☆`61`
- Turns YAML-defined shell commands into MCP tools [inercia/MCPShell](https://github.com/inercia/MCPShell) ☆`73`
- Clicks and types in the background via accessibility [munimtechnologies/munim-computer-use](https://github.com/munimtechnologies/munim-computer-use) ☆`57`
- Runs local and SSH consoles and checks their output [ooples/mcp-console-automation](https://github.com/ooples/mcp-console-automation) ☆`55`
- Clicks desktop apps via accessibility and browsers via CDP [Touchpoint-Labs/Touchpoint](https://github.com/Touchpoint-Labs/Touchpoint) ☆`52`
- Reads the screen with OmniParser and operates the GUI [NON906/omniparser-autogui-mcp](https://github.com/NON906/omniparser-autogui-mcp) ☆`71`
- Searches the Arch Wiki, AUR, and official packages [nihalxkumar/arch-mcp](https://github.com/nihalxkumar/arch-mcp) ☆`64`
- Captures the screen and controls the mouse and keyboard [Mtehabsim/ScreenPilot](https://github.com/Mtehabsim/ScreenPilot) ☆`55`
- Drives Windows apps by control name, not by pixels [Harusame64/desktop-touch-mcp](https://github.com/Harusame64/desktop-touch-mcp) ☆`28`
- Gives an agent a persistent interactive terminal [yiwenlu66/PiloTY](https://github.com/yiwenlu66/PiloTY) ☆`44`
- Opens interactive shells, SSH sessions, and serial ports [raychao-oao/pty-mcp](https://github.com/raychao-oao/pty-mcp) ☆`21`
- Runs the command after approval and keeps a signed receipt [OthmaneBlial/term_mcp_deepseek](https://github.com/OthmaneBlial/term_mcp_deepseek) ☆`17`
- Combines screenshots, OCR, windows, and shortcuts in the menu bar [ostapondo/Plonk](https://github.com/ostapondo/Plonk) ☆`17`
- Sends real mouse and keyboard input through a Pico USB device [tinqiao-oss/clawtouch-mcp](https://github.com/tinqiao-oss/clawtouch-mcp) ☆`17`
- Runs shell, file, and git commands for Claude, locally or over SSH [54yyyu/code-mcp](https://github.com/54yyyu/code-mcp) ☆`38`
- Controls Hyprland windows, layouts, and inputs through hyprctl [stefanoamorelli/hyprmcp](https://github.com/stefanoamorelli/hyprmcp) ☆`34`
- Spawns persistent terminals and returns only new output [ferodrigop/forge](https://github.com/ferodrigop/forge) ☆`29`
- Wraps a Click, Typer, or argparse program as MCP tools [ofek/pycli-mcp](https://github.com/ofek/pycli-mcp) ☆`22`
- Turns any CLI into MCP tools from its --help text [eirikb/any-cli-mcp-server](https://github.com/eirikb/any-cli-mcp-server) ☆`27`
- Runs a Windows or Linux shell and commands over SSH [PhialsBasement/CMD-MCP-Server](https://github.com/PhialsBasement/CMD-MCP-Server) ☆`26`
- Drives terminal apps through a Terminal State Tree [aybelatchane/mcp-server-terminal](https://github.com/aybelatchane/mcp-server-terminal) ☆`21`
- Stores SSH hosts in groups and runs commands across them [blakerouse/ssh-mcp](https://github.com/blakerouse/ssh-mcp) ☆`21`
- Searches files with the local grep binary [erniebrodeur/mcp-grep](https://github.com/erniebrodeur/mcp-grep) ☆`25`
- Opens REPLs, SSH, database clients, and Docker [amol21p/mcp-interactive-terminal](https://github.com/amol21p/mcp-interactive-terminal) ☆`19`

<a id="cli-tools--local-mac"></a>
**Local Mac**

- Exposes calendar, mail, messages, files, and other Mac apps [mattt/iMCP](https://github.com/mattt/iMCP) ☆`2,108`
- Controls a local or remote Mac desktop [baryhuang/mcp-remote-macos-use](https://github.com/baryhuang/mcp-remote-macos-use) ☆`493`
- Runs AppleScript to control the Mac [peakmojo/applescript-mcp](https://github.com/peakmojo/applescript-mcp) ☆`467`
- Runs AppleScript for calendars, files, and notifications [joshrutkowski/applescript-mcp](https://github.com/joshrutkowski/applescript-mcp) ☆`399`
- Uses AppleScript or iCloud for mail, calendar, notes, and messages [MrGo2/icloud-mcp](https://github.com/MrGo2/icloud-mcp) ☆`111`
- Lets an assistant use Mac apps, files, the terminal, and the browser [bulutarkan/mac-mcp](https://github.com/bulutarkan/mac-mcp) ☆`106`
- Connects local mail, chat, files, and Office for agents [colibird-ai/local-mcp-releases](https://github.com/colibird-ai/local-mcp-releases) ☆`91`
- Controls the macOS mouse and keyboard through SwiftAutoGUI [NakaokaRei/swift-mcp-gui](https://github.com/NakaokaRei/swift-mcp-gui) ☆`61`
- Uses Mail, Calendar, Reminders, Messages, and other Mac apps [JonathanRReed/Apple-MCPs](https://github.com/JonathanRReed/Apple-MCPs) ☆`44`
- Lets a coding agent launch, drive, and debug a native GUI app [fixed-width/glass](https://github.com/fixed-width/glass) ☆`33`
- Launch, screenshot and interact with any TUI app. [nvms/tui-mcp](https://github.com/nvms/tui-mcp) ☆`16`
## CRM & ERP


<a id="crm--erp--crm"></a>
**CRM**

- CRM for companies, people and deals that an agent can update [relaticle/relaticle](https://github.com/relaticle/relaticle) ☆`1,986`
- CRM for contacts, deals and follow-ups an agent can update [customermates/customermates](https://github.com/customermates/customermates) ☆`227`
- Queries and edits Salesforce records, metadata, and Apex [tsmztech/mcp-server-salesforce](https://github.com/tsmztech/mcp-server-salesforce) ☆`170`
- Runs SOQL and SOSL queries and edits Salesforce records [smn2gnt/MCP-Salesforce](https://github.com/smn2gnt/MCP-Salesforce) ☆`180`
- Creates and reads HubSpot contacts, companies, and activity [baryhuang/mcp-hubspot](https://github.com/baryhuang/mcp-hubspot) ☆`129`
- Connects an agent to SaaS apps through Maton [maton-ai/agent-toolkit](https://github.com/maton-ai/agent-toolkit) ☆`50`
- Reads and edits Dynamics 365 F&O data, metadata, and reports [mafzaal/d365fo-client](https://github.com/mafzaal/d365fo-client) ☆`43`
- Keeps a founder's CRM, tasks, ledger, feeds, and memory [OurThinkTank/founders-os](https://github.com/OurThinkTank/founders-os) ☆`26`
- Reads and edits any Salesforce object, and can back it up [AiondaDotCom/mcp-salesforce](https://github.com/AiondaDotCom/mcp-salesforce) ☆`17`
- Reads and edits Dynamics 365 accounts [srikanth-paladugula/mcp-dynamics365-server](https://github.com/srikanth-paladugula/mcp-dynamics365-server) ☆`23`
- Reads Attio company records and writes company notes [hmk/attio-mcp-server](https://github.com/hmk/attio-mcp-server) ☆`16`

<a id="crm--erp--erp"></a>
**ERP**

- Gives agents access to Odoo, with writes that need approval [erpipe-org/mcp-odoo](https://github.com/erpipe-org/mcp-odoo) ☆`442`
- Reads and edits Odoo records, and can run workflow actions [ivnvxd/mcp-server-odoo](https://github.com/ivnvxd/mcp-server-odoo) ☆`425`
- Reads and edits records in a 1C:Enterprise database [infaton/MCP35](https://github.com/infaton/MCP35) ☆`49`
- Runs NetSuite SuiteQL, reports, and saved searches [dsvantien/netsuite-mcp-server](https://github.com/dsvantien/netsuite-mcp-server) ☆`21`
## Cloud & Infrastructure


<a id="cloud--infrastructure--aws"></a>
**AWS**

- Collects specialized MCP servers for AWS services [awslabs/mcp](https://github.com/awslabs/mcp) ☆`10,063`
- Blocks wasteful AWS spend in IaC and in a live account [towardsthecloud/cloudburn](https://github.com/towardsthecloud/cloudburn) ☆`1,799`
- Reads AWS Cost Explorer spend and Bedrock usage [aarora79/aws-cost-explorer-mcp-server](https://github.com/aarora79/aws-cost-explorer-mcp-server) ☆`127`
- Runs S3 and DynamoDB operations and logs them [rishikavikondala/mcp-server-aws](https://github.com/rishikavikondala/mcp-server-aws) ☆`128`
- Lists S3 buckets and reads objects, including PDFs [aws-samples/sample-mcp-server-s3](https://github.com/aws-samples/sample-mcp-server-s3) ☆`78`
- Reads GuardDuty, Security Hub, and CloudTrail findings [groovyBugify/aws-security-mcp](https://github.com/groovyBugify/aws-security-mcp) ☆`84`
- Lets an agent start LocalStack and deploy into it [localstack/localstack-mcp-server](https://github.com/localstack/localstack-mcp-server) ☆`30`
- Inspects AWS databases, queues, functions, and IaC drift [Sidd27/infrawise](https://github.com/Sidd27/infrawise) ☆`22`
- Runs boto3 code against AWS resources [baryhuang/mcp-server-aws-resources-python](https://github.com/baryhuang/mcp-server-aws-resources-python) ☆`24`

<a id="cloud--infrastructure--cloud-platforms"></a>
**Cloud Platforms**

- Lists Google's official MCP servers and Cloud examples [google/mcp](https://github.com/google/mcp) ☆`4,803`
- Exposes separate MCP servers for Cloudflare products [cloudflare/mcp-server-cloudflare](https://github.com/cloudflare/mcp-server-cloudflare) ☆`4,553`
- Calls the Cloudflare API from a small code-mode tool set [cloudflare/mcp](https://github.com/cloudflare/mcp) ☆`1,306`
- Runs CloudBase databases, functions, and storage [TencentCloudBase/CloudBase-AI-Toolkit](https://github.com/TencentCloudBase/CloudBase-AI-Toolkit) ☆`1,182`
- Lets an agent run gcloud commands [googleapis/gcloud-mcp](https://github.com/googleapis/gcloud-mcp) ☆`972`
- Deploys apps to Cloud Run and reads their logs [GoogleCloudPlatform/cloud-run-mcp](https://github.com/GoogleCloudPlatform/cloud-run-mcp) ☆`650`
- Exposes Cloudflare Worker methods as MCP tools [cloudflare/workers-mcp](https://github.com/cloudflare/workers-mcp) ☆`648`
- Shares Volcengine MCP servers for its cloud products [volcengine/mcp-server](https://github.com/volcengine/mcp-server) ☆`337`
- Manages Render services, databases, and deploy logs [render-oss/render-mcp-server](https://github.com/render-oss/render-mcp-server) ☆`210`
- Calls the Hostinger API, hosted or from this package [hostinger/mcp](https://github.com/hostinger/mcp) ☆`186`
- Queries and edits Google Cloud resources [eniayomi/gcp-mcp](https://github.com/eniayomi/gcp-mcp) ☆`199`
- Manages ECS, RDS, OSS, and VPC on Alibaba Cloud [aliyun/alibaba-cloud-ops-mcp-server](https://github.com/aliyun/alibaba-cloud-ops-mcp-server) ☆`139`
- Manages Hetzner servers, volumes, firewalls, and SSH keys [dkruyt/mcp-hetzner](https://github.com/dkruyt/mcp-hetzner) ☆`163`
- Manages Heroku apps through the Heroku CLI [heroku/heroku-mcp-server](https://github.com/heroku/heroku-mcp-server) ☆`83`
- Queries cloud costs, tags, and usage in Vantage [vantage-sh/vantage-mcp-server](https://github.com/vantage-sh/vantage-mcp-server) ☆`86`
- Answers cloud cost questions from FinOps playbooks [OptimNow/cloud-finops-skills](https://github.com/OptimNow/cloud-finops-skills) ☆`80`
- Manages Backblaze B2 buckets, objects, and keys [Backblaze/b2-mcp](https://github.com/Backblaze/b2-mcp) ☆`52`
- Lets a coding agent add auth, a database, storage, and functions [InsForge/insforge-mcp](https://github.com/InsForge/insforge-mcp) ☆`38`
- Manages Porkbun domains, DNS, and the rest of the v3 API [oborseth/Porkbun-MCP](https://github.com/oborseth/Porkbun-MCP) ☆`39`
- Manages AWS, Hetzner, OVH, and SSH hosts from one terminal [zb-ss/servonaut](https://github.com/zb-ss/servonaut) ☆`33`
- Manages Liveblocks rooms, comments, and storage [liveblocks/liveblocks-mcp-server](https://github.com/liveblocks/liveblocks-mcp-server) ☆`20`
- Prices a planned cloud command before the agent runs it [getnable/finopsmcp](https://github.com/getnable/finopsmcp) ☆`20`
- Manages PythonAnywhere files, apps, and tasks [pythonanywhere/pythonanywhere-mcp-server](https://github.com/pythonanywhere/pythonanywhere-mcp-server) ☆`18`
- Runs Azure Resource Graph queries [hardik-id/azure-resource-graph-mcp-server](https://github.com/hardik-id/azure-resource-graph-mcp-server) ☆`18`
- Collects Azure samples for hosting and calling MCP servers [Azure-Samples/mcp](https://github.com/Azure-Samples/mcp) ☆`42`
- Uploads, lists, and processes files in Tencent COS [Tencent/cos-mcp](https://github.com/Tencent/cos-mcp) ☆`41`
- Lists and rents Hyperbolic GPU instances [HyperbolicLabs/hyperbolic-mcp](https://github.com/HyperbolicLabs/hyperbolic-mcp) ☆`17`
- Manages local and remote Docker daemons with typed tools [L337-org/docker-mcp](https://github.com/L337-org/docker-mcp) ☆`18`
- Manages Qiniu storage, CDN, images, and live streams [qiniu/qiniu-mcp-server](https://github.com/qiniu/qiniu-mcp-server) ☆`39`
- Runs flyctl commands for Fly.io apps [superfly/flymcp](https://github.com/superfly/flymcp) ☆`34`
- Manages storacha.network spaces and uploads through w3 [alexbakers/mcp-ipfs](https://github.com/alexbakers/mcp-ipfs) ☆`22`
- Manages Consul services, health checks, and the KV store [kocierik/consul-mcp-server](https://github.com/kocierik/consul-mcp-server) ☆`18`

<a id="cloud--infrastructure--kubernetes"></a>
**Kubernetes**

- Shows Kubernetes issues and topology, and serves them over MCP [skyhook-io/radar](https://github.com/skyhook-io/radar) ☆`4,550`
- Manages Kubernetes and OpenShift resources and Helm [containers/kubernetes-mcp-server](https://github.com/containers/kubernetes-mcp-server) ☆`2,356`
- Manages Kubernetes resources from a kubeconfig [Flux159/mcp-server-kubernetes](https://github.com/Flux159/mcp-server-kubernetes) ☆`1,622`
- Manages Kubernetes workloads and Helm through chat [rohitg00/kubectl-mcp-server](https://github.com/rohitg00/kubectl-mcp-server) ☆`979`
- Routes and manages MCP servers running on Kubernetes [microsoft/mcp-gateway](https://github.com/microsoft/mcp-gateway) ☆`947`
- Runs a multi-cluster Kubernetes dashboard with built-in MCP [weibaohui/k8m](https://github.com/weibaohui/k8m) ☆`903`
- Manages Argo CD applications [argoproj-labs/mcp-for-argocd](https://github.com/argoproj-labs/mcp-for-argocd) ☆`624`
- Lists and edits Kubernetes resources, pods, and logs [strowk/mcp-k8s-go](https://github.com/strowk/mcp-k8s-go) ☆`384`
- Recommends Kubernetes deploys and remediates issues [vfarcic/dot-ai](https://github.com/vfarcic/dot-ai) ☆`338`
- Reads and edits Kubernetes resources and pod logs [reza-gholizade/k8s-mcp-server](https://github.com/reza-gholizade/k8s-mcp-server) ☆`191`
- Runs a multi-cluster Kubernetes dashboard [kubestellar/console](https://github.com/kubestellar/console) ☆`162`
- Reads and edits Kubernetes resources and Helm releases [silenceper/mcp-k8s](https://github.com/silenceper/mcp-k8s) ☆`152`
- Offers a Go SDK for Kubernetes calls and an MCP server [weibaohui/kom](https://github.com/weibaohui/kom) ☆`150`
- Lists and applies Kubernetes resources and runs commands in pods [StacklokLabs/mkp](https://github.com/StacklokLabs/mkp) ☆`60`
- Reads Helm chart files and values without Helm installed [zekker6/mcp-helm](https://github.com/zekker6/mcp-helm) ☆`30`
- Deploys MCP servers on Kubernetes and checks that they speak MCP [vitorbari/mcp-operator](https://github.com/vitorbari/mcp-operator) ☆`29`
- Infrastructure access broker for AI agents - SSH & Kubernetes [luisgf/infrabroker](https://github.com/luisgf/infrabroker) ☆`16`
- Manages Kubernetes resources and diagnoses workloads [wenhuwang/mcp-k8s-eye](https://github.com/wenhuwang/mcp-k8s-eye) ☆`29`
- Creates and updates Kubernetes apps as Cyclops modules [cyclops-ui/mcp-cyclops](https://github.com/cyclops-ui/mcp-cyclops) ☆`30`
- Manages Kubernetes workloads, networking, storage, and RBAC [basebandit/kai](https://github.com/basebandit/kai) ☆`20`
- Reads KubeSphere workspaces, clusters, users, and extensions [kubesphere/ks-mcp-server](https://github.com/kubesphere/ks-mcp-server) ☆`17`
- Manages and troubleshoots cert-manager certificates [pibblokto/cert-manager-mcp-server](https://github.com/pibblokto/cert-manager-mcp-server) ☆`23`
- Manages several Kubernetes clusters from one server [razvanmacovei/k8s-multicluster-mcp](https://github.com/razvanmacovei/k8s-multicluster-mcp) ☆`16`

<a id="cloud--infrastructure--virtualization--iac"></a>
**Virtualization & IaC**

- Reads Terraform providers, modules, and HCP workspaces [hashicorp/terraform-mcp-server](https://github.com/hashicorp/terraform-mcp-server) ☆`1,576`
- Plans and applies local Terraform and reads registry data [nwiizo/tfmcp](https://github.com/nwiizo/tfmcp) ☆`371`
- Calls Portainer for environments, GitOps, Docker, and Kubernetes [portainer/portainer-mcp](https://github.com/portainer/portainer-mcp) ☆`244`
- Searches Docker Hub images and manages repositories [docker/hub-mcp](https://github.com/docker/hub-mcp) ☆`173`
- Manages 1Panel websites, certificates, apps, and databases [1Panel-dev/mcp-1panel](https://github.com/1Panel-dev/mcp-1panel) ☆`174`
- Manages virtual machines on ESXi and vCenter [bright8192/esxi-mcp-server](https://github.com/bright8192/esxi-mcp-server) ☆`65`
- Inspects Nomad jobs, nodes, and variables, and can change them [kocierik/mcp-nomad](https://github.com/kocierik/mcp-nomad) ☆`61`
- Reads one OpenStack project and can change it when enabled [call518/MCP-OpenStack-Ops](https://github.com/call518/MCP-OpenStack-Ops) ☆`56`
- Manages containerd containers and images through CRI [jokemanfire/mcp-containerd](https://github.com/jokemanfire/mcp-containerd) ☆`54`
- Creates Proxmox VMs and containers and manages snapshots [felhen-ai/mcp-proxmox](https://github.com/felhen-ai/mcp-proxmox) ☆`20`
- Deploys a static website onto 1Panel [ruibaby/1Panel-mcp](https://github.com/ruibaby/1Panel-mcp) ☆`36`
- Runs Ansible playbooks and roles against an inventory [bsahane/mcp-ansible](https://github.com/bsahane/mcp-ansible) ☆`30`
- Manages OpenStack servers, images, and networks [openstack-kr/python-openstackmcp-server](https://github.com/openstack-kr/python-openstackmcp-server) ☆`19`
- Manages Terraform Cloud workspaces, runs, and plans [severity1/terraform-cloud-mcp](https://github.com/severity1/terraform-cloud-mcp) ☆`23`
## Communication & Messaging


<a id="communication--messaging--apple-messages"></a>
**Apple Messages**

- Searches, reads, and sends macOS Messages [carterlasalle/mac_messages_mcp](https://github.com/carterlasalle/mac_messages_mcp) ☆`350`
- Queries iMessage chats and attachments [hannesrudolph/imessage-query-fastmcp-mcp-server](https://github.com/hannesrudolph/imessage-query-fastmcp-mcp-server) ☆`86`
- Reads the local iMessage database and can search contacts [wyattjoh/imessage-mcp](https://github.com/wyattjoh/imessage-mcp) ☆`29`

<a id="communication--messaging--email"></a>
**Email**

- Organizes a Gmail or Outlook inbox and drafts replies [elie222/inbox-zero](https://github.com/elie222/inbox-zero) ☆`13,446`
- Gives an agent an inbox it can read and send from [Atomic-Mail/atomic-mail-agentic](https://github.com/Atomic-Mail/atomic-mail-agentic) ☆`261`
- Reads, searches, sends, and files mail over IMAP and SMTP [codefuturist/email-mcp](https://github.com/codefuturist/email-mcp) ☆`188`
- Searches, moves, and sends mail on a JMAP server [wyattjoh/jmap-mcp](https://github.com/wyattjoh/jmap-mcp) ☆`180`
- Reads and sends mail over IMAP, SMTP, EWS, and Graph [tecnologicachile/mail-mcp](https://github.com/tecnologicachile/mail-mcp) ☆`135`
- Reads and sends Fastmail mail, contacts, and calendar [MadLlama25/fastmail-mcp](https://github.com/MadLlama25/fastmail-mcp) ☆`131`
- Searches, drafts, and sends Proton Mail via Bridge [googlarz/proton-mail-bridge-client](https://github.com/googlarz/proton-mail-bridge-client) ☆`112`
- Searches, reads, and sends mail [ZilongXue/claude-post](https://github.com/ZilongXue/claude-post) ☆`113`
- Searches the full text of Apple Mail, including large mailboxes [imdinu/apple-mail-mcp](https://github.com/imdinu/apple-mail-mcp) ☆`80`
- Manages Nylas mail, calendar, and contacts from the CLI or MCP [nylas/cli](https://github.com/nylas/cli) ☆`86`
- Exposes the hosted AgentMail tool catalog [agentmail-to/agentmail-mcp](https://github.com/agentmail-to/agentmail-mcp) ☆`73`
- Sends Mailgun mail and manages domains, routes, and templates [mailgun/mailgun-mcp-server](https://github.com/mailgun/mailgun-mcp-server) ☆`66`
- Sends and tests mail through Mailtrap, including sandboxes [mailtrap/mailtrap-mcp](https://github.com/mailtrap/mailtrap-mcp) ☆`66`
- Self-hosts agent mail and records task handoffs [openagentemail/openagentemail](https://github.com/openagentemail/openagentemail) ☆`62`
- Sends attached mail and searches files to attach [Shy2593666979/mcp-server-email](https://github.com/Shy2593666979/mcp-server-email) ☆`81`
- Sends and reads mail through the Qubrics SDKs and MCP tools [qubrics/qubrics-sdk](https://github.com/qubrics/qubrics-sdk) ☆`54`
- Gives an agent approved access to mail, calendar, and files [adecubed/gigamail](https://github.com/adecubed/gigamail) ☆`51`
- Manages Outlook calendar and mail, and drafts messages [desek/outlook-local-mcp](https://github.com/desek/outlook-local-mcp) ☆`49`
- Searches Apple Mail's own index, sends mail, and triages by plan [parasxos/apple-mail-mcp](https://github.com/parasxos/apple-mail-mcp) ☆`46`
- Manages Outlook mail, calendar, contacts, and rules [littlebearapps/outlook-assistant](https://github.com/littlebearapps/outlook-assistant) ☆`42`
- Reads and sends Gmail without storing credentials locally [baryhuang/mcp-headless-gmail](https://github.com/baryhuang/mcp-headless-gmail) ☆`55`
- Reads and sends Gmail, Outlook, iCloud, and IMAP from one server [marlinjai/email-mcp](https://github.com/marlinjai/email-mcp) ☆`30`
- Serves read-only IMAP mail from a local notmuch index [wildsurfer/your-mail-mcp](https://github.com/wildsurfer/your-mail-mcp) ☆`22`
- Parses Outlook attachments, sends local files [Zacccck/Claude-MCP-Read-Email-Attachments](https://github.com/Zacccck/Claude-MCP-Read-Email-Attachments) ☆`21`
- Expose IMAP mail operations as tools for an AI assistant [langmail/imap-mcp](https://github.com/langmail/imap-mcp) ☆`17`
- Sends plain or HTML email with attachments over SMTP [egyptianego17/email-mcp-server](https://github.com/egyptianego17/email-mcp-server) ☆`28`

<a id="communication--messaging--messengers"></a>
**Messengers**

- Searches and sends personal WhatsApp chats, including media [lharries/whatsapp-mcp](https://github.com/lharries/whatsapp-mcp) ☆`7,135`
- Searches, drafts, and sends Telegram chats, media, and contacts [chigwell/telegram-mcp](https://github.com/chigwell/telegram-mcp) ☆`2,294`
- Sends text and flex messages from a LINE Official Account [line/line-bot-mcp-server](https://github.com/line/line-bot-mcp-server) ☆`822`
- Lists Telegram dialogs, reads messages, and sends drafts [chaindead/telegram-mcp](https://github.com/chaindead/telegram-mcp) ☆`356`
- Reads Telegram dialogs and unread messages [sparfenyuk/mcp-telegram](https://github.com/sparfenyuk/mcp-telegram) ☆`194`
- Runs a personal Telegram account, self-hosted or hosted [mcp-telegram/mcp-telegram](https://github.com/mcp-telegram/mcp-telegram) ☆`87`
- Lets local Claude Code answer about a repo from Telegram [areweai/tsgram-mcp](https://github.com/areweai/tsgram-mcp) ☆`88`
- Exposes eight Telegram tools over HTTP or stdio [leshchenko1979/fast-mcp-telegram](https://github.com/leshchenko1979/fast-mcp-telegram) ☆`51`
- Reads and sends Matrix rooms, messages, and direct chats [mjknowles/matrix-mcp-server](https://github.com/mjknowles/matrix-mcp-server) ☆`59`
- Sends SMS, WhatsApp, and email through Infobip [infobip/mcp](https://github.com/infobip/mcp) ☆`36`
- Summarizes Telegram channels and chats into a daily or weekly digest [belaytzev/Telebrief](https://github.com/belaytzev/Telebrief) ☆`29`
- Searches a local Signal history and can send, reply, and react [googlarz/signal-mcp](https://github.com/googlarz/signal-mcp) ☆`25`
- Searches a Telegram-Archive of chats, topics, and photos [GeiserX/archive-tg-mcp](https://github.com/GeiserX/archive-tg-mcp) ☆`17`
- Scrapes Telegram channels through the API or a browser [DLHellMe/telegram-mcp-server](https://github.com/DLHellMe/telegram-mcp-server) ☆`31`
- Reads LINE bot messages, including text, stickers, and images [amornpan/py-mcp-line](https://github.com/amornpan/py-mcp-line) ☆`20`

<a id="communication--messaging--notifications"></a>
**Notifications**

- Shows desktop alerts when a coding agent needs attention [777genius/agent-notifications](https://github.com/777genius/agent-notifications) ☆`847`
- Sends and reads ntfy messages on ntfy.sh or a self-hosted server [gitmotion/ntfy-me-mcp](https://github.com/gitmotion/ntfy-me-mcp) ☆`79`
- Sends Pushover alerts that can repeat until acknowledged [AshikNesin/pushover-mcp](https://github.com/AshikNesin/pushover-mcp) ☆`44`
- Shows a desktop alert with sound when an agent task ends [Cactusinhand/mcp_server_notify](https://github.com/Cactusinhand/mcp_server_notify) ☆`54`
- Sends an ntfy notification when an agent task finishes [teddyzxcv/ntfy-mcp](https://github.com/teddyzxcv/ntfy-mcp) ☆`44`
- Pushes to WeCom, DingTalk, Lark, Telegram, Bark, ntfy, and Home Assistant [aahl/mcp-notify](https://github.com/aahl/mcp-notify) ☆`29`
- Sends macOS alerts, prompts, speech, and screenshots [turlockmike/apple-notifier-mcp](https://github.com/turlockmike/apple-notifier-mcp) ☆`26`

<a id="communication--messaging--team-chat"></a>
**Team Chat**

- Reads Slack channels and DMs and posts only when enabled [korotovsky/slack-mcp-server](https://github.com/korotovsky/slack-mcp-server) ☆`1,936`
- Sends Discord messages and manages channels, categories, and webhooks [SaseQ/discord-mcp](https://github.com/SaseQ/discord-mcp) ☆`666`
- Sends and reads Discord channel messages [v-3/discordmcp](https://github.com/v-3/discordmcp) ☆`251`
- Sends Discord messages, manages roles, and can time a user out [hanweg/mcp-discord](https://github.com/hanweg/mcp-discord) ☆`169`
- Searches Discourse topics and posts, and can write when enabled [discourse/discourse-mcp](https://github.com/discourse/discourse-mcp) ☆`83`
- Reads and posts Slack channels and threads through a bot [zencoderai/slack-mcp-server](https://github.com/zencoderai/slack-mcp-server) ☆`75`
- Moderates Discord and manages roles, channels, forums, and events [PaSympa/discord-mcp](https://github.com/PaSympa/discord-mcp) ☆`52`
- Reads Slack from a Chrome session, including files and canvases [jtalk22/slack-mcp-server](https://github.com/jtalk22/slack-mcp-server) ☆`33`
- Operates LINE WORKS messages, calendar, drive, mail, tasks, and boards [yjcho9317/nworks](https://github.com/yjcho9317/nworks) ☆`28`
- Sends text, markdown, and images to a WeCom group robot [gotoolkits/mcp-wecombot-server](https://github.com/gotoolkits/mcp-wecombot-server) ☆`36`

<a id="communication--messaging--voice--telephony"></a>
**Voice & Telephony**

- Joins Google Meet, Zoom, or Teams and speaks or chats in the call [joinly-ai/joinly](https://github.com/joinly-ai/joinly) ☆`585`
- Calls a US business and returns outcome, transcript, and recording [voygr-tech/placecall](https://github.com/voygr-tech/placecall) ☆`125`
- Rings an iPhone or Android phone and returns the spoken answer [radres/call-me](https://github.com/radres/call-me) ☆`59`
- Inspects Asterisk or FreeSWITCH and can place calls when enabled [ictinnovations/pbx-mcp](https://github.com/ictinnovations/pbx-mcp) ☆`20`
- Calls via Telnyx and a live voice model and returns a transcript [skeptrunedev/call4me](https://github.com/skeptrunedev/call4me) ☆`21`
- Lists ICTFax status and can send a fax when writes are on [ictinnovations/ictfax-mcp](https://github.com/ictinnovations/ictfax-mcp) ☆`19`
- Reads ICTPBX extensions, DIDs, trunks, tenants, and statistics [ictinnovations/ictpbx-mcp](https://github.com/ictinnovations/ictpbx-mcp) ☆`16`
- Places a self-hosted phone call the user can interrupt [mohitbadwal/ringback](https://github.com/mohitbadwal/ringback) ☆`36`
- Places a VoIP call and runs the conversation [gerkensm/callcenter.js-mcp](https://github.com/gerkensm/callcenter.js-mcp) ☆`25`
## Data & Analytics


<a id="data--analytics--aiml-platforms"></a>
**AI/ML Platforms**

- Evaluates the quality of AI data, models, and apps [MigoXLab/dingo](https://github.com/MigoXLab/dingo) ☆`773`
- Searches the Hugging Face Hub and calls Gradio apps [huggingface/hf-mcp-server](https://github.com/huggingface/hf-mcp-server) ☆`333`
- Invokes Dify workflows by their app keys [YanxingLiu/dify-mcp-server](https://github.com/YanxingLiu/dify-mcp-server) ☆`278`
- Summarizes text, pages, PDFs, and EPUB books with Gemini [0xshellming/mcp-summarizer](https://github.com/0xshellming/mcp-summarizer) ☆`166`
- Runs Optuna studies and plots the results [optuna/optuna-mcp](https://github.com/optuna/optuna-mcp) ☆`95`
- Chats with Chronulus forecasting and prediction agents [ChronulusAI/chronulus-mcp](https://github.com/ChronulusAI/chronulus-mcp) ☆`113`
- Reads ZenML pipelines and models, and can trigger a run [zenml-io/mcp-zenml](https://github.com/zenml-io/mcp-zenml) ☆`49`
- Lists named Dify workflows and runs them [gotoolkits/mcp-difyworkflow-server](https://github.com/gotoolkits/mcp-difyworkflow-server) ☆`62`
- Searches and downloads Kaggle datasets [arrismo/kaggle-mcp](https://github.com/arrismo/kaggle-mcp) ☆`39`
- Reads ClearML experiments, metrics, and models [prassanna-ravishankar/clearml-mcp](https://github.com/prassanna-ravishankar/clearml-mcp) ☆`17`
- Manages Label Studio projects, tasks, predictions [HumanSignal/label-studio-mcp-server](https://github.com/HumanSignal/label-studio-mcp-server) ☆`40`
- Browses Hugging Face dataset rows, stats, and search [privetin/dataset-viewer](https://github.com/privetin/dataset-viewer) ☆`31`

<a id="data--analytics--data-apis"></a>
**Data APIs**

- Paid tools for search, markets, crypto, and trades [BlockRunAI/blockrun-mcp](https://github.com/BlockRunAI/blockrun-mcp) ☆`392`
- Searches Israel open data and can chart or map it [aviveldan/datagov-mcp](https://github.com/aviveldan/datagov-mcp) ☆`144`
- Reads Steam, YouTube, Bilibili, Spotify, and Reddit [YangLiangwei/PersonalizationMCP](https://github.com/YangLiangwei/PersonalizationMCP) ☆`65`
- Lists World Bank countries and their indicators [anshumax/world_bank_mcp_server](https://github.com/anshumax/world_bank_mcp_server) ☆`50`
- Reads Brazilian crop prices, trade, climate, and fires [bruno-portfolio/agrobr-mcp](https://github.com/bruno-portfolio/agrobr-mcp) ☆`32`
- Reads US federal and state contracts, spending, and sanctions [cliwant/mcp-sam-gov](https://github.com/cliwant/mcp-sam-gov) ☆`21`
- Searches car listings, decodes VINs, and checks recalls [drivly/auto-dev-skill](https://github.com/drivly/auto-dev-skill) ☆`20`
- Reads Jellyfish engineering metrics, teams, and delivery [Jellyfish-AI/jellyfish-mcp](https://github.com/Jellyfish-AI/jellyfish-mcp) ☆`19`
- Reads open data for 84 German cities, including transit [street1983nk/infranode](https://github.com/street1983nk/infranode) ☆`19`
- Reads UK companies, officers, and filings [stefanoamorelli/companies-house-mcp](https://github.com/stefanoamorelli/companies-house-mcp) ☆`32`
- Searches Crunchbase companies, funding, and people [Cyreslab-AI/crunchbase-mcp-server](https://github.com/Cyreslab-AI/crunchbase-mcp-server) ☆`18`

<a id="data--analytics--data-exploration"></a>
**Data Exploration**

- Loads a CSV and runs Python on it [reading-plus-ai/mcp-server-data-exploration](https://github.com/reading-plus-ai/mcp-server-data-exploration) ☆`544`
- Queries databases and files with SQL and plots results [kdqed/zaturn](https://github.com/kdqed/zaturn) ☆`75`
- Runs R code in a stateful session and can show plots [phisanti/MCPR](https://github.com/phisanti/MCPR) ☆`27`
- Edits CSV, Excel, Parquet, and JSON files, with undo [santoshray02/csv-editor](https://github.com/santoshray02/csv-editor) ☆`25`
- Builds graphs and runs NetworkX algorithms [brightlikethelight/networkx-mcp-server](https://github.com/brightlikethelight/networkx-mcp-server) ☆`22`
- Filters JSON from files or URLs and builds a schema [kehvinbehvin/json-mcp-filter](https://github.com/kehvinbehvin/json-mcp-filter) ☆`26`

<a id="data--analytics--data-platforms"></a>
**Data Platforms**

- Edits Power BI semantic models from an agent [microsoft/powerbi-modeling-mcp](https://github.com/microsoft/powerbi-modeling-mcp) ☆`1,345`
- Queries dbt models and runs jobs, SQL, and the CLI [dbt-labs/dbt-mcp](https://github.com/dbt-labs/dbt-mcp) ☆`628`
- Queries Tableau data and browses workbooks and views [tableau/tableau-mcp](https://github.com/tableau/tableau-mcp) ☆`392`
- Inspects Spark jobs in the History Server [kubeflow/mcp-apache-spark-history-server](https://github.com/kubeflow/mcp-apache-spark-history-server) ☆`216`
- Queries Fabric Eventhouse and manages Eventstreams [microsoft/fabric-rti-mcp](https://github.com/microsoft/fabric-rti-mcp) ☆`136`
- Searches DataHub assets and traces their lineage [acryldata/mcp-server-datahub](https://github.com/acryldata/mcp-server-datahub) ☆`86`
- Exposes Keboola storage, SQL, and job triggers [keboola/mcp-server](https://github.com/keboola/mcp-server) ☆`84`
- Manages DataWorks resources via the Open API [aliyun/alibabacloud-dataworks-mcp-server](https://github.com/aliyun/alibabacloud-dataworks-mcp-server) ☆`62`
- Queries a ThoughtSpot instance and returns live answers [thoughtspot/mcp-server](https://github.com/thoughtspot/mcp-server) ☆`36`
- Reads and writes GrowthBook flags and experiments [growthbook/growthbook-mcp](https://github.com/growthbook/growthbook-mcp) ☆`26`
- Runs Databricks SQL and lists jobs [JordiNeil/mcp-databricks-server](https://github.com/JordiNeil/mcp-databricks-server) ☆`50`
- Reads Databricks Unity Catalog and runs SQL [RafaelCartenet/mcp-databricks-server](https://github.com/RafaelCartenet/mcp-databricks-server) ☆`43`
- Governs IBM metadata, quality, and lineage [IBM/data-intelligence-mcp-server](https://github.com/IBM/data-intelligence-mcp-server) ☆`21`
- Searches an Alation catalog and can write SQL against it [Alation/alation-ai-agent-sdk](https://github.com/Alation/alation-ai-agent-sdk) ☆`20`
- Manages Gravitino catalogs, tables, tags, and models [datastrato/mcp-server-gravitino](https://github.com/datastrato/mcp-server-gravitino) ☆`23`
- Searches a local dbt manifest, docs, and lineage [mattijsdp/dbt-docs-mcp](https://github.com/mattijsdp/dbt-docs-mcp) ☆`23`
- Manages Fabric workspaces, lakehouses, and notebooks [datumnova/ms-fabric-mcp](https://github.com/datumnova/ms-fabric-mcp) ☆`17`
- Asks Databricks Genie and returns SQL plus results [yashshingvi/databricks-genie-MCP](https://github.com/yashshingvi/databricks-genie-MCP) ☆`17`

<a id="data--analytics--jupyter--notebooks"></a>
**Jupyter & Notebooks**

- Edits Jupyter notebooks and runs their cells [datalayer/jupyter-mcp-server](https://github.com/datalayer/jupyter-mcp-server) ☆`1,351`
- Drives Jupyter Notebook 6: insert, run, and read cells [jjsantos01/jupyter-notebook-mcp](https://github.com/jjsantos01/jupyter-notebook-mcp) ☆`128`
- Creates, edits, and reads local Jupyter notebook files [UsamaK98/python-notebook-mcp](https://github.com/UsamaK98/python-notebook-mcp) ☆`46`
- Reads, edits, and runs cells in Jupyter or JupyterLab [ihrpr/mcp-server-jupyter](https://github.com/ihrpr/mcp-server-jupyter) ☆`33`
- Controls Colab notebooks and can assign a GPU [SebastianGilPinzon/colab-mcp](https://github.com/SebastianGilPinzon/colab-mcp) ☆`25`

<a id="data--analytics--visualization"></a>
**Visualization**

- Draws more than 25 chart types with AntV [antvis/mcp-server-chart](https://github.com/antvis/mcp-server-chart) ☆`4,450`
- Draws ECharts locally and exports PNG or SVG [hustcc/mcp-echarts](https://github.com/hustcc/mcp-echarts) ☆`272`
- Manages Metabase dashboards, cards, and databases [easecloudio/mcp-metabase-server](https://github.com/easecloudio/mcp-metabase-server) ☆`84`
- Saves a table and draws it with Vega-Lite [isaacwasserman/mcp-vegalite-server](https://github.com/isaacwasserman/mcp-vegalite-server) ☆`101`
- Manages Superset dashboards, charts, datasets, and SQL Lab [bintocher/mcp-superset](https://github.com/bintocher/mcp-superset) ☆`68`
- Creates, updates, and publishes Datawrapper charts [palewire/datawrapper-mcp](https://github.com/palewire/datawrapper-mcp) ☆`66`
- Renders interactive charts and dashboards inside the chat [KyuRish/mcp-dashboards](https://github.com/KyuRish/mcp-dashboards) ☆`55`
- Renders VTK science visualizations with no display [kimimgo/viznoir](https://github.com/kimimgo/viznoir) ☆`20`
- Lists Lightdash projects, charts, dashboards, and metrics [syucream/lightdash-mcp-server](https://github.com/syucream/lightdash-mcp-server) ☆`27`
## Databases


<a id="databases--analytics--warehouses"></a>
**Analytics & Warehouses**

- Queries ClickHouse and can write when that is enabled [ClickHouse/mcp-clickhouse](https://github.com/ClickHouse/mcp-clickhouse) ☆`938`
- Runs SQL on DuckDB files, S3, or MotherDuck [motherduckdb/mcp-server-motherduck](https://github.com/motherduckdb/mcp-server-motherduck) ☆`549`
- Runs Snowflake SQL and reads schema context [isaacwasserman/mcp-snowflake-server](https://github.com/isaacwasserman/mcp-snowflake-server) ☆`185`
- Queries DuckDB and can create tables [ktanaka101/mcp-server-duckdb](https://github.com/ktanaka101/mcp-server-duckdb) ☆`178`
- Lists BigQuery tables and runs SQL [LucasHild/mcp-server-bigquery](https://github.com/LucasHild/mcp-server-bigquery) ☆`129`
- Runs read-only SQL on BigQuery [ergut/mcp-bigquery-server](https://github.com/ergut/mcp-bigquery-server) ☆`148`
- Queries Azure Data Explorer and lists databases [pab1it0/adx-mcp-server](https://github.com/pab1it0/adx-mcp-server) ☆`59`
- Runs AWS Athena SQL and returns the results [lishenxydlgzs/aws-athena-mcp](https://github.com/lishenxydlgzs/aws-athena-mcp) ☆`42`
- Runs SELECT, DML, and DDL on Hologres [aliyun/alibabacloud-hologres-mcp-server](https://github.com/aliyun/alibabacloud-hologres-mcp-server) ☆`38`
- Queries AnalyticDB MySQL; writes stay off [aliyun/alibabacloud-adb-mysql-mcp-server](https://github.com/aliyun/alibabacloud-adb-mysql-mcp-server) ☆`32`
- Runs read-only SQL and reads Pinot metadata [startreedata/mcp-pinot](https://github.com/startreedata/mcp-pinot) ☆`18`
- Manages and analyzes an Apache Druid cluster [iunera/druid-mcp-server](https://github.com/iunera/druid-mcp-server) ☆`19`
- Reads AnalyticDB PostgreSQL metadata and runs SQL [aliyun/alibabacloud-adbpg-mcp-server](https://github.com/aliyun/alibabacloud-adbpg-mcp-server) ☆`16`

<a id="databases--cache--key-value"></a>
**Cache & Key-Value**

- Stores, searches, and caches data in Redis [redis/mcp-redis](https://github.com/redis/mcp-redis) ☆`653`
- Creates Redis Cloud databases and lists subscriptions [redis/mcp-redis-cloud](https://github.com/redis/mcp-redis-cloud) ☆`43`
- Gets and sets keys in Redis or MemoryDB [prajwalnayak7/mcp-server-redis](https://github.com/prajwalnayak7/mcp-server-redis) ☆`25`

<a id="databases--database-platforms"></a>
**Database Platforms**

- Provides a realtime database, auth, storage, and presence [instantdb/instant](https://github.com/instantdb/instant) ☆`10,588`
- Connects assistants to Supabase projects and databases [supabase/mcp](https://github.com/supabase/mcp) ☆`3,072`
- Manages Neon Postgres databases through its API [neondatabase/mcp-server-neon](https://github.com/neondatabase/mcp-server-neon) ☆`674`
- Branches PlanetScale databases and opens deploy requests [planetscale/cli](https://github.com/planetscale/cli) ☆`678`
- Manages Firestore, Storage, and Firebase users [gannonh/firebase-mcp](https://github.com/gannonh/firebase-mcp) ☆`247`
- Reads and inserts Supabase rows; still a demo [coleam00/supabase-mcp](https://github.com/coleam00/supabase-mcp) ☆`197`
- Calls Appwrite databases, users, functions, and storage [appwrite/mcp](https://github.com/appwrite/mcp) ☆`72`
- Manages Aiven services, including Postgres and Kafka [Aiven-Open/mcp-aiven](https://github.com/Aiven-Open/mcp-aiven) ☆`28`
- Manages Nile databases, tenants, users, and auth [niledatabase/nile-mcp-server](https://github.com/niledatabase/nile-mcp-server) ☆`19`

<a id="databases--graph-databases"></a>
**Graph Databases**

- Ships Neo4j servers for Cypher, memory, and Aura [neo4j-contrib/mcp-neo4j](https://github.com/neo4j-contrib/mcp-neo4j) ☆`1,000`
- Builds agent memory and GraphRAG on Memgraph [memgraph/ai-toolkit](https://github.com/memgraph/ai-toolkit) ☆`121`
- Runs Neo4j graph algorithms for data science [neo4j-contrib/gds-agent](https://github.com/neo4j-contrib/gds-agent) ☆`102`
- Queries FalkorDB with OpenCypher and can write [FalkorDB/FalkorDB-MCPServer](https://github.com/FalkorDB/FalkorDB-MCPServer) ☆`43`
- Runs Cypher on Neo4j and can create nodes [da-okazaki/mcp-neo4j-server](https://github.com/da-okazaki/mcp-neo4j-server) ☆`59`
- Reads and writes ArangoDB data and schema [ravenwits/mcp-server-arangodb](https://github.com/ravenwits/mcp-server-arangodb) ☆`46`
- Runs read-only SPARQL on Ontotext GraphDB [keonchennl/mcp-server-graphdb](https://github.com/keonchennl/mcp-server-graphdb) ☆`17`

<a id="databases--multi-database-tools"></a>
**Multi-Database Tools**

- Connects agents to databases and hosts custom tools [googleapis/mcp-toolbox](https://github.com/googleapis/mcp-toolbox) ☆`17,360`
- Serves REST and MCP on an existing Postgres or MySQL [prest/prest](https://github.com/prest/prest) ☆`4,643`
- Runs SQL on Postgres, MySQL, SQL Server, and more [bytebase/dbhub](https://github.com/bytebase/dbhub) ☆`4,191`
- Queries apps, files, and databases with SQL [julien040/anyquery](https://github.com/julien040/anyquery) ☆`1,797`
- Stores shared records, docs, and skills for agents [busabase/busabase](https://github.com/busabase/busabase) ☆`926`
- Exposes a database through MCP or OpenAPI [centralmind/gateway](https://github.com/centralmind/gateway) ☆`552`
- Queries several databases and can open a transaction [FreePeak/db-mcp-server](https://github.com/FreePeak/db-mcp-server) ☆`493`
- Lists SQLAlchemy tables and reads their schema [runekaagaard/mcp-alchemy](https://github.com/runekaagaard/mcp-alchemy) ☆`422`
- Queries SQLite, SQL Server, Postgres, and MySQL [executeautomation/mcp-database-server](https://github.com/executeautomation/mcp-database-server) ☆`412`
- Turns questions into SQL for a connected database [XGenerationLab/xiyan_mcp_server](https://github.com/XGenerationLab/xiyan_mcp_server) ☆`238`
- Reads SQLite, MySQL, and Postgres without writes [donghao1393/mcp-dbutils](https://github.com/donghao1393/mcp-dbutils) ☆`89`
- Queries SQL, Redis, MongoDB, Milvus, and Kafka [wenb1n-dev/SmartDB_MCP](https://github.com/wenb1n-dev/SmartDB_MCP) ☆`79`
- Publishes databases as access-controlled MCP tools [yimindev/dati](https://github.com/yimindev/dati) ☆`81`
- Queries several SQL databases through one API [TheRaLabs/legion-mcp](https://github.com/TheRaLabs/legion-mcp) ☆`95`
- Queries MySQL, MariaDB, Postgres, and SQLite with redaction [haymon-ai/dbmcp](https://github.com/haymon-ai/dbmcp) ☆`34`
- Queries databases and replicates them with CDC [slotix/dbconvert-streams-public](https://github.com/slotix/dbconvert-streams-public) ☆`24`
- Reads and writes Microsoft Dataverse schema and records [codeurali/mcp-dataverse](https://github.com/codeurali/mcp-dataverse) ☆`20`
- Extends JDBC with multi-language queries and a remote bridge [jdbcx/jdbcx](https://github.com/jdbcx/jdbcx) ☆`33`
- MCP Server for IBGE APIs - Brazilian geographic [SidneyBissoli/ibge-br-mcp](https://github.com/SidneyBissoli/ibge-br-mcp) ☆`16`
- Turns a question into SQL after a keyword check [FocusSearch/focus_mcp_sql](https://github.com/FocusSearch/focus_mcp_sql) ☆`38`
- Lists Dameng tables and runs read-only SQL [wangzhaobo168/dm-mcp-server](https://github.com/wangzhaobo168/dm-mcp-server) ☆`16`
- Queries Datomic with q, pull, and datoms [theronic/datomic-mcp](https://github.com/theronic/datomic-mcp) ☆`25`
- Queries SQLite, SQL Server, Postgres, and MongoDB [cuongtl1992/mcp-dbs](https://github.com/cuongtl1992/mcp-dbs) ☆`21`
- Lists JDBC schemas and describes tables [OpenLinkSoftware/mcp-jdbc-server](https://github.com/OpenLinkSoftware/mcp-jdbc-server) ☆`17`

<a id="databases--nosql--document"></a>
**NoSQL & Document**

- Queries MongoDB and manages Atlas clusters [mongodb-js/mongodb-mcp-server](https://github.com/mongodb-js/mongodb-mcp-server) ☆`1,176`
- Queries and writes MongoDB, with a read-only mode [kiliczsh/mcp-mongo-server](https://github.com/kiliczsh/mcp-mongo-server) ☆`282`
- Queries MongoDB, runs aggregations, and explains plans [furey/mongodb-lens](https://github.com/furey/mongodb-lens) ☆`207`
- Queries MongoDB and can insert, update, or delete [QuantGeekDev/mongo-mcp](https://github.com/QuantGeekDev/mongo-mcp) ☆`175`
- Ships Tablestore samples in Java and Python [aliyun/alibabacloud-tablestore-mcp-server](https://github.com/aliyun/alibabacloud-tablestore-mcp-server) ☆`157`
- Shows four Cosmos DB sample servers [AzureCosmosDB/azure-cosmos-mcp-server-samples](https://github.com/AzureCosmosDB/azure-cosmos-mcp-server-samples) ☆`64`
- Manages Astra DB collections, records, and vector search [datastax/astra-db-mcp](https://github.com/datastax/astra-db-mcp) ☆`43`
- Queries Couchbase and can run in read-only mode [couchbase/mcp-server-couchbase](https://github.com/couchbase/mcp-server-couchbase) ☆`34`
- Stores shared agent records without a fixed schema [ExpeditedProjects/hutchdb](https://github.com/ExpeditedProjects/hutchdb) ☆`37`

<a id="databases--sql-databases"></a>
**SQL Databases**

- Checks Postgres health, tunes indexes, and runs SQL [crystaldba/postgres-mcp](https://github.com/crystaldba/postgres-mcp) ☆`3,562`
- Queries MySQL and writes only when that is enabled [benborla/mcp-server-mysql](https://github.com/benborla/mcp-server-mysql) ☆`2,250`
- Lists MySQL tables and runs SELECT or DML [designcomputer/mysql_mcp_server](https://github.com/designcomputer/mysql_mcp_server) ☆`1,432`
- Asks a Postgres database in plain language [subnetmarco/pgmcp](https://github.com/subnetmarco/pgmcp) ☆`542`
- Ships reference MCP servers for Oracle products [oracle/mcp](https://github.com/oracle/mcp) ☆`497`
- Lists SQL Server tables and runs SQL, writes if enabled [RichardHan/mssql_mcp_server](https://github.com/RichardHan/mssql_mcp_server) ☆`407`
- Queries Apache Doris and inspects the cluster, read-only [apache/doris-mcp-server](https://github.com/apache/doris-mcp-server) ☆`364`
- Runs MySQL SQL and checks locks, health, and plans [wenb1n-dev/mysql_mcp_server_pro](https://github.com/wenb1n-dev/mysql_mcp_server_pro) ☆`249`
- Runs StarRocks SQL and can chart the result [StarRocks/mcp-server-starrocks](https://github.com/StarRocks/mcp-server-starrocks) ☆`201`
- Manages Postgres and starts in read-only mode [HenkDz/postgresql-mcp-server](https://github.com/HenkDz/postgresql-mcp-server) ☆`204`
- Inspects Postgres locks, bloat, and slow queries [call518/MCP-PostgreSQL-Ops](https://github.com/call518/MCP-PostgreSQL-Ops) ☆`164`
- Connects to MySQL and runs SELECT or writes [f4ww4z/mcp-mysql-server](https://github.com/f4ww4z/mcp-mysql-server) ☆`171`
- Sends text-to-SQL only the tables the caller may read [ashishsinha1602/schemagate](https://github.com/ashishsinha1602/schemagate) ☆`130`
- Ships OceanBase servers for SQL and cluster ops [oceanbase/awesome-oceanbase-mcp](https://github.com/oceanbase/awesome-oceanbase-mcp) ☆`112`
- Reads and writes a SQLite database [jparkerweb/mcp-sqlite](https://github.com/jparkerweb/mcp-sqlite) ☆`130`
- Runs read-only SQL on SQLite [hannesrudolph/sqlite-explorer-fastmcp-mcp-server](https://github.com/hannesrudolph/sqlite-explorer-fastmcp-mcp-server) ☆`106`
- Queries Teradata and can profile, chart, and administer [Teradata/teradata-mcp-server](https://github.com/Teradata/teradata-mcp-server) ☆`61`
- Manages Alibaba Cloud RDS instances [aliyun/alibabacloud-rds-openapi-mcp-server](https://github.com/aliyun/alibabacloud-rds-openapi-mcp-server) ☆`55`
- Lists SQL Server tables and runs read or write SQL [JexinSam/mssql_mcp_server](https://github.com/JexinSam/mssql_mcp_server) ☆`63`
- Gives each person read-only Postgres, writes need approval [B0yko/pgwarden](https://github.com/B0yko/pgwarden) ☆`51`
- Runs MySQL CRUD in Go, with a read-only mode [Zhwt/go-mcp-mysql](https://github.com/Zhwt/go-mcp-mysql) ☆`67`
- Stores and searches TiDB data from Python [pingcap/pytidb](https://github.com/pingcap/pytidb) ☆`34`
- Turns questions into Oracle SQL and returns rows [rahgadda/oracledb_mcp_server](https://github.com/rahgadda/oracledb_mcp_server) ☆`35`
- Finds slow Postgres queries and tests hypothetical indexes [isdaniel/pgtuner_mcp](https://github.com/isdaniel/pgtuner_mcp) ☆`32`
- Queries several SQL Server databases and can write [daobataotie/mssql-mcp](https://github.com/daobataotie/mssql-mcp) ☆`40`
- Reads and writes libSQL, including tables and schema [Xexr/mcp-libsql](https://github.com/Xexr/mcp-libsql) ☆`21`
- Queries versioned Dolt databases and their branches [dolthub/dolt-mcp](https://github.com/dolthub/dolt-mcp) ☆`20`
- Manages Turso databases and runs read or write SQL [spences10/mcp-turso-cloud](https://github.com/spences10/mcp-turso-cloud) ☆`18`
- Postgres MCP Server [devopam/MCPg](https://github.com/devopam/MCPg) ☆`17`
- Manages SingleStore workspaces [singlestore-labs/mcp-server-singlestore](https://github.com/singlestore-labs/mcp-server-singlestore) ☆`33`
- Runs YDB SQL and explains the query plan [ydb-platform/ydb-mcp](https://github.com/ydb-platform/ydb-mcp) ☆`29`
- Runs Postgres SELECT and INSERT across connections [tyrchen/postgres-mcp](https://github.com/tyrchen/postgres-mcp) ☆`33`
- Queries Postgres and writes only when that is enabled [antonorlov/mcp-postgres-server](https://github.com/antonorlov/mcp-postgres-server) ☆`26`
- Runs read-only Postgres SQL over HTTP or stdio [ahmedmustahid/postgres-mcp-server](https://github.com/ahmedmustahid/postgres-mcp-server) ☆`31`
- Queries SQLite, with Datasette metadata and canned SQL [panasenco/mcp-sqlite](https://github.com/panasenco/mcp-sqlite) ☆`28`
- Offers a Postgres server as an MCP learning template [NetanelBollag/simple-psql-mcp](https://github.com/NetanelBollag/simple-psql-mcp) ☆`32`
- Inspects SQL Server schemas and runs SQL [amornpan/py-mcp-mssql](https://github.com/amornpan/py-mcp-mssql) ☆`27`
- Creates and edits Postgres tables and rows [vignesh-codes/ai-agents-mcp-pg](https://github.com/vignesh-codes/ai-agents-mcp-pg) ☆`27`
- Runs Postgres SQL, including DML and DDL [syahiidkamil/mcp-postgres-full-access](https://github.com/syahiidkamil/mcp-postgres-full-access) ☆`25`
- Connects to Oracle through a connection string [hdcola/mcp-server-oracle](https://github.com/hdcola/mcp-server-oracle) ☆`25`
- Lists MySQL tables and keys, without the rows [shibayu36/mysql-schema-explorer-mcp](https://github.com/shibayu36/mysql-schema-explorer-mcp) ☆`22`
- Lists ODBC schemas and describes tables [OpenLinkSoftware/mcp-sqlalchemy-server](https://github.com/OpenLinkSoftware/mcp-sqlalchemy-server) ☆`25`
- Explores SQL Server schema and runs queries and procedures [ian-cowley/MCPSqlServer](https://github.com/ian-cowley/MCPSqlServer) ☆`19`
- Connects to a TiDB Cloud database [c4pt0r/mcp-server-tidb](https://github.com/c4pt0r/mcp-server-tidb) ☆`23`
- Runs read-only SQL on MySQL [dave-wind/mysql-mcp-server](https://github.com/dave-wind/mysql-mcp-server) ☆`16`
- Runs read-only SQL on MariaDB [abel9851/mcp-server-mariadb](https://github.com/abel9851/mcp-server-mariadb) ☆`20`
- Lists Trino tables and runs SQL [Dataring-engineering/mcp-server-trino](https://github.com/Dataring-engineering/mcp-server-trino) ☆`18`

<a id="databases--search-engines"></a>
**Search Engines**

- Searches Elasticsearch and runs ES|QL [elastic/mcp-server-elasticsearch](https://github.com/elastic/mcp-server-elasticsearch) ☆`752`
- Searches Elasticsearch or OpenSearch indices [cr7258/elasticsearch-mcp-server](https://github.com/cr7258/elasticsearch-mcp-server) ☆`328`
- Searches OpenSearch indices and mappings [opensearch-project/opensearch-mcp-server-py](https://github.com/opensearch-project/opensearch-mcp-server-py) ☆`165`
- Searches Solr collections and can index documents [apache/solr-mcp](https://github.com/apache/solr-mcp) ☆`25`
- Searches Typesense collections and fetches documents [suhail-ak-2/mcp-typesense-server](https://github.com/suhail-ak-2/mcp-typesense-server) ☆`19`

<a id="databases--spreadsheets--no-code"></a>
**Spreadsheets & No-Code**

- Builds no-code databases, apps, and agents on shared data [baserow/baserow](https://github.com/baserow/baserow) ☆`6,600`
- Creates and edits Excel files with no Excel app [haris-musa/excel-mcp-server](https://github.com/haris-musa/excel-mcp-server) ☆`4,440`
- Lists and edits Google Sheets in Drive [xing5/mcp-google-sheets](https://github.com/xing5/mcp-google-sheets) ☆`1,030`
- Reads and writes Excel cells, formulas, and sheets [negokaz/excel-mcp-server](https://github.com/negokaz/excel-mcp-server) ☆`1,052`
- Drives installed Excel, including Power Query and DAX [sbroenne/mcp-server-excel](https://github.com/sbroenne/mcp-server-excel) ☆`1,004`
- Reads and writes Airtable schemas and records [domdomegg/airtable-mcp-server](https://github.com/domdomegg/airtable-mcp-server) ☆`455`
- Reads and writes Google Sheets [freema/mcp-gsheets](https://github.com/freema/mcp-gsheets) ☆`108`
- Manages Airtable schema, comments, and webhooks [rashidazarang/airtable-mcp](https://github.com/rashidazarang/airtable-mcp) ☆`91`
- Reads, checks, and edits Excel workbooks [PSU3D0/agent-spreadsheet](https://github.com/PSU3D0/agent-spreadsheet) ☆`68`
- Creates, reads, updates, and deletes NocoDB rows [edwinbernadus/nocodb-mcp-server](https://github.com/edwinbernadus/nocodb-mcp-server) ☆`76`
- Creates Airtable tables, fields, and records [felores/airtable-mcp](https://github.com/felores/airtable-mcp) ☆`75`
- Calculates spreadsheet formulas and exports xlsx [logisky/logisheets-mcp](https://github.com/logisky/logisheets-mcp) ☆`41`
- Recalculates workbook formulas in Node and saves JSON [proompteng/bilig](https://github.com/proompteng/bilig) ☆`35`
- Lists, copies, and reads Google Sheets and Drive files [kazz187/mcp-google-spreadsheet](https://github.com/kazz187/mcp-google-spreadsheet) ☆`51`
- Reads Excel workbooks through openpyxl [jonemo/openpyxl-mcp-server](https://github.com/jonemo/openpyxl-mcp-server) ☆`19`
- Reads Excel cells and the images embedded in them [VOYAGER-Inc/excel-vision-mcp](https://github.com/VOYAGER-Inc/excel-vision-mcp) ☆`20`
- Creates Google Sheets and edits their tabs [rohans2/mcp-google-sheets](https://github.com/rohans2/mcp-google-sheets) ☆`18`

<a id="databases--streaming--messaging"></a>
**Streaming & Messaging**

- Manages Confluent Kafka, Flink SQL, and schemas [confluentinc/mcp-confluent](https://github.com/confluentinc/mcp-confluent) ☆`173`
- Creates Kafka topics and produces or consumes messages [kanapuli/mcp-kafka](https://github.com/kanapuli/mcp-kafka) ☆`82`
- Manages RabbitMQ queues and exchanges, writes stay off [amazon-mq/mcp-server-rabbitmq](https://github.com/amazon-mq/mcp-server-rabbitmq) ☆`45`
- TypeScript SDK that appends and reads S2 streams [s2-streamstore/s2-sdk-typescript](https://github.com/s2-streamstore/s2-sdk-typescript) ☆`37`
- Manages Kafka Schema Registry schemas across registries [aywengo/kafka-schema-reg-mcp](https://github.com/aywengo/kafka-schema-reg-mcp) ☆`32`

<a id="databases--time-series--metrics"></a>
**Time-Series & Metrics**

- Stores metrics, logs, and traces in one engine [GreptimeTeam/greptimedb](https://github.com/GreptimeTeam/greptimedb) ☆`6,920`
- Runs PromQL instant and range queries [pab1it0/prometheus-mcp-server](https://github.com/pab1it0/prometheus-mcp-server) ☆`528`
- Queries and writes an InfluxDB v2 instance [idoru/influxdb-mcp-server](https://github.com/idoru/influxdb-mcp-server) ☆`53`
- Runs IoTDB SQL in tree or table mode [apache/iotdb-mcp-server](https://github.com/apache/iotdb-mcp-server) ☆`40`
- Connects to InfluxDB 3 Core, Enterprise, and Cloud [influxdata/influxdb3_mcp_server](https://github.com/influxdata/influxdb3_mcp_server) ☆`39`
- Queries GreptimeDB with SQL and PromQL-style TQL [GreptimeTeam/greptimedb-mcp-server](https://github.com/GreptimeTeam/greptimedb-mcp-server) ☆`29`

<a id="databases--vector-databases"></a>
**Vector Databases**

- Stores and finds memories in Qdrant [qdrant/mcp-server-qdrant](https://github.com/qdrant/mcp-server-qdrant) ☆`1,590`
- Creates Chroma collections and searches their documents [chroma-core/chroma-mcp](https://github.com/chroma-core/chroma-mcp) ☆`606`
- Searches Milvus with vectors or full text [zilliztech/mcp-server-milvus](https://github.com/zilliztech/mcp-server-milvus) ☆`246`
- Retrieves vectors and extracts text in Vectorize [vectorize-io/vectorize-mcp-server](https://github.com/vectorize-io/vectorize-mcp-server) ☆`116`
- Creates Pinecone indexes and searches their records [pinecone-io/pinecone-mcp](https://github.com/pinecone-io/pinecone-mcp) ☆`72`
- Searches code and git history in a local Qdrant [mhalder/qdrant-mcp-server](https://github.com/mhalder/qdrant-mcp-server) ☆`37`
- Searches and manages documents in Chroma [privetin/chroma](https://github.com/privetin/chroma) ☆`41`
- Searches Chroma, Qdrant, MongoDB, Couchbase, or pgvector [Knuckles-Team/vector-mcp](https://github.com/Knuckles-Team/vector-mcp) ☆`16`
- Defines tools in YAML and stores each call in Qdrant [p-funk/fegis](https://github.com/p-funk/fegis) ☆`24`
## Developer Tools


<a id="developer-tools--api-tools"></a>
**API Tools**

- Exposes WordPress abilities as MCP tools [WordPress/mcp-adapter](https://github.com/WordPress/mcp-adapter) ☆`1,985`
- Fetches pages as Markdown, text, or a YouTube transcript [zcaceres/fetch-mcp](https://github.com/zcaceres/fetch-mcp) ☆`838`
- Implements a JSON-RPC 2.0 client and server for Node.js [tedeh/jayson](https://github.com/tedeh/jayson) ☆`729`
- Introspects a GraphQL API and runs queries [blurrah/mcp-graphql](https://github.com/blurrah/mcp-graphql) ☆`408`
- Reads Postman collections, specs, and environments [postmanlabs/postman-mcp-server](https://github.com/postmanlabs/postman-mcp-server) ☆`339`
- Exposes chosen GraphQL operations as MCP tools [apollographql/apollo-mcp-server](https://github.com/apollographql/apollo-mcp-server) ☆`323`
- Manages Ghost posts, members, offers, and newsletters [MFYDev/ghost-mcp](https://github.com/MFYDev/ghost-mcp) ☆`254`
- Creates and edits Postman collections and environments [delano/postman-mcp-server](https://github.com/delano/postman-mcp-server) ☆`158`
- Calls any REST endpoint and inspects the response [dkmaker/mcp-rest-api](https://github.com/dkmaker/mcp-rest-api) ☆`106`
- Lists Next.js API routes, methods, and schemas [vertile-ai/next-mcp-server](https://github.com/vertile-ai/next-mcp-server) ☆`99`
- Runs Postman collections with Newman [shannonlal/mcp-postman](https://github.com/shannonlal/mcp-postman) ☆`84`
- Manages Contentful content through the Management API [ivo-toby/contentful-mcp](https://github.com/ivo-toby/contentful-mcp) ☆`62`
- Reads PubNub SDK docs and manages apps, messages, and presence [pubnub/pubnub-mcp-server](https://github.com/pubnub/pubnub-mcp-server) ☆`33`
- Exposes Django REST Framework APIs as tools [zacharypodbela/django-rest-framework-mcp](https://github.com/zacharypodbela/django-rest-framework-mcp) ☆`56`
- Proxies a gRPC service through descriptors or reflection [adiom-data/grpcmcp](https://github.com/adiom-data/grpcmcp) ☆`29`
- Creates Insomnia collections, requests, and environments [anggasct/mcp-insomnia](https://github.com/anggasct/mcp-insomnia) ☆`28`
- Connects over stdio to the Drupal MCP module [Omedia/mcp-server-drupal](https://github.com/Omedia/mcp-server-drupal) ☆`51`
- Sends HTTP with a browser TLS fingerprint and converts HTML or PDF [xxxbrian/mcp-rquest](https://github.com/xxxbrian/mcp-rquest) ☆`47`
- Calls JSON-RPC methods described by OpenRPC [shanejonas/openrpc-mcp-server](https://github.com/shanejonas/openrpc-mcp-server) ☆`41`
- Explores a GraphQL schema file without calling the API [hannesj/mcp-graphql-schema](https://github.com/hannesj/mcp-graphql-schema) ☆`46`
- Finds a tool and the steps that supply its inputs [SonAIengine/graph-tool-call](https://github.com/SonAIengine/graph-tool-call) ☆`18`
- Rewrites Spring REST controllers into MCP tools [addozhang/spring-rest-to-mcp](https://github.com/addozhang/spring-rest-to-mcp) ☆`40`
- Turns a question into a GraphQL query [Arize-ai/text-to-graphql-mcp](https://github.com/Arize-ai/text-to-graphql-mcp) ☆`27`
- Calls REST endpoints from a local client [hijaz/postmancer](https://github.com/hijaz/postmancer) ☆`29`
- Turns GraphQL operations into MCP tools [fotoetienne/gqai](https://github.com/fotoetienne/gqai) ☆`23`
- Turns REST endpoints into MCP resources [cromwellian/hippycampus](https://github.com/cromwellian/hippycampus) ☆`20`

<a id="developer-tools--cicd--devops"></a>
**CI/CD & DevOps**

- Debugs, edits, and validates n8n workflows [czlonkowski/n8n-mcp](https://github.com/czlonkowski/n8n-mcp) ☆`23,453`
- Works with Azure DevOps boards, repos, and pipelines [microsoft/azure-devops-mcp](https://github.com/microsoft/azure-devops-mcp) ☆`2,123`
- Lists, edits, and runs n8n workflows through the API [leonardsellem/n8n-mcp-server](https://github.com/leonardsellem/n8n-mcp-server) ☆`1,628`
- Runs scheduled agent skills on your GitHub Actions [aeonfun/diel-cloud](https://github.com/aeonfun/diel-cloud) ☆`808`
- Deploys Compose stacks and inspects containers [ckreiling/mcp-server-docker](https://github.com/ckreiling/mcp-server-docker) ☆`764`
- Creates, manages, and runs n8n workflows [makafeli/n8n-workflow-builder](https://github.com/makafeli/n8n-workflow-builder) ☆`554`
- Deploys projects to EdgeOne Makers [TencentEdgeOne/edgeone-makers-mcp](https://github.com/TencentEdgeOne/edgeone-makers-mcp) ☆`441`
- Calls Azure DevOps Server and Services [Tiberriver256/mcp-server-azure-devops](https://github.com/Tiberriver256/mcp-server-azure-devops) ☆`409`
- Builds and monitors n8n workflows from chat [salacoste/mcp-n8n-workflow-builder](https://github.com/salacoste/mcp-n8n-workflow-builder) ☆`242`
- Manages Yunxiao repos, pipelines, and tests [aliyun/alibabacloud-devops-mcp-server](https://github.com/aliyun/alibabacloud-devops-mcp-server) ☆`198`
- Lists, pauses, and deletes Airflow DAGs [yangkyeongmo/mcp-server-apache-airflow](https://github.com/yangkyeongmo/mcp-server-apache-airflow) ☆`184`
- Deploys a Compose app to your own cloud [DefangLabs/defang](https://github.com/DefangLabs/defang) ☆`172`
- Compiles TypeScript in Bazel with rules for tsc [aspect-build/rules_ts](https://github.com/aspect-build/rules_ts) ☆`140`
- Manages Harness pipelines, services, and GitOps [harness/mcp-server](https://github.com/harness/mcp-server) ☆`122`
- Reads Buildkite pipelines, builds, jobs, and tests [buildkite/buildkite-mcp-server](https://github.com/buildkite/buildkite-mcp-server) ☆`56`
- Inspects and triggers DAGs on Airflow 2 and 3 [call518/MCP-Airflow-API](https://github.com/call518/MCP-Airflow-API) ☆`54`
- Reads Azure DevOps work items, repos, and boards [RyanCardin15/AzureDevOps-MCP](https://github.com/RyanCardin15/AzureDevOps-MCP) ☆`60`
- Manages Bitrise apps, builds, and artifacts [bitrise-io/bitrise-mcp](https://github.com/bitrise-io/bitrise-mcp) ☆`44`
- Builds and deploys ServiceNow apps with the Fluent SDK [modesty/fluent-mcp](https://github.com/modesty/fluent-mcp) ☆`35`
- Serves LaunchDarkly flags for EU and Federal hosts [launchdarkly/mcp-server](https://github.com/launchdarkly/mcp-server) ☆`28`
- TypeScript feature-flag SDKs for web, mobile, Node, and OpenFeature [reflagcom/javascript](https://github.com/reflagcom/javascript) ☆`26`
- Debugs Zuul failures, logs, and pipelines [imatza-rh/mcp-zuul](https://github.com/imatza-rh/mcp-zuul) ☆`22`
- Administers n8n and builds workflows from a node catalog [leonardosepulvedat/mcp-n8n](https://github.com/leonardosepulvedat/mcp-n8n) ☆`22`
- Finds cloud resources and turns them into IaC [gofireflyio/firefly-mcp](https://github.com/gofireflyio/firefly-mcp) ☆`16`
- Creates and edits ConfigCat flags and environments [configcat/mcp-server](https://github.com/configcat/mcp-server) ☆`17`
- Connects Cline to Azure DevOps [stefanskiasan/azure-devops-mcp-server](https://github.com/stefanskiasan/azure-devops-mcp-server) ☆`33`
- Controls Airflow 3 DAGs, with a read-only mode [abhishekbhakat/airflow-mcp-server](https://github.com/abhishekbhakat/airflow-mcp-server) ☆`33`
- Explains MSBuild logs: errors, targets, and slow projects [baronfel/mcp-binlog-tool](https://github.com/baronfel/mcp-binlog-tool) ☆`23`
- Creates and runs Conductor workflows [conductor-oss/conductor-mcp](https://github.com/conductor-oss/conductor-mcp) ☆`16`
- Lists Codemagic apps and starts builds [stefanoamorelli/codemagic-mcp](https://github.com/stefanoamorelli/codemagic-mcp) ☆`16`

<a id="developer-tools--code-analysis"></a>
**Code Analysis**

- Indexes code, docs, and infrastructure in one graph [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) ☆`50,364`
- Searches a codebase semantically for coding agents [zilliztech/claude-context](https://github.com/zilliztech/claude-context) ☆`12,796`
- Indexes a repo for callers, health, and dead code [repowise-dev/repowise](https://github.com/repowise-dev/repowise) ☆`8,687`
- Finds duplicated code across more than 200 languages [kucherenko/jscpd](https://github.com/kucherenko/jscpd) ☆`6,746`
- Knowledge graph RAG for multi-language codebase analysis [vitali87/code-graph-rag](https://github.com/vitali87/code-graph-rag) ☆`5,489`
- Indexes a repo into a graph an agent can query [CodeGraphContext/CodeGraphContext](https://github.com/CodeGraphContext/CodeGraphContext) ☆`4,509`
- Searches code by its AST from the command line [cocoindex-io/cocoindex-code](https://github.com/cocoindex-io/cocoindex-code) ☆`3,024`
- Navigates code, rewrites shell commands, and stores memory [Mibayy/token-savior](https://github.com/Mibayy/token-savior) ☆`1,255`
- Indexes a repository so a model can search the code [johnhuang316/code-index-mcp](https://github.com/johnhuang316/code-index-mcp) ☆`1,005`
- Finds code locally and on GitHub and cites the lines [bgauryy/octocode](https://github.com/bgauryy/octocode) ☆`986`
- Reads SonarQube issues and scans a snippet [SonarSource/sonarqube-mcp-server](https://github.com/SonarSource/sonarqube-mcp-server) ☆`703`
- Searches code semantically and traces symbol links [Muvon/octocode](https://github.com/Muvon/octocode) ☆`534`
- Ranks files by dependencies and draws their graph [admica/FileScopeMCP](https://github.com/admica/FileScopeMCP) ☆`299`
- Traces Go call graphs and the blast radius of a change [ozgurcd/gograph](https://github.com/ozgurcd/gograph) ☆`237`
- Builds a framework-aware graph and shows change impact [nikolai-vysotskyi/trace-mcp](https://github.com/nikolai-vysotskyi/trace-mcp) ☆`211`
- Sends an agent only the code it needs from the AST [toprakahmetaydogmus/TZeroAlgorithm](https://github.com/toprakahmetaydogmus/TZeroAlgorithm) ☆`195`
- Extracts public signatures and types from a codebase [janreges/ai-distiller](https://github.com/janreges/ai-distiller) ☆`179`
- Grades a codebase and builds context for agents [paiml/paiml-mcp-agent-toolkit](https://github.com/paiml/paiml-mcp-agent-toolkit) ☆`175`
- Diagrams Django and SQLAlchemy models and flags N+1 risk [FROWNINGdev/orm-lens](https://github.com/FROWNINGdev/orm-lens) ☆`117`
- Parses, formats, and lints SQL in pure Go [ajitpratap0/GoSQLX](https://github.com/ajitpratap0/GoSQLX) ☆`128`
- Runs CodeQL queries and decodes their results [JordyZomer/codeql-mcp](https://github.com/JordyZomer/codeql-mcp) ☆`148`
- Maps symbols, impact, and owners across a codebase [SimplyLiz/ckb](https://github.com/SimplyLiz/ckb) ☆`116`
- Scans a repo for secrets, dependencies, IaC, and SAST [cycodehq/cycode-cli](https://github.com/cycodehq/cycode-cli) ☆`101`
- Measures PHP complexity and git hotspots [PhpCodeArcheology/PhpCodeArcheology](https://github.com/PhpCodeArcheology/PhpCodeArcheology) ☆`97`
- Searches code by meaning and jumps to the symbol [st3v3nmw/sourcerer-mcp](https://github.com/st3v3nmw/sourcerer-mcp) ☆`121`
- Navigates .NET callers, diagnostics, and tests [MarcelRoozekrans/roslyn-codelens-mcp](https://github.com/MarcelRoozekrans/roslyn-codelens-mcp) ☆`80`
- Converts source code into an AST, with no runtime [micl2e2/code-to-tree](https://github.com/micl2e2/code-to-tree) ☆`91`
- Gives an agent symbols, callers, and blast radius [sverklo/sverklo](https://github.com/sverklo/sverklo) ☆`83`
- Reviews a git diff for complexity and security [hyperb1iss/lucidity-mcp](https://github.com/hyperb1iss/lucidity-mcp) ☆`90`
- Scans code, dependencies, and config with Snyk [snyk/studio-mcp](https://github.com/snyk/studio-mcp) ☆`61`
- Searches code, call graphs, and git hotspots [srclight/srclight](https://github.com/srclight/srclight) ☆`61`
- Reads Codacy quality, coverage, and security [codacy/codacy-mcp-server](https://github.com/codacy/codacy-mcp-server) ☆`58`
- Packs a repository with RepoMix for an agent to read [DeDeveloper23/codebase-mcp](https://github.com/DeDeveloper23/codebase-mcp) ☆`84`
- Shows a codebase's layout, signatures, and references [srijanshukla18/xray](https://github.com/srijanshukla18/xray) ☆`52`
- Scans generated code locally, then rescans after fixes [Synvoya/codeinspectus](https://github.com/Synvoya/codeinspectus) ☆`51`
- Looks up package vulnerabilities in OSV [StacklokLabs/osv-mcp](https://github.com/StacklokLabs/osv-mcp) ☆`47`
- Maps a codebase so the agent opens fewer files [James-Chahwan/repo-graph](https://github.com/James-Chahwan/repo-graph) ☆`47`
- Builds a C and C++ graph from clangd for questions [2015xli/clangd-graph-rag](https://github.com/2015xli/clangd-graph-rag) ☆`63`
- Indexes functions, imports, and change impact [MikeRecognex/mcp-codebase-index](https://github.com/MikeRecognex/mcp-codebase-index) ☆`63`
- Loads a codebase into Gemini and queries it [Mitek99/deepview-mcp](https://github.com/Mitek99/deepview-mcp) ☆`66`
- Shows method and database impact from Lineai [lineai-intelligence/lineai-mcp-server](https://github.com/lineai-intelligence/lineai-mcp-server) ☆`37`
- Parses code into an AST and a semantic graph [angrysky56/ast-mcp-server](https://github.com/angrysky56/ast-mcp-server) ☆`37`
- Finds C++ classes, functions, and inheritance [kandrwmrtn/cplusplus_mcp](https://github.com/kandrwmrtn/cplusplus_mcp) ☆`34`
- Counts lines in a public GitHub repo without cloning [huanglizhuo/OctoCounts](https://github.com/huanglizhuo/OctoCounts) ☆`34`
- Reads React components and writes their docs [azer/react-analyzer-mcp](https://github.com/azer/react-analyzer-mcp) ☆`58`
- Runs Semgrep rules across a project [vetcoders/mcp-server-semgrep](https://github.com/vetcoders/mcp-server-semgrep) ☆`29`
- Searches a local repo and shows impact with provenance [cq27-dev/rag-rat](https://github.com/cq27-dev/rag-rat) ☆`29`
- Reviews a diff for security boundaries and blast radius [MykytaStel/repopilot](https://github.com/MykytaStel/repopilot) ☆`29`
- Finds the most serious Java design issue to refactor [cqfn/aibolit-mcp-server](https://github.com/cqfn/aibolit-mcp-server) ☆`27`
- Reports complexity, hotspots, and blast radius in a codebase [panbanda/omen](https://github.com/panbanda/omen) ☆`25`
- Maps TypeScript and Go symbols across repositories [Luqueee/kivgraph](https://github.com/Luqueee/kivgraph) ☆`25`
- Flags hallucinated imports and stale APIs [raye-deng/open-code-review](https://github.com/raye-deng/open-code-review) ☆`44`
- Builds one graph of code, infrastructure, and decisions [Disentinel/grafema](https://github.com/Disentinel/grafema) ☆`37`
- Turns a repo into a searchable knowledge base [vezlo/src-to-kb](https://github.com/vezlo/src-to-kb) ☆`40`
- Searches a codebase with a local LanceDB index [danielbowne/claude-context](https://github.com/danielbowne/claude-context) ☆`17`
- Read, write, analyze and test the VBA inside Excel, Word [WilliamSmithEdward/xlide_mcp](https://github.com/WilliamSmithEdward/xlide_mcp) ☆`17`
- Scans code snippets and changes for security issues [winfunc/asterisk-mcp-server](https://github.com/winfunc/asterisk-mcp-server) ☆`35`
- Lints SQL and converts it between dialects [j4c0bs/mcp-server-sql-analyzer](https://github.com/j4c0bs/mcp-server-sql-analyzer) ☆`32`
- Explains a .NET codebase to a coding agent [willibrandon/NetContextServer](https://github.com/willibrandon/NetContextServer) ☆`32`
- Indexes a repo once and answers symbol and call queries [graphpilot-oss/graphpilot](https://github.com/graphpilot-oss/graphpilot) ☆`17`
- Builds a graph of a codebase and answers queries [CartographAI/mcp-server-codegraph](https://github.com/CartographAI/mcp-server-codegraph) ☆`22`
- Extracts and merges code files for a model [yy1588133/code-merge-mcp](https://github.com/yy1588133/code-merge-mcp) ☆`21`
- Extracts symbols from JavaScript, TypeScript, and Python [AB498/code-context-provider-mcp](https://github.com/AB498/code-context-provider-mcp) ☆`20`
- Turns a codebase into a prompt a model can read [ODAncona/code2prompt-mcp](https://github.com/ODAncona/code2prompt-mcp) ☆`19`
- Runs Compiler Explorer and compares the assembly [torshepherd/compiler-explorer-mcp](https://github.com/torshepherd/compiler-explorer-mcp) ☆`16`

<a id="developer-tools--debuggers"></a>
**Debuggers**

- Records an agent run and replays it offline [Continuum-AI-Corp/OrcaReplay](https://github.com/Continuum-AI-Corp/OrcaReplay) ☆`1,248`
- Debugs a program through the VS Code debugger [jasonjmcghee/claude-debugs-for-you](https://github.com/jasonjmcghee/claude-debugs-for-you) ☆`516`
- Reads and edits the memory of a running process [JeanExtreme002/PyMemoryEditor](https://github.com/JeanExtreme002/PyMemoryEditor) ☆`232`
- Debugs ARM, RISC-V, and ESP32 through a probe [Adancurusul/embedded-debugger-mcp](https://github.com/Adancurusul/embedded-debugger-mcp) ☆`231`
- Drives the debugger inside JetBrains IDEs [hechtcarmel/jetbrains-debugger-mcp-plugin](https://github.com/hechtcarmel/jetbrains-debugger-mcp-plugin) ☆`123`
- Controls LLDB breakpoints, memory, and execution [stass/lldb-mcp](https://github.com/stass/lldb-mcp) ☆`114`
- Drives GDB or LLDB: breakpoints, memory, and the stack [smadi0x86/MDB-MCP](https://github.com/smadi0x86/MDB-MCP) ☆`75`
- Controls GDB sessions, breakpoints, and stepping [pansila/mcp_server_gdb](https://github.com/pansila/mcp_server_gdb) ☆`69`
- Debugs Safari on a real iPhone through the WebKit inspector [nnemirovsky/iwdp-mcp](https://github.com/nnemirovsky/iwdp-mcp) ☆`23`
- Debugs a .NET app with a bundled debugger [magna-nz/aspnetcore-debugger-mcp](https://github.com/magna-nz/aspnetcore-debugger-mcp) ☆`16`

<a id="developer-tools--design--ui"></a>
**Design & UI**

- Sends a simplified Figma layout to the coding agent [GLips/Figma-Context-MCP](https://github.com/GLips/Figma-Context-MCP) ☆`16,485`
- Reads and edits a Figma file through its plugin [grab/cursor-talk-to-figma-mcp](https://github.com/grab/cursor-talk-to-figma-mcp) ☆`7,182`
- Reads shadcn/ui source, demos, and blocks [Jpisnice/shadcn-ui-mcp-server](https://github.com/Jpisnice/shadcn-ui-mcp-server) ☆`3,134`
- Turns Figma frames into code and writes the canvas back [awdr74100/figwright](https://github.com/awdr74100/figwright) ☆`1,816`
- Reads Figma through the desktop app to avoid API caps [gethopp/figma-mcp-bridge](https://github.com/gethopp/figma-mcp-bridge) ☆`1,065`
- Supplies design systems, tokens, and UI reviews [marvkr/better-design](https://github.com/marvkr/better-design) ☆`639`
- Adds accessible web components on top of HTML [public-ui/kolibri](https://github.com/public-ui/kolibri) ☆`293`
- Reads MasterGo files as DSL for an agent [mastergo-design/mastergo-magic-mcp](https://github.com/mastergo-design/mastergo-magic-mcp) ☆`293`
- Reads a Figma file and posts comments [MatthewDailey/figma-mcp](https://github.com/MatthewDailey/figma-mcp) ☆`217`
- Reads Figma files, with writes still disabled [TimHolden/figma-mcp-server](https://github.com/TimHolden/figma-mcp-server) ☆`149`
- Searches SVG icons and writes one into the repo [LeulAria/Aria-Icons](https://github.com/LeulAria/Aria-Icons) ☆`115`
- Builds .icon bundles and renders Liquid Glass [ethbak/icon-composer-mcp](https://github.com/ethbak/icon-composer-mcp) ☆`86`
- Builds a Tailwind palette from any color [bourhaouta/vscode-tailwindshades](https://github.com/bourhaouta/vscode-tailwindshades) ☆`79`
- Extracts Storybook component HTML and styles [freema/mcp-design-system-extractor](https://github.com/freema/mcp-design-system-extractor) ☆`73`
- Calls the Figma REST API, from files to webhooks [thirdstrandstudio/mcp-figma](https://github.com/thirdstrandstudio/mcp-figma) ☆`79`
- Validates XAML and scaffolds Avalonia projects [decriptor/DilettoLabs.AvaloniaUI.MCP](https://github.com/decriptor/DilettoLabs.AvaloniaUI.MCP) ☆`39`
- Guides Starwind UI v3 in Astro, React, Vue, and Svelte [starwind-ui/starwind-ui-mcp](https://github.com/starwind-ui/starwind-ui-mcp) ☆`35`
- Searches real product screens and website design systems [uxkin/agent](https://github.com/uxkin/agent) ☆`37`
- Pins review comments on a preview and blocks the merge [maple-kit/maple](https://github.com/maple-kit/maple) ☆`23`
- Serves Flowbite components, themes, and Figma-to-code [themesberg/flowbite-mcp](https://github.com/themesberg/flowbite-mcp) ☆`42`
- Lists Webflow sites and reads one site [kapilduraphe/webflow-mcp-server](https://github.com/kapilduraphe/webflow-mcp-server) ☆`21`
- Turns brand files into tokens an agent can check [Brandcode-Studio/brandsystem-mcp](https://github.com/Brandcode-Studio/brandsystem-mcp) ☆`17`
- Builds and validates Adaptive Cards for Teams [VikrantSingh01/adaptive-cards-mcp](https://github.com/VikrantSingh01/adaptive-cards-mcp) ☆`33`
- Builds UI blocks and pages from FlyonUI [themeselection/flyonui-mcp](https://github.com/themeselection/flyonui-mcp) ☆`34`
- Lists and installs shadcn/ui components and blocks [heilgar/shadcn-ui-mcp-server](https://github.com/heilgar/shadcn-ui-mcp-server) ☆`26`
- Generate PlantUML Diagrams as PNG/SVG with Embedded Web Viewer [2niuhe/mcp_plantuml](https://github.com/2niuhe/mcp_plantuml) ☆`16`

<a id="developer-tools--diagrams"></a>
**Diagrams**

- Draws and edits draw.io diagrams from chat [DayuanJiang/next-ai-draw-io](https://github.com/DayuanJiang/next-ai-draw-io) ☆`37,702`
- Draws on a live Excalidraw canvas and exports it [yctimlin/mcp_excalidraw](https://github.com/yctimlin/mcp_excalidraw) ☆`2,780`
- Draws cloud diagrams from a prompt or from Terraform [patrickchugh/terravision](https://github.com/patrickchugh/terravision) ☆`1,718`
- Draws a Mermaid diagram and exports the picture [hustcc/mcp-mermaid](https://github.com/hustcc/mcp-mermaid) ☆`657`
- Designs a network and exports SVG and PowerPoint [cisco-open/network-sketcher](https://github.com/cisco-open/network-sketcher) ☆`434`
- Turns Markdown into an interactive mind map [jinzcdev/markmap-mcp-server](https://github.com/jinzcdev/markmap-mcp-server) ☆`290`
- Renders a Mermaid diagram to PNG or SVG [peng-shawn/mermaid-mcp-server](https://github.com/peng-shawn/mermaid-mcp-server) ☆`234`
- Previews Mermaid diagrams with live reload [veelenga/claude-mermaid](https://github.com/veelenga/claude-mermaid) ☆`225`
- Turns Markdown into a markmap HTML page [YuChenSSR/mindmap-mcp-server](https://github.com/YuChenSSR/mindmap-mcp-server) ☆`240`
- Lays out architecture diagrams in Excalidraw [BV-Venky/excalidraw-architect-mcp](https://github.com/BV-Venky/excalidraw-architect-mcp) ☆`167`
- Draws diagrams for AWS, Azure, GCP, and Kubernetes [andrewmoshu/diagram-mcp-server](https://github.com/andrewmoshu/diagram-mcp-server) ☆`151`
- Creates and reads XMind mind maps [apeyroux/mcp-xmind](https://github.com/apeyroux/mcp-xmind) ☆`97`
- Renders Mermaid diagrams of code and architecture [abrinsmead/mindpilot-mcp](https://github.com/abrinsmead/mindpilot-mcp) ☆`91`
- Creates Miro boards, cards, stickies, and connectors [k-jarzyna/mcp-miro](https://github.com/k-jarzyna/mcp-miro) ☆`64`
- Draws Mermaid diagrams from built-in templates [Narasimhaponnada/mermaid-mcp](https://github.com/Narasimhaponnada/mermaid-mcp) ☆`53`
- Open-source mind maps and whiteboard on your computer [Hackeatutiempo/mapache](https://github.com/Hackeatutiempo/mapache) ☆`16`
- Searches Lucid documents and creates diagrams [smartzan63/lucid-mcp-server](https://github.com/smartzan63/lucid-mcp-server) ☆`19`

<a id="developer-tools--documentation"></a>
**Documentation**

- Fetches current library docs and code examples [upstash/context7](https://github.com/upstash/context7) ☆`66,927`
- Teaches MCP through samples in six languages [microsoft/mcp-for-beginners](https://github.com/microsoft/mcp-for-beginners) ☆`17,935`
- Holds the MCP specification and schema [modelcontextprotocol/modelcontextprotocol](https://github.com/modelcontextprotocol/modelcontextprotocol) ☆`10,006`
- Serves documentation for any GitHub project [idosal/git-mcp](https://github.com/idosal/git-mcp) ☆`8,582`
- Teaches MCP servers in Chinese [liaokongVFX/MCP-Chinese-Getting-Started-Guide](https://github.com/liaokongVFX/MCP-Chinese-Getting-Started-Guide) ☆`3,589`
- Serves Microsoft Learn docs and code samples [MicrosoftDocs/mcp](https://github.com/MicrosoftDocs/mcp) ☆`2,067`
- Indexes library docs by the version you use [arabold/docs-mcp-server](https://github.com/arabold/docs-mcp-server) ☆`2,001`
- Ships MCP tutorial servers and clients [modelcontextprotocol/quickstart-resources](https://github.com/modelcontextprotocol/quickstart-resources) ☆`1,260`
- Searches Apple developer docs and WWDC videos [kimsungwhee/apple-docs-mcp](https://github.com/kimsungwhee/apple-docs-mcp) ☆`1,397`
- Indexes local documents and searches them [andrea9293/mcp-documentation-server](https://github.com/andrea9293/mcp-documentation-server) ☆`348`
- Answers questions from one Rust crate's docs [Govcraft/rust-docs-mcp-server](https://github.com/Govcraft/rust-docs-mcp-server) ☆`300`
- Searches docsets installed in Dash [Kapeli/dash-mcp-server](https://github.com/Kapeli/dash-mcp-server) ☆`192`
- Reads CometChat docs and writes chat, voice, and video [cometchat/docs-mcp](https://github.com/cometchat/docs-mcp) ☆`166`
- Serves Svelte 5 and SvelteKit documentation [khromov/svelte-llm-mcp](https://github.com/khromov/svelte-llm-mcp) ☆`156`
- Looks up Svelte 5 and SvelteKit definitions [spences10/mcp-svelte-docs](https://github.com/spences10/mcp-svelte-docs) ☆`124`
- Serves Go package docs without reading the source [mrjoshuak/godoc-mcp](https://github.com/mrjoshuak/godoc-mcp) ☆`133`
- Returns docs, types, and examples for any npm package [augmnt/augments-mcp-server](https://github.com/augmnt/augments-mcp-server) ☆`127`
- Indexes your docs into Pinecone and serves search [dodopayments/context-mcp](https://github.com/dodopayments/context-mcp) ☆`97`
- Publishes Taskade docs, guides, and app kits [taskade/taskade](https://github.com/taskade/taskade) ☆`74`
- Checks sites for llms.txt and lists known ones [thedaviddias/mcp-llms-txt-explorer](https://github.com/thedaviddias/mcp-llms-txt-explorer) ☆`78`
- Searches official UniFi API docs and schemas [KallistoX/mcp-unifi-applications](https://github.com/KallistoX/mcp-unifi-applications) ☆`46`
- Serves the current Astro documentation [withastro/docs-mcp](https://github.com/withastro/docs-mcp) ☆`67`
- Checks architecture decisions against the code [tosin2013/mcp-adr-analysis-server](https://github.com/tosin2013/mcp-adr-analysis-server) ☆`36`
- Reports Baseline browser support for a web feature [yamanoku/baseline-mcp-server](https://github.com/yamanoku/baseline-mcp-server) ☆`37`
- Extracts docs for a dependency of a local project [daipendency/daipendency-mcp](https://github.com/daipendency/daipendency-mcp) ☆`58`
- Searches Apple docs, interface guidelines, and WWDC [mishafyi/Apple-Docs-2.0-MCP](https://github.com/mishafyi/Apple-Docs-2.0-MCP) ☆`32`
- Answers questions from the Vercel AI SDK docs [IvanAmador/vercel-ai-docs-mcp](https://github.com/IvanAmador/vercel-ai-docs-mcp) ☆`49`
- Fetches Rust crate pages from docs.rs [0xKoda/mcp-rust-docs](https://github.com/0xKoda/mcp-rust-docs) ☆`48`
- Lists .NET types from compiled assemblies [V0v1kkk/DotNetMetadataMcpServer](https://github.com/V0v1kkk/DotNetMetadataMcpServer) ☆`33`
- Searches Go packages and docs on pkg.go.dev [yikakia/godoc-mcp-server](https://github.com/yikakia/godoc-mcp-server) ☆`38`
- Annotated screenshots for AI agents: Skitch-style arrows [dontpayfull/AInotate](https://github.com/dontpayfull/AInotate) ☆`16`
- Writes the missing manual for a project [ryanjoachim/mcp-rtfm](https://github.com/ryanjoachim/mcp-rtfm) ☆`35`
- Searches local indexes of EIPs, BIPs, and chain specs [dioptx/web3-docs](https://github.com/dioptx/web3-docs) ☆`35`
- Serves library and framework docs as markdown [CartographAI/atlas-docs-mcp](https://github.com/CartographAI/atlas-docs-mcp) ☆`36`
- Returns page-cited snippets from embedded docs [ByteAsk/ByteAsk-Embedded-MCP](https://github.com/ByteAsk/ByteAsk-Embedded-MCP) ☆`26`
- Loads llms.txt pages from its curated list [SecretiveShell/MCP-llms-txt](https://github.com/SecretiveShell/MCP-llms-txt) ☆`26`
- Answers from docs hosted in your Inkeep project [inkeep/mcp-server-python](https://github.com/inkeep/mcp-server-python) ☆`25`
- Searches codewiki.google and fetches a repo's docs [izzzzzi/codewiki-mcp](https://github.com/izzzzzi/codewiki-mcp) ☆`19`
- Turns a codebase into docs that stay current [sequa-ai/sequa-mcp](https://github.com/sequa-ai/sequa-mcp) ☆`22`
- Reads Terragrunt docs and GitHub issues [Excoriate/mcp-terragrunt-docs](https://github.com/Excoriate/mcp-terragrunt-docs) ☆`20`
- Reads Julia docstrings and the matching source [jonathanfischer97/juliadoc-mcp](https://github.com/jonathanfischer97/juliadoc-mcp) ☆`18`
- Searches man pages on the local machine [guyru/man-mcp-server](https://github.com/guyru/man-mcp-server) ☆`17`
- Looks up Java, Python, and React style guides [ggerve/coding-standards-mcp](https://github.com/ggerve/coding-standards-mcp) ☆`17`

<a id="developer-tools--ide--editors"></a>
**IDE & Editors**

- Runs a language server for definitions and renames [isaacphi/mcp-language-server](https://github.com/isaacphi/mcp-language-server) ☆`1,631`
- Browses a project's database in VS Code or Cursor [damms005/devdb-vscode](https://github.com/damms005/devdb-vscode) ☆`1,470`
- Connects a coding agent to a Clojure REPL [bhauman/clojure-mcp](https://github.com/bhauman/clojure-mcp) ☆`793`
- Runs Stata from VS Code, Cursor, and Antigravity [hanlulong/stata-mcp](https://github.com/hanlulong/stata-mcp) ☆`542`
- Serves JetBrains code index to an agent [hechtcarmel/jetbrains-index-mcp-plugin](https://github.com/hechtcarmel/jetbrains-index-mcp-plugin) ☆`413`
- Edits files in VS Code and can run shell commands [juehang/vscode-mcp-server](https://github.com/juehang/vscode-mcp-server) ☆`397`
- Manages Xcode projects, builds, and simulators [r-huijts/xcode-mcp-server](https://github.com/r-huijts/xcode-mcp-server) ☆`386`
- Drives Neovim buffers, commands, and search [bigcodegen/mcp-neovim-server](https://github.com/bigcodegen/mcp-neovim-server) ☆`325`
- Mirrors an Antigravity session on a phone [cafeTechne/antigravity-link-extension](https://github.com/cafeTechne/antigravity-link-extension) ☆`231`
- Exposes VS Code find-usages and rename [biegehydra/BifrostMCP](https://github.com/biegehydra/BifrostMCP) ☆`225`
- Orchestrates language servers into agent workflows [blackwell-systems/agent-lsp](https://github.com/blackwell-systems/agent-lsp) ☆`201`
- Asks an LSP server for hover and completion [Tritlo/lsp-mcp](https://github.com/Tritlo/lsp-mcp) ☆`130`
- Navigates Go with gopls and runs its tests [hloiseau/mcp-gopls](https://github.com/hloiseau/mcp-gopls) ☆`105`
- Connects several Neovim instances and reads diagnostics [linw1995/nvim-mcp](https://github.com/linw1995/nvim-mcp) ☆`80`
- Adds MCP resource mentions to a CodeMirror editor [marimo-team/codemirror-mcp](https://github.com/marimo-team/codemirror-mcp) ☆`80`
- Drives a running Neovim instance, with no plugin [paulburgess1357/nvim-mcp](https://github.com/paulburgess1357/nvim-mcp) ☆`70`
- Builds and tests an Xcode project and returns errors [ShenghaiWang/xcodebuild](https://github.com/ShenghaiWang/xcodebuild) ☆`85`
- Refactors C# with Roslyn in Visual Studio [LadislavSopko/mcp-ai-server-visual-studio](https://github.com/LadislavSopko/mcp-ai-server-visual-studio) ☆`57`
- Navigates and refactors Java with Eclipse JDT [pzalutski-pixel/javalens-mcp](https://github.com/pzalutski-pixel/javalens-mcp) ☆`51`
- Gives an agent Elisp tools inside Emacs [laurynas-biveinis/elisp-dev-mcp](https://github.com/laurynas-biveinis/elisp-dev-mcp) ☆`50`
- Edits with coding agents on the VS Code core [LeulAria/volt](https://github.com/LeulAria/volt) ☆`45`
- Navigates and refactors C# with Roslyn [pzalutski-pixel/sharplens-mcp](https://github.com/pzalutski-pixel/sharplens-mcp) ☆`42`
- Anchors review comments for an agent to resolve [WatermelonBros/reado](https://github.com/WatermelonBros/reado) ☆`33`
- Lists, searches, and restores Cursor and VS Code history [xxczaki/local-history-mcp](https://github.com/xxczaki/local-history-mcp) ☆`16`

<a id="developer-tools--mcp-sdks"></a>
**MCP SDKs**

- Builds MCP servers, clients, and apps in Python [PrefectHQ/fastmcp](https://github.com/PrefectHQ/fastmcp) ☆`29,112`
- Official Python SDK for MCP servers and clients [modelcontextprotocol/python-sdk](https://github.com/modelcontextprotocol/python-sdk) ☆`25,247`
- Official TypeScript SDK for servers and clients [modelcontextprotocol/typescript-sdk](https://github.com/modelcontextprotocol/typescript-sdk) ☆`13,989`
- Exposes FastAPI endpoints as MCP tools, with auth and schemas [tadata-org/fastapi_mcp](https://github.com/tadata-org/fastapi_mcp) ☆`12,038`
- Builds MCP servers in Go with tools, resources, and prompts [mark3labs/mcp-go](https://github.com/mark3labs/mcp-go) ☆`9,303`
- Builds AI apps in JavaScript and Go; Python is beta, Dart is preview [genkit-ai/genkit](https://github.com/genkit-ai/genkit) ☆`6,748`
- Official Go SDK for MCP servers and clients [modelcontextprotocol/go-sdk](https://github.com/modelcontextprotocol/go-sdk) ☆`5,509`
- Creates MCP app interfaces in TypeScript, Python, and Ruby [MCP-UI-Org/mcp-ui](https://github.com/MCP-UI-Org/mcp-ui) ☆`5,313`
- Official C# SDK for MCP servers and clients [modelcontextprotocol/csharp-sdk](https://github.com/modelcontextprotocol/csharp-sdk) ☆`4,707`
- Official Rust SDK for MCP servers and clients [modelcontextprotocol/rust-sdk](https://github.com/modelcontextprotocol/rust-sdk) ☆`4,277`
- Official Java SDK for MCP servers and clients [modelcontextprotocol/java-sdk](https://github.com/modelcontextprotocol/java-sdk) ☆`3,786`
- Spec and SDK for MCP apps embedded in a chat [modelcontextprotocol/ext-apps](https://github.com/modelcontextprotocol/ext-apps) ☆`3,291`
- TypeScript framework for MCP servers with sessions [punkpeye/fastmcp](https://github.com/punkpeye/fastmcp) ☆`3,295`
- Official PHP SDK for MCP servers and clients [modelcontextprotocol/php-sdk](https://github.com/modelcontextprotocol/php-sdk) ☆`1,701`
- Official Swift SDK for MCP servers and clients [modelcontextprotocol/swift-sdk](https://github.com/modelcontextprotocol/swift-sdk) ☆`1,677`
- Official Kotlin SDK for MCP servers and clients [modelcontextprotocol/kotlin-sdk](https://github.com/modelcontextprotocol/kotlin-sdk) ☆`1,510`
- The TypeScript MCP framework [basementstudio/xmcp](https://github.com/basementstudio/xmcp) ☆`1,363`
- Unofficial Go SDK for typed MCP servers and clients [metoro-io/mcp-golang](https://github.com/metoro-io/mcp-golang) ☆`1,233`
- Official Ruby SDK for MCP servers and clients [modelcontextprotocol/ruby-sdk](https://github.com/modelcontextprotocol/ruby-sdk) ☆`984`
- Discovers TypeScript MCP tools, prompts, and resources [QuantGeekDev/mcp-framework](https://github.com/QuantGeekDev/mcp-framework) ☆`1,010`
- Mounts an MCP server in Next.js, Nuxt, SvelteKit, and Hono [vercel-labs/mcp-handler](https://github.com/vercel-labs/mcp-handler) ☆`719`
- Builds Laravel MCP servers over HTTP and stdio [php-mcp/laravel](https://github.com/php-mcp/laravel) ☆`476`
- Builds MCP servers and clients in .NET [afrise/MCPSharp](https://github.com/afrise/MCPSharp) ☆`378`
- Builds chats and wizards from React components and hooks [supercorp-ai/superinterface](https://github.com/supercorp-ai/superinterface) ☆`345`
- Registers Streamable HTTP MCP routes in Laravel and Lumen [opgginc/laravel-mcp-server](https://github.com/opgginc/laravel-mcp-server) ☆`331`
- Builds TypeScript MCP servers behind an egress firewall [vinkius-labs/mcpfusion](https://github.com/vinkius-labs/mcpfusion) ☆`255`
- Adds MCP tools, resources, and prompts to a Quarkus app [quarkiverse/quarkus-mcp-server](https://github.com/quarkiverse/quarkus-mcp-server) ☆`209`
- Serves a running R session and calls other MCP servers [posit-dev/mcptools](https://github.com/posit-dev/mcptools) ☆`209`
- Routes generate, stream, and decide calls across model providers [juspay/neurolink](https://github.com/juspay/neurolink) ☆`183`
- Ships Quarkus MCP demos, not for production [quarkiverse/quarkus-mcp-server-examples](https://github.com/quarkiverse/quarkus-mcp-server-examples) ☆`197`
- Adds MCP tools to LangChain; official adapter supersedes it [rectalogic/langchain-mcp](https://github.com/rectalogic/langchain-mcp) ☆`203`
- TypeScript API for MCP tools, prompts, and resources [zcaceres/easy-mcp](https://github.com/zcaceres/easy-mcp) ☆`197`
- TypeScript framework for MCP servers on Node, Bun, and Workers [cyanheads/mcp-ts-core](https://github.com/cyanheads/mcp-ts-core) ☆`154`
- Serves typed MCP tools with auth, jobs, and dependency injection [agentfront/frontmcp](https://github.com/agentfront/frontmcp) ☆`155`
- Sample .NET MCP server on Azure Functions [Azure-Samples/remote-mcp-functions-dotnet](https://github.com/Azure-Samples/remote-mcp-functions-dotnet) ☆`134`
- Tracks MCP tool calls and intent in TypeScript [agentcathq/agentcat-typescript-sdk](https://github.com/agentcathq/agentcat-typescript-sdk) ☆`129`
- Dart and Flutter SDK for MCP clients, servers, and hosts [leehack/mcp_dart](https://github.com/leehack/mcp_dart) ☆`117`
- TypeScript server project for an MCP client [lucasmontano/mcp-montano-server](https://github.com/lucasmontano/mcp-montano-server) ☆`133`
- Rust SDK for MCP servers and clients, with macros [Epistates/turbomcp](https://github.com/Epistates/turbomcp) ☆`101`
- One TypeScript file becomes a CLI, an MCP server and a web UI [portel-dev/photon](https://github.com/portel-dev/photon) ☆`101`
- Clojure library for MCP tools, resources and prompts [theronic/modex](https://github.com/theronic/modex) ☆`123`
- Builds Go MCP servers for tools, resources, and prompts [strowk/foxy-contexts](https://github.com/strowk/foxy-contexts) ☆`114`
- Reference remote MCP server with HTTP and OAuth [NapthaAI/http-oauth-mcp-server](https://github.com/NapthaAI/http-oauth-mcp-server) ☆`111`
- Rails starter for an MCP server with sign-in and OAuth [f/mcp-startup-boilerplate](https://github.com/f/mcp-startup-boilerplate) ☆`111`
- Builds and grades MCP servers from a spec, code, or brief [gabrielekarra/mcp-anything](https://github.com/gabrielekarra/mcp-anything) ☆`81`
- TypeScript MCP starter with a working IP lookup [aashari/boilerplate-mcp-server](https://github.com/aashari/boilerplate-mcp-server) ☆`74`
- Creates and runs child MCP servers from TypeScript [tesla0225/mcp-create](https://github.com/tesla0225/mcp-create) ☆`99`
- Exposes existing Gin routes as MCP tools [ckanthony/gin-mcp](https://github.com/ckanthony/gin-mcp) ☆`86`
- Rust starter for a command-line MCP server [linux-china/mcp-rs-template](https://github.com/linux-china/mcp-rs-template) ☆`82`
- Scaffolds a FastMCP server from the command line [mcpdotdirect/template-mcp-server](https://github.com/mcpdotdirect/template-mcp-server) ☆`76`
- Builds MCP servers with schema checks and tests [raw-labs/mxcp](https://github.com/raw-labs/mxcp) ☆`68`
- Shows a Node MCP server with an add tool [lucianoayres/mcp-server-node](https://github.com/lucianoayres/mcp-server-node) ☆`76`
- Tracks MCP tool calls and intent in Python [agentcathq/agentcat-python-sdk](https://github.com/agentcathq/agentcat-python-sdk) ☆`53`
- Modular skeleton for implementing an MCP server [profullstack/mcp-server](https://github.com/profullstack/mcp-server) ☆`45`
- Runs Java and Kotlin MCP servers on Netty, with optional sessions [tachyonmcp/tachyon](https://github.com/tachyonmcp/tachyon) ☆`42`
- Saves interactive MCP apps and the data behind them [2nd1st/open-mcp-apps](https://github.com/2nd1st/open-mcp-apps) ☆`40`
- C23 SDK for MCP servers over stdio; the client is unfinished [micl2e2/mcpc](https://github.com/micl2e2/mcpc) ☆`38`
- Converts LangChain tools into FastMCP tools [xiaotonng/lc2mcp](https://github.com/xiaotonng/lc2mcp) ☆`54`
- PHP client for MCP servers over stdio and server-sent events [php-mcp/client](https://github.com/php-mcp/client) ☆`58`
- Deno starter for a local, remote, or binary MCP server [phughesmcr/deno-mcp-template](https://github.com/phughesmcr/deno-mcp-template) ☆`34`
- Sample MCP servers that show authentication [Azure-Samples/mcp-auth-servers](https://github.com/Azure-Samples/mcp-auth-servers) ☆`52`
- Perl SDK for MCP servers on Mojolicious; the API is still changing [mojolicious/mojo-mcp](https://github.com/mojolicious/mojo-mcp) ☆`24`
- Exposes a running .NET app's tools, prompts, and resources [IvanMurzak/MCP-Plugin-dotnet](https://github.com/IvanMurzak/MCP-Plugin-dotnet) ☆`23`
- Uses MCP tools as Semantic Kernel functions [StefH/McpDotNet.Extensions.SemanticKernel](https://github.com/StefH/McpDotNet.Extensions.SemanticKernel) ☆`38`
- Sample .NET MCP server for Azure App Service [Azure-Samples/remote-mcp-webapp-dotnet](https://github.com/Azure-Samples/remote-mcp-webapp-dotnet) ☆`40`
- Shared AI agent skills and MCP tooling [CrestApps/CrestApps.AgentSkills](https://github.com/CrestApps/CrestApps.AgentSkills) ☆`16`
- Go SDK for MCP clients and servers over stdio [riza-io/mcp-go](https://github.com/riza-io/mcp-go) ☆`36`
- Starter for an MCP application in .NET [NikiforovAll/mcp-template-dotnet](https://github.com/NikiforovAll/mcp-template-dotnet) ☆`24`
- Hosts multi-tenant MCP servers on FastMCP, with OAuth [Super-I-Tech/mcp_plexus](https://github.com/Super-I-Tech/mcp_plexus) ☆`32`
- Creates Python tools from a prompt; unfinished, Windows only [hanweg/mcp-tool-builder](https://github.com/hanweg/mcp-tool-builder) ☆`25`
- Sample Hello World MCP server for a CI check [lobehub/mcp-hello-world](https://github.com/lobehub/mcp-hello-world) ☆`21`
- Scaffolds a TypeScript MCP server and registers it in editors [stephencme/create-mcp-ts](https://github.com/stephencme/create-mcp-ts) ☆`21`
- Python library and CLI that calls MCP tools and local functions [johnrobinsn/askit](https://github.com/johnrobinsn/askit) ☆`21`
- Wraps Python tools for Twitter, crypto, weather, and stocks [mcpagents-ai/mcpagentai](https://github.com/mcpagents-ai/mcpagentai) ☆`21`

<a id="developer-tools--mobile-development"></a>
**Mobile Development**

- Drives iOS and Android apps on virtual and real devices [mobile-next/mobile-mcp](https://github.com/mobile-next/mobile-mcp) ☆`11,568`
- Builds and tests iOS and macOS apps and captures their logs [getsentry/MobileBuildMCP](https://github.com/getsentry/MobileBuildMCP) ☆`6,687`
- Controls mobile, web, TV, and desktop apps locally or remotely [callstack/agent-device](https://github.com/callstack/agent-device) ☆`5,887`
- Taps, types, swipes, and reads the iOS Simulator UI [joshuayoes/ios-simulator-mcp](https://github.com/joshuayoes/ios-simulator-mcp) ☆`2,249`
- Drives an Android phone or emulator by element refs over adb [minhalvp/android-mcp-server](https://github.com/minhalvp/android-mcp-server) ☆`825`
- Drives a real Android phone or iPhone, or a farm [ghost-in-the-droid/android-agent](https://github.com/ghost-in-the-droid/android-agent) ☆`447`
- Controls Android over ADB and reads logs, files, and heap dumps [hyperb1iss/droidmind](https://github.com/hyperb1iss/droidmind) ☆`458`
- Drives a running Flutter app, with snapshots and hot reload [Arenukvern/mcp_flutter](https://github.com/Arenukvern/mcp_flutter) ☆`403`
- Drives iOS and tvOS simulators through IDB [InditexTech/mcp-server-simulator-ios-idb](https://github.com/InditexTech/mcp-server-simulator-ios-idb) ☆`346`
- Calls, texts, and taps an Android phone over ADB [hao-cyber/phone-mcp](https://github.com/hao-cyber/phone-mcp) ☆`256`
- Guides Flutter code from Figma components and screens [mhmzdev/figma-flutter-mcp](https://github.com/mhmzdev/figma-flutter-mcp) ☆`245`
- Takes screenshots and taps Android devices on a Mac [ateymoori/oh-my-android](https://github.com/ateymoori/oh-my-android) ☆`173`
- Leases real phones, emulators, Macs and Linux desktops to AI agents [LambdaTest/embody](https://github.com/LambdaTest/embody) ☆`128`
- Manages App Store Connect apps, builds, TestFlight, and reviews [zelentsov-dev/asc-mcp](https://github.com/zelentsov-dev/asc-mcp) ☆`95`
- Mobile automation MCP and libraries for tests [auto-mobile-oss/auto-mobile](https://github.com/auto-mobile-oss/auto-mobile) ☆`61`
- Takes screenshots, taps, and reads logcat on Android [martingeidobler/android-mcp-server](https://github.com/martingeidobler/android-mcp-server) ☆`78`
- Controls Android 11+ over outbound WebSocket without root [hsd221/android-phone-bridge](https://github.com/hsd221/android-phone-bridge) ☆`52`
- Updates App Store and Play listings, screenshots, and releases [mikusnuz/app-publish-mcp](https://github.com/mikusnuz/app-publish-mcp) ☆`46`
- Builds a SwiftUI app and runs it in the Simulator [Nagarjuna2997/ios-agent-skill](https://github.com/Nagarjuna2997/ios-agent-skill) ☆`45`
- Drives Android over adb and runs Gradle builds and tests [iksnerd/adb-mcp](https://github.com/iksnerd/adb-mcp) ☆`31`
- Looks up Ionic and Capacitor docs and runs their CLI [Tommertom/awesome-ionic-mcp](https://github.com/Tommertom/awesome-ionic-mcp) ☆`45`
- Turns an Android phone into an MCP server on the local network [axonixtools/PocketMCP](https://github.com/axonixtools/PocketMCP) ☆`23`
- Sends iOS and Android builds to the stores and Expo [FidelisMM/shipstores](https://github.com/FidelisMM/shipstores) ☆`23`
- Drives Android apps from the accessibility tree [thecombatwombat/replicant-mcp](https://github.com/thecombatwombat/replicant-mcp) ☆`21`
- Controls a HarmonyOS device [XixianLiang/HarmonyOS-mcp-server](https://github.com/XixianLiang/HarmonyOS-mcp-server) ☆`35`
- Exposes ADB for Android testing and reverse engineering [Neverlow512/agent-droid-bridge](https://github.com/Neverlow512/agent-droid-bridge) ☆`24`
- Drives Android over ADB, with a vision model [github-hewei/mcp-android-adb-server](https://github.com/github-hewei/mcp-android-adb-server) ☆`27`
- Controls a connected Android phone: screen, apps, and files [wolfcoming/adb_mcp_server](https://github.com/wolfcoming/adb_mcp_server) ☆`25`
- Runs simctl on the iOS Simulator over stdio or HTTP [ambar/simctl-mcp](https://github.com/ambar/simctl-mcp) ☆`20`

<a id="developer-tools--openapi"></a>
**OpenAPI**

- Searches OpenAPI specs on oapis.org in plain language [janwilmake/openapi-mcp-server](https://github.com/janwilmake/openapi-mcp-server) ☆`904`
- Turns an OpenAPI v3 document into an MCP server [automation-ai-labs/mcp-link](https://github.com/automation-ai-labs/mcp-link) ☆`625`
- Serves any OpenAPI spec as an MCP server [mattt/emcee](https://github.com/mattt/emcee) ☆`339`
- Exposes OpenAPI endpoints as MCP tools [ivo-toby/mcp-openapi-server](https://github.com/ivo-toby/mcp-openapi-server) ☆`302`
- Converts an OpenAPI spec into a Higress MCP config [higress-group/openapi-to-mcpserver](https://github.com/higress-group/openapi-to-mcpserver) ☆`297`
- Runs a Docker MCP server from an OpenAPI file [ckanthony/openapi-mcp](https://github.com/ckanthony/openapi-mcp) ☆`199`
- Exposes Twilio APIs and can serve any OpenAPI spec [twilio-labs/mcp](https://github.com/twilio-labs/mcp) ☆`114`
- Browses large OpenAPI specs via resource templates [kadykov/mcp-openapi-schema-explorer](https://github.com/kadykov/mcp-openapi-schema-explorer) ☆`77`
- Loads several OpenAPI specs for an editor [ReAPI-com/mcp-openapi](https://github.com/ReAPI-com/mcp-openapi) ☆`89`
- Turns an OpenAPI spec into MCP tools from the CLI [zaizaizhao/mcp-swagger-server](https://github.com/zaizaizhao/mcp-swagger-server) ☆`77`
- Builds a .NET MCP server from OpenAPI or Discovery specs [gunpal5/QuickMCP](https://github.com/gunpal5/QuickMCP) ☆`70`
- Finds OpenAPI operations by meaning and calls them [baryhuang/mcp-server-any-openapi](https://github.com/baryhuang/mcp-server-any-openapi) ☆`79`
- Browses an OpenAPI file: paths, schemas, and search [hannesj/mcp-openapi-schema](https://github.com/hannesj/mcp-openapi-schema) ☆`51`
- Mounts OpenAPI specs as MCP servers, with access rules [mroops0111/openapi-mcp-gateway](https://github.com/mroops0111/openapi-mcp-gateway) ☆`21`
- Writes MCP servers, skills, and agent docs from OpenAPI [MonadWorks/agentify](https://github.com/MonadWorks/agentify) ☆`41`
- Exposes OpenAPI endpoints as typed MCP tools [criteo/openapi-to-mcp](https://github.com/criteo/openapi-to-mcp) ☆`35`

<a id="developer-tools--package-managers"></a>
**Package Managers**

- Searches NixOS packages, options, and Home Manager [utensils/mcp-nixos](https://github.com/utensils/mcp-nixos) ☆`909`
- Checks Maven Central versions, licenses, and transitive CVEs [arvindand/maven-tools-mcp](https://github.com/arvindand/maven-tools-mcp) ☆`38`
- Scans a build for outdated Maven artifacts and CVEs [kirich1409/maven-mcp](https://github.com/kirich1409/maven-mcp) ☆`39`
- Searches npm, Cargo, PyPI, and NuGet packages [Artmann/package-registry-mcp](https://github.com/Artmann/package-registry-mcp) ☆`39`
- Checks Maven Central for the latest dependency versions [Bigsy/maven-mcp-server](https://github.com/Bigsy/maven-mcp-server) ☆`34`
- Installs, searches, and upgrades packages with Homebrew [jeannier/homebrew-mcp](https://github.com/jeannier/homebrew-mcp) ☆`30`
- Searches npm packages with the npm search command [btwiuse/npm-search-mcp-server](https://github.com/btwiuse/npm-search-mcp-server) ☆`16`
- Lists gems in a project's Gemfile and reads their source [subelsky/bundler_mcp](https://github.com/subelsky/bundler_mcp) ☆`21`

<a id="developer-tools--robotics--automation"></a>
**Robotics & Automation**

- Ships JavaScript firmware and mods for an M5Stack robot [stack-chan/stack-chan](https://github.com/stack-chan/stack-chan) ☆`1,973`
- Controls a ROS robot over rosbridge and reads its state [robotmcp/ros-mcp-server](https://github.com/robotmcp/ros-mcp-server) ☆`1,610`
- Queries robotics, drone, and IoT logs in plain language [Extelligence-ai/bagel](https://github.com/Extelligence-ai/bagel) ☆`415`
- Drives robots and scenes in NVIDIA Isaac Sim [omni-mcp/isaac-sim-mcp](https://github.com/omni-mcp/isaac-sim-mcp) ☆`216`
- Edits and compiles Structured Text in CODESYS [johannesPettersson80/codesys-mcp-toolkit](https://github.com/johannesPettersson80/codesys-mcp-toolkit) ☆`179`
- Publishes and calls ROS 2 topics, services, and actions via rclpy [wise-vision/ros2_mcp](https://github.com/wise-vision/ros2_mcp) ☆`102`
- Controls a Unitree Go2 robot through ROS 2 [lpigeon/unitree-go2-mcp-server](https://github.com/lpigeon/unitree-go2-mcp-server) ☆`91`
- Drives motors and servos on an Arduino or ESP32 robot [vishalmysore/choturobo](https://github.com/vishalmysore/choturobo) ☆`81`
- Controls ROS robots through topics, services, and actions [Yutarop/ros-mcp](https://github.com/Yutarop/ros-mcp) ☆`38`

<a id="developer-tools--testing--qa"></a>
**Testing & QA**

- Inspects MCP servers in a browser, CLI, or TUI [modelcontextprotocol/inspector](https://github.com/modelcontextprotocol/inspector) ☆`11,562`
- Tests MCP servers across clients and runs evals [MCPJam/inspector](https://github.com/MCPJam/inspector) ☆`2,398`
- Writes adapting web and mobile tests in natural language [vostride/agent-qa](https://github.com/vostride/agent-qa) ☆`847`
- Drives end-to-end checks across ten app platforms [ai-dashboad/flutter-skill](https://github.com/ai-dashboad/flutter-skill) ☆`418`
- Mocks HTTP, gRPC, MQTT, GraphQL, and WebSocket in one binary [getmockd/mockd](https://github.com/getmockd/mockd) ☆`171`
- Scores MCP tools with a model and offers a GitHub Action [mclenhard/mcp-evals](https://github.com/mclenhard/mcp-evals) ☆`135`
- Inspects an MCP server and hot-reloads it [cameroncooke/reloaderoo](https://github.com/cameroncooke/reloaderoo) ☆`127`
- Audits a page with axe-core and checks color contrast [ronantakizawa/a11ymcp](https://github.com/ronantakizawa/a11ymcp) ☆`97`
- Runs JMeter tests and summarizes the result files [QAInsights/jmeter-mcp-server](https://github.com/QAInsights/jmeter-mcp-server) ☆`74`
- Browses an app and returns pass or fail with screenshots [debugg-ai/debugg-ai-mcp](https://github.com/debugg-ai/debugg-ai-mcp) ☆`70`
- Opens BugSnag, Swagger, Zephyr, PactFlow, and Reflect [SmartBear/smartbear-mcp](https://github.com/SmartBear/smartbear-mcp) ☆`47`
- Audits a page with axe-core and can filter by WCAG tag [priyankark/a11y-mcp](https://github.com/priyankark/a11y-mcp) ☆`53`
- Runs Bruno collections and returns the test results [hungthai1401/bruno-mcp](https://github.com/hungthai1401/bruno-mcp) ☆`44`
- Runs pytest, Jest, Cypress, Go, and Maestro tests [kao273183/mk-qa-master](https://github.com/kao273183/mk-qa-master) ☆`39`
- Inspects, tests, and scans MCP servers [muppet-dev/kit](https://github.com/muppet-dev/kit) ☆`58`
- Runs browser end-to-end tests from YAML, with an MCP server [desplega-ai/qa-use](https://github.com/desplega-ai/qa-use) ☆`30`
- Reads ReportPortal runs, cases, and plans [reportportal/reportportal-mcp-server](https://github.com/reportportal/reportportal-mcp-server) ☆`26`
- Inspects a running WPF app and records the steps as tests [faze79/WPFVisualTreeMcp](https://github.com/faze79/WPFVisualTreeMcp) ☆`27`
- Reads Currents CI runs, flakes, and failures [currents-dev/currents-mcp](https://github.com/currents-dev/currents-mcp) ☆`22`
- Gives agents real tasks through a CLI or MCP server and grades them [malmhq/malm](https://github.com/malmhq/malm) ☆`22`
- Runs code-aware browser tests with regression memory [AishwaryShrivastav/vibe-testing](https://github.com/AishwaryShrivastav/vibe-testing) ☆`19`
- Runs k6 load tests with a duration and virtual users [QAInsights/k6-mcp-server](https://github.com/QAInsights/k6-mcp-server) ☆`26`

<a id="developer-tools--utilities"></a>
**Utilities**

- Records computer work locally and finds repeated workflows [screenpipe/screenpipe](https://github.com/screenpipe/screenpipe) ☆`22,854`
- Measures rooms on a construction PDF and builds the bid [Kentucky-ai/opentakeoff](https://github.com/Kentucky-ai/opentakeoff) ☆`1,213`
- Runs code, reads logs, and queries a Phoenix database [tidewave-ai/tidewave_phoenix](https://github.com/tidewave-ai/tidewave_phoenix) ☆`873`
- Connects an agent to a running Next.js dev server [vercel/next-devtools-mcp](https://github.com/vercel/next-devtools-mcp) ☆`839`
- Lists security checks for MCP servers and clients [slowmist/MCP-Security-Checklist](https://github.com/slowmist/MCP-Security-Checklist) ☆`836`
- Runs code, reads logs, and queries a Rails database [tidewave-ai/tidewave_rails](https://github.com/tidewave-ai/tidewave_rails) ☆`477`
- Demo MCP server for plans, screenshots, and review [kleneway/awesome-cursor-mpc-server](https://github.com/kleneway/awesome-cursor-mpc-server) ☆`339`
- Reads NetBox inventory for an agent [netboxlabs/netbox-mcp-server](https://github.com/netboxlabs/netbox-mcp-server) ☆`270`
- Scans and blocks MCP traffic in desktop coding apps [MCP-Defender/MCP-Defender](https://github.com/MCP-Defender/MCP-Defender) ☆`255`
- Searches and runs ACI.dev tools, or serves one app [aipotheosis-labs/aci-mcp](https://github.com/aipotheosis-labs/aci-mcp) ☆`258`
- Compiles OpenSCAD into STL files and PNG previews [jhacksman/OpenSCAD-MCP-Server](https://github.com/jhacksman/OpenSCAD-MCP-Server) ☆`230`
- Sample agent that orders burgers [Azure-Samples/mcp-agent-langchainjs](https://github.com/Azure-Samples/mcp-agent-langchainjs) ☆`210`
- Samples of MCP servers and clients in .NET [microsoft/mcp-dotnet-samples](https://github.com/microsoft/mcp-dotnet-samples) ☆`207`
- Builds build123d models, checks them, and exports STEP or STL [pzfreo/build123d-mcp](https://github.com/pzfreo/build123d-mcp) ☆`212`
- Snippets that reproduce MCP tool poisoning [invariantlabs-ai/mcp-injection-experiments](https://github.com/invariantlabs-ai/mcp-injection-experiments) ☆`214`
- Casts local BaZi, Zi Wei, and Western natal charts [openfate-ai/openfate-mcp](https://github.com/openfate-ai/openfate-mcp) ☆`176`
- Bundles search, memory, and utility tools in one Go binary [sammcj/mcp-devtools](https://github.com/sammcj/mcp-devtools) ☆`165`
- Evaluates a numeric expression [githejie/mcp-server-calculator](https://github.com/githejie/mcp-server-calculator) ☆`161`
- Orchestrates local services from a keyboard-first terminal [kranz-org/kranz](https://github.com/kranz-org/kranz) ☆`62`
- Reads public RuFlo channels and marks them untrusted [ruvnet/federated-mcp](https://github.com/ruvnet/federated-mcp) ☆`67`
- Forwards MCP calls to a running Lisply service [gornskew/cyborg-whisperer](https://github.com/gornskew/cyborg-whisperer) ☆`54`
- Rewrites AI-sounding text into more natural prose [Text2Go/ai-humanizer-mcp-server](https://github.com/Text2Go/ai-humanizer-mcp-server) ☆`66`
- Routes Manus tasks so they spend fewer credits [rafsilva85/credit-optimizer-v5](https://github.com/rafsilva85/credit-optimizer-v5) ☆`56`
- Tells the time, holidays, and gaps between dates [andybrandt/mcp-simple-timeserver](https://github.com/andybrandt/mcp-simple-timeserver) ☆`33`
- Draws random numbers, shuffles lists, and makes tokens [zazencodes/random-number-mcp](https://github.com/zazencodes/random-number-mcp) ☆`50`
- Edits files without breaking their encoding [knewstimek/agent-tool](https://github.com/knewstimek/agent-tool) ☆`33`
- Formats dates and builds filenames from them [ZeparHyfar/mcp-datetime](https://github.com/ZeparHyfar/mcp-datetime) ☆`31`
- Turns a feature idea into a spec and then into code [feiyun0112/spec-coding-mcp](https://github.com/feiyun0112/spec-coding-mcp) ☆`49`
- Looks up family history across archives and databases [igormel81/genealogy-mcp](https://github.com/igormel81/genealogy-mcp) ☆`27`
- Checks claims, sources, and signs of manipulation [bmorphism/anti-bullshit-mcp-server](https://github.com/bmorphism/anti-bullshit-mcp-server) ☆`23`
- Edits JSON, YAML, TOML, and code by structure, with a dry run [patchloom/patchloom](https://github.com/patchloom/patchloom) ☆`23`
- Runs symbolic and numeric math and draws plots [abhiphile/fermat-mcp](https://github.com/abhiphile/fermat-mcp) ☆`22`
- Reports the current time in a named timezone [SecretiveShell/MCP-timeserver](https://github.com/SecretiveShell/MCP-timeserver) ☆`42`
- Generates QR codes in the browser [open-qr/openqr](https://github.com/open-qr/openqr) ☆`18`
- MCP server to expose Claude Code Skills to AI agents [back1ply/agent-skill-loader](https://github.com/back1ply/agent-skill-loader) ☆`16`
- Shortens tool output so agents spend fewer tokens [Braffolk/mcp-summarization-functions](https://github.com/Braffolk/mcp-summarization-functions) ☆`37`
- Works with Jira, Confluence, and GitLab [nguyenvanduocit/dev-kit](https://github.com/nguyenvanduocit/dev-kit) ☆`33`
- Parses dates and times in natural language, with timezones [TheoBrigitte/mcp-time](https://github.com/TheoBrigitte/mcp-time) ☆`25`
- Provides badges for MCP servers, clients, and developers [mcpx-dev/mcp-badges](https://github.com/mcpx-dev/mcp-badges) ☆`30`
- Calls the Stakpak API [stakpak/mcp](https://github.com/stakpak/mcp) ☆`18`
- Runs extra tools for an agent on Modal [philipp-eisen/modal-mcp-toolbox](https://github.com/philipp-eisen/modal-mcp-toolbox) ☆`25`
- Shortens the steps to install an MCP server [janwilmake/install-this-mcp](https://github.com/janwilmake/install-this-mcp) ☆`25`

<a id="developer-tools--version-control"></a>
**Version Control**

- Manages GitHub repositories, issues, and pull requests [github/github-mcp-server](https://github.com/github/github-mcp-server) ☆`35,533`
- Drives git, GitHub, and Jira from the GitKraken CLI [gitkraken/gk-cli](https://github.com/gitkraken/gk-cli) ☆`474`
- Reads a GitHub repository layout and its key files [adhikasp/mcp-git-ingest](https://github.com/adhikasp/mcp-git-ingest) ☆`315`
- Clones, commits, branches, and merges local git repos [cyanheads/git-mcp-server](https://github.com/cyanheads/git-mcp-server) ☆`249`
- Reads Bitbucket code, repos, and pull requests [aashari/mcp-server-atlassian-bitbucket](https://github.com/aashari/mcp-server-atlassian-bitbucket) ☆`163`
- Reads Bitbucket Cloud and Server repos and pull requests [MatanYemini/bitbucket-mcp](https://github.com/MatanYemini/bitbucket-mcp) ☆`169`
- Reads a GitHub repository summary, tree, and files [puravparab/Gitingest-MCP](https://github.com/puravparab/Gitingest-MCP) ☆`139`
- Reads and comments on GitLab merge requests and issues [kopfrechner/gitlab-mr-mcp](https://github.com/kopfrechner/gitlab-mr-mcp) ☆`94`
- Manages Gitee repositories, issues, and pull requests [oschina/mcp-gitee](https://github.com/oschina/mcp-gitee) ☆`67`
- Finds and runs GitLab actions, with a read-only mode [jmrplens/gitlab-mcp-server](https://github.com/jmrplens/gitlab-mcp-server) ☆`57`
- Manages Gitea and Forgejo repositories [raohwork/forgejo-mcp](https://github.com/raohwork/forgejo-mcp) ☆`74`
- Lists trending GitHub repositories and developers [hetaoBackend/mcp-github-trending](https://github.com/hetaoBackend/mcp-github-trending) ☆`62`
- Browses a public GitHub repository and reads its files [Ryan0204/github-repo-mcp](https://github.com/Ryan0204/github-repo-mcp) ☆`33`
- Reads, stages, and commits in local Git repositories [geropl/git-mcp-go](https://github.com/geropl/git-mcp-go) ☆`37`
- Reads GitHub Enterprise repos, issues, and pull requests [ddukbg/github-enterprise-mcp](https://github.com/ddukbg/github-enterprise-mcp) ☆`29`
- Manages GitHub repos with a personal access token [kurdin/github-repos-manager-mcp](https://github.com/kurdin/github-repos-manager-mcp) ☆`22`
## Embedded & IoT


<a id="embedded--iot--home-assistant"></a>
**Home Assistant**

- Manages a Home Assistant instance from an agent [homeassistant-ai/ha-mcp](https://github.com/homeassistant-ai/ha-mcp) ☆`8,562`
- Controls and monitors a Home Assistant instance [tevonsb/homeassistant-mcp](https://github.com/tevonsb/homeassistant-mcp) ☆`572`
- Controls and queries Home Assistant devices [voska/hass-mcp](https://github.com/voska/hass-mcp) ☆`352`
- Controls Home Assistant devices [jango-blockchained/advanced-homeassistant-mcp](https://github.com/jango-blockchained/advanced-homeassistant-mcp) ☆`58`
- Controls and monitors Home Assistant devices [hekmon8/Homeassistant-server-mcp](https://github.com/hekmon8/Homeassistant-server-mcp) ☆`48`
- Finds and controls Home Assistant lights and devices [hpohlmann/home-assistant-mcp](https://github.com/hpohlmann/home-assistant-mcp) ☆`24`

<a id="embedded--iot--industrial"></a>
**Industrial**

- Queries ThingsBoard devices, entities, and telemetry [thingsboard/thingsboard-mcp](https://github.com/thingsboard/thingsboard-mcp) ☆`99`
- Reads and writes OPC UA nodes on industrial systems [kukapay/opcua-mcp](https://github.com/kukapay/opcua-mcp) ☆`31`
- Reads and writes Modbus registers and coils [kukapay/modbus-mcp](https://github.com/kukapay/modbus-mcp) ☆`25`

<a id="embedded--iot--mcu"></a>
**MCU**

- Runs a voice chatbot on ESP32 and controls devices over MCP [78/xiaozhi-esp32](https://github.com/78/xiaozhi-esp32) ☆`35,041`
- Runs ESP-IDF install, build, flash, and tests [horw/esp-mcp](https://github.com/horw/esp-mcp) ☆`164`

<a id="embedded--iot--mqtt--mesh"></a>
**MQTT & Mesh**

- Bridges MCP to MQTT so an agent can control devices [mcp2everything/mcp2mqtt](https://github.com/mcp2everything/mcp2mqtt) ☆`374`
- Checks Zigbee2MQTT mesh health, pairing, and OTA [alexpfau/zigbee2mqtt-mcp](https://github.com/alexpfau/zigbee2mqtt-mcp) ☆`39`

<a id="embedded--iot--smart-home"></a>
**Smart Home**

- Controls Philips Hue lights and sends Morse code [ykhli/mcp-light-control](https://github.com/ykhli/mcp-light-control) ☆`22`

<a id="embedded--iot--iot"></a>
**IoT**

- Manages MikroTik RouterOS devices from an agent [wiresage/mikrotik-mcp](https://github.com/wiresage/mikrotik-mcp) ☆`392`
- Lists, opens, and runs Siri Shortcuts on macOS [dvcrn/mcp-server-siri-shortcuts](https://github.com/dvcrn/mcp-server-siri-shortcuts) ☆`200`
- Reads TeslaMate drives, charging, and battery data [cobanov/teslamate-mcp](https://github.com/cobanov/teslamate-mcp) ☆`147`
- Controls embedded devices through the Golioth API [golioth/tinymcp](https://github.com/golioth/tinymcp) ☆`158`
- Operates MikroTik RouterOS routers and SwOS switches [AliKarami/MikroMCP](https://github.com/AliKarami/MikroMCP) ☆`121`
- Talks to serial devices through timed JSON macros [Adancurusul/serial-mcp-server](https://github.com/Adancurusul/serial-mcp-server) ☆`99`
- Controls Xiaomi Mijia devices over MCP and HomeKit [handsomejustin/mijia-control](https://github.com/handsomejustin/mijia-control) ☆`86`
- Controls LG, Samsung, Roku, and Android TVs [Hybirdss/smartest-tv](https://github.com/Hybirdss/smartest-tv) ☆`66`
- Drives a C64 in VICE or on Ultimate hardware [chrisgleissner/c64bridge](https://github.com/chrisgleissner/c64bridge) ☆`54`
- Reads and controls devices on the ThingsPanel platform [ThingsPanel/thingspanel-mcp](https://github.com/ThingsPanel/thingspanel-mcp) ☆`48`
- Connects an agent to Aqara homes and devices [aqara/aqara-mcp-server](https://github.com/aqara/aqara-mcp-server) ☆`56`
- Controls a FRITZ!Box router from an agent [kambriso/fritzbox-mcp-server](https://github.com/kambriso/fritzbox-mcp-server) ☆`32`
- Builds, flashes, and talks to STM32 boards [shieldyguy/stm32-mcp](https://github.com/shieldyguy/stm32-mcp) ☆`27`
- Designs and checks a KNX project without the live bus [NickoScope/nickol-knx-mcp](https://github.com/NickoScope/nickol-knx-mcp) ☆`39`
- Queries Redfish servers, systems, and network interfaces [nokia-steward/mcp-redfish](https://github.com/nokia-steward/mcp-redfish) ☆`20`
- Reads and controls LG ThinQ devices [thinq-connect/thinqconnect-mcp](https://github.com/thinq-connect/thinqconnect-mcp) ☆`41`
- Scans nearby Bluetooth devices and reads their details [Hypijump31/bluetooth-mcp-server](https://github.com/Hypijump31/bluetooth-mcp-server) ☆`25`
- Controls an Android TV over local ADB [MiddlePoint-Solutions/mcp-on-android-tv](https://github.com/MiddlePoint-Solutions/mcp-on-android-tv) ☆`24`
- Controls ESP RainMaker devices through the official CLI [espressif/esp-rainmaker-mcp](https://github.com/espressif/esp-rainmaker-mcp) ☆`19`
## File Systems & Storage


<a id="file-systems--storage--local-files"></a>
**Local Files**

- Reads and writes files on the local filesystem [mark3labs/mcp-filesystem-server](https://github.com/mark3labs/mcp-filesystem-server) ☆`698`
- Fast file search across Windows, macOS, Linux [mamertofabian/mcp-everything-search](https://github.com/mamertofabian/mcp-everything-search) ☆`373`
- Reads and edits project files from one binary [context-hub/generator](https://github.com/context-hub/generator) ☆`346`
- Lists a directory tree and searches it for an agent [8b-is/smart-tree](https://github.com/8b-is/smart-tree) ☆`278`
- Reads and writes files through an async Rust server [rust-mcp-stack/rust-mcp-filesystem](https://github.com/rust-mcp-stack/rust-mcp-filesystem) ☆`194`
- Edits text files by line and checks for conflicts [tumf/mcp-text-editor](https://github.com/tumf/mcp-text-editor) ☆`202`
- Edits project files and works with git and GitHub [MarcusJellinghaus/mcp-workspace](https://github.com/MarcusJellinghaus/mcp-workspace) ☆`49`
- Reads and edits local files, including large ones [efforthye/fast-filesystem-mcp](https://github.com/efforthye/fast-filesystem-mcp) ☆`66`
- Manages files over FTP, FTPS, and SFTP [alxspiker/mcp-server-ftp](https://github.com/alxspiker/mcp-server-ftp) ☆`40`
- Searches, reads, and edits files in chosen directories [j0hanz/filesystem-mcp](https://github.com/j0hanz/filesystem-mcp) ☆`36`
- Searches, reads, and edits files and directory trees [cyanheads/filesystem-mcp-server](https://github.com/cyanheads/filesystem-mcp-server) ☆`56`
- Reads and writes text files in their original encoding [dimitar-grigorov/mcp-file-tools](https://github.com/dimitar-grigorov/mcp-file-tools) ☆`32`
- Chunks, searches, and streams large files [willianpinho/large-file-mcp](https://github.com/willianpinho/large-file-mcp) ☆`19`
- Connects an agent to NetApp docs, storage, and telemetry [NetApp/mcp](https://github.com/NetApp/mcp) ☆`19`
- Merges several files into one [exoticknight/mcp-file-merger](https://github.com/exoticknight/mcp-file-merger) ☆`28`
- Lists and reads files through Apache OpenDAL [Xuanwo/mcp-server-opendal](https://github.com/Xuanwo/mcp-server-opendal) ☆`35`
- Lists, reads, and writes files from a Rust server [TexasFortress-AI/rs_filesystem](https://github.com/TexasFortress-AI/rs_filesystem) ☆`22`
- Compresses and decompresses ZIP files [7gugu/zip-mcp](https://github.com/7gugu/zip-mcp) ☆`17`

<a id="file-systems--storage--cloud-storage"></a>
**Cloud Storage**

- Manages files and downloads on a Synology NAS [atom2ueki/mcp-server-synology](https://github.com/atom2ueki/mcp-server-synology) ☆`282`
- Manages TrueNAS users, storage, and file shares [vespo92/TrueNasCoreMCP](https://github.com/vespo92/TrueNasCoreMCP) ☆`35`
- Lists, uploads, downloads, and searches Dropbox files [amgadabdelhafez/dbx-mcp-server](https://github.com/amgadabdelhafez/dbx-mcp-server) ☆`30`
## Finance


<a id="finance--accounting--budgeting"></a>
**Accounting & Budgeting**

- Serves tax figures for many countries, cited to law [openaccountants/openaccountants](https://github.com/openaccountants/openaccountants) ☆`575`
- Reads and updates QuickBooks Online [intuit/quickbooks-online-mcp-server](https://github.com/intuit/quickbooks-online-mcp-server) ☆`482`
- Manages Xero contacts, accounts, and invoices [XeroAPI/xero-mcp-server](https://github.com/XeroAPI/xero-mcp-server) ☆`404`
- Reads Actual Budget accounts and transactions [s-stefanov/actual-mcp](https://github.com/s-stefanov/actual-mcp) ☆`312`
- Reads a YNAB plan, and edits it when write mode is on [calebl/ynab-mcp-server](https://github.com/calebl/ynab-mcp-server) ☆`177`
- Reads Lunch Money accounts, transactions, and budgets [akutishevsky/lunchmoney-mcp](https://github.com/akutishevsky/lunchmoney-mcp) ☆`120`
- Reads and writes a local GnuCash book [ninetails-io/gnucash-mcp](https://github.com/ninetails-io/gnucash-mcp) ☆`97`
- Queries and edits local Copilot Money data [ignaciohermosillacornejo/copilot-money-mcp](https://github.com/ignaciohermosillacornejo/copilot-money-mcp) ☆`94`
- Creates Norman invoices and prepares tax returns [norman-finance/norman-mcp-server](https://github.com/norman-finance/norman-mcp-server) ☆`67`
- Queries a local hledger journal, with a read-only mode [iiAtlas/hledger-mcp](https://github.com/iiAtlas/hledger-mcp) ☆`65`
- Queries and updates personal finances in Finlynq [finlynq/finlynq](https://github.com/finlynq/finlynq) ☆`47`
- Calls the Mifos X API from an agent [openMF/mcp-mifosx](https://github.com/openMF/mcp-mifosx) ☆`34`
- Reads a local TallyPrime company and prepares vouchers [ComplyEaze/bridge](https://github.com/ComplyEaze/bridge) ☆`39`
- Manages Moneybird contacts, invoices, and payments [vanderheijden86/moneybird-mcp-server](https://github.com/vanderheijden86/moneybird-mcp-server) ☆`30`
- Queries a Beancount ledger with BQL [vanto/beanquery-mcp](https://github.com/vanto/beanquery-mcp) ☆`53`
- Queries a Ledger CLI journal [minhyeoky/mcp-server-ledger](https://github.com/minhyeoky/mcp-server-ledger) ☆`51`
- Queries and updates an Actual Budget book [henfrydls/actual-budget-mcp](https://github.com/henfrydls/actual-budget-mcp) ☆`26`
- Connects an agent to a Xero company [john-zhang-dev/xero-mcp](https://github.com/john-zhang-dev/xero-mcp) ☆`22`

<a id="finance--crypto--blockchain"></a>
**Crypto & Blockchain**

- Calls many Ethereum-compatible networks from an agent [mcpdotdirect/evm-mcp-server](https://github.com/mcpdotdirect/evm-mcp-server) ☆`380`
- Researches crypto tokens from CoinGecko and DeFiLlama [aaronjmars/web3-research-mcp](https://github.com/aaronjmars/web3-research-mcp) ☆`174`
- Swaps tokens and manages wallets in Armor Crypto [armorwallet/armor-crypto-mcp](https://github.com/armorwallet/armor-crypto-mcp) ☆`178`
- Runs Solana transactions and reads account data [sendaifun/solana-mcp](https://github.com/sendaifun/solana-mcp) ☆`168`
- Runs RustChain wallets, bounties, video, and agent messages [Scottcjn/rustchain-mcp](https://github.com/Scottcjn/rustchain-mcp) ☆`120`
- Reads DEX pools, tokens, and trading activity [coinpaprika/dexpaprika-mcp](https://github.com/coinpaprika/dexpaprika-mcp) ☆`122`
- Computes crypto indicators and trading signals [kukapay/crypto-indicators-mcp](https://github.com/kukapay/crypto-indicators-mcp) ☆`132`
- Sends BNB, moves BEP-20 tokens, and calls contracts [TermiX-official/bsc-mcp](https://github.com/TermiX-official/bsc-mcp) ☆`106`
- Reads a Binance account and places trades [TermiX-official/binance-mcp](https://github.com/TermiX-official/binance-mcp) ☆`96`
- Calls the hosted Alchemy blockchain API [alchemyplatform/alchemy-mcp-server](https://github.com/alchemyplatform/alchemy-mcp-server) ☆`88`
- Reads crypto prices and assets from CoinCap [QuantGeekDev/coincap-mcp](https://github.com/QuantGeekDev/coincap-mcp) ☆`93`
- Reads balances and sends transfers on several chains [amygdala-labs/web3-mcp](https://github.com/amygdala-labs/web3-mcp) ☆`93`
- Pays through a Lightning wallet over Nostr [getAlby/mcp](https://github.com/getAlby/mcp) ☆`67`
- Queries BNB Chain, BSC, opBNB, and Greenfield [bnb-chain/bnbchain-mcp](https://github.com/bnb-chain/bnbchain-mcp) ☆`61`
- Reads crypto prices and market summaries from exchanges [Nayshins/mcp-server-ccxt](https://github.com/Nayshins/mcp-server-ccxt) ☆`84`
- Generates Bitcoin keys and reads chain data [AbdelStark/bitcoin-mcp](https://github.com/AbdelStark/bitcoin-mcp) ☆`77`
- Reads the latest cryptocurrency headlines [kukapay/cryptopanic-mcp-server](https://github.com/kukapay/cryptopanic-mcp-server) ☆`75`
- Calls Heurist Mesh crypto analytics agents [heurist-network/heurist-mesh-mcp-server](https://github.com/heurist-network/heurist-mesh-mcp-server) ☆`67`
- Reads Algorand and signs with a local wallet [GoPlausible/algorand-mcp](https://github.com/GoPlausible/algorand-mcp) ☆`44`
- Lets agents lend, borrow, and add liquidity across chains [edwin-finance/edwin](https://github.com/edwin-finance/edwin) ☆`66`
- Reads crypto prices and history from CoinCap [truss44/mcp-crypto-price](https://github.com/truss44/mcp-crypto-price) ☆`42`
- Reads DeFi protocol and chain totals from DefiLlama [demcp/demcp-defillama-mcp](https://github.com/demcp/demcp-defillama-mcp) ☆`63`
- Tracks large cryptocurrency transfers [kukapay/whale-tracker-mcp](https://github.com/kukapay/whale-tracker-mcp) ☆`59`
- Swaps and transfers tokens across chains with deBridge [debridge-finance/debridge-mcp](https://github.com/debridge-finance/debridge-mcp) ☆`31`
- Reads the crypto Fear and Greed index [kukapay/crypto-feargreed-mcp](https://github.com/kukapay/crypto-feargreed-mcp) ☆`53`
- Reads CoinPaprika prices, tickers, and exchanges [coinpaprika/coinpaprika-mcp](https://github.com/coinpaprika/coinpaprika-mcp) ☆`30`
- Reads CoinMarketCap trends, metrics, and candles [shinzo-labs/coinmarketcap-mcp](https://github.com/shinzo-labs/coinmarketcap-mcp) ☆`51`
- Reads crypto sentiment from social and news data [kukapay/crypto-sentiment-mcp](https://github.com/kukapay/crypto-sentiment-mcp) ☆`48`
- Reads selected CoinMarketCap endpoints [anjor/coinmarket-mcp-server](https://github.com/anjor/coinmarket-mcp-server) ☆`49`
- Runs a labor market where work is paid in USDC [t2000-afi/t2000](https://github.com/t2000-afi/t2000) ☆`25`
- Reads blockchain data from the Codex API [Codex-Data/codex-mcp](https://github.com/Codex-Data/codex-mcp) ☆`25`
- Reads Solana tokens, accounts, and transactions [wowinter13/solscan-mcp](https://github.com/wowinter13/solscan-mcp) ☆`48`
- Writes Arbitrum Stylus contracts and Orbit chain code [Quantum3-Labs/ARBuilder](https://github.com/Quantum3-Labs/ARBuilder) ☆`24`
- Reads multi-chain data from the Nodit API [noditlabs/nodit-mcp-server](https://github.com/noditlabs/nodit-mcp-server) ☆`23`
- Reads markets, wallets, DeFi, and NFT data from Hive [hive-intel/hive-sdk](https://github.com/hive-intel/hive-sdk) ☆`21`
- Reads Hyperliquid prices, candles, and the order book [mektigboy/server-hyperliquid](https://github.com/mektigboy/server-hyperliquid) ☆`44`
- Reads CoinStats prices, wallets, and portfolios [CoinStatsHQ/coinstats-mcp](https://github.com/CoinStatsHQ/coinstats-mcp) ☆`18`
- Quotes and swaps tokens on Uniswap [kukapay/uniswap-trader-mcp](https://github.com/kukapay/uniswap-trader-mcp) ☆`40`
- Runs saved Dune queries and returns the rows [kukapay/dune-analytics-mcp](https://github.com/kukapay/dune-analytics-mcp) ☆`40`
- Reads TON balances and transactions from a liteserver [tonnode/mcp](https://github.com/tonnode/mcp) ☆`17`
- Reads CoinMarketCap listings and quotes [longmans/coin_api_mcp](https://github.com/longmans/coin_api_mcp) ☆`38`
- Lists Kukapay crypto and Web3 servers [kukapay/kukapay-mcp-servers](https://github.com/kukapay/kukapay-mcp-servers) ☆`32`
- Serves Klever contract patterns and examples [klever-io/mcp-klever-vm](https://github.com/klever-io/mcp-klever-vm) ☆`31`
- Calls the NEAR blockchain from an agent [nearai/near-mcp](https://github.com/nearai/near-mcp) ☆`32`
- Reads ETH balances, transactions, and transfers [crazyrabbitLTC/mcp-etherscan-server](https://github.com/crazyrabbitLTC/mcp-etherscan-server) ☆`30`
- Reads Bitcoin SV data and sends payments [opldotdev/bsv-mcp](https://github.com/opldotdev/bsv-mcp) ☆`22`
- Reads Hyperliquid positions, orders, and trades [kukapay/hyperliquid-info-mcp](https://github.com/kukapay/hyperliquid-info-mcp) ☆`30`
- Checks a Solana token for rug-pull risks [kukapay/rug-check-mcp](https://github.com/kukapay/rug-check-mcp) ☆`29`
- Swaps Solana tokens through Jupiter [kukapay/jupiter-mcp](https://github.com/kukapay/jupiter-mcp) ☆`29`
- Reads TON trades, trends, and account activity [devonmojito/ton-blockchain-mcp](https://github.com/devonmojito/ton-blockchain-mcp) ☆`27`
- Reads a token price in USDT from Bitget [pwh-pwh/coin-mcp-server](https://github.com/pwh-pwh/coin-mcp-server) ☆`26`
- Reads DEX pairs, tokens, and markets from DexScreener [openSVM/dexscreener-mcp-server](https://github.com/openSVM/dexscreener-mcp-server) ☆`25`
- Calls Solana RPC methods for accounts and balances [aldrin-labs/solana-mcp-server](https://github.com/aldrin-labs/solana-mcp-server) ☆`25`
- Deploys ERC-20 tokens and reads their metadata [kukapay/token-minter-mcp](https://github.com/kukapay/token-minter-mcp) ☆`22`
- Scores blockchain addresses and domains for risk [ahnlabio/bicscan-mcp](https://github.com/ahnlabio/bicscan-mcp) ☆`16`
- Reads crypto prices from CoinGecko [saintdoresh/Crypto-Trader-MCP-ClaudeDesktop](https://github.com/saintdoresh/Crypto-Trader-MCP-ClaudeDesktop) ☆`21`
- Sends USDC on Base through a Coinbase wallet [magnetai/mcp-free-usdc-transfer](https://github.com/magnetai/mcp-free-usdc-transfer) ☆`21`
- Reads on-chain token prices from Dexscreener [janswist/mcp-dexscreener](https://github.com/janswist/mcp-dexscreener) ☆`19`
- Calls the Etherscan API [xiaok/etherscan-mcp](https://github.com/xiaok/etherscan-mcp) ☆`18`
- Reads cryptocurrency headlines from RSS feeds [kukapay/crypto-rss-mcp](https://github.com/kukapay/crypto-rss-mcp) ☆`17`
- Creates Stellar accounts and calls Soroban contracts [syronlabs/stellar-mcp](https://github.com/syronlabs/stellar-mcp) ☆`18`
- Lists DeFi yield pools from DefiLlama [kukapay/defi-yields-mcp](https://github.com/kukapay/defi-yields-mcp) ☆`16`
- Measures order-book depth and imbalance across exchanges [kukapay/crypto-orderbook-mcp](https://github.com/kukapay/crypto-orderbook-mcp) ☆`16`

<a id="finance--payments--banking"></a>
**Payments & Banking**

- Stripe plugins and skills for agents [stripe/ai](https://github.com/stripe/ai) ☆`2,164`
- Handles Antom payments and refunds [ant-intl/global-antom-mcp](https://github.com/ant-intl/global-antom-mcp) ☆`330`
- Official Razorpay server for payment operations [razorpay/razorpay-mcp-server](https://github.com/razorpay/razorpay-mcp-server) ☆`234`
- Creates PayPal invoices, orders, and subscriptions [paypal/agent-toolkit](https://github.com/paypal/agent-toolkit) ☆`206`
- Payment links and checkout for AI agents [yolfinance/yolfi-agent](https://github.com/yolfinance/yolfi-agent) ☆`169`
- Calls the Square API from a hosted or local server [square/square-mcp-server](https://github.com/square/square-mcp-server) ☆`113`
- Uses T-Bank accounts, transfers, tickets, and travel [icyberdeveloper/tbank-mcp](https://github.com/icyberdeveloper/tbank-mcp) ☆`68`
- Gives an agent a wallet, email, and paid tools [atxp-dev/atxp](https://github.com/atxp-dev/atxp) ☆`49`
- Answers PortOne integration questions from the official docs [portone-io/mcp-server](https://github.com/portone-io/mcp-server) ☆`30`
- Handles Stripe payments, customers, and refunds [atharvagupta2003/mcp-stripe](https://github.com/atharvagupta2003/mcp-stripe) ☆`43`
- Lets an agent pay for a purchase through Fewsats [Fewsats/fewsats-mcp](https://github.com/Fewsats/fewsats-mcp) ☆`21`

<a id="finance--stock-data--analytics"></a>
**Stock Data & Analytics**

- Compares saved backtests and their cost assumptions [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) ☆`14,658`
- Reads income statements, prices, and market news [financial-datasets/mcp-server](https://github.com/financial-datasets/mcp-server) ☆`2,344`
- Reads A-share, Hong Kong, and US market data [chengzuopeng/stock-sdk](https://github.com/chengzuopeng/stock-sdk) ☆`2,067`
- Stores a local China A-share data lake for research [rootSunc/CNEquity](https://github.com/rootSunc/CNEquity) ☆`1,232`
- Reads stocks, funds, bonds, and crypto from Tushare [guangxiangdebizi/FinanceMCP](https://github.com/guangxiangdebizi/FinanceMCP) ☆`886`
- Screens stocks in seven markets and checks red flags [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) ☆`831`
- Reads BIST and US stocks, funds, crypto, and FX [saidsurucu/borsa-mcp](https://github.com/saidsurucu/borsa-mcp) ☆`744`
- Designs, backtests, and submits factors to WorldQuant BRAIN [Miasyster/QuantGPT](https://github.com/Miasyster/QuantGPT) ☆`542`
- Reads China A-share quotes, basics, and financials [elsejj/mcp-cn-a-stock](https://github.com/elsejj/mcp-cn-a-stock) ☆`464`
- Calls the Massive.com market-data API [massive-com/mcp_massive](https://github.com/massive-com/mcp_massive) ☆`405`
- Reads SEC filings, statements, and insider trades [stefanoamorelli/sec-edgar-mcp](https://github.com/stefanoamorelli/sec-edgar-mcp) ☆`398`
- Reads Yahoo Finance quotes, fundamentals, and history [Alex2Yang97/yahoo-finance-mcp](https://github.com/Alex2Yang97/yahoo-finance-mcp) ☆`378`
- Reads stock and crypto quotes, history, and A-share flows [aahl/mcp-aktools](https://github.com/aahl/mcp-aktools) ☆`391`
- Researches stocks for a long-term investor [ferdousbhai/investor-agent](https://github.com/ferdousbhai/investor-agent) ☆`351`
- Charts A-share candles and forecasts a stock [QuantMLResearch/AI-Kline](https://github.com/QuantMLResearch/AI-Kline) ☆`344`
- Reads SEC filings, 13F holdings, and daily prices [daniel3303/Equibles](https://github.com/daniel3303/Equibles) ☆`260`
- Reads Chinese stock data through akshare-one [zwldarren/akshare-one-mcp](https://github.com/zwldarren/akshare-one-mcp) ☆`249`
- Reads stock prices, scores, and technical reports [wbsu2003/stock-scanner-mcp](https://github.com/wbsu2003/stock-scanner-mcp) ☆`244`
- Reads Yahoo Finance financials, targets, and news [narumiruna/yfinance-mcp](https://github.com/narumiruna/yfinance-mcp) ☆`214`
- Reads Korean prices and filings from DART and KRX [jjlabsio/korea-stock-mcp](https://github.com/jjlabsio/korea-stock-mcp) ☆`204`
- Reads NSE and BSE prices and filings [Tapetide-hq/nse-bse-indian-stock-market-data-mcp](https://github.com/Tapetide-hq/nse-bse-indian-stock-market-data-mcp) ☆`163`
- Reads Financial Modeling Prep market data [imbenrabi/Financial-Modeling-Prep-MCP-Server](https://github.com/imbenrabi/Financial-Modeling-Prep-MCP-Server) ☆`150`
- Answers questions on filings, earnings, and markets [OctagonAI/octagon-mcp-server](https://github.com/OctagonAI/octagon-mcp-server) ☆`150`
- Reads economic series from FRED [stefanoamorelli/fred-mcp-server](https://github.com/stefanoamorelli/fred-mcp-server) ☆`136`
- Reads Chinese stock basics, candles, and industries [HuggingAGI/mcp-baostock-server](https://github.com/HuggingAGI/mcp-baostock-server) ☆`118`
- Reads Unusual Whales options flow [unusual-whales/unusual-whales-official-mcp](https://github.com/unusual-whales/unusual-whales-official-mcp) ☆`97`
- Streams market prices, fundamentals, and indicators [twelvedata/mcp](https://github.com/twelvedata/mcp) ☆`93`
- Draws charts for crypto, stocks, and forex [Kernel-Hunter/kandle](https://github.com/Kernel-Hunter/kandle) ☆`84`
- Reads Alpha Vantage quotes, profiles, and crypto rates [berlinbra/alpha-vantage-mcp](https://github.com/berlinbra/alpha-vantage-mcp) ☆`104`
- Screens stocks and reads filings, sentiment, and news [netanelavr/trading-mcp](https://github.com/netanelavr/trading-mcp) ☆`76`
- Tracks A-share news heat for stocks and sectors [dustinliang666-blip/lava-mcp](https://github.com/dustinliang666-blip/lava-mcp) ☆`79`
- Serves LLMQuant finance datasets to an agent [LLMQuant/data-mcp](https://github.com/LLMQuant/data-mcp) ☆`91`
- Serves Alpha Vantage market data from the hosted endpoint [calvernaz/alphavantage](https://github.com/calvernaz/alphavantage) ☆`74`
- Reads datasets from Nasdaq Data Link [stefanoamorelli/nasdaq-data-link-mcp](https://github.com/stefanoamorelli/nasdaq-data-link-mcp) ☆`69`
- Reads KOSPI and KOSDAQ prices from KRX [dragon1086/kospi-kosdaq-stock-server](https://github.com/dragon1086/kospi-kosdaq-stock-server) ☆`75`
- Screens Yahoo Finance stocks with saved watchlists [twolven/mcp-stockscreen](https://github.com/twolven/mcp-stockscreen) ☆`49`
- Reads live Yahoo Finance prices and keeps a watchlist [Adity-star/mcp-yfinance-server](https://github.com/Adity-star/mcp-yfinance-server) ☆`54`
- Reads Yahoo Finance quotes, news, and search results [AgentX-ai/yahoo-finance-server](https://github.com/AgentX-ai/yahoo-finance-server) ☆`55`
- Reads financial data from Tushare, Wind, and DataYes [zlinzzzz/finData-mcp-server](https://github.com/zlinzzzz/finData-mcp-server) ☆`57`
- Reads WallStreetBets posts and their comments [ferdousbhai/wsb-analyst-mcp](https://github.com/ferdousbhai/wsb-analyst-mcp) ☆`32`
- Reads Yahoo Finance quotes, history, and options [danishashko/yahoo-finance-mcp](https://github.com/danishashko/yahoo-finance-mcp) ☆`29`
- Analyzes option strategies from Yahoo Finance [twolven/mcp-optionsflow](https://github.com/twolven/mcp-optionsflow) ☆`41`
- Reads Korean filings and quotes, without a buy call [Mrbaeksang/korea-stock-analyzer-mcp](https://github.com/Mrbaeksang/korea-stock-analyzer-mcp) ☆`26`
- Finds past stock charts that resemble the current one [grahammccain/chart-library-mcp](https://github.com/grahammccain/chart-library-mcp) ☆`26`
- Check Russian companies: registry, bankruptcy, and tax debt [atomno-mcp/mcp-fns-check](https://github.com/atomno-mcp/mcp-fns-check) ☆`17`
- Reads Yahoo prices, history, and insiders [saintdoresh/YFinance-Trader-MCP-ClaudeDesktop](https://github.com/saintdoresh/YFinance-Trader-MCP-ClaudeDesktop) ☆`39`
- Reads Yahoo Finance prices, statements, and options [twolven/mcp-stockflow](https://github.com/twolven/mcp-stockflow) ☆`27`
- Runs venture-capital agents on private-market data [OctagonAI/octagon-vc-agents](https://github.com/OctagonAI/octagon-vc-agents) ☆`34`
- Reads A-share quotes, fund flow, and candles [27dream/mcp-eastmoney](https://github.com/27dream/mcp-eastmoney) ☆`21`

<a id="finance--trading--exchanges"></a>
**Trading & Exchanges**

- Runs a trading agent for research, backtests, and orders [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) ☆`43,542`
- Screens and backtests stocks, crypto, FX, and metals [atilaahmettaner/tradingmcp](https://github.com/atilaahmettaner/tradingmcp) ☆`5,428`
- Samples the Korea Investment Securities API [koreainvestment/open-trading-api](https://github.com/koreainvestment/open-trading-api) ☆`1,709`
- Records trading fills and surfaces losing trades [mnemox-ai/tradememory-protocol](https://github.com/mnemox-ai/tradememory-protocol) ☆`1,484`
- Trades stocks, ETFs, crypto, and options on Alpaca [alpacahq/alpaca-mcp-server](https://github.com/alpacahq/alpaca-mcp-server) ☆`1,226`
- Trades crypto, stocks, forex, and futures on Kraken [krakenfx/kraken-cli](https://github.com/krakenfx/kraken-cli) ☆`1,184`
- Backtests strategies for stocks, crypto, and forex [whchien/ai-trader](https://github.com/whchien/ai-trader) ☆`1,152`
- Lets an agent trade through the MetaTrader platform [ariadng/metatrader-mcp-server](https://github.com/ariadng/metatrader-mcp-server) ☆`896`
- Runs agents that find surging stocks and place trades [dragon1086/prism-insight](https://github.com/dragon1086/prism-insight) ☆`821`
- Runs a Wyckoff screen for A-shares, HK, and US [YoungCan-Wang/WyckoffTradingAgent](https://github.com/YoungCan-Wang/WyckoffTradingAgent) ☆`804`
- Reads Yahoo Finance data and runs local backtests [wshobson/maverick-mcp](https://github.com/wshobson/maverick-mcp) ☆`746`
- Trades spot, futures, options, and grids on OKX [okx/agent-trade-kit](https://github.com/okx/agent-trade-kit) ☆`546`
- Serves Longbridge quotes, orders, and positions [longbridge/openapi](https://github.com/longbridge/openapi) ☆`485`
- Analyzes option trades and can use Interactive Brokers [staskh/trading_skills](https://github.com/staskh/trading_skills) ☆`438`
- Backtests Taiwan and US stocks on FinLab market data [koreal6803/finlab-ai](https://github.com/koreal6803/finlab-ai) ☆`430`
- Official Zerodha Kite server for data, holdings, and orders [zerodha/kite-mcp-server](https://github.com/zerodha/kite-mcp-server) ☆`346`
- Runs several agents for stock analysis and risk [guangxiangdebizi/TradingAgents-MCPmode](https://github.com/guangxiangdebizi/TradingAgents-MCPmode) ☆`344`
- Reads MetaTrader 5 data and places trades [Qoyyuum/mcp-metatrader5-server](https://github.com/Qoyyuum/mcp-metatrader5-server) ☆`256`
- Unofficial; reads an IB account and places trades [code-rabi/interactive-brokers-mcp](https://github.com/code-rabi/interactive-brokers-mcp) ☆`229`
- QMT research skills for agents [dfkai/xtquantai](https://github.com/dfkai/xtquantai) ☆`176`
- Controls a Freqtrade crypto bot over its API [kukapay/freqtrade-mcp](https://github.com/kukapay/freqtrade-mcp) ☆`153`
- Writes, backtests, and deploys QuantConnect algorithms [taylorwilsdon/quantconnect-mcp](https://github.com/taylorwilsdon/quantconnect-mcp) ☆`128`
- Reads crypto markets and places orders through CCXT [doggybee/mcp-server-ccxt](https://github.com/doggybee/mcp-server-ccxt) ☆`145`
- Reads data and places orders through the IB Web API [rcontesti/IB_MCP](https://github.com/rcontesti/IB_MCP) ☆`141`
- Official hosted QuantConnect server for research and trading [QuantConnect/mcp-server](https://github.com/QuantConnect/mcp-server) ☆`94`
- Reads a tastytrade account and places orders [ferdousbhai/tasty-agent](https://github.com/ferdousbhai/tasty-agent) ☆`89`
- Trades on crypto exchanges through the CCXT library [lazy-dinosaur/ccxt-mcp](https://github.com/lazy-dinosaur/ccxt-mcp) ☆`95`
- Reviews brokerage accounts and drafts an order for approval [trade-it-inc/trade-it-mcp](https://github.com/trade-it-inc/trade-it-mcp) ☆`62`
- Trades perpetual futures on several decentralized exchanges [hypurrquant/perp-cli](https://github.com/hypurrquant/perp-cli) ☆`47`
- Trades Binance spot and reads the account [ethancod1ng/binance-mcp-server](https://github.com/ethancod1ng/binance-mcp-server) ☆`34`
- Trades a Robinhood account and reads the portfolio [trayders/trayd-mcp](https://github.com/trayders/trayd-mcp) ☆`42`
- Official Longbridge server for quotes, options, and orders [longbridge/longbridge-mcp](https://github.com/longbridge/longbridge-mcp) ☆`19`
- Places stock and crypto orders on Alpaca [laukikk/alpaca-mcp](https://github.com/laukikk/alpaca-mcp) ☆`35`
- Trades stocks and reads positions on Alpaca [tedlikeskix/alpaca-mcp-server](https://github.com/tedlikeskix/alpaca-mcp-server) ☆`28`
- Official Paper server for quotes and simulated orders [paperinvest/mcp-server](https://github.com/paperinvest/mcp-server) ☆`24`
- Reads Upbit markets and places or cancels orders [solangii/upbit-mcp-server](https://github.com/solangii/upbit-mcp-server) ☆`17`

<a id="finance--prediction-markets"></a>
**Prediction Markets**

- Reads and trades Polymarket prediction markets [caiovicentino/polymarket-mcp-server](https://github.com/caiovicentino/polymarket-mcp-server) ☆`786`
- Paper-trades Polymarket against live order books [agent-next/polymarket-paper-trader](https://github.com/agent-next/polymarket-paper-trader) ☆`509`
- Reads Polymarket prices, details, and history [berlinbra/polymarket-mcp](https://github.com/berlinbra/polymarket-mcp) ☆`143`
- Reads odds from Polymarket, PredictIt, and Kalshi [JamesANZ/prediction-market-mcp](https://github.com/JamesANZ/prediction-market-mcp) ☆`40`
- Reads Polymarket prices and searches markets [ozgureyilmaz/polymarket-mcp](https://github.com/ozgureyilmaz/polymarket-mcp) ☆`49`
- Reads Kalshi markets and places trades [9crusher/mcp-server-kalshi](https://github.com/9crusher/mcp-server-kalshi) ☆`34`
- Discovers, trades, and backtests Polymarket markets [demwick/polymarket-agent-mcp](https://github.com/demwick/polymarket-agent-mcp) ☆`20`
## Gaming


<a id="gaming--engines"></a>
**Engines**

- Controls the Unity Editor from an AI assistant [CoplayDev/unity-mcp](https://github.com/CoplayDev/unity-mcp) ☆`16,964`
- Launches Godot, runs the project, and reads debug output [Coding-Solo/godot-mcp](https://github.com/Coding-Solo/godot-mcp) ☆`7,323`
- Edits Unity scenes and C#, runs tests, and takes screenshots [IvanMurzak/Unity-MCP](https://github.com/IvanMurzak/Unity-MCP) ☆`4,893`
- Edits Unity scenes, components, and prefabs, and runs tests [CoderGamester/mcp-unity](https://github.com/CoderGamester/mcp-unity) ☆`2,025`
- Paid Godot 4 editor server; this repo ships only the addon [youichi-uda/godot-mcp-pro](https://github.com/youichi-uda/godot-mcp-pro) ☆`660`
- Edits Godot nodes, scripts, and scenes from an editor plugin [ee0pdt/Godot-MCP](https://github.com/ee0pdt/Godot-MCP) ☆`623`
- Edits Unreal scenes; unfinished and tested on Windows [kvick-games/UnrealMCP](https://github.com/kvick-games/UnrealMCP) ☆`615`
- Edits scenes and scripts in the .NET build of Godot 4.3+ [IvanMurzak/Godot-MCP](https://github.com/IvanMurzak/Godot-MCP) ☆`463`
- Analyzes Unreal C++ classes and their references [ayeletstudioindia/unreal-analyzer-mcp](https://github.com/ayeletstudioindia/unreal-analyzer-mcp) ☆`161`
- Runs C# in Unity, reads the scene, and toggles play mode [quazaai/UnityMCPIntegration](https://github.com/quazaai/UnityMCPIntegration) ☆`153`
- Drives Godot 4 headless and at runtime, with no addon [Erodenn/godot-mcp-runtime](https://github.com/Erodenn/godot-mcp-runtime) ☆`123`
- Edits actors, Blueprints, and C++ in Unreal Engine 5.5-5.9 [IvanMurzak/Unreal-MCP](https://github.com/IvanMurzak/Unreal-MCP) ☆`73`
- Edits Godot 4 inside the editor and screenshots the game [beckettlab/beckett-godot-mcp](https://github.com/beckettlab/beckett-godot-mcp) ☆`57`
- Lets Claude Desktop control the Godot editor and import Meshy meshes [Dokujaa/Godot-MCP](https://github.com/Dokujaa/Godot-MCP) ☆`55`
- Inspects and edits Unity scenes and runs playtests [german-krasnikov/unity-biome-mcp](https://github.com/german-krasnikov/unity-biome-mcp) ☆`34`
- Hosts MCP for the Unity, Godot, and Unreal plugins [IvanMurzak/GameDev-MCP-Server](https://github.com/IvanMurzak/GameDev-MCP-Server) ☆`28`
- Arranges Unreal 5.3 assets and creates primitive meshes [runeape-sats/unreal-mcp](https://github.com/runeape-sats/unreal-mcp) ☆`47`
- Controls Blender and Unreal Engine from one server [tahooki/unreal-blender-mcp](https://github.com/tahooki/unreal-blender-mcp) ☆`22`

<a id="gaming--chess"></a>
**Chess**

- Reads Chess.com profiles, games, clubs, and titled players [pab1it0/chess-mcp](https://github.com/pab1it0/chess-mcp) ☆`98`
- Gives agents chess domain knowledge [jalpp/chessagine-mcp](https://github.com/jalpp/chessagine-mcp) ☆`37`
- Plays, analyzes, and joins tournaments on Lichess [karayaman/lichess-mcp](https://github.com/karayaman/lichess-mcp) ☆`21`
- Plays chess against the connected language model [jiayao/mcp-chess](https://github.com/jiayao/mcp-chess) ☆`22`
- Sends positions to the Stockfish chess engine [sonirico/mcp-stockfish](https://github.com/sonirico/mcp-stockfish) ☆`16`

<a id="gaming--games"></a>
**Games**

- Automates the PlayCanvas Editor and checks that scenes run [playcanvas/editor-mcp-server](https://github.com/playcanvas/editor-mcp-server) ☆`157`
- Generates 2D and 3D game assets from text with Hugging Face [sato942/game-asset-mcp](https://github.com/sato942/game-asset-mcp) ☆`169`
- MCP server for OP.GG game data (LoL, TFT, Valorant) [opgginc/opgg-mcp](https://github.com/opgginc/opgg-mcp) ☆`112`
- Edits Roblox Studio scripts, terrain, lighting, and UI [hope1026/weppy-roblox-mcp](https://github.com/hope1026/weppy-roblox-mcp) ☆`100`
- Plays Minesweeper against a local game server [tonypan2/minesweeper-mcp-server](https://github.com/tonypan2/minesweeper-mcp-server) ☆`106`
- Reads BoardGameGeek games, collections, prices, and rules [kkjdaniel/bgg-mcp](https://github.com/kkjdaniel/bgg-mcp) ☆`68`
- Reads and changes VRChat friends, avatars, worlds, and groups [sawa-zen/vrchat-mcp](https://github.com/sawa-zen/vrchat-mcp) ☆`71`
- Debugs MV events, edits maps, and playtests [DiegoLopez0208/RpgMakerMVUltimate-MCP](https://github.com/DiegoLopez0208/RpgMakerMVUltimate-MCP) ☆`35`
- Reads D&D 5e spells, monsters, classes, and equipment [procload/dnd-mcp](https://github.com/procload/dnd-mcp) ☆`56`
- Runs SRD 5.2.1 character creation, sheets, and battles [dearlordylord/5e-quint](https://github.com/dearlordylord/5e-quint) ☆`33`
- Runs Pyxel games headlessly and returns screenshots and state [kitao/pyxel-mcp](https://github.com/kitao/pyxel-mcp) ☆`33`
- Persistent Project Context for Claude — IANA-registered .faf format · Core 14 MCP tools (30 with FAF_TOOLS=all) + 2 prompts · MCP Registry #2759 [Wolfe-Jam/claude-faf-mcp](https://github.com/Wolfe-Jam/claude-faf-mcp) ☆`24`
- Reads Arknights lore, operator files, and voice lines [3aKHP/prts-mcp](https://github.com/3aKHP/prts-mcp) ☆`20`
- Looks up Magic card details, rulings, and prices [cryppadotta/scryfall-mcp](https://github.com/cryppadotta/scryfall-mcp) ☆`39`
- Reads League of Legends ranks, mastery, and matches [jifrozen0110/mcp-riot](https://github.com/jifrozen0110/mcp-riot) ☆`27`
## Healthcare & Bioinformatics


<a id="healthcare--bioinformatics--bioinformatics"></a>
**Bioinformatics**

- Searches biomedical sources and analyzes local studies [genomoncology/biomcp](https://github.com/genomoncology/biomcp) ☆`707`
- Searches ENCODE sequencing data and runs analysis pipelines [ammawla/encode-toolkit](https://github.com/ammawla/encode-toolkit) ☆`21`
- Reads biomedical records from BioThings.io [longevity-genie/biothings-mcp](https://github.com/longevity-genie/biothings-mcp) ☆`37`
- Runs gget searches for genes, sequences, and expression [longevity-genie/gget-mcp](https://github.com/longevity-genie/gget-mcp) ☆`32`
- Reads aging and longevity data from OpenGenes [longevity-genie/opengenes-mcp](https://github.com/longevity-genie/opengenes-mcp) ☆`21`
- Analyzes protein active sites and finds disease-related proteins [acashmoney/bio-mcp](https://github.com/acashmoney/bio-mcp) ☆`20`

<a id="healthcare--bioinformatics--healthcare"></a>
**Healthcare**

- Unifies wearable health data into one API, with MCP [the-momentum/open-wearables](https://github.com/the-momentum/open-wearables) ☆`2,929`
- Self-hosted health record from labs and wearables [thetahealth/mirobody](https://github.com/thetahealth/mirobody) ☆`2,025`
- Queries a Health CSV export with DuckDB [neiltron/apple-health-mcp](https://github.com/neiltron/apple-health-mcp) ☆`583`
- Reads OpenNutrition foods, nutrients, and barcodes [deadletterq/mcp-opennutrition](https://github.com/deadletterq/mcp-opennutrition) ☆`218`
- Searches a FHIR server and filters results with FHIRPath [wso2/fhir-mcp-server](https://github.com/wso2/fhir-mcp-server) ☆`145`
- Reads FDA, WHO, PubMed, and RxNorm without an API key [JamesANZ/medical-mcp](https://github.com/JamesANZ/medical-mcp) ☆`125`
- Queries, reads, and moves studies on a DICOM server [ChristianHinge/dicom-mcp](https://github.com/ChristianHinge/dicom-mcp) ☆`110`
- Collects many wearables into one local health API [soma-intelligence/open-health-sync](https://github.com/soma-intelligence/open-health-sync) ☆`98`
- Reads Fitbit and Pixel Watch data through Google Health [davidmosiah/google-health-mcp](https://github.com/davidmosiah/google-health-mcp) ☆`95`
- Exports Mi Fitness data to local SQLite, CSV, and JSON [shkyyy18/mi_fitness_data_bridge](https://github.com/shkyyy18/mi_fitness_data_bridge) ☆`93`
- Creates, reads, and updates records on a FHIR server [the-momentum/fhir-mcp-server](https://github.com/the-momentum/fhir-mcp-server) ☆`102`
- Syncs Apple Health to a computer for MCP queries [roian6/apple-health-ai-bridge](https://github.com/roian6/apple-health-ai-bridge) ☆`54`
- Runs spatial transcriptomics analysis through named tools [cafferychen777/ChatSpatial](https://github.com/cafferychen777/ChatSpatial) ☆`51`
- Reads Withings sleep, weight, workouts, and heart data [akutishevsky/withings-mcp](https://github.com/akutishevsky/withings-mcp) ☆`51`
- Reads local health exports and marks how strong a claim is [Thecimal/quantified-self-mcp](https://github.com/Thecimal/quantified-self-mcp) ☆`41`
- Drives 3D Slicer from an agent [zhaoyouj/mcp-slicer](https://github.com/zhaoyouj/mcp-slicer) ☆`51`
- Unofficial client that reads and writes a Fitatu diary [Jezue/fitatu_library](https://github.com/Jezue/fitatu_library) ☆`29`
- Reads unofficial Bee conversations, facts, and locations [OkGoDoIt/beemcp](https://github.com/OkGoDoIt/beemcp) ☆`51`
- Maps clinical terms to OMOP concepts [OHNLP/omop_mcp](https://github.com/OHNLP/omop_mcp) ☆`44`
- Looks up ICD-11, LOINC, RxNorm, MeSH, and ATC [SidneyBissoli/medical-terminologies-mcp](https://github.com/SidneyBissoli/medical-terminologies-mcp) ☆`19`
- Reads Oura sleep, readiness, and resilience [tomekkorbak/oura-mcp-server](https://github.com/tomekkorbak/oura-mcp-server) ☆`38`
- Creates openEHR compositions on an EHRbase server [deak-ai/openehr-mcp-server](https://github.com/deak-ai/openehr-mcp-server) ☆`18`
## LLM Bridges

- Runs official Perplexity search and research [perplexityai/modelcontextprotocol](https://github.com/perplexityai/modelcontextprotocol) ☆`2,715`
- Asks the Gemini CLI to analyze large files and codebases [jamubc/gemini-mcp-tool](https://github.com/jamubc/gemini-mcp-tool) ☆`2,335`
- Calls DeepSeek chat, vision, files, and completions [DMontgomery40/deepseek-mcp-server](https://github.com/DMontgomery40/deepseek-mcp-server) ☆`365`
- Sends large file sets to a long-context model on OpenRouter [szeider/consult7](https://github.com/szeider/consult7) ☆`294`
- Calls Gemini chat, vision, and embeddings [aliargun/mcp-server-gemini](https://github.com/aliargun/mcp-server-gemini) ☆`268`
- Asks several model APIs and coding-agent CLIs [nesquikm/mcp-rubber-duck](https://github.com/nesquikm/mcp-rubber-duck) ☆`185`
- Calls an OpenAI-compatible chat API as a tool [pyroprompts/any-chat-completions-mcp](https://github.com/pyroprompts/any-chat-completions-mcp) ☆`166`
- Asks Gemini through the official CLI [eLyiN/gemini-bridge](https://github.com/eLyiN/gemini-bridge) ☆`115`
- Chats and generates images, audio, and video [stabgan/openrouter-mcp-multimodal](https://github.com/stabgan/openrouter-mcp-multimodal) ☆`105`
- Hands heavy Claude Code tasks to the Antigravity CLI [sshahzaiib/agy-bridge](https://github.com/sshahzaiib/agy-bridge) ☆`77`
- Asks the Gemini CLI to chat and search the web [choplin/mcp-gemini-cli](https://github.com/choplin/mcp-gemini-cli) ☆`100`
- Calls Grok for chat, search, vision, and generated media [merterbak/Grok-MCP](https://github.com/merterbak/Grok-MCP) ☆`57`
- Returns DeepSeek reasoning from the API or from Ollama [ruixingshi/deepseek-thinker-mcp](https://github.com/ruixingshi/deepseek-thinker-mcp) ☆`68`
- Calls DeepSeek R1 and V3 from Claude Desktop [kamelirzouni/MCP-server-Deepseek_R1](https://github.com/kamelirzouni/MCP-server-Deepseek_R1) ☆`69`
- Runs chat completions and lists models on OpenRouter [heltonteixeira/openrouterai](https://github.com/heltonteixeira/openrouterai) ☆`64`
- Calls DeepSeek V4 for chat, thinking, and tool use [arikusi/deepseek-mcp-server](https://github.com/arikusi/deepseek-mcp-server) ☆`28`
- Adds DeepSeek R1 reasoning inside Claude Desktop [HarshJ23/deepseek-claude-MCP-server](https://github.com/HarshJ23/deepseek-claude-MCP-server) ☆`51`
- Asks the Codex CLI to edit, review, and resume work [x51xxx/codex-mcp-tool](https://github.com/x51xxx/codex-mcp-tool) ☆`24`
- Searches the web and models through OpenRouter [adawalli/nexus](https://github.com/adawalli/nexus) ☆`21`
- Calls ChatGPT, Claude, Gemini, Grok, and other models [JamesANZ/cross-llm-mcp](https://github.com/JamesANZ/cross-llm-mcp) ☆`18`
- Runs OpenAI assistants and their saved threads [andybrandt/mcp-simple-openai-assistant](https://github.com/andybrandt/mcp-simple-openai-assistant) ☆`39`
- Asks a model running in Ollama [emgeee/mcp-ollama](https://github.com/emgeee/mcp-ollama) ☆`34`
- Calls the Claude API from Claude Desktop [mlobo2012/Claude_Desktop_API_USE_VIA_MCP](https://github.com/mlobo2012/Claude_Desktop_API_USE_VIA_MCP) ☆`34`
- Calls Gemini from any MCP host and picks the model [PV-Bhat/gemsuite-mcp](https://github.com/PV-Bhat/gemsuite-mcp) ☆`31`
- Calls the ChatGPT Responses API, including web search [billster45/mcp-chatgpt-responses](https://github.com/billster45/mcp-chatgpt-responses) ☆`25`
- Calls Qwen Max, Plus, and Turbo [kamelirzouni/MCP-server-Qwen_Max](https://github.com/kamelirzouni/MCP-server-Qwen_Max) ☆`24`
- Uses MCP servers as tools in the Vercel AI SDK [vrknetha/aisdk-mcp-bridge](https://github.com/vrknetha/aisdk-mcp-bridge) ☆`23`
## Location & Maps


<a id="location--maps--gis"></a>
**GIS**

- Creates QGIS projects and layers and runs processing tools [jjsantos01/qgis_mcp](https://github.com/jjsantos01/qgis_mcp) ☆`1,196`
- Measures, transforms, and overlays vectors and rasters [mahdin75/gis-mcp](https://github.com/mahdin75/gis-mcp) ☆`213`
- Drives an open ArcGIS Pro project and its geoprocessing tools [Knight60/ArcGIS-Pro-MCP](https://github.com/Knight60/ArcGIS-Pro-MCP) ☆`114`
- Queries GeoServer layers and draws maps [mahdin75/geoserver-mcp](https://github.com/mahdin75/geoserver-mcp) ☆`95`
- Converts, reprojects, and clips rasters and vectors [JordanGunn/gdal-mcp](https://github.com/JordanGunn/gdal-mcp) ☆`87`
- Calls local ArcGIS Pro through ArcPy [muend/arcgis-mcp-bridge](https://github.com/muend/arcgis-mcp-bridge) ☆`31`
- Searches STAC catalogs for imagery and other datasets [BnJam/stac-mcp](https://github.com/BnJam/stac-mcp) ☆`20`

<a id="location--maps--ip-geolocation"></a>
**IP Geolocation**

- Looks up an IP address on IP2Location.io [ip2location/mcp-ip2location-io](https://github.com/ip2location/mcp-ip2location-io) ☆`19`
- Looks up IP location, proxies, and abuse contacts [iplocate/mcp-server-iplocate](https://github.com/iplocate/mcp-server-iplocate) ☆`20`

<a id="location--maps--maps--navigation"></a>
**Maps & Navigation**

- Searches places, routes, and local SEO data on Google Maps [cablate/mcp-google-map](https://github.com/cablate/mcp-google-map) ☆`518`
- Searches Baidu places, routes, traffic, and weather [baidu-maps/mcp](https://github.com/baidu-maps/mcp) ☆`453`
- Geocodes, searches places, and routes on Mapbox [mapbox/mcp-server](https://github.com/mapbox/mcp-server) ☆`381`
- Geocodes places and finds nearby points [jagan-shanmugam/open-streetmap-mcp](https://github.com/jagan-shanmugam/open-streetmap-mcp) ☆`238`
- Drives a CesiumJS scene from an agent or the browser [gaopengbin/cesium-mcp](https://github.com/gaopengbin/cesium-mcp) ☆`157`
- Reads TomTom places, routes, and traffic [tomtom-international/tomtom-maps-mcp](https://github.com/tomtom-international/tomtom-maps-mcp) ☆`64`
- Geocodes addresses and coordinates with GeoPy [webcoderz/MCP-Geo](https://github.com/webcoderz/MCP-Geo) ☆`34`
- Geocodes, routes, and draws maps on Stadia Maps [stadiamaps/stadiamaps-mcp-server-ts](https://github.com/stadiamaps/stadiamaps-mcp-server-ts) ☆`26`
- Finds nearby Google Places from the current IP location [kukapay/nearby-search-mcp](https://github.com/kukapay/nearby-search-mcp) ☆`22`
- Foursquare API tools for Model Context Protocol [foursquare/foursquare-places-mcp](https://github.com/foursquare/foursquare-places-mcp) ☆`20`

<a id="location--maps--weather"></a>
**Weather**

- Reads weather and air quality from Open-Meteo [isdaniel/mcp_weather_server](https://github.com/isdaniel/mcp_weather_server) ☆`61`
- Reads forecasts from Caiyun Weather [caiyunapp/mcp-caiyun-weather](https://github.com/caiyunapp/mcp-caiyun-weather) ☆`49`
- Reads Swiss transport, weather, maps, and company data [vikramgorla/mcp-swiss](https://github.com/vikramgorla/mcp-swiss) ☆`29`
- Reads hourly AccuWeather forecasts [adhikasp/mcp-weather](https://github.com/adhikasp/mcp-weather) ☆`39`
- Reads hourly and daily AccuWeather forecasts [TimLukaHorstmann/mcp-weather](https://github.com/TimLukaHorstmann/mcp-weather) ☆`34`
- Reads WeatherAPI conditions, forecasts, and air quality [sjanaX01/weather-mcp-server](https://github.com/sjanaX01/weather-mcp-server) ☆`24`
- Reads current weather and a five-day OpenWeather forecast [mschneider82/mcp-openweather](https://github.com/mschneider82/mcp-openweather) ☆`21`
## MCP Clients

- Adds agents to existing team chats and schedules their work [lobehub/lobehub](https://github.com/lobehub/lobehub) ☆`86,910`
- Runs a desktop and CLI agent and ships the oi-kit runtime [aaif-goose/goose](https://github.com/aaif-goose/goose) ☆`58,203`
- Chats with cloud and local models and runs agents [CherryHQ/cherry-studio](https://github.com/CherryHQ/cherry-studio) ☆`54,801`
- Hosts a chat app with agents, MCP, and many models [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) ☆`48,583`
- Runs local agents with MCP and remote chat control [ThinkInAIXYZ/deepchat](https://github.com/ThinkInAIXYZ/deepchat) ☆`6,466`
- Connects trusted custom MCP servers to desktop project agents [Orkas-AI/Orkas](https://github.com/Orkas-AI/Orkas) ☆`5,449`
- Runs a desktop assistant with MCP tools and a local knowledge base [nanbingxyz/5ire](https://github.com/nanbingxyz/5ire) ☆`5,385`
- Adds MCP tools to ChatGPT, Gemini, Grok, and others [srbhptl39/MCP-SuperAssistant](https://github.com/srbhptl39/MCP-SuperAssistant) ☆`2,774`
- Chats in the terminal with Ollama, OpenAI, Anthropic, and others [ggozad/oterm](https://github.com/ggozad/oterm) ☆`2,454`
- Chats with models and MCP tools on desktop, mobile, and the web [daodao97/chatmcp](https://github.com/daodao97/chatmcp) ☆`2,222`
- Chats locally, with workspaces, plugins, and optional cloud sync [NitroRCr/AIaW](https://github.com/NitroRCr/AIaW) ☆`1,839`
- Hosts MCP tools for any model that can call them [OpenAgentPlatform/Dive](https://github.com/OpenAgentPlatform/Dive) ☆`1,824`
- Connects Neovim chat plugins to MCP servers [ravitemer/mcphub.nvim](https://github.com/ravitemer/mcphub.nvim) ☆`1,794`
- Runs a local chat client for MCP servers [CopilotKit/open-mcp-client](https://github.com/CopilotKit/open-mcp-client) ☆`1,652`
- Lets a local Ollama model call MCP tools [patruff/ollama-mcp-bridge](https://github.com/patruff/ollama-mcp-bridge) ☆`985`
- Runs local models and offline search on the desktop [xark-argo/argo](https://github.com/xark-argo/argo) ☆`848`
- Runs a self-hosted team of bots that use MCP tool servers [alexsergivan/kwant](https://github.com/alexsergivan/kwant) ☆`745`
- Chats with many models and calls tools over MCP [BigSweetPotatoStudio/HyperChat](https://github.com/BigSweetPotatoStudio/HyperChat) ☆`706`
- Runs a coding agent from one binary, in the terminal or CI [Muvon/octomind](https://github.com/Muvon/octomind) ☆`678`
- Builds local agents visually, with MCP and branching workflows [mario-andreschak/FLUJO](https://github.com/mario-andreschak/FLUJO) ☆`678`
- Runs a prompt in the terminal and calls MCP tools [adhikasp/mcp-client-cli](https://github.com/adhikasp/mcp-client-cli) ☆`676`
- Connects MCP servers to OpenAI, Anthropic, Ollama, or LM Studio [QuixiAI/dolphin-mcp](https://github.com/QuixiAI/dolphin-mcp) ☆`536`
- Builds local agents in a desktop app, with payments [dcSpark/shinkai-local-ai-agents](https://github.com/dcSpark/shinkai-local-ai-agents) ☆`439`
- Shows Claude Code, Codex, and other configs in one panel [mcpware/cross-code-organizer](https://github.com/mcpware/cross-code-organizer) ☆`399`
- Runs a local chat app with MCP tools [Lucassssss/eechat](https://github.com/Lucassssss/eechat) ☆`354`
- Manages MCP servers for Claude in a web page [amxv/mcp-manager](https://github.com/amxv/mcp-manager) ☆`297`
- Codes in the terminal, with many providers and a plan mode [autohandai/code-cli](https://github.com/autohandai/code-cli) ☆`227`
- Runs local models and tools on macOS, Windows, and Linux [off-grid-ai/OGAD](https://github.com/off-grid-ai/OGAD) ☆`226`
- Lets a cloud model call local stdio MCP servers [EvalsOne/MCP-connect](https://github.com/EvalsOne/MCP-connect) ☆`240`
- Chats on the desktop through MCP tools [AI-QL/chat-mcp](https://github.com/AI-QL/chat-mcp) ☆`241`
- Tests and debugs MCP servers on Apple platforms [mattt/Companion](https://github.com/mattt/Companion) ☆`190`
- Drives Claude Code from a desktop app, including background agents [aofp/yume](https://github.com/aofp/yume) ☆`155`
- Attaches several MCP servers to a Go program [yincongcyincong/mcp-client-go](https://github.com/yincongcyincong/mcp-client-go) ☆`149`
- Calls MCP tools from Dify and can drive the screen [3dify-project/dify-mcp-client](https://github.com/3dify-project/dify-mcp-client) ☆`172`
- Answers Slack through a bot that calls MCP tools [sooperset/mcp-client-slackbot](https://github.com/sooperset/mcp-client-slackbot) ☆`162`
- Tries MCP servers and agents from the terminal or the web [Flux159/mcp-chat](https://github.com/Flux159/mcp-chat) ☆`138`
- Installs and configures MCP servers from a desktop app [Jeamee/MCPHub-Desktop](https://github.com/Jeamee/MCPHub-Desktop) ☆`147`
- Makes launch films, demos, and ads from the command line [SylphAI-Inc/adal-cli](https://github.com/SylphAI-Inc/adal-cli) ☆`112`
- Runs a browser coding agent on Anthropic, with MCP per project [nick1udwig/kibitz](https://github.com/nick1udwig/kibitz) ☆`112`
- Tries Apify Actors through an MCP client [apify/tester-mcp-client](https://github.com/apify/tester-mcp-client) ☆`80`
- Streams chat and calls MCP tools over server-sent events [Xingsandesu/CarrotAI](https://github.com/Xingsandesu/CarrotAI) ☆`86`
- Runs parallel agents from schedules, webhooks, and app events [benord-labs/frink](https://github.com/benord-labs/frink) ☆`61`
- Talks to MCP servers from a zoomable canvas [n00bvn/CanvasMCPClient](https://github.com/n00bvn/CanvasMCPClient) ☆`79`
- Runs local-first desktop agents that connect to MCP servers [emreocell/Praxi-Bot](https://github.com/emreocell/Praxi-Bot) ☆`43`
- Chats on the desktop and calls MCP tools [seekrays/seekchat](https://github.com/seekrays/seekchat) ☆`65`
- Calls the SchemaCrawler AI server [schemacrawler/SchemaCrawler-AI-MCP-Server-Usage](https://github.com/schemacrawler/SchemaCrawler-AI-MCP-Server-Usage) ☆`30`
- Calls MCP servers from a REST API and a CLI via LangChain [rakesh-eltropy/mcp-client](https://github.com/rakesh-eltropy/mcp-client) ☆`50`
- Runs agents on business records and workflows, with approval steps [TulipFarm/tulipfarm](https://github.com/TulipFarm/tulipfarm) ☆`25`
- Shows a cross-platform MCP client written in C# [Ming-jiayou/mcp_demo](https://github.com/Ming-jiayou/mcp_demo) ☆`47`
- Switches Claude Code, Codex, and a built-in agent in one local window [phinn/KinetAios](https://github.com/phinn/KinetAios) ☆`18`
- Chats with models on the web and in the terminal [gcc3/simple-ai-chat](https://github.com/gcc3/simple-ai-chat) ☆`16`
- Connects Claude to desktop apps through Cursor [Buga-luga/cursor-mcp](https://github.com/Buga-luga/cursor-mcp) ☆`39`
- Connects Mattermost to MCP servers through LangGraph [jagan-shanmugam/mattermost-mcp-host](https://github.com/jagan-shanmugam/mattermost-mcp-host) ☆`34`
- Calls one MCP client from another to split the context [tanevanwifferen/mcp-inception](https://github.com/tanevanwifferen/mcp-inception) ☆`27`
- Calls MCP servers from a CLI built with DSPy [shane-kercheval/mcp-client-agent](https://github.com/shane-kercheval/mcp-client-agent) ☆`24`
- Connects a model to external MCP tools from the command line [vincent-pli/mcp-cli-host](https://github.com/vincent-pli/mcp-cli-host) ☆`21`
## Marketing & Analytics


<a id="marketing--analytics--ads"></a>
**Ads**

- Reads Google Analytics reports and live data [googleanalytics/google-analytics-mcp](https://github.com/googleanalytics/google-analytics-mcp) ☆`4,051`
- Queries and manages Google Ads accounts [googleads/google-ads-mcp](https://github.com/googleads/google-ads-mcp) ☆`1,346`
- Reads and manages Meta ads on this machine [gomarble-ai/facebook-ads-mcp-server](https://github.com/gomarble-ai/facebook-ads-mcp-server) ☆`374`
- Reads Search Console, Bing, AdSense, and GA4 [saurabhsharma2u/search-console-mcp](https://github.com/saurabhsharma2u/search-console-mcp) ☆`347`
- Searches the hosted Facebook ads library [proxy-intell/facebook-ads-library-mcp](https://github.com/proxy-intell/facebook-ads-library-mcp) ☆`341`
- Calls the DataForSEO API and reads its docs [dataforseo/mcp-server-typescript](https://github.com/dataforseo/mcp-server-typescript) ☆`275`
- Reads Clarity analytics, recordings, and AI citations [microsoft/clarity-mcp-server](https://github.com/microsoft/clarity-mcp-server) ☆`161`
- Queries Google Ads with GAQL and keyword ideas [gomarble-ai/google-ads-mcp-server](https://github.com/gomarble-ai/google-ads-mcp-server) ☆`147`
- Manages Google, Meta, Amazon, LinkedIn, TikTok, and ChatGPT ads [amekala/ads-mcp](https://github.com/amekala/ads-mcp) ☆`113`
- Builds leads and runs LinkedIn, Instagram, and email outreach [needle-ai/needle-mcp](https://github.com/needle-ai/needle-mcp) ☆`110`
- Manages Facebook and Instagram campaigns, ads, and audiences [mikusnuz/meta-ads-mcp](https://github.com/mikusnuz/meta-ads-mcp) ☆`103`
- Runs headless Screaming Frog crawls and reads exports [bzsasson/screaming-frog-mcp](https://github.com/bzsasson/screaming-frog-mcp) ☆`99`
- Reads TikTok Ads campaigns, audiences, and spend [AdsMCP/tiktok-ads-mcp-server](https://github.com/AdsMCP/tiktok-ads-mcp-server) ☆`57`
- Reads Bing Webmaster traffic and submits URLs [isiahw1/mcp-server-bing-webmaster](https://github.com/isiahw1/mcp-server-bing-webmaster) ☆`34`
- Reads Amazon Ads, sellers, vendors, and AMC [MarketplaceAdPros/amazon-ads-mcp-server](https://github.com/MarketplaceAdPros/amazon-ads-mcp-server) ☆`29`
- Creates and reviews Meta ads behind a safety check [brandu-mos/konquest-meta-ads-mcp](https://github.com/brandu-mos/konquest-meta-ads-mcp) ☆`46`
- Reads dozens of ad platforms and can edit campaigns [Synter-Media-AI/mcp-server](https://github.com/Synter-Media-AI/mcp-server) ☆`26`
- Reads ICTBroadcast voice, SMS, and fax campaigns [ictinnovations/ictbroadcast-mcp](https://github.com/ictinnovations/ictbroadcast-mcp) ☆`16`
- Manages VK Ads campaigns, bids, and statistics [askads/mcp-vk-ads](https://github.com/askads/mcp-vk-ads) ☆`18`
- Manages Smartlead campaigns, leads, and stats [jonathan-politzki/smartlead-mcp-server](https://github.com/jonathan-politzki/smartlead-mcp-server) ☆`18`

<a id="marketing--analytics--seo"></a>
**SEO**

- Gives agents SEO, GEO, and marketing skills [nowork-studio/notfair-plugin](https://github.com/nowork-studio/notfair-plugin) ☆`4,441`
- Queries and diagnoses Google Search Console data [ahonn/mcp-server-gsc](https://github.com/ahonn/mcp-server-gsc) ☆`297`
- Reads Ahrefs backlinks, keywords, and traffic [cnych/seo-mcp](https://github.com/cnych/seo-mcp) ☆`259`
- Open-source SEO content software with a hosted MCP server [AltoRank/altorank](https://github.com/AltoRank/altorank) ☆`25`
- Google Search Console MCP server for Claude, Cursor, ChatGPT [AKzar1el/mcp-gsc](https://github.com/AKzar1el/mcp-gsc) ☆`22`

<a id="marketing--analytics--analytics"></a>
**Analytics**

- Queries GA4 reports with schema lookup and totals [surendranb/google-analytics-mcp](https://github.com/surendranb/google-analytics-mcp) ☆`242`

<a id="marketing--analytics--marketing"></a>
**Marketing**

- Manages Google Tag Manager containers [stape-io/google-tag-manager-mcp-server](https://github.com/stape-io/google-tag-manager-mcp-server) ☆`259`
- Builds value maps and edits marketing copy [open-strategy-partners/osp_marketing_tools](https://github.com/open-strategy-partners/osp_marketing_tools) ☆`271`
- Tracks brand mentions and citations in AI answers [AKzar1el/mcp-geo](https://github.com/AKzar1el/mcp-geo) ☆`70`
- Looks up the technologies a website uses [builtwith/builtwith-mcp](https://github.com/builtwith/builtwith-mcp) ☆`43`
- Estimates TAM and SAM from public economic data [gvaibhav/TAM-MCP-Server](https://github.com/gvaibhav/TAM-MCP-Server) ☆`36`
- Manages Mailchimp campaigns, audiences, and reports [damientilman/mailchimp-mcp-server](https://github.com/damientilman/mailchimp-mcp-server) ☆`26`
- Sets up Stape server-side tagging containers [stape-io/stape-mcp-server](https://github.com/stape-io/stape-mcp-server) ☆`22`
- Manages Storyblok stories, components, and assets [Kiran1689/storyblok-mcp-server](https://github.com/Kiran1689/storyblok-mcp-server) ☆`41`
- Manages orders and creatives in Google Ad Manager [MatiousCorp/google-ad-manager-mcp](https://github.com/MatiousCorp/google-ad-manager-mcp) ☆`23`
## Media Processing


<a id="media-processing--3d--animation"></a>
**3D & Animation**

- Blender 3D modeling with Claude AI [ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) ☆`41,230`
- Draws and animates pixel art in Aseprite [diivi/aseprite-mcp](https://github.com/diivi/aseprite-mcp) ☆`1,274`
- Creates, edits, and queries nodes in TouchDesigner [8beeeaaat/touchdesigner-mcp](https://github.com/8beeeaaat/touchdesigner-mcp) ☆`661`
- Creates and edits components in a live SketchUp model [mhyrr/sketchup-mcp](https://github.com/mhyrr/sketchup-mcp) ☆`657`
- Builds and versions a live TouchDesigner network [dylanroscover/Embody](https://github.com/dylanroscover/Embody) ☆`230`
- Models and checks Blender parts for 3D printing [jangtrinh/design-os-3d-blender](https://github.com/jangtrinh/design-os-3d-blender) ☆`153`
- Drives Blender and can switch Ollama or other models [dhakalnirajan/blender-open-mcp](https://github.com/dhakalnirajan/blender-open-mcp) ☆`128`
- Helps agents build Three.js apps with Mint 3D models [mintdotgg/mint-threejs-skills](https://github.com/mintdotgg/mint-threejs-skills) ☆`129`
- Creates objects, materials, and scenes in Maya [PatrickPalmer/MayaMCP](https://github.com/PatrickPalmer/MayaMCP) ☆`130`
- Controls a live Blender scene over JSON and TCP [pranav-deshmukh/blender-mcp](https://github.com/pranav-deshmukh/blender-mcp) ☆`99`
- Builds a playable TouchDesigner network from a description [Pantani/tdmcp](https://github.com/Pantani/tdmcp) ☆`72`
- Generates Blender meshes from text or an image [FishWoWater/trellis_blender](https://github.com/FishWoWater/trellis_blender) ☆`82`
- Searches ShaderToy and reads shader source [wilsonchenghy/ShaderToy-MCP](https://github.com/wilsonchenghy/ShaderToy-MCP) ☆`51`
- Drives SketchUp in Traditional Chinese [BearNetwork-BRNKC/SketchUp-MCP](https://github.com/BearNetwork-BRNKC/SketchUp-MCP) ☆`29`
- Searches LottieFiles and returns animation details [junmer/mcp-server-lottiefiles](https://github.com/junmer/mcp-server-lottiefiles) ☆`19`

<a id="media-processing--3d-printing"></a>
**3D Printing**

- Designs, slices, prints, and versions each 3D model [codeofaxel/Kiln](https://github.com/codeofaxel/Kiln) ☆`319`
- Starts prints and slices on common printer APIs [DMontgomery40/mcp-3D-printer-server](https://github.com/DMontgomery40/mcp-3D-printer-server) ☆`290`
- Loads a model in OrcaSlicer, tunes settings, and slices [MaxEllis/orcaslicer-mcp](https://github.com/MaxEllis/orcaslicer-mcp) ☆`153`
- Reads hosted printer status and can pause or cancel [OctoEverywhere/mcp](https://github.com/OctoEverywhere/mcp) ☆`43`

<a id="media-processing--cad--electronics"></a>
**CAD & Electronics**

- Edits 3D buildings in the browser and over MCP [pascalorg/editor](https://github.com/pascalorg/editor) ☆`26,854`
- Draws and edits in AutoCAD, GstarCAD, and ZWCAD [daobataotie/CAD-MCP](https://github.com/daobataotie/CAD-MCP) ☆`813`
- Draws in AutoCAD LT and can write a headless DXF [puran-water/autocad-mcp](https://github.com/puran-water/autocad-mcp) ☆`790`
- Reads KiCad boards, schematics, and parts lists [lamaalrajih/kicad-mcp](https://github.com/lamaalrajih/kicad-mcp) ☆`546`
- Lightly maintained; draws lines and circles in AutoCAD [zh19980811/Easy-MCP-AutoCad](https://github.com/zh19980811/Easy-MCP-AutoCad) ☆`303`
- Queries and edits a live Altium Designer project [coffeenmusic/altium-mcp](https://github.com/coffeenmusic/altium-mcp) ☆`258`
- Controls the open FreeCAD document [bonninr/freecad_mcp](https://github.com/bonninr/freecad_mcp) ☆`232`
- Sketches, extrudes, and exports Fusion 360 bodies [faust-machines/fusion360-mcp-server](https://github.com/faust-machines/fusion360-mcp-server) ☆`162`
- Writes Altium footprint and symbol library files [embedded-society/altium-designer-mcp](https://github.com/embedded-society/altium-designer-mcp) ☆`113`
- Builds and measures parts in a running SolidWorks session [hjbaard/SolidWorks-MCP](https://github.com/hjbaard/SolidWorks-MCP) ☆`95`
- Synthesizes Verilog and runs an RTL-to-GDSII flow [NellyW8/MCP4EDA](https://github.com/NellyW8/MCP4EDA) ☆`116`
- Nests parts on sheets for laser, CNC, and plasma [skulitom/Nestbolt](https://github.com/skulitom/Nestbolt) ☆`46`
- Edits a live Revit model and keeps one undo [sharafutdinovdi/revit-model-mcp](https://github.com/sharafutdinovdi/revit-model-mcp) ☆`46`
- Reads and writes KiCad schematic files [circuit-synth/kicad-sch-api](https://github.com/circuit-synth/kicad-sch-api) ☆`58`
- Reads and edits DipTrace schematics and boards [fireostendere/mcp_diptrace](https://github.com/fireostendere/mcp_diptrace) ☆`32`
- Traces connectivity in SystemVerilog, Verilog, and VHDL [keplertech/naja-scope](https://github.com/keplertech/naja-scope) ☆`23`
- Creates walls, rooms, and MEP elements in Revit [ZedMoster/revit-mcp](https://github.com/ZedMoster/revit-mcp) ☆`39`
- Models FreeCAD parts and runs mechanical simulations [gchen19/AnkusDrive](https://github.com/gchen19/AnkusDrive) ☆`21`
- Inspects and edits elements in a Revit model [NonicaTeam/AI-Connector-for-Revit](https://github.com/NonicaTeam/AI-Connector-for-Revit) ☆`19`
- KiCad schematic and board tools, now maintenance-only [ProductOfAmerica/mcp-server-kicad](https://github.com/ProductOfAmerica/mcp-server-kicad) ☆`16`
- Builds JupyterCAD solids with booleans and fillets [asmith26/jupytercad-mcp](https://github.com/asmith26/jupytercad-mcp) ☆`20`
- Turns text into editable CAD files on gNucleus [gNucleus/text-to-cad-mcp](https://github.com/gNucleus/text-to-cad-mcp) ☆`19`

<a id="media-processing--audio--music"></a>
**Audio & Music**

- Creates tracks and arranges clips in Ableton Live [ahujasid/ableton-mcp](https://github.com/ahujasid/ableton-mcp) ☆`3,629`
- Inactive; plays Spotify and edits playlists [varunneal/spotify-mcp](https://github.com/varunneal/spotify-mcp) ☆`618`
- Plays Spotify and builds playlists [marcelmarais/spotify-mcp-server](https://github.com/marcelmarais/spotify-mcp-server) ☆`542`
- Reads and edits an Ableton set over MCP or HTTP [adamjmurray/producer-pal](https://github.com/adamjmurray/producer-pal) ☆`447`
- Controls Ableton Live through OSC [Simon-Kansara/ableton-live-mcp-server](https://github.com/Simon-Kansara/ableton-live-mcp-server) ☆`398`
- Explains and builds patches in Max [tiianhk/MaxMSP-MCP-Server](https://github.com/tiianhk/MaxMSP-MCP-Server) ☆`292`
- Mixes, arranges, and edits notes in FL Studio [rosasynthesiz/flstudio-mcp](https://github.com/rosasynthesiz/flstudio-mcp) ☆`229`
- Composes, mixes, and masters inside REAPER [xDarkzx/Reaper-MCP](https://github.com/xDarkzx/Reaper-MCP) ☆`165`
- Mixes and masters in REAPER, including MIDI [TwelveTake-Studios/reaper-mcp](https://github.com/TwelveTake-Studios/reaper-mcp) ☆`162`
- Reads a REAPER project without changing it [dschuler36/reaper-mcp-server](https://github.com/dschuler36/reaper-mcp-server) ☆`139`
- Generates lyrics, songs, and background music [SkyworkAI/Mureka-mcp](https://github.com/SkyworkAI/Mureka-mcp) ☆`131`
- Generates Suno songs, lyrics, and cover audio [AceDataCloud/SunoMCP](https://github.com/AceDataCloud/SunoMCP) ☆`84`
- Plays Spotify and reads listening history [imprvhub/mcp-claude-spotify](https://github.com/imprvhub/mcp-claude-spotify) ☆`57`
- Sets REAPER plugins and measures the mix change [wretcher207/reaper-daemon](https://github.com/wretcher207/reaper-daemon) ☆`56`
- Searches Apple Music and edits library playlists [Cifero74/mcp-apple-music](https://github.com/Cifero74/mcp-apple-music) ☆`48`
- Free CC0 sound effects - describe a sound to find it, preview [sfxmint/sfxmint-mcp](https://github.com/sfxmint/sfxmint-mcp) ☆`16`
- Searches and plays MyInstants sound buttons [austenstone/myinstants-mcp](https://github.com/austenstone/myinstants-mcp) ☆`23`
- Sends music code to Sonic Pi over OSC [abhishekjairath/sonic-pi-mcp](https://github.com/abhishekjairath/sonic-pi-mcp) ☆`19`
- Plays Spotify and manages the queue [vsaez/mcp-spotify-player](https://github.com/vsaez/mcp-spotify-player) ☆`23`

<a id="media-processing--image-generation"></a>
**Image Generation**

- Finds references and generates images and video [jau123/MeiGen-AI-Design-MCP](https://github.com/jau123/MeiGen-AI-Design-MCP) ☆`1,841`
- Turns ComfyUI workflows into image, audio, and video tools [ATH-MaaS/Pixelle-MCP](https://github.com/ATH-MaaS/Pixelle-MCP) ☆`1,135`
- Runs a local ComfyUI instance from an AI agent [Comfy-Org/comfy-mcp](https://github.com/Comfy-Org/comfy-mcp) ☆`439`
- Generates images, video, and audio on hosted Glif [glifxyz/glif-mcp-server](https://github.com/glifxyz/glif-mcp-server) ☆`227`
- Generates and edits images on Gemini, OpenAI, or Seedream [shinpr/mcp-image](https://github.com/shinpr/mcp-image) ☆`215`
- Sees, edits, and runs ComfyUI graphs [ConstantineB6/comfy-pilot](https://github.com/ConstantineB6/comfy-pilot) ☆`231`
- Generates images and SVG files through Replicate [awkoy/replicate-flux-mcp](https://github.com/awkoy/replicate-flux-mcp) ☆`107`
- Generates images from text with Flux on Replicate [mikeyny/ai-image-gen-mcp](https://github.com/mikeyny/ai-image-gen-mcp) ☆`124`
- OpenAI GPT-4o image generation and editing [SureScaleAI/openai-gpt-image-mcp](https://github.com/SureScaleAI/openai-gpt-image-mcp) ☆`122`
- Generates, edits, and vectorizes SVG images [GenWaveLLC/svgmaker-mcp](https://github.com/GenWaveLLC/svgmaker-mcp) ☆`94`
- Generates images, video, and music through PiAPI [apinetwork/piapi-mcp-server](https://github.com/apinetwork/piapi-mcp-server) ☆`77`
- Generates images with Google Imagen 3 [hamflx/imagen3-mcp](https://github.com/hamflx/imagen3-mcp) ☆`81`
- Generates and edits images, video, and audio on Fal [luminarylane/fal-mcp-server](https://github.com/luminarylane/fal-mcp-server) ☆`64`
- Runs image, video, audio, and 3D models on WaveSpeed [WaveSpeedAI/mcp-server](https://github.com/WaveSpeedAI/mcp-server) ☆`40`
- Builds icons, logos, and favicons from one brief [MohamedAbdallah-14/prompt-to-asset](https://github.com/MohamedAbdallah-14/prompt-to-asset) ☆`26`
- Renders animated SVG logos, icons, and banners [arikusi/nakkas](https://github.com/arikusi/nakkas) ☆`32`
- Generates images with Amazon Bedrock Nova Canvas [zxkane/mcp-server-amazon-bedrock](https://github.com/zxkane/mcp-server-amazon-bedrock) ☆`25`

<a id="media-processing--image-processing"></a>
**Image Processing**

- Captures the macOS screen and drives clicks and typing [openclaw/Peekaboo](https://github.com/openclaw/Peekaboo) ☆`5,672`
- Builds image and video work on a local canvas and timeline [BeatAPI/BeatDesign](https://github.com/BeatAPI/BeatDesign) ☆`405`
- Edits a live GIMP image and checks each step [gimp-mcp/gimp-mcp](https://github.com/gimp-mcp/gimp-mcp) ☆`360`
- Crops, draws, detects, and OCRs images locally [sunriseapps/imagesorcery-mcp](https://github.com/sunriseapps/imagesorcery-mcp) ☆`340`
- Detects objects in an image and describes regions [IDEA-Research/DINO-X-MCP](https://github.com/IDEA-Research/DINO-X-MCP) ☆`115`
- Searches a self-hosted Immich library and builds albums [drolosoft/immich-photo-manager](https://github.com/drolosoft/immich-photo-manager) ☆`74`
- Edits photos and posters in Photopea in the browser [attalla1/photopea-mcp-server](https://github.com/attalla1/photopea-mcp-server) ☆`63`
- Analyzes images and video with Gemini or Vertex AI [tan-yong-sheng/ai-vision-mcp](https://github.com/tan-yong-sheng/ai-vision-mcp) ☆`79`
- Captures full-page and element screenshots of a site [upnorthmedia/ScreenshotMCP](https://github.com/upnorthmedia/ScreenshotMCP) ☆`63`
- Finds objects in an image with a Hugging Face model [groundlight/mcp-vision](https://github.com/groundlight/mcp-vision) ☆`64`
- Renders site screenshots and can return page Markdown [screenshotone/mcp](https://github.com/screenshotone/mcp) ☆`38`
- Edits layered photos in Photoshop or GIMP [editmamei/editmamei](https://github.com/editmamei/editmamei) ☆`33`
- Searches an iCloud Photos library [Siddhant-K-code/memory-journal-mcp-server](https://github.com/Siddhant-K-code/memory-journal-mcp-server) ☆`27`
- Renders themed screenshots of source code and diffs [MoussaabBadla/code-screenshot-mcp](https://github.com/MoussaabBadla/code-screenshot-mcp) ☆`43`
- Reads EXIF, GPS, XMP, and IPTC from local images [stass/exif-mcp](https://github.com/stass/exif-mcp) ☆`42`
- Compresses JPEG, PNG, WebP, and AVIF images [InhiblabCore/mcp-image-compression](https://github.com/InhiblabCore/mcp-image-compression) ☆`34`
- Captures the screen and reads Japanese or English text [kazuph/mcp-screenshot](https://github.com/kazuph/mcp-screenshot) ☆`23`
- Resizes, crops, converts, and compresses images [flowy11/imagician](https://github.com/flowy11/imagician) ☆`18`

<a id="media-processing--media-services"></a>
**Media Services**

- Searches Unsplash by keyword, color, and orientation [hellokaton/unsplash-mcp-server](https://github.com/hellokaton/unsplash-mcp-server) ☆`240`
- Searches Pexels and Unsplash and downloads the photo [joelio/stocky](https://github.com/joelio/stocky) ☆`29`
- Searches Unsplash and returns ready-made attribution [cevatkerim/unsplash-mcp](https://github.com/cevatkerim/unsplash-mcp) ☆`41`
- Searches Pexels photos, videos, and collections [garylab/pexels-mcp-server](https://github.com/garylab/pexels-mcp-server) ☆`35`

<a id="media-processing--video"></a>
**Video**

- Edits and grades a DaVinci Resolve Studio project [samuelgursky/davinci-resolve-mcp](https://github.com/samuelgursky/davinci-resolve-mcp) ☆`4,961`
- Generates Veo video and Imagen images in Google Flow [ffroliva/gflow-cli](https://github.com/ffroliva/gflow-cli) ☆`2,559`
- Edits a Premiere Pro timeline from an agent [hetpatel-11/Adobe_Premiere_Pro_MCP](https://github.com/hetpatel-11/Adobe_Premiere_Pro_MCP) ☆`1,126`
- Reads Clipy screen recordings, transcripts, and clicks [clipy-recorder/clipy-mcp](https://github.com/clipy-recorder/clipy-mcp) ☆`870`
- Edits browser video from one JSON timeline [ronak-create/FableCut](https://github.com/ronak-create/FableCut) ☆`867`
- Edits a local timeline and writes motion graphics in code [WeftCut/WeftCut](https://github.com/WeftCut/WeftCut) ☆`840`
- Cuts footage and motion graphics into a checked MP4 [Orkas-AI/Orkas-VideoStudio](https://github.com/Orkas-AI/Orkas-VideoStudio) ☆`777`
- Uploads YouTube videos and manages playlists and comments [eat-pray-ai/yutu](https://github.com/eat-pray-ai/yutu) ☆`766`
- Runs Manim code and returns the rendered video [abhiemj/manim-mcp-server](https://github.com/abhiemj/manim-mcp-server) ☆`674`
- Searches YouTube videos, channels, and transcripts [ZubeidHendricks/youtube-mcp-server](https://github.com/ZubeidHendricks/youtube-mcp-server) ☆`634`
- Downloads YouTube subtitles with yt-dlp [anaisbetts/mcp-youtube](https://github.com/anaisbetts/mcp-youtube) ☆`554`
- Checks each FFmpeg edit, then writes a new file [KyaniteLabs/kinocut](https://github.com/KyaniteLabs/kinocut) ☆`330`
- Searches Video Jungle clips and builds an edit [burningion/video-editing-mcp](https://github.com/burningion/video-editing-mcp) ☆`297`
- Asks Cassette to cut a montage and export an MP4 [Cassette-Editor/oh-my-cassette](https://github.com/Cassette-Editor/oh-my-cassette) ☆`209`
- Reads and edits Final Cut Pro timelines as FCPXML [DareDev256/fcp-mcp-server](https://github.com/DareDev256/fcp-mcp-server) ☆`196`
- Calls the Mux Video and Data APIs from TypeScript [muxinc/mux-ts](https://github.com/muxinc/mux-ts) ☆`183`
- Switches OBS scenes and starts streams or recordings [royshil/obs-mcp](https://github.com/royshil/obs-mcp) ☆`193`
- Finds, trims, joins, and overlays local video with FFmpeg [video-creator/ffmpeg-mcp](https://github.com/video-creator/ffmpeg-mcp) ☆`163`
- Uploads, updates, and schedules YouTube videos [anwerj/youtube-uploader-mcp](https://github.com/anwerj/youtube-uploader-mcp) ☆`86`
- Cuts and grades a DaVinci Resolve timeline [flamexnreal/davinci-resolve-ai-bridge-mcp](https://github.com/flamexnreal/davinci-resolve-ai-bridge-mcp) ☆`86`
- Cuts and captions a shared local multi-track timeline [frankShan001/CutVoke](https://github.com/frankShan001/CutVoke) ☆`77`
- Generates AI videos, images and ads from an AI assistant [openclips/skills](https://github.com/openclips/skills) ☆`73`
- Makes lipsync video from avatar footage and audio [Flyworks-AI/flyworks-mcp](https://github.com/Flyworks-AI/flyworks-mcp) ☆`94`
- Lists RunAPI models and starts image, video, and audio tasks [runapi-ai/mcp](https://github.com/runapi-ai/mcp) ☆`58`
- Earlier VideoDB toolkit; new work is in video-db/skills [video-db/agent-toolkit](https://github.com/video-db/agent-toolkit) ☆`50`
- Runs After Effects scripts and renders a preview frame [a-y-ibrahim/after-effects-mcp](https://github.com/a-y-ibrahim/after-effects-mcp) ☆`37`
- Searches movie and TV torrents and where they stream [torrentclaw/torrentclaw-mcp](https://github.com/torrentclaw/torrentclaw-mcp) ☆`21`
- JSON scenes to MP4 on the GPU, with an MCP server for agents [ultrafastmov/ultrafast](https://github.com/ultrafastmov/ultrafast) ☆`20`
- Trims, merges, and converts video and can download it [Aditya2755/video-edit-mcp](https://github.com/Aditya2755/video-edit-mcp) ☆`31`
- Transcribes YouTube videos with an OpenAI key [format37/youtube_mcp](https://github.com/format37/youtube_mcp) ☆`32`
- Converts, trims, and compresses video and images [maoxiaoke/mcp-media-processor](https://github.com/maoxiaoke/mcp-media-processor) ☆`29`
- Renders a video from a json2video project [omergocmen/json2video-mcp-server](https://github.com/omergocmen/json2video-mcp-server) ☆`27`
- Makes avatar, URL, and short videos on Creatify [TSavo/creatify-mcp](https://github.com/TSavo/creatify-mcp) ☆`23`
- Captures stills from a webcam or video source [13rac1/videocapture-mcp](https://github.com/13rac1/videocapture-mcp) ☆`20`
- Reads YouTube titles, stats, and transcripts [sinjab/mcp_youtube_extract](https://github.com/sinjab/mcp_youtube_extract) ☆`19`
- Turns a video clip into a GIF [ananddtyagi/gif-creator-mcp](https://github.com/ananddtyagi/gif-creator-mcp) ☆`18`
## Monitoring & Observability


<a id="monitoring--observability--apm"></a>
**APM**

- Searches Sentry issues, traces, and logs [getsentry/toolkit](https://github.com/getsentry/toolkit) ☆`1,010`
- Captures live packets and checks IPs for threats [0xKoda/WireMCP](https://github.com/0xKoda/WireMCP) ☆`612`
- Answers questions about a pcap using tshark [bx33661/Wireshark-MCP](https://github.com/bx33661/Wireshark-MCP) ☆`452`
- Compares server snapshots and reports what changed [Higangssh/homebutler](https://github.com/Higangssh/homebutler) ☆`445`
- Calls the Zabbix API, including alerts and PDF reports [initMAX/zabbix-mcp-server](https://github.com/initMAX/zabbix-mcp-server) ☆`268`
- Calls any Zabbix API method through three tools [mpeirone/zabbix-mcp-server](https://github.com/mpeirone/zabbix-mcp-server) ☆`269`
- Queries traces in Jaeger, Tempo, and Traceloop [traceloop/opentelemetry-mcp-server](https://github.com/traceloop/opentelemetry-mcp-server) ☆`207`
- Reviews local agent sessions and proposes fixes [Necmttn/ax](https://github.com/Necmttn/ax) ☆`125`
- Debugs Langfuse traces, sessions, and exceptions [avivsinai/langfuse-mcp](https://github.com/avivsinai/langfuse-mcp) ☆`112`
- Audits pages with PageSpeed Insights or Lighthouse [ruslanlap/pagespeed-insights-mcp](https://github.com/ruslanlap/pagespeed-insights-mcp) ☆`93`
- Searches and manages a Kibana instance [TocharianOU/mcp-server-kibana](https://github.com/TocharianOU/mcp-server-kibana) ☆`89`
- Inspects a live JVM with jps, jstack, and jmap [xzq-xu/jvm-mcp-server](https://github.com/xzq-xu/jvm-mcp-server) ☆`91`
- Queries ActivityWatch time-tracking data [8bitgentleman/activitywatch-mcp-server](https://github.com/8bitgentleman/activitywatch-mcp-server) ☆`76`
- Analyzes DNS, DHCP, TCP, and ICMP in a pcap [mcpcap/mcpcap](https://github.com/mcpcap/mcpcap) ☆`55`
- Attributes MCP tool-call cost by tool and project [andreisirbu91-lab/MCPSpend](https://github.com/andreisirbu91-lab/MCPSpend) ☆`57`
- Reads Datadog monitors, logs, metrics, and incidents [GeLi2001/datadog-mcp-server](https://github.com/GeLi2001/datadog-mcp-server) ☆`70`
- Queries LibreNMS devices, alerts, and graphs [mhajder/librenms-mcp](https://github.com/mhajder/librenms-mcp) ☆`48`
- Queries hosted Datadog logs, metrics, and traces [datadog-labs/mcp-server](https://github.com/datadog-labs/mcp-server) ☆`50`
- Calls the Rootly API from an agent [rootlyhq/rootly-mcp-server](https://github.com/rootlyhq/rootly-mcp-server) ☆`45`
- Queries problems and logs in Dynatrace Managed [dynatrace-oss/dynatrace-managed-mcp](https://github.com/dynatrace-oss/dynatrace-managed-mcp) ☆`37`
- Reads Red Hat Lightspeed inventory and advisories [RedHatInsights/insights-mcp](https://github.com/RedHatInsights/insights-mcp) ☆`29`
- Shows live Hono requests, exceptions, and queries [Jubstaaa/hono-telescope](https://github.com/Jubstaaa/hono-telescope) ☆`28`
- Lists OpenTelemetry Collector components and schemas [mottibec/otelcol-mcp](https://github.com/mottibec/otelcol-mcp) ☆`52`
- Investigates Raygun crashes, performance, and sessions [MindscapeHQ/mcp-server-raygun](https://github.com/MindscapeHQ/mcp-server-raygun) ☆`31`
- Runs Inspektor Gadget traces in Kubernetes [inspektor-gadget/ig-mcp-server](https://github.com/inspektor-gadget/ig-mcp-server) ☆`29`
- Queries Perfetto traces, including Chrome scroll jank [tooluse-labs/perfetto-mcp-rs](https://github.com/tooluse-labs/perfetto-mcp-rs) ☆`24`
- Enriches Godot C# exceptions with Roslyn source [buildepicshit/Wick](https://github.com/buildepicshit/Wick) ☆`23`
- Investigates Bugsnag errors and their stack traces [tgeselle/bugsnag-mcp](https://github.com/tgeselle/bugsnag-mcp) ☆`24`

<a id="monitoring--observability--logs"></a>
**Logs**

- Reads Opik traces and can log scores [comet-ml/opik-mcp](https://github.com/comet-ml/opik-mcp) ☆`226`
- Shows MCP stdio traffic in a local web page [emicklei/mcp-log-proxy](https://github.com/emicklei/mcp-log-proxy) ☆`32`
- Lists CloudWatch log groups and reads matching events [serkanh/cloudwatch-logs-mcp](https://github.com/serkanh/cloudwatch-logs-mcp) ☆`27`
- Reads OpenObserve logs, dashboards, and traces [alilxxey/openobserve-community-mcp](https://github.com/alilxxey/openobserve-community-mcp) ☆`16`

<a id="monitoring--observability--metrics"></a>
**Metrics**

- Queries Grafana dashboards, alerts, logs, and metrics [grafana/mcp-grafana](https://github.com/grafana/mcp-grafana) ☆`3,821`
- Queries VictoriaMetrics metrics and alert rules [VictoriaMetrics/mcp-victoriametrics](https://github.com/VictoriaMetrics/mcp-victoriametrics) ☆`253`
- Reads Alibaba Cloud logs and metrics [aliyun/alibabacloud-observability-mcp-server](https://github.com/aliyun/alibabacloud-observability-mcp-server) ☆`175`
- Runs PromQL and reads Prometheus config and docs [prometheus/prometheus-mcp](https://github.com/prometheus/prometheus-mcp) ☆`164`
- Queries VictoriaLogs streams, fields, and docs [VictoriaMetrics/mcp-victorialogs](https://github.com/VictoriaMetrics/mcp-victorialogs) ☆`119`
- Reads CPU, memory, disk, and process stats [seekrays/mcp-monitor](https://github.com/seekrays/mcp-monitor) ☆`91`
- Reads Last9 logs, metrics, traces, and alerts [last9/last9-mcp-server](https://github.com/last9/last9-mcp-server) ☆`65`
- Queries Kubernetes metrics and traces in Metoro [metoro-io/metoro-mcp-server](https://github.com/metoro-io/metoro-mcp-server) ☆`50`
- Reads CPU, memory, ports, and coding agents, and plans Mac cleanups [YORDINDIA/tidybyte](https://github.com/YORDINDIA/tidybyte) ☆`26`
- Queries services and traces in VictoriaTraces [VictoriaMetrics/mcp-victoriatraces](https://github.com/VictoriaMetrics/mcp-victoriatraces) ☆`20`
- Queries Loki logs through a Grafana API [tumf/grafana-loki-mcp](https://github.com/tumf/grafana-loki-mcp) ☆`29`
- Queries Prometheus metrics over a time range [CaesarYangs/prometheus_mcp_server](https://github.com/CaesarYangs/prometheus_mcp_server) ☆`33`
- Finds heavy CPU, memory, and network use on macOS [Pratyay/mac-monitor-mcp](https://github.com/Pratyay/mac-monitor-mcp) ☆`23`

<a id="monitoring--observability--alerting"></a>
**Alerting**

- Lists Alertmanager alerts and can create silences [ntk148v/alertmanager-mcp-server](https://github.com/ntk148v/alertmanager-mcp-server) ☆`28`
- Reads ilert alerts and incidents [iLert/mcp-ilert](https://github.com/iLert/mcp-ilert) ☆`17`

<a id="monitoring--observability--uptime"></a>
**Uptime**

- Runs uptime checks, incidents, and status pages [solidping/solidping](https://github.com/solidping/solidping) ☆`96`
- Checks app uptime, cron heartbeats, and incidents [phuryn/staygreen](https://github.com/phuryn/staygreen) ☆`35`
## Productivity


<a id="productivity--atlassian"></a>
**Atlassian**

- Searches and edits Jira and Confluence on Cloud or Server [sooperset/mcp-atlassian](https://github.com/sooperset/mcp-atlassian) ☆`6,245`
- Searches and edits Jira, Confluence, and Bitbucket [atlassian/atlassian-mcp-server](https://github.com/atlassian/atlassian-mcp-server) ☆`1,223`
- Calls any Jira endpoint to read or edit issues [aashari/mcp-server-atlassian-jira](https://github.com/aashari/mcp-server-atlassian-jira) ☆`79`
- Manages Jira issues, sprints, and linked pull requests [nguyenvanduocit/jira-mcp](https://github.com/nguyenvanduocit/jira-mcp) ☆`96`
- Reads and edits Confluence pages and spaces [aashari/mcp-server-atlassian-confluence](https://github.com/aashari/mcp-server-atlassian-confluence) ☆`63`
- Manages Jira issues and sprints plus Confluence pages [phuc-nt/mcp-atlassian-server](https://github.com/phuc-nt/mcp-atlassian-server) ☆`52`
- Calls Jira, GitLab, YouTube, Gmail, and web search [athapong/aio-mcp](https://github.com/athapong/aio-mcp) ☆`38`
- Fetches Jira issues for an agent to work from [rahulthedevil/Jira-Context-MCP](https://github.com/rahulthedevil/Jira-Context-MCP) ☆`26`
- Runs JQL and creates, edits, or deletes Jira issues [KS-GEN-AI/jira-mcp-server](https://github.com/KS-GEN-AI/jira-mcp-server) ☆`26`

<a id="productivity--collaboration"></a>
**Collaboration**

- Syncs an encrypted clipboard across devices [CrossPaste/crosspaste-desktop](https://github.com/CrossPaste/crosspaste-desktop) ☆`2,811`
- Creates and searches Raindrop.io bookmarks [hiromitsusasaki/raindrop-io-mcp-server](https://github.com/hiromitsusasaki/raindrop-io-mcp-server) ☆`75`
- Reads and edits kintone apps, records, and spaces [kintone/mcp-server](https://github.com/kintone/mcp-server) ☆`63`
- Assigns project tasks to teammates and agents [tale-project/tale](https://github.com/tale-project/tale) ☆`54`
- Publishes HTML, PDFs, and Office files as versioned links [lexmount/artifact-site](https://github.com/lexmount/artifact-site) ☆`51`
- Reads and edits Coda pages, tables, and rows [orellazri/coda-mcp](https://github.com/orellazri/coda-mcp) ☆`62`
- Free to self-host goal & process maps with an AI advisor [tengolabs/killbottleneck](https://github.com/tengolabs/killbottleneck) ☆`16`

<a id="productivity--documents"></a>
**Documents**

- Reads and writes Korean HWP, PDF, and Office files [chrisryugj/kordoc](https://github.com/chrisryugj/kordoc) ☆`3,402`
- Converts files, web pages, and Git repos to Markdown [zcaceres/markdownify-mcp](https://github.com/zcaceres/markdownify-mcp) ☆`3,015`
- Converts PDF, Office, EPUB, images, audio, and video to Markdown [SylphxAI/anymd](https://github.com/SylphxAI/anymd) ☆`1,108`
- Converts documents between formats with pandoc [vivekVells/mcp-pandoc](https://github.com/vivekVells/mcp-pandoc) ☆`587`
- Reads EPUB and PDF metadata, contents, and chapters [onebirdrocks/ebook-mcp](https://github.com/onebirdrocks/ebook-mcp) ☆`400`
- Drives Hangul to create and edit HWP documents [jkf87/hwp-mcp](https://github.com/jkf87/hwp-mcp) ☆`274`
- Edits a Word file as Markdown and writes tracked changes [dealfluence/adeu](https://github.com/dealfluence/adeu) ☆`177`
- Checks Typst, converts LaTeX, and renders a preview [johannesbrandenburger/typst-mcp](https://github.com/johannesbrandenburger/typst-mcp) ☆`188`
- Searches and files documents in Paperless-ngx [baruchiro/paperless-mcp](https://github.com/baruchiro/paperless-mcp) ☆`161`
- Reads and edits novels and screenplays in Scrivener [writerslogic/scrivener-mcp](https://github.com/writerslogic/scrivener-mcp) ☆`84`
- Merges PDFs, extracts pages, and searches the text [hanweg/mcp-pdf-tools](https://github.com/hanweg/mcp-pdf-tools) ☆`76`
- Creates and publishes Contentful entries [contentful/contentful-mcp-server](https://github.com/contentful/contentful-mcp-server) ☆`64`
- Searches and edits Feishu document blocks [ztxtxwd/open-feishu-mcp-server](https://github.com/ztxtxwd/open-feishu-mcp-server) ☆`87`
- Reads Apple Books progress, highlights, and chapter text [vgnshiyer/apple-books-mcp](https://github.com/vgnshiyer/apple-books-mcp) ☆`66`
- Extracts and redacts on-prem documents [PSPDFKit/nutrient-document-engine-mcp-server](https://github.com/PSPDFKit/nutrient-document-engine-mcp-server) ☆`62`
- Creates and redlines Word files, with comments and notes [SecurityRonin/docx-mcp](https://github.com/SecurityRonin/docx-mcp) ☆`71`
- Anchors review comments in a Markdown file [dejuknow/md-redline](https://github.com/dejuknow/md-redline) ☆`57`
- Reads, edits, and compares Word and OpenDocument files [UseJunior/safe-docx](https://github.com/UseJunior/safe-docx) ☆`54`
- Sends and edits eSignatures.com contracts [esignaturescom/mcp-server-esignatures](https://github.com/esignaturescom/mcp-server-esignatures) ☆`40`
- Edits a self-hosted CMS through the admin UI, REST, and MCP [metavert-io/lightcms](https://github.com/metavert-io/lightcms) ☆`38`
- Generates PowerPoint decks and adds voice narration [2slides/mcp-2slides](https://github.com/2slides/mcp-2slides) ☆`36`
- Edits Word, PowerPoint, and Excel files from a plan [ilia-sokolov/OfficeAgent.NET](https://github.com/ilia-sokolov/OfficeAgent.NET) ☆`32`
- Fetches a page and converts its HTML to Markdown [levz0r/html-to-markdown-mcp](https://github.com/levz0r/html-to-markdown-mcp) ☆`27`
- Extracts text, images, and tables from a PDF [saury1120/pdf-mcp](https://github.com/saury1120/pdf-mcp) ☆`51`
- Renders PDF pages and merges or snips them [danielkennedy1/pdf-tools-mcp](https://github.com/danielkennedy1/pdf-tools-mcp) ☆`32`
- Reads PDF text, searches it, and returns metadata [gpetraroli/mcp_pdf_reader](https://github.com/gpetraroli/mcp_pdf_reader) ☆`32`
- Drives PowerPoint and Excel through Windows COM [jenstangen1/pptx-xlsx-mcp](https://github.com/jenstangen1/pptx-xlsx-mcp) ☆`31`
- Runs TextIn OCR and converts documents to Markdown [intsig-textin/textin-mcp](https://github.com/intsig-textin/textin-mcp) ☆`29`
- Highlights a Zotero PDF and writes reading notes [dengls24/annota](https://github.com/dengls24/annota) ☆`21`
- Merges, splits, encrypts, and compresses PDFs [Sohaib-2/pdf-mcp-server](https://github.com/Sohaib-2/pdf-mcp-server) ☆`16`

<a id="productivity--google-workspace"></a>
**Google Workspace**

- Runs Gmail, Calendar, Drive, Docs, and Sheets [taylorwilsdon/google_workspace_mcp](https://github.com/taylorwilsdon/google_workspace_mcp) ☆`3,694`
- Reads Gmail and manages Calendar events [MarkusPfundstein/mcp-gsuite](https://github.com/MarkusPfundstein/mcp-gsuite) ☆`491`
- Searches Drive files and reads or edits Sheets [isaacphi/mcp-gdrive](https://github.com/isaacphi/mcp-gdrive) ☆`283`
- Calls Google Workspace through an Apps Script server [tanaikech/ToolsForMCPServer](https://github.com/tanaikech/ToolsForMCPServer) ☆`109`
- Searches and reads files in Google Drive [felores/gdrive-mcp-server](https://github.com/felores/gdrive-mcp-server) ☆`72`
- Reads and edits Gmail, Calendar, and Drive [giuseppe-coco/Google-Workspace-MCP-Server](https://github.com/giuseppe-coco/Google-Workspace-MCP-Server) ☆`30`
- Sends Gmail and manages Google Calendar events [vakharwalad23/google-mcp](https://github.com/vakharwalad23/google-mcp) ☆`21`

<a id="productivity--helpdesk--support"></a>
**Helpdesk & Support**

- Queries and edits ServiceNow records and its catalog [echelon-ai-labs/servicenow-mcp](https://github.com/echelon-ai-labs/servicenow-mcp) ☆`308`
- Reads and updates Zendesk tickets and help articles [reminia/zendesk-mcp-server](https://github.com/reminia/zendesk-mcp-server) ☆`126`
- Creates, updates, and searches Freshdesk tickets [effytech/freshdesk_mcp](https://github.com/effytech/freshdesk_mcp) ☆`70`
- Clusters support tickets and requests into product themes [dkships/pm-copilot](https://github.com/dkships/pm-copilot) ☆`30`
- Connects a hosted Quickchat agent to an MCP client [quickchatai/quickchat-ai-mcp](https://github.com/quickchatai/quickchat-ai-mcp) ☆`24`

<a id="productivity--learning--flashcards"></a>
**Learning & Flashcards**

- Reviews due Anki cards and creates notes over stdio [ankimcp/anki-mcp-server](https://github.com/ankimcp/anki-mcp-server) ☆`625`
- Searches LeetCode problems on the global and China sites [jinzcdev/leetcode-mcp-server](https://github.com/jinzcdev/leetcode-mcp-server) ☆`166`
- Reviews due Anki cards and adds one basic card [scorzeth/anki-mcp-server](https://github.com/scorzeth/anki-mcp-server) ☆`186`
- Lists Anki decks and adds notes through AnkiConnect [CamdenClark/anki-mcp-server](https://github.com/CamdenClark/anki-mcp-server) ☆`81`
- Creates and searches Anki notes, including cloze cards [jasperket/clanki](https://github.com/jasperket/clanki) ☆`45`
- Quizzes due Anki cards and finds leeches [nietus/anki-mcp](https://github.com/nietus/anki-mcp) ☆`44`
- Creates Rember flashcards from notes you pass in [rember/rember-mcp](https://github.com/rember/rember-mcp) ☆`63`
- Adds and searches Anki notes through AnkiConnect [spacholski1225/anki-connect-mcp](https://github.com/spacholski1225/anki-connect-mcp) ☆`27`
- Reads LeetCode problems, profiles, and contests [doggybee/mcp-server-leetcode](https://github.com/doggybee/mcp-server-leetcode) ☆`45`

<a id="productivity--microsoft-365"></a>
**Microsoft 365**

- Calls Microsoft 365 mail, calendar, and files [Softeria/ms-365-mcp-server](https://github.com/Softeria/ms-365-mcp-server) ☆`1,235`
- Reads and posts messages in a Microsoft Teams channel [InditexTech/mcp-teams-server](https://github.com/InditexTech/mcp-teams-server) ☆`474`
- Queries Microsoft 365 and Azure through their APIs [merill/lokka](https://github.com/merill/lokka) ☆`322`
- Runs Microsoft 365 CLI commands from a prompt [pnp/cli-microsoft365-mcp-server](https://github.com/pnp/cli-microsoft365-mcp-server) ☆`142`
- Reads and sends Outlook mail and reads the calendar [XenoXilus/outlook-mcp](https://github.com/XenoXilus/outlook-mcp) ☆`33`
- Reads Outlook mail and calendar and searches files [Norcim133/OutlookMCPServer](https://github.com/Norcim133/OutlookMCPServer) ☆`16`

<a id="productivity--note-taking--docs"></a>
**Note-taking & Docs**

- Reads and edits GitHub Gists used as daily notes [lostintangent/gistpad-mcp](https://github.com/lostintangent/gistpad-mcp) ☆`209`
- Searches a Bear library and edits notes in Bear [vasylenko/bear-notes-mcp](https://github.com/vasylenko/bear-notes-mcp) ☆`206`
- Creates and links atomic Zettelkasten notes [entanglr/zettelkasten-mcp](https://github.com/entanglr/zettelkasten-mcp) ☆`168`
- Searches and edits Google Keep notes and lists [feuerdev/keep-mcp](https://github.com/feuerdev/keep-mcp) ☆`123`
- Searches and edits a Roam Research graph [2b3pro/roam-research-mcp](https://github.com/2b3pro/roam-research-mcp) ☆`102`
- Keeps notes, files, and tasks in a local workspace [koruworks/mono](https://github.com/koruworks/mono) ☆`89`
- Searches and edits notes in Joplin [dweigend/joplin-mcp-server](https://github.com/dweigend/joplin-mcp-server) ☆`96`
- Reads and edits HackMD notes and teams [yuna0x0/hackmd-mcp](https://github.com/yuna0x0/hackmd-mcp) ☆`71`
- Stores local facts about people for an agent [JinyangWang27/people-context](https://github.com/JinyangWang27/people-context) ☆`61`
- Searches and reads notes in Evernote [brentmid/evernote-mcp-server](https://github.com/brentmid/evernote-mcp-server) ☆`56`
- Edits encrypted notes shared between iPhone and Mac [pinto-notes/pinto-notes](https://github.com/pinto-notes/pinto-notes) ☆`50`
- Reads a Logseq graph and writes under an agent prefix [dailydaniel/logseq-mcp](https://github.com/dailydaniel/logseq-mcp) ☆`46`
- Previews Markdown live in a native Mac window [paulhkang94/markview](https://github.com/paulhkang94/markview) ☆`40`
- Manages ONLYOFFICE rooms, files, and permissions [ONLYOFFICE/docspace-mcp](https://github.com/ONLYOFFICE/docspace-mcp) ☆`33`
- Reads and edits Apple Notes through AppleScript [henilcalagiya/mcp-apple-notes](https://github.com/henilcalagiya/mcp-apple-notes) ☆`53`
- Reads and searches notes in the Bear database [akseyh/bear-mcp-server](https://github.com/akseyh/bear-mcp-server) ☆`44`
- Edits Apple Notes and keeps their native formatting [ailenshen/apple-notes-mcp](https://github.com/ailenshen/apple-notes-mcp) ☆`19`
- Writes atomic notes and searches their full text [joshylchen/zettelkasten](https://github.com/joshylchen/zettelkasten) ☆`40`
- Records and looks up notes stored in DynamoDB [9Ninety/MCPNotes](https://github.com/9Ninety/MCPNotes) ☆`37`
- Searches and edits lists in Workflowy [danield137/mcp-workflowy](https://github.com/danield137/mcp-workflowy) ☆`29`
- Searches and creates notes on a Memos server [RyoJerryYu/mcp-server-memos-py](https://github.com/RyoJerryYu/mcp-server-memos-py) ☆`21`

<a id="productivity--notion"></a>
**Notion**

- Reads and edits Notion pages as compact Markdown [suekou/mcp-notion-server](https://github.com/suekou/mcp-notion-server) ☆`925`
- Edits Notion pages, databases, comments, and files [awkoy/notion-mcp-server](https://github.com/awkoy/notion-mcp-server) ☆`186`
- Searches and updates Notion pages, databases, and comments [v-3/notion-server](https://github.com/v-3/notion-server) ☆`117`
- Reads and writes Notion as Markdown, with fewer tokens [Grey-Iris/easy-notion-mcp](https://github.com/Grey-Iris/easy-notion-mcp) ☆`57`
- Manages Notion tasks, subtasks, and databases [pbohannon/notion-api-mcp](https://github.com/pbohannon/notion-api-mcp) ☆`29`
- Lists, adds, and updates tasks on a Notion page [Badhansen/notion-mcp](https://github.com/Badhansen/notion-mcp) ☆`31`
- Creates Notion pages and builds mdBooks [Harry-027/JotDown](https://github.com/Harry-027/JotDown) ☆`24`
- Creates and updates Notion pages through Systemprompt [Ejb503/systemprompt-mcp-notion](https://github.com/Ejb503/systemprompt-mcp-notion) ☆`26`
- Calls the Notion API to read and edit pages [orbit-logistics/notion-mcp-server](https://github.com/orbit-logistics/notion-mcp-server) ☆`21`

<a id="productivity--obsidian"></a>
**Obsidian**

- Reads and edits Obsidian notes via its REST plugin [MarkusPfundstein/mcp-obsidian](https://github.com/MarkusPfundstein/mcp-obsidian) ☆`4,589`
- Reads and edits Obsidian notes, keeping unchanged frontmatter [bitbonsai/mcpvault](https://github.com/bitbonsai/mcpvault) ☆`1,773`
- Reads and edits Obsidian notes and updates backlinks [StevenStavrakis/obsidian-mcp](https://github.com/StevenStavrakis/obsidian-mcp) ☆`758`
- Edits one Obsidian section through the REST plugin [cyanheads/obsidian-mcp-server](https://github.com/cyanheads/obsidian-mcp-server) ☆`734`
- Searches and edits an Obsidian vault, with tasks and OAuth [aliasunder/vault-cortex](https://github.com/aliasunder/vault-cortex) ☆`55`
- Searches and edits Obsidian notes on disk, with no plugin [shaqmughal/seekstone](https://github.com/shaqmughal/seekstone) ☆`42`
- Searches Obsidian read-only and cites paths and note age [oomkapwn/enquire-mcp](https://github.com/oomkapwn/enquire-mcp) ☆`37`
- Reads and edits Obsidian notes, tags, links, and canvases [rps321321/obsidian-mcp-pro](https://github.com/rps321321/obsidian-mcp-pro) ☆`35`
- Searches Obsidian via the Omnisearch plugin [anpigon/mcp-server-obsidian-omnisearch](https://github.com/anpigon/mcp-server-obsidian-omnisearch) ☆`30`
- Reads markdown notes on disk without opening Obsidian [Piotr1215/mcp-obsidian](https://github.com/Piotr1215/mcp-obsidian) ☆`25`
- Builds a semantic graph over Markdown, Obsidian, and Logseq [Semiotronika/NOUZ-MCP](https://github.com/Semiotronika/NOUZ-MCP) ☆`26`
- Searches and edits an Obsidian vault, with a change feed [maxkuminov/obsidian-mcp](https://github.com/maxkuminov/obsidian-mcp) ☆`22`
- Reads and edits Obsidian notes and Bases, with no plugin [aka-kika/kika-obsidian-mcp](https://github.com/aka-kika/kika-obsidian-mcp) ☆`21`
- Reads and edits Obsidian notes on disk, by section [smith-and-web/obsidian-mcp-server](https://github.com/smith-and-web/obsidian-mcp-server) ☆`20`
- Gates Obsidian tools with auth, ACLs, and an audit log [The-40-Thieves/reliquary-tc](https://github.com/The-40-Thieves/reliquary-tc) ☆`19`
- Searches an Obsidian graph and guards remote edits [junnnnnw00/obsidian-everywhere](https://github.com/junnnnnw00/obsidian-everywhere) ☆`18`
- Searches an Obsidian vault and reads notes [louis030195/easy-obsidian-mcp](https://github.com/louis030195/easy-obsidian-mcp) ☆`19`

<a id="productivity--project-management"></a>
**Project Management**

- Parses a PRD into tasks and tracks the next step [eyaltoledano/claude-task-master](https://github.com/eyaltoledano/claude-task-master) ☆`28,666`
- Reads and edits Trello cards, lists, and checklists [delorenj/mcp-server-trello](https://github.com/delorenj/mcp-server-trello) ☆`448`
- Tracks agent projects, tasks, and notes in Neo4j [cyanheads/atlas-mcp-server](https://github.com/cyanheads/atlas-mcp-server) ☆`483`
- Reads and updates monday.com boards and items [mondaycom/mcp](https://github.com/mondaycom/mcp) ☆`442`
- Reads and manages Plane projects, cycles, and work items [makeplane/plane-mcp-server](https://github.com/makeplane/plane-mcp-server) ☆`386`
- Manages Backlog projects, issues, wiki, and Git [nulab/backlog-mcp-server](https://github.com/nulab/backlog-mcp-server) ☆`261`
- Runs Taskade projects, agents, automations, and apps [taskade/mcp](https://github.com/taskade/mcp) ☆`176`
- Reads and updates Linear issues, projects, and cycles [tacticlaunch/mcp-linear](https://github.com/tacticlaunch/mcp-linear) ☆`151`
- Searches and updates Asana tasks, projects, and tags [roychri/mcp-server-asana](https://github.com/roychri/mcp-server-asana) ☆`149`
- Reads and updates Yandex Tracker issues and queues [aikts/yandex-tracker-mcp](https://github.com/aikts/yandex-tracker-mcp) ☆`128`
- Searches and updates YouTrack issues on Server and Cloud [tonyzorin/youtrack-mcp](https://github.com/tonyzorin/youtrack-mcp) ☆`101`
- Edits Basecamp projects, to-dos, and messages [georgeantonopoulos/Basecamp-MCP-Server](https://github.com/georgeantonopoulos/Basecamp-MCP-Server) ☆`101`
- Manages Huly work items and documents [dearlordylord/huly-mcp](https://github.com/dearlordylord/huly-mcp) ☆`64`
- Manages ClickUp tasks, docs, sprints, and time [taazkareem/clickup-mcp-server](https://github.com/taazkareem/clickup-mcp-server) ☆`58`
- Puts teammates and their coding agents on one project [JoxoAI/joxo](https://github.com/JoxoAI/joxo) ☆`53`
- Reads and updates OpenProject projects and work packages [jtauschl/openproject-ce-mcp](https://github.com/jtauschl/openproject-ce-mcp) ☆`48`
- Tracks projects, epics, and tasks in a local SQLite file [spranab/saga-mcp](https://github.com/spranab/saga-mcp) ☆`45`
- Discovers and calls Procore REST API endpoints [TylerIlunga/procore-mcp-server](https://github.com/TylerIlunga/procore-mcp-server) ☆`25`
- Searches and edits Trello boards, cards, and lists [kocakli/Trello-Desktop-MCP](https://github.com/kocakli/Trello-Desktop-MCP) ☆`40`
- Manages Polarion documents, work items, and test runs [devemberx/mcp-server-polarion](https://github.com/devemberx/mcp-server-polarion) ☆`20`
- Reads and edits ClickUp tasks, docs, and checklists [nsxdavid/clickup-mcp-server](https://github.com/nsxdavid/clickup-mcp-server) ☆`43`
- Lists Plane projects and creates or updates issues [kelvin6365/plane-mcp-server](https://github.com/kelvin6365/plane-mcp-server) ☆`40`
- Manages Kanboard projects, tasks, and users [bivex/kanboard-mcp](https://github.com/bivex/kanboard-mcp) ☆`30`
- Reads and edits monday.com boards, items, and comments [Prat011/mcp-server-monday](https://github.com/Prat011/mcp-server-monday) ☆`34`
- Reads and edits ClickUp tasks, spaces, and docs [Nazruden/clickup-mcp-server](https://github.com/Nazruden/clickup-mcp-server) ☆`23`
- Breaks product work into tasks and tracks dependencies [khaoss85/mcp-orchestro](https://github.com/khaoss85/mcp-orchestro) ☆`17`

<a id="productivity--jobs"></a>
**Jobs**

- Searches jobs, tailors resumes, and tracks applications [workopia/workopia-mcp](https://github.com/workopia/workopia-mcp) ☆`297`
- Searches jobs on Indeed, LinkedIn, and Glassdoor [borgius/jobspy-mcp-server](https://github.com/borgius/jobspy-mcp-server) ☆`137`
- Lists jobs by keyword, date, and remote work [0xDAEF0F/job-searchoor](https://github.com/0xDAEF0F/job-searchoor) ☆`66`
- Builds an ATS-friendly CV, cover letter, and email [thechandanbhagat/cv-forge](https://github.com/thechandanbhagat/cv-forge) ☆`30`
- Searches jobs, tailors resumes, and submits applications [6figr-com/jobgpt-mcp-server](https://github.com/6figr-com/jobgpt-mcp-server) ☆`28`
- Searches remote jobs, salaries, and candidates [Himalayas-App/himalayas-mcp](https://github.com/Himalayas-App/himalayas-mcp) ☆`23`
- Searches public Fiverr gigs and sellers [KyuRish/mcp-server-for-fiverr-unofficial](https://github.com/KyuRish/mcp-server-for-fiverr-unofficial) ☆`18`

<a id="productivity--tasks--calendar"></a>
**Tasks & Calendar**

- Reads and edits Google Calendar events across accounts [nspady/google-calendar-mcp](https://github.com/nspady/google-calendar-mcp) ☆`1,224`
- Reads and updates Todoist tasks for an agent [todoist/todoist-mcp](https://github.com/todoist/todoist-mcp) ☆`570`
- Creates and completes Todoist tasks in plain language [abhiz123/todoist-mcp-server](https://github.com/abhiz123/todoist-mcp-server) ☆`392`
- Reads and edits events in the Mac calendar [Omar-V2/mcp-ical](https://github.com/Omar-V2/mcp-ical) ☆`337`
- Reads and edits Apple reminders and calendar events [FradSer/mcp-server-apple-events](https://github.com/FradSer/mcp-server-apple-events) ☆`251`
- Reads and edits Google Tasks from an assistant [zcaceres/gtasks-mcp](https://github.com/zcaceres/gtasks-mcp) ☆`181`
- Reads and edits TickTick and Dida365 tasks [dev-mirzabicer/ticktick-sdk](https://github.com/dev-mirzabicer/ticktick-sdk) ☆`149`
- Lists and edits CalDAV events and tasks [langmail/caldav-mcp](https://github.com/langmail/caldav-mcp) ☆`121`
- Reads and edits TickTick tasks, projects, and habits [alexarevalo9/ticktick-mcp-server](https://github.com/alexarevalo9/ticktick-mcp-server) ☆`73`
- Lists and edits Google Tasks lists and tasks [arpitbatra123/mcp-googletasks](https://github.com/arpitbatra123/mcp-googletasks) ☆`52`
- Reads and edits calendars, contacts, and tasks over DAV [PhilflowIO/dav-mcp](https://github.com/PhilflowIO/dav-mcp) ☆`51`
- Edits Todoist tasks, projects, and labels [stanislavlysenko0912/todoist-mcp-server](https://github.com/stanislavlysenko0912/todoist-mcp-server) ☆`63`
- Filters and edits TickTick tasks, projects, and tags [jen6/ticktick-mcp](https://github.com/jen6/ticktick-mcp) ☆`67`
- Reads and edits Google Calendar events [takumi0706/google-calendar-mcp](https://github.com/takumi0706/google-calendar-mcp) ☆`59`
- Reads Toggl time entries and starts timers [verygoodplugins/mcp-toggl](https://github.com/verygoodplugins/mcp-toggl) ☆`36`
- Tracks tasks kept in Markdown, JSON, or YAML [flesler/mcp-tasks](https://github.com/flesler/mcp-tasks) ☆`47`
- Lists, adds, and completes local Taskwarrior tasks [awwaiid/mcp-server-taskwarrior](https://github.com/awwaiid/mcp-server-taskwarrior) ☆`51`
- Manages Harvest time entries, projects, and clients [taiste/harvest-mcp-server](https://github.com/taiste/harvest-mcp-server) ☆`37`
- Reads TickTick, Notion, GitHub, and Obsidian tasks [renezander030/agentic-task-system](https://github.com/renezander030/agentic-task-system) ☆`19`
- Lists, creates, and completes Apple reminders [shadowfax92/apple-reminders-mcp](https://github.com/shadowfax92/apple-reminders-mcp) ☆`40`
- Reads and edits Things3 tasks, projects, and tags [urbanogardun/things3-mcp](https://github.com/urbanogardun/things3-mcp) ☆`25`
- Reads and edits lists and tasks in Microsoft To Do [MAG-Cie/mcp-microsoft-todo](https://github.com/MAG-Cie/mcp-microsoft-todo) ☆`23`
- Tracks plans and tasks stored in Valkey [jbrinkman/valkey-ai-tasks](https://github.com/jbrinkman/valkey-ai-tasks) ☆`25`
- Guides one GoalMochi goal and writes a story around it [hichana/goalstory-mcp](https://github.com/hichana/goalstory-mcp) ☆`18`
- Reads and edits Cal.com event types and bookings [Danielpeter-99/calcom-mcp](https://github.com/Danielpeter-99/calcom-mcp) ☆`19`

<a id="productivity--wiki--collaboration"></a>
**Wiki & Collaboration**

- Searches and edits Anytype objects and spaces [anyproto/anytype-mcp](https://github.com/anyproto/anytype-mcp) ☆`563`
- Edits Nextcloud notes, files, calendars, and mail [cbcoutinho/nextcloud-mcp-server](https://github.com/cbcoutinho/nextcloud-mcp-server) ☆`450`
- Searches and edits Outline documents and comments [Vortiago/mcp-outline](https://github.com/Vortiago/mcp-outline) ☆`161`
- Reads and edits pages on any MediaWiki wiki [ProfessionalWiki/MediaWiki-MCP-Server](https://github.com/ProfessionalWiki/MediaWiki-MCP-Server) ☆`157`
- Hosts a Markdown wiki that agents can read and edit [zcag/tela](https://github.com/zcag/tela) ☆`135`
- Hosts a Git-backed team wiki that people and agents edit [evergreen-it-dev/folio](https://github.com/evergreen-it-dev/folio) ☆`135`
- Writes and searches notes for people and agents [HiAi-gg/docsmint](https://github.com/HiAi-gg/docsmint) ☆`73`
- Searches a folder of Markdown posts by tag and text [lethain/library-mcp](https://github.com/lethain/library-mcp) ☆`92`
- Searches and edits Yuque documents [HenryHaoson/Yuque-MCP-Server](https://github.com/HenryHaoson/Yuque-MCP-Server) ☆`70`
- Stores agent decisions as Markdown and queues edits [knaisoma/data-olympus](https://github.com/knaisoma/data-olympus) ☆`32`
- Searches and edits MediaWiki pages from MCP or CLI [olgasafonova/mediawiki-mcp-server](https://github.com/olgasafonova/mediawiki-mcp-server) ☆`27`
- Searches files, docs, and tickets for agents [Destrayon/Connapse](https://github.com/Destrayon/Connapse) ☆`24`
- Searches and edits GROWI pages, tags, and comments [growilabs/growi-mcp-server](https://github.com/growilabs/growi-mcp-server) ☆`21`
- Reads and edits pages on a self-hosted Docmost [wisflux/docmost-local-mcp](https://github.com/wisflux/docmost-local-mcp) ☆`20`

<a id="productivity--education"></a>
**Education**

- Reads courses, grades, and files in Canvas LMS [vishalsachdev/canvas-mcp](https://github.com/vishalsachdev/canvas-mcp) ☆`356`
- Reads Brightspace grades, due dates, and files [RohanMuppa/brightspace-mcp-server](https://github.com/RohanMuppa/brightspace-mcp-server) ☆`77`
- Reads and edits EduBase exams, questions, and results [EduBase/MCP](https://github.com/EduBase/MCP) ☆`28`
- Reads ICTExam exams and gradebooks, and can publish [ictinnovations/ictexam-mcp](https://github.com/ictinnovations/ictexam-mcp) ☆`17`
- Reads SJTU schedules, grades, and library bookings [SJTU-Geek/sjtu-mcp-server](https://github.com/SJTU-Geek/sjtu-mcp-server) ☆`20`
## Research & Science

- Writes cited research reports from web and local files [assafelovic/gpt-researcher](https://github.com/assafelovic/gpt-researcher) ☆`31,325`
- Checks Lean proofs and searches theorems [oOo0oOo/lean-lsp-mcp](https://github.com/oOo0oOo/lean-lsp-mcp) ☆`590`
- Reads Overleaf projects and edits LaTeX through Git [mjyoo2/OverleafMCP](https://github.com/mjyoo2/OverleafMCP) ☆`388`
- Turns evidence into a report and reviews the draft [rrrrrredy/research-toolkit](https://github.com/rrrrrredy/research-toolkit) ☆`305`
- Runs PFC, FLAC, and other ITASCA simulations [yusong652/itasca-mcp](https://github.com/yusong652/itasca-mcp) ☆`256`
- Solves SAT, SMT, and answer-set programs [szeider/mcp-solver](https://github.com/szeider/mcp-solver) ☆`190`
- Writes a cited report for one question [reading-plus-ai/mcp-server-deep-research](https://github.com/reading-plus-ai/mcp-server-deep-research) ☆`213`
- Diagnoses machine faults from vibration evidence [LGDiMaggio/predictive-maintenance-mcp](https://github.com/LGDiMaggio/predictive-maintenance-mcp) ☆`135`
- Runs deep research via OpenAI, Gemini, Tavily, or local [pminervini/deep-research-mcp](https://github.com/pminervini/deep-research-mcp) ☆`119`
- Reads imagery and other data from public NASA APIs [ProgramComputer/NASA-MCP-server](https://github.com/ProgramComputer/NASA-MCP-server) ☆`95`
- Runs Octagon deep research across many sources [OctagonAI/octagon-deep-research-mcp](https://github.com/OctagonAI/octagon-deep-research-mcp) ☆`96`
- Queries and creates NotebookLM notebooks [Pantheon-Security/notebooklm-mcp-secure](https://github.com/Pantheon-Security/notebooklm-mcp-secure) ☆`87`
- Answers questions through the Wolfram Alpha API [SecretiveShell/MCP-wolfram-alpha](https://github.com/SecretiveShell/MCP-wolfram-alpha) ☆`76`
- Surveys a simulated spectrum and writes GNU Radio graphs [yoelbassin/gr-mcp](https://github.com/yoelbassin/gr-mcp) ☆`58`
- Reads and edits a family tree in Gramps Web [Scormave/gramps-web-mcp](https://github.com/Scormave/gramps-web-mcp) ☆`35`
- Runs YADE simulations and looks up the API [yusong652/yade-mcp](https://github.com/yusong652/yade-mcp) ☆`27`
- Builds and simulates Modelica models in ODE+ [odeplus/MCP](https://github.com/odeplus/MCP) ☆`23`
- Reads Jewish texts from the Sefaria API [Sivan22/mcp-sefaria-server](https://github.com/Sivan22/mcp-sefaria-server) ☆`35`
- Searches the web and writes a cited research report [ameeralns/DeepResearchMCP](https://github.com/ameeralns/DeepResearchMCP) ☆`27`
- Runs hosted research and enriches datasets on Parallel [parallel-web/task-mcp](https://github.com/parallel-web/task-mcp) ☆`16`
- Runs MATLAB scripts by section and inspects figures [neuromechanist/matlab-mcp-tools](https://github.com/neuromechanist/matlab-mcp-tools) ☆`19`
- Guides an agent through phased research with templates [nguyenvanduocit/research-kit](https://github.com/nguyenvanduocit/research-kit) ☆`19`
- Solves constraint models with Google OR-Tools [Jacck/mcp-ortools](https://github.com/Jacck/mcp-ortools) ☆`22`
## Sandboxing & Execution


<a id="sandboxing--execution--containers"></a>
**Containers**

- Runs code in isolated Docker containers [Automata-Labs-team/code-sandbox-mcp](https://github.com/Automata-Labs-team/code-sandbox-mcp) ☆`329`
- Runs JavaScript in ephemeral Docker containers [alfonsograziano/node-code-sandbox-mcp](https://github.com/alfonsograziano/node-code-sandbox-mcp) ☆`154`
- Runs Python, JavaScript, Bash, and Go in cloud containers [hopx-ai/mcp](https://github.com/hopx-ai/mcp) ☆`127`
- Runs code, shell, and files inside Podman or Docker [54rt1n/container-mcp](https://github.com/54rt1n/container-mcp) ☆`22`
- Runs code in Docker and returns the result [axliupore/mcp-code-runner](https://github.com/axliupore/mcp-code-runner) ☆`18`

<a id="sandboxing--execution--code-execution"></a>
**Code Execution**

- Runs untrusted workloads in fast local microVMs [superradcompany/microsandbox](https://github.com/superradcompany/microsandbox) ☆`9,593`
- Runs WebAssembly components in a Wasmtime sandbox [microsoft/wassette](https://github.com/microsoft/wassette) ☆`989`
- Runs local agents in a sandbox, with approvals and audit [sandbaseai/sandbase-harness](https://github.com/sandbaseai/sandbase-harness) ☆`643`
- Checks agent actions and resumes a run after a crash [omnirexflora-labs/omnicoreagent](https://github.com/omnirexflora-labs/omnicoreagent) ☆`256`
- Runs code snippets in many languages [formulahendry/mcp-server-code-runner](https://github.com/formulahendry/mcp-server-code-runner) ☆`240`
- Runs stateful Python on hosted machines [jamsocket/forevervm](https://github.com/jamsocket/forevervm) ☆`231`
- Runs Python in a Conda, venv, or uv environment [bazinga012/mcp_code_executor](https://github.com/bazinga012/mcp_code_executor) ☆`211`
- Runs JavaScript and TypeScript in a sandboxed V8 isolate [r33drichards/mcp-js](https://github.com/r33drichards/mcp-js) ☆`65`
- Runs Python, shell, and MCP calls in one IPython kernel [gradion-ai/ipybox](https://github.com/gradion-ai/ipybox) ☆`76`
- Lambda calculus runtime that lets an agent build tools [hungryrobot1/MCP-PIF](https://github.com/hungryrobot1/MCP-PIF) ☆`57`
- Runs YepCode processes and scripts as MCP tools [yepcode/mcp-server-js](https://github.com/yepcode/mcp-server-js) ☆`49`
- Runs Python locally with no file access [maxim-saplin/mcp_safe_local_python_executor](https://github.com/maxim-saplin/mcp_safe_local_python_executor) ☆`48`
- Runs Python in a persistent REPL session [hdresearch/mcp-python](https://github.com/hdresearch/mcp-python) ☆`45`
- A programming language designed for AI agents [Sowiedu/Edict](https://github.com/Sowiedu/Edict) ☆`16`
- Writes and runs MATLAB scripts and functions [Tsuchijo/matlab-mcp](https://github.com/Tsuchijo/matlab-mcp) ☆`39`
- Runs Python in a fresh sandbox [hileamlakB/Python-Runtime-Interpreter-MCP-Server](https://github.com/hileamlakB/Python-Runtime-Interpreter-MCP-Server) ☆`31`
- Runs sandboxed JavaScript, including HTTP calls [CharlieDigital/runjs](https://github.com/CharlieDigital/runjs) ☆`32`
- Starts throw-away databases and services in a local VM [endorhq/cli](https://github.com/endorhq/cli) ☆`26`
## Search & Extraction


<a id="search--extraction--academic-research"></a>
**Academic Research**

- Reads arXiv papers by LaTeX section and stores them [blazickjp/arxiv-mcp-server](https://github.com/blazickjp/arxiv-mcp-server) ☆`3,358`
- Searches Anna's Archive and downloads books and articles [iosifache/annas-mcp](https://github.com/iosifache/annas-mcp) ☆`1,192`
- Searches Google Scholar papers and authors [JackKuo666/Google-Scholar-MCP-Server](https://github.com/JackKuo666/Google-Scholar-MCP-Server) ☆`443`
- Searches arXiv and reads papers as Markdown [andybrandt/mcp-simple-arxiv](https://github.com/andybrandt/mcp-simple-arxiv) ☆`203`
- Searches PubMed and reads open-access full text [andybrandt/mcp-simple-pubmed](https://github.com/andybrandt/mcp-simple-pubmed) ☆`174`
- Searches arXiv and Google Scholar [adityak74/mcp-scholarly](https://github.com/adityak74/mcp-scholarly) ☆`185`
- Searches a Zotero library and reads PDF text [kujenga/zotero-mcp](https://github.com/kujenga/zotero-mcp) ☆`165`
- Reads arXiv papers from their LaTeX source [takashiishida/arxiv-latex-mcp](https://github.com/takashiishida/arxiv-latex-mcp) ☆`152`
- Lists and searches a Zotero library [kaliaboi/mcp-zotero](https://github.com/kaliaboi/mcp-zotero) ☆`165`
- Searches PubMed articles and their metadata [JackKuo666/PubMed-MCP-Server](https://github.com/JackKuo666/PubMed-MCP-Server) ☆`132`
- Searches PubMed and fetches article records [grll/pubmedmcp](https://github.com/grll/pubmedmcp) ☆`122`
- Searches papers on Semantic Scholar and Crossref [afrise/academic-search-mcp-server](https://github.com/afrise/academic-search-mcp-server) ☆`119`
- Links Zotero, Obsidian, and NotebookLM in one workspace [WenyuChiou/research-hub](https://github.com/WenyuChiou/research-hub) ☆`77`
- Searches Zotero, adds by DOI, and quotes PDF pages [oscardvs/zoteus](https://github.com/oscardvs/zoteus) ☆`77`
- Searches patents, PubMed, arXiv, and papers [patsnap/patent-literature-search-mcp](https://github.com/patsnap/patent-literature-search-mcp) ☆`90`
- Answers Wolfram Alpha queries from a Python client [akalaric/mcp-wolframalpha](https://github.com/akalaric/mcp-wolframalpha) ☆`88`
- Searches and edits a Mendeley library [pallaprolus/mendeley-mcp](https://github.com/pallaprolus/mendeley-mcp) ☆`59`
- Turns mixed references into BibTeX or CSL-JSON [HzaCode/OneCite](https://github.com/HzaCode/OneCite) ☆`68`
- Searches a local DBLP copy and exports BibTeX [szeider/mcp-dblp](https://github.com/szeider/mcp-dblp) ☆`50`
- Searches PubMed, trials, drugs, and preprints [kidzik/other-public-mcps](https://github.com/kidzik/other-public-mcps) ☆`57`
- Disambiguates OpenAlex authors and lists their papers [drAbreu/alex-mcp](https://github.com/drAbreu/alex-mcp) ☆`59`
- Searches Semantic Scholar papers and citations [smaniches/semantic-scholar-mcp](https://github.com/smaniches/semantic-scholar-mcp) ☆`34`
- Reads and edits a local Zotero 10 library [dvdsosa/zotero-native-mcp](https://github.com/dvdsosa/zotero-native-mcp) ☆`19`
- Reads PubMed, Europe PMC, drug labels, and trials [nickjlamb/pubcrawl](https://github.com/nickjlamb/pubcrawl) ☆`17`
- Searches arXiv and downloads papers as PDF [prashalruchiranga/arxiv-mcp-server](https://github.com/prashalruchiranga/arxiv-mcp-server) ☆`41`
- Searches bioRxiv and stores papers locally [JackKuo666/bioRxiv-MCP-Server](https://github.com/JackKuo666/bioRxiv-MCP-Server) ☆`27`
- Finds papers and the code repositories behind them [hbg/mcp-paperswithcode](https://github.com/hbg/mcp-paperswithcode) ☆`26`
- Searches Google Scholar over HTTP [mochow13/google-scholar-mcp](https://github.com/mochow13/google-scholar-mcp) ☆`26`
- Fetches OpenReview papers and saves PDF and JSON [anyakors/openreview-mcp-server](https://github.com/anyakors/openreview-mcp-server) ☆`18`
- Searches arXiv and exports papers in several formats [anuj0456/arxiv-mcp-server](https://github.com/anuj0456/arxiv-mcp-server) ☆`20`

<a id="search--extraction--lookups"></a>
**Lookups**

- Calculates a Bazi chart from a solar or lunar date [cantian-ai/bazi-mcp](https://github.com/cantian-ai/bazi-mcp) ☆`437`
- Searches Wikipedia and reads articles in many languages [Rudra-ravi/wikipedia-mcp](https://github.com/Rudra-ravi/wikipedia-mcp) ☆`318`
- Free-tier LLM API providers, limits and OpenAI client configs [Free LLM API Hub](https://github.com/pacocartones/free-llm-api-hub) ☆`220`
- Searches offline ZIM archives, including Wikipedia [cameronrye/openzim-mcp](https://github.com/cameronrye/openzim-mcp) ☆`173`
- Searches Discogs and edits a music collection [cswkim/discogs-mcp-server](https://github.com/cswkim/discogs-mcp-server) ☆`140`
- Searches Open Library books, authors, and covers [8enSmith/mcp-open-library](https://github.com/8enSmith/mcp-open-library) ☆`105`
- Searches USPTO patents and trademarks [riemannzeta/patent_mcp_server](https://github.com/riemannzeta/patent_mcp_server) ☆`91`
- Searches AniList anime, manga, and characters [yuna0x0/anilist-mcp](https://github.com/yuna0x0/anilist-mcp) ☆`90`
- Plans movies and TV and checks where they stream [Laksh-star/screenward](https://github.com/Laksh-star/screenward) ☆`78`
- Checks whether a domain name is available [imprvhub/mcp-domain-availability](https://github.com/imprvhub/mcp-domain-availability) ☆`64`
- Searches the Rijksmuseum collection and its images [r-huijts/rijksmuseum-mcp](https://github.com/r-huijts/rijksmuseum-mcp) ☆`74`
- Reads Quran verses, translations, and tafsir [djalal/quran-mcp-server](https://github.com/djalal/quran-mcp-server) ☆`73`
- Searches the web and reads news, markets, and sports [DappierAI/dappier-mcp](https://github.com/DappierAI/dappier-mcp) ☆`45`
- Searches the Met collection and reads artwork details [mikechao/metmuseum-mcp](https://github.com/mikechao/metmuseum-mcp) ☆`37`
- Searches and requests media in Overseerr or Seerr [jhomen368/overseerr-mcp](https://github.com/jhomen368/overseerr-mcp) ☆`32`
- Searches Wikidata and runs SPARQL queries [zzaebok/mcp-wikidata](https://github.com/zzaebok/mcp-wikidata) ☆`51`
- Checks domain names, prices, and social handles [dorukardahan/domain-search-mcp](https://github.com/dorukardahan/domain-search-mcp) ☆`28`
- Searches many museums and returns rights-checked works [cfpramod/open-museum-mcp](https://github.com/cfpramod/open-museum-mcp) ☆`17`
- Searches and posts messages in Google Chat [siva010928/multi-chat-mcp-server](https://github.com/siva010928/multi-chat-mcp-server) ☆`27`
- Finds Ticketmaster events, venues, and attractions [delorenj/mcp-server-ticketmaster](https://github.com/delorenj/mcp-server-ticketmaster) ☆`25`
- Searches Jewish texts and literature [Sivan22/mcp-otzaria-server](https://github.com/Sivan22/mcp-otzaria-server) ☆`23`
- Reads Bible verses and chapters in many translations [Trevato/bible-mcp](https://github.com/Trevato/bible-mcp) ☆`17`

<a id="search--extraction--news--content"></a>
**News & Content**

- Tracks live news, geopolitics, and infrastructure [koala73/worldmonitor](https://github.com/koala73/worldmonitor) ☆`96,162`
- Scores Chinese AI news and writes a daily digest [KKKKhazix/AIHOT](https://github.com/KKKKhazix/AIHOT) ☆`12,565`
- Reads news with impact scores and trading signals [6551Team/opennews-mcp](https://github.com/6551Team/opennews-mcp) ☆`2,455`
- Reports new AI model and product names before keyword tools [zhuyansen/new-term-radar](https://github.com/zhuyansen/new-term-radar) ☆`2,302`
- Extracts text from pages, documents, and media [lfnovo/content-core](https://github.com/lfnovo/content-core) ☆`193`
- Searches Google News and sorts articles by topic [ChanMeng666/server-google-news](https://github.com/ChanMeng666/server-google-news) ☆`133`
- Reads Hacker News stories, comments, and users [erithwik/mcp-hn](https://github.com/erithwik/mcp-hn) ☆`77`
- Reads RSS feeds and groups them by category [imprvhub/mcp-rss-aggregator](https://github.com/imprvhub/mcp-rss-aggregator) ☆`27`
- Ranks news stories by how positive they sound [VectorInstitute/mcp-goodnews](https://github.com/VectorInstitute/mcp-goodnews) ☆`48`
- Scores a news domain against a credibility dataset [aloth/cred-1](https://github.com/aloth/cred-1) ☆`20`
- Reads NewsNow headlines from many sources [ourongxing/newsnow-mcp-server](https://github.com/ourongxing/newsnow-mcp-server) ☆`35`
- Lists Hacker News stories from the site [pskill9/hn-server](https://github.com/pskill9/hn-server) ☆`40`
- Clusters world news by topic and region [pranciskus/newsmcp](https://github.com/pranciskus/newsmcp) ☆`34`
- Searches New York Times articles from the last 30 days [angheljf/nyt](https://github.com/angheljf/nyt) ☆`18`
- Reads GeekNews articles and the weekly digest [the0807/GeekNews-MCP-Server](https://github.com/the0807/GeekNews-MCP-Server) ☆`18`

<a id="search--extraction--web-search-engines"></a>
**Web Search Engines**

- Searches the web and reads pages through Exa [exa-labs/exa-mcp-server](https://github.com/exa-labs/exa-mcp-server) ☆`5,372`
- Searches the web and crawls sites through Tavily [tavily-ai/tavily-mcp](https://github.com/tavily-ai/tavily-mcp) ☆`2,546`
- Searches several engines without an API key [Aas-ee/open-webSearch](https://github.com/Aas-ee/open-webSearch) ☆`1,960`
- Searches Brave for web, news, images, and places [brave/brave-search-mcp-server](https://github.com/brave/brave-search-mcp-server) ☆`1,661`
- Searches DuckDuckGo and reads result pages [nickclyde/duckduckgo-mcp-server](https://github.com/nickclyde/duckduckgo-mcp-server) ☆`1,617`
- Searches the web through your own SearXNG [ihor-sokoliuk/mcp-searxng](https://github.com/ihor-sokoliuk/mcp-searxng) ☆`1,440`
- Searches the web locally and reads full pages [mrkrsl/web-search-mcp](https://github.com/mrkrsl/web-search-mcp) ☆`1,230`
- Scans GitHub, Hacker News, npm, and PyPI for an idea [mnemox-ai/idea-reality-mcp](https://github.com/mnemox-ai/idea-reality-mcp) ☆`841`
- Searches Kagi and reads pages as Markdown [kagisearch/kagimcp](https://github.com/kagisearch/kagimcp) ☆`589`
- Searches Google and needs no API key [pskill9/web-search](https://github.com/pskill9/web-search) ☆`471`
- Searches Tavily, Brave, Kagi, Exa, and Firecrawl [spences10/mcp-omnisearch](https://github.com/spences10/mcp-omnisearch) ☆`361`
- Runs several Google searches in one browser [jae-jae/g-search-mcp](https://github.com/jae-jae/g-search-mcp) ☆`274`
- Searches, then crawls pages to Markdown [DasDigitaleMomentum/searxNcrawl](https://github.com/DasDigitaleMomentum/searxNcrawl) ☆`207`
- Searches Google, Bing, and other engines through SerpApi [serpapi/serpapi-mcp](https://github.com/serpapi/serpapi-mcp) ☆`199`
- Searches the web and news through Search1API [superagents-lab/search1api-mcp](https://github.com/superagents-lab/search1api-mcp) ☆`177`
- Searches the web locally and ranks passages on device [nkapila6/mcpsurfr](https://github.com/nkapila6/mcpsurfr) ☆`153`
- Searches the web, social, news, and academic sources [damionrashford/RivalSearchMCP](https://github.com/damionrashford/RivalSearchMCP) ☆`143`
- Searches Brave for web, news, images, and video [mikechao/brave-search-mcp](https://github.com/mikechao/brave-search-mcp) ☆`134`
- Scrapes pages through the ScrapeGraph API [ScrapeGraphAI/scrapegraph-mcp](https://github.com/ScrapeGraphAI/scrapegraph-mcp) ☆`128`
- Searches the English and Chinese web without an API key [lennney/agent-search-mcp](https://github.com/lennney/agent-search-mcp) ☆`116`
- Searches the web through a SearXNG instance [SecretiveShell/MCP-searxng](https://github.com/SecretiveShell/MCP-searxng) ☆`131`
- Searches the web, reads pages, and checks citations [zoharbabin/web-researcher-mcp](https://github.com/zoharbabin/web-researcher-mcp) ☆`108`
- Searches Naver web, news, blogs, and shopping [isnow890/naver-search-mcp](https://github.com/isnow890/naver-search-mcp) ☆`91`
- Searches Naver blogs, news, and books [pfldy2850/py-mcp-naver](https://github.com/pfldy2850/py-mcp-naver) ☆`115`
- Searches Taobao, JD, Xiaohongshu, Zhihu, and Weibo [goesByhc/cn-scraper-mcp](https://github.com/goesByhc/cn-scraper-mcp) ☆`95`
- Asks Perplexity and returns an answer with citations [tanigami/mcp-server-perplexity](https://github.com/tanigami/mcp-server-perplexity) ☆`95`
- Searches the Wayback Machine and reads saved pages [Mearman/mcp-wayback-machine](https://github.com/Mearman/mcp-wayback-machine) ☆`71`
- Searches the web through OpenAI reasoning models [ConechoAI/openai-websearch-mcp](https://github.com/ConechoAI/openai-websearch-mcp) ☆`93`
- Searches DuckDuckGo and returns Markdown results [zhsama/duckduckgo-mcp-server](https://github.com/zhsama/duckduckgo-mcp-server) ☆`87`
- Searches Bing for web pages, news, and images [leehanchung/bing-search-mcp](https://github.com/leehanchung/bing-search-mcp) ☆`82`
- Searches Google and reads the result pages [adenot/mcp-google-search](https://github.com/adenot/mcp-google-search) ☆`71`
- Free web search and page fetching for agents. Hosted MCP, no API key required. [parallel-web/search-mcp](https://github.com/parallel-web/search-mcp) ☆`42`
- Searches private documents through Vertex AI [ubie-oss/mcp-vertexai-search](https://github.com/ubie-oss/mcp-vertexai-search) ☆`38`
- Searches SearXNG by category and reads pages [OvertliDS/mcp-searxng-enhanced](https://github.com/OvertliDS/mcp-searxng-enhanced) ☆`55`
- Queries public SearXNG instances and parses HTML [pwilkin/mcp-searxng-public](https://github.com/pwilkin/mcp-searxng-public) ☆`56`
- Searches the web, extracts pages, and reads library docs [n24q02m/wet](https://github.com/n24q02m/wet) ☆`29`
- Forwards local MCP calls to the hosted You.com server [youdotcom-oss/mcp](https://github.com/youdotcom-oss/mcp) ☆`29`
- Searches the web through the Tavily API [Tomatio13/mcp-server-tavily](https://github.com/Tomatio13/mcp-server-tavily) ☆`50`
- Searches the web and images, and reads pages as Markdown [Role1776/mcp-retrieval](https://github.com/Role1776/mcp-retrieval) ☆`24`
- Searches and summarizes Kagi with a session token [czottmann/kagi-ken-mcp](https://github.com/czottmann/kagi-ken-mcp) ☆`43`
- Web search that returns citations and a confidence score [LastSearch-HQ/lastsearch](https://github.com/LastSearch-HQ/lastsearch) ☆`20`
- MCP server for web search integration [mnhlt/WebSearch-MCP](https://github.com/mnhlt/WebSearch-MCP) ☆`43`
- A Serper MCP Server [garylab/serper-mcp-server](https://github.com/garylab/serper-mcp-server) ☆`41`
- Model Context Protocol server for the Web Access API. [usestring/string-ai-mcp](https://github.com/usestring/string-ai-mcp) ☆`17`
- Dreamwork MCP server: job search, tailored application materials [dreamworkhq/mcp](https://github.com/dreamworkhq/mcp) ☆`16`
- Web search for agents, with no API key [wd041216-bit/zero-api-key-web-search](https://github.com/wd041216-bit/zero-api-key-web-search) ☆`20`
- Domains and DNS on Porkbun, Namecheap, GoDaddy and Cloudflare [oso95/domain-suite-mcp](https://github.com/oso95/domain-suite-mcp) ☆`25`
## Security


<a id="security--identity--access"></a>
**Identity & Access**

- MCP server for interaction with Bitwarden. [bitwarden/mcp-server](https://github.com/bitwarden/mcp-server) ☆`359`
- Auth0 tenant management via natural language [auth0/auth0-mcp-server](https://github.com/auth0/auth0-mcp-server) ☆`126`
- Read secrets and manage HashiCorp Vault policies via MCP. [hashicorp/vault-mcp-server](https://github.com/hashicorp/vault-mcp-server) ☆`69`
- MCP server for Keycloak identity and access management [sshaaf/keycloak-mcp-server](https://github.com/sshaaf/keycloak-mcp-server) ☆`50`
- Keycloak user and realm management [ChristophEnglisch/keycloak-model-context-protocol](https://github.com/ChristophEnglisch/keycloak-model-context-protocol) ☆`49`
- Vaultwarden / Bitwarden MCP server for credential-aware AI agents [icoretech/warden-mcp](https://github.com/icoretech/warden-mcp) ☆`40`
- A Model-Context-Protocol (MCP) Server for Active Directory [ruudmens/Koppla](https://github.com/ruudmens/Koppla) ☆`61`
- Authenticator App for AI agents [firstorderai/authenticator_mcp](https://github.com/firstorderai/authenticator_mcp) ☆`48`
- 1Password vaults without secrets in the chat [CakeRepository/1Password-MCP](https://github.com/CakeRepository/1Password-MCP) ☆`23`
- Okta MCP Server [kapilduraphe/okta-mcp-server](https://github.com/kapilduraphe/okta-mcp-server) ☆`22`
- EntraID via Microsoft Graph API [hieuttmmo/entraid-mcp-server](https://github.com/hieuttmmo/entraid-mcp-server) ☆`41`
- Descope user management and audits [descope-sample-apps/descope-mcp-server-stdio](https://github.com/descope-sample-apps/descope-mcp-server-stdio) ☆`38`
- Secrets management for AI agents via MCP • @janeesecure [rsdouglas/janee](https://github.com/rsdouglas/janee) ☆`30`
- Stores API keys in the local keychain or an encrypted file [Jktfe/serveMyAPI](https://github.com/Jktfe/serveMyAPI) ☆`25`

<a id="security--mcp-security"></a>
**MCP Security**

- Red-team scans of agents, MCP servers and jailbreaks [Tencent/AI-Infra-Guard](https://github.com/Tencent/AI-Infra-Guard) ☆`8,082`
- Security scanner for AI agents, MCP servers and agent skills. [snyk/agent-scan](https://github.com/snyk/agent-scan) ☆`3,395`
- Damn Vulnerable MCP Server [harishsg993010/damn-vulnerable-MCP-server](https://github.com/harishsg993010/damn-vulnerable-MCP-server) ☆`1,398`
- Block risky tools, secrets and prompt injection [hashgraph-online/hol-guard](https://github.com/hashgraph-online/hol-guard) ☆`1,182`
- Scans MCP servers for security findings [cisco-ai-defense/mcp-scanner](https://github.com/cisco-ai-defense/mcp-scanner) ☆`1,165`
- Security and drift checks for OpenClaw-family agents [prompt-security/clawsec](https://github.com/prompt-security/clawsec) ☆`1,146`
- Firewall for agent traffic: HTTP, MCP and WebSocket [pipelab-org/pipelock](https://github.com/pipelab-org/pipelock) ☆`1,069`
- Security scanner for MCP servers [riseandignite/mcp-shield](https://github.com/riseandignite/mcp-shield) ☆`555`
- Manage / Proxy / Secure your MCP Servers [eqtylab/mcp-guardian](https://github.com/eqtylab/mcp-guardian) ☆`205`
- Security scanner for MCP servers [kapilduraphe/mcp-watch](https://github.com/kapilduraphe/mcp-watch) ☆`140`
- Scans MCP apps for token leaks, injection, and rogue servers [makalin/SecureMCP](https://github.com/makalin/SecureMCP) ☆`139`
- Local security tests for MCP servers [clearframes/mcp-observatory](https://github.com/clearframes/mcp-observatory) ☆`112`
- Scans agent and MCP server code and applies fixes [trustabl/agent-reliability-analyzer](https://github.com/trustabl/agent-reliability-analyzer) ☆`94`
- The open source security engine for AI agent and supply-chain trust. [garagon/aguara](https://github.com/garagon/aguara) ☆`95`
- Reviews security documents against policy and reports gaps [arthurpanhku/DocSentinel](https://github.com/arthurpanhku/DocSentinel) ☆`94`
- MCP security with real-time proxying [82ch/MCP-Dandan](https://github.com/82ch/MCP-Dandan) ☆`69`
- The Privacy Firewall for LLMs [postralai/masquerade](https://github.com/postralai/masquerade) ☆`80`
- Demo of securing MCP servers and clients with Pomerium [pomerium/mcp-app-demo](https://github.com/pomerium/mcp-app-demo) ☆`51`
- Prompts that try to push a weaker model past its limits [pollinations/chucknorris](https://github.com/pollinations/chucknorris) ☆`70`
- Inventory of agents, MCP servers and what they can reach [koda-ai-studio/agent-bom](https://github.com/koda-ai-studio/agent-bom) ☆`41`
- CyberChef encode, hash and forensics operations as tools [doublegate/CyberChef-MCP](https://github.com/doublegate/CyberChef-MCP) ☆`42`
- Tamper-evident audit log and dashboard for agent events [agentkitai/agentlens](https://github.com/agentkitai/agentlens) ☆`32`
- Block unsafe tool calls, require approval and keep an audit log [jamjet-labs/jamjet](https://github.com/jamjet-labs/jamjet) ☆`27`
- Signed hash-chained audit of coding-agent actions [SaravananJaichandar/world-model-mcp](https://github.com/SaravananJaichandar/world-model-mcp) ☆`26`
- Attest that the MCP server code is untampered [kontext-security/attestable-mcp-server](https://github.com/kontext-security/attestable-mcp-server) ☆`23`
- Perimeter checks, policy and adversarial tests for agents [mastyf-ai/mastyf.ai](https://github.com/mastyf-ai/mastyf.ai) ☆`23`
- Shared records and a signed gate on AI-written code [delimit-ai/delimit-mcp-server](https://github.com/delimit-ai/delimit-mcp-server) ☆`23`
- Python guardrails for prompt injection, PII and toxicity [Acacian/aegis](https://github.com/Acacian/aegis) ☆`19`
- Policy check on every MCP call, with identity and an audit trail [mcp-hangar/mcp-hangar](https://github.com/mcp-hangar/mcp-hangar) ☆`18`
- Block prompt injection and record why each request was blocked [cgrtml/reasongate](https://github.com/cgrtml/reasongate) ☆`19`
- Open evidence profile for MCP tool actions [Rul1an/assay](https://github.com/Rul1an/assay) ☆`17`
- Security gateway for agents and Docker [Top-Celestial-Company-Ltd/DROS-VajraClaw-Hacker](https://github.com/Top-Celestial-Company-Ltd/DROS-VajraClaw-Hacker) ☆`16`
- Guardrails on coding-agent actions, in Claude Code, MCP and CI [sgroy10/speclock](https://github.com/sgroy10/speclock) ☆`27`
- Log every GitHub Copilot MCP tool call in VS Code [borisdan/mcp-audit-extension](https://github.com/borisdan/mcp-audit-extension) ☆`27`
- Turn your AI agent into a hacker by plugging in this MCP [operantlabs/operant-mcp](https://github.com/operantlabs/operant-mcp) ☆`28`
- Scan, enforce and audit every agent tool call [agentward-ai/agentward](https://github.com/agentward-ai/agentward) ☆`19`
- A local-first secret leak prevention layer for AI coding agents [ajipurn/fida](https://github.com/ajipurn/fida) ☆`19`
- CI scanner that scores the attack surface of MCP servers [aak204/MCP-Scorecard](https://github.com/aak204/MCP-Scorecard) ☆`21`
- AIM MCP Server :: Guard and Protect your MCPs & AI Chatting [AIM-Intelligence/AIM-MCP](https://github.com/AIM-Intelligence/AIM-MCP) ☆`23`
- Scan agents, MCP servers and plugins and produce one report [elliotllliu/agent-shield](https://github.com/elliotllliu/agent-shield) ☆`17`
- Shows sample MCP security flaws for teaching [cmpxchg16/mcp-ethical-hacking](https://github.com/cmpxchg16/mcp-ethical-hacking) ☆`21`
- Limit which MCP tools an agent is allowed to call [shinzo-labs/heimdall](https://github.com/shinzo-labs/heimdall) ☆`21`

<a id="security--network--firewall"></a>
**Network & Firewall**

- Controls UniFi Network, Protect, and Access [sirkirby/unifi-mcp](https://github.com/sirkirby/unifi-mcp) ☆`1,499`
- MCP Server for OPNSense to act as IaC proxy [vespo92/OPNSenseMCP](https://github.com/vespo92/OPNSenseMCP) ☆`105`
- Drafts egress policy from a tool's sandboxed run [trustabl/agent-network-access-probe](https://github.com/trustabl/agent-network-access-probe) ☆`71`
- Remote network commands for LLMs [jsdelivr/globalping-mcp-server](https://github.com/jsdelivr/globalping-mcp-server) ☆`73`
- AI-accessible Check Point firewall and threat management. [CheckPointSW/mcp-servers](https://github.com/CheckPointSW/mcp-servers) ☆`49`
- Tailscale MCP server for managing your tailnet from AI assistants [YawLabs/tailscale-mcp](https://github.com/YawLabs/tailscale-mcp) ☆`42`
- Netbird network management [aantti/mcp-netbird](https://github.com/aantti/mcp-netbird) ☆`63`
- MCP Server for GenieACS written in Go [GeiserX/genieacs-mcp](https://github.com/GeiserX/genieacs-mcp) ☆`19`
- Ping, traceroute, nmap, DNS, TLS and HTTP checks [alpadalar/netops-mcp](https://github.com/alpadalar/netops-mcp) ☆`16`

<a id="security--pentesting--osint"></a>
**Pentesting & OSINT**

- Gives an agent a local pentest tool set [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) ☆`16,762`
- Passive OSINT checks as a CLI, an MCP server and a web UI [OpenOSINT/OpenOSINT](https://github.com/OpenOSINT/OpenOSINT) ☆`2,135`
- Autonomous pentest host for 80+ security tools [ASCIT31/Dark-Moon](https://github.com/ASCIT31/Dark-Moon) ☆`1,615`
- Markets, filings, conflict and aviation from public APIs [marc-shade/world-intel-mcp](https://github.com/marc-shade/world-intel-mcp) ☆`1,123`
- Open-source privacy testing for AI agents [yagobski/agentleak](https://github.com/yagobski/agentleak) ☆`413`
- Username, email and phone lookups with evidence [OSINT-Experts-Society/Consensus-OSINT](https://github.com/OSINT-Experts-Society/Consensus-OSINT) ☆`409`
- Maigret OSINT user account collection [w0h1v/mcp-maigret](https://github.com/w0h1v/mcp-maigret) ☆`285`
- Several OSINT tools behind one server [frishtik/osint-tools-mcp-server](https://github.com/frishtik/osint-tools-mcp-server) ☆`257`
- MCP server for Shodan - device search, IP recon, CVE intel [w0h1v/mcp-shodan](https://github.com/w0h1v/mcp-shodan) ☆`199`
- All-in-one security testing toolbox via MCP [securityfortech/secops-mcp](https://github.com/securityfortech/secops-mcp) ☆`220`
- VirusTotal API queries [w0h1v/mcp-virustotal](https://github.com/w0h1v/mcp-virustotal) ☆`158`
- Install security tools and run them in a disposable VM via MCP [26zl/cybersec-toolkit](https://github.com/26zl/cybersec-toolkit) ☆`129`
- Check whether an email showed up in a breach [XposedOrNot/XposedOrNot-API](https://github.com/XposedOrNot/XposedOrNot-API) ☆`112`
- A set of MCP servers aimed at Kali Linux [ccq1/awsome_kali_MCPServers](https://github.com/ccq1/awsome_kali_MCPServers) ☆`111`
- CVE database security queries [roadwy/cve-search_mcp](https://github.com/roadwy/cve-search_mcp) ☆`111`
- MCP server for ZoomEye network asset information [zoomeye-ai/mcp_zoomeye](https://github.com/zoomeye-ai/mcp_zoomeye) ☆`88`
- Guided OWASP ZAP scans, findings and reports [dtkmn/mcp-zap-server](https://github.com/dtkmn/mcp-zap-server) ☆`72`
- OSINT playbooks and tools for recon and threat intel [frangelbarrera/osint-agent-skills](https://github.com/frangelbarrera/osint-agent-skills) ☆`67`
- A simple POC to expose Mythic as a MCP server [xpn/mythic_mcp](https://github.com/xpn/mythic_mcp) ☆`83`
- Map an external attack surface for recon and bug bounty [MorDavid/ExternalAttacker-MCP](https://github.com/MorDavid/ExternalAttacker-MCP) ☆`79`
- DNS fuzzing for phishing detection [w0h1v/mcp-dnstwist](https://github.com/w0h1v/mcp-dnstwist) ☆`52`
- MCP Server for Burp [PortSwigger/mcp-server](https://github.com/PortSwigger/mcp-server) ☆`44`
- Shodan host lookup, CVEs and alerts [Cyreslab-AI/shodan-mcp-server](https://github.com/Cyreslab-AI/shodan-mcp-server) ☆`56`
- Security testing and vulnerability research for bug bounty [telmon95/VulneraMCP](https://github.com/telmon95/VulneraMCP) ☆`53`
- Looks up domain registration with whois [bharathvaj-ganesan/whois-mcp](https://github.com/bharathvaj-ganesan/whois-mcp) ☆`61`
- Linux security audit tool [girste/CHIHUAUDIT](https://github.com/girste/CHIHUAUDIT) ☆`56`
- Burp Suite extension that exposes the proxy to an assistant [swgee/BurpMCP](https://github.com/swgee/BurpMCP) ☆`56`
- Live reconnaissance and attack-surface mapping for agents [AynOps/AynOps](https://github.com/AynOps/AynOps) ☆`28`
- CVE records, KEV, EPSS and exploit notes [echelongraph/echelongraph-mcp](https://github.com/echelongraph/echelongraph-mcp) ☆`30`
- Azure AD ROADrecon analysis for Claude [atomicchonk/roadrecon_mcp_server](https://github.com/atomicchonk/roadrecon_mcp_server) ☆`52`
- OSINT tools with an indicator classifier [SOsintOps/claudii-exploratores](https://github.com/SOsintOps/claudii-exploratores) ☆`29`
- Run Nuclei scans with the context the model needs [addcontent/nuclei-mcp](https://github.com/addcontent/nuclei-mcp) ☆`52`
- An MCP server to let AI agents control Intruder [intruder-io/intruder-mcp](https://github.com/intruder-io/intruder-mcp) ☆`25`
- Audits smart-home devices on the local network [emirmrkaljevic/iotaudit](https://github.com/emirmrkaljevic/iotaudit) ☆`19`
- Checks whether many domain names are registered [bingal/FastDomainCheck-MCP-Server](https://github.com/bingal/FastDomainCheck-MCP-Server) ☆`40`
- Was I hit by an npm supply-chain attack [mopanc/depguard](https://github.com/mopanc/depguard) ☆`16`
- MobSF APK and IPA security scanning [pullkitsan/mobsf-mcp-server](https://github.com/pullkitsan/mobsf-mcp-server) ☆`24`
- Reads MalwareBazaar threat reports and sample metadata [mytechnotalent/MalwareBazaar_MCP](https://github.com/mytechnotalent/MalwareBazaar_MCP) ☆`32`
- Tellix conversational recon interface [nickpending/mcp-recon](https://github.com/nickpending/mcp-recon) ☆`31`
- Query Shodan for host and search reconnaissance [ADEOSec/mcp-shodan](https://github.com/ADEOSec/mcp-shodan) ☆`27`
- Run Hashcat cracking jobs in natural language [MorDavid/Hashcat-MCP](https://github.com/MorDavid/Hashcat-MCP) ☆`27`
- Clearfront OSINT: free, open-source AI OSINT agent [scottmartinanderson/clearfront](https://github.com/scottmartinanderson/clearfront) ☆`16`
- Drives OWASP ZAP scans from an agent [ajtazer/ZAP-MCP](https://github.com/ajtazer/ZAP-MCP) ☆`23`
- CVE intelligence from NVD, MITRE, GitHub [gnlds/mcp-cve-intelligence-server-lite](https://github.com/gnlds/mcp-cve-intelligence-server-lite) ☆`20`
- Security tests against backend APIs [ricauts/CyberMCP](https://github.com/ricauts/CyberMCP) ☆`17`
- MCP server for Shodan search and host data [Hexix23/shodan-mcp](https://github.com/Hexix23/shodan-mcp) ☆`16`

<a id="security--reverse-engineering"></a>
**Reverse Engineering**

- Local CLI and MCP server for agent-assisted reverse engineering. [morluto/rea](https://github.com/morluto/rea) ☆`510,186`
- IDA Pro reverse engineering with AI [mrexodia/ida-pro-mcp](https://github.com/mrexodia/ida-pro-mcp) ☆`13,869`
- MCP Server for Ghidra [LaurieWired/GhidraMCP](https://github.com/LaurieWired/GhidraMCP) ☆`12,393`
- Plugin for JADX to integrate MCP server [zinja-coder/jadx-ai-mcp](https://github.com/zinja-coder/jadx-ai-mcp) ☆`3,119`
- Model Context Protocol for WinDbg. [svnscha/mcp-windbg](https://github.com/svnscha/mcp-windbg) ☆`1,699`
- Ghidra, Frida, x64dbg, Rizin, and YARA in one lab [LING71671/open-reverselab](https://github.com/LING71671/open-reverselab) ☆`1,445`
- Reverse-engineering help inside Ghidra [cyberkaida/reverse-engineering-assistant](https://github.com/cyberkaida/reverse-engineering-assistant) ☆`1,022`
- MCP server for JADX-AI Plugin [zinja-coder/jadx-mcp-server](https://github.com/zinja-coder/jadx-mcp-server) ☆`881`
- An native MCP server extension for Ghidra [symgraph/GhidrAssistMCP](https://github.com/symgraph/GhidrAssistMCP) ☆`830`
- APK Tool for Android reverse engineering [zinja-coder/apktool-mcp-server](https://github.com/zinja-coder/apktool-mcp-server) ☆`724`
- Model Context Protocol for x64dbg & x32dbg [Wasdubya/x64dbgMCP](https://github.com/Wasdubya/x64dbgMCP) ☆`617`
- Binary Ninja plugin for LLM integration [fosdickio/binary_ninja_mcp](https://github.com/fosdickio/binary_ninja_mcp) ☆`495`
- MCP stdio server for frida [dnakov/frida-mcp](https://github.com/dnakov/frida-mcp) ☆`513`
- MCP stdio server for radare2 [radareorg/radare2-mcp](https://github.com/radareorg/radare2-mcp) ☆`399`
- IDA Pro plugin that serves an MCP endpoint [taida957789/ida-mcp-server-plugin](https://github.com/taida957789/ida-mcp-server-plugin) ☆`190`
- Active Socket based MCP Server for Ghidra [13bm/GhidraMCP](https://github.com/13bm/GhidraMCP) ☆`151`
- Kernel debugging in WinDbg, driven from the editor [NadavLor/windbg-ext-mcp](https://github.com/NadavLor/windbg-ext-mcp) ☆`119`
- Live access to code decompiled in jadx [mobilehackinglab/jadx-mcp-plugin](https://github.com/mobilehackinglab/jadx-mcp-plugin) ☆`108`
- Reverse-engineer a binary inside IDA Pro [fdrechsler/mcp-server-idapro](https://github.com/fdrechsler/mcp-server-idapro) ☆`103`
- Talk to a Binary Ninja database from a model [Invoke-RE/binja-lattice-mcp](https://github.com/Invoke-RE/binja-lattice-mcp) ☆`67`
- Analyzes a binary in headless IDA Pro [cnitlrt/headless-ida-mcp-server](https://github.com/cnitlrt/headless-ida-mcp-server) ☆`45`
- Another™ MCP Server for Binary Ninja with superpower [MCPPhalanx/binaryninja-mcp](https://github.com/MCPPhalanx/binaryninja-mcp) ☆`54`
- This repo hosts an MCP server for volatility3.x [Gaffx/volatility-mcp](https://github.com/Gaffx/volatility-mcp) ☆`54`
- Self-hosted reverse-engineering workspace API [boy-offi9-inc/hexforge-gateway](https://github.com/boy-offi9-inc/hexforge-gateway) ☆`17`
- Reverse-engineers binaries through Cutter [ap425q/CutterMCP](https://github.com/ap425q/CutterMCP) ☆`33`
- MCP server for decompiling Java .class files to source [idachev/mcp-javadc](https://github.com/idachev/mcp-javadc) ☆`22`
- Analyze an iPhone or iPad filesystem [RLabs-Inc/ios-forensics-mcp](https://github.com/RLabs-Inc/ios-forensics-mcp) ☆`21`

<a id="security--siem--secops"></a>
**SIEM & SecOps**

- Low-code honeypot with AI virtualization [beelzebub-labs/beelzebub](https://github.com/beelzebub-labs/beelzebub) ☆`2,316`
- Chronicle and Mandiant tools for detection and response [google/mcp-security](https://github.com/google/mcp-security) ☆`557`
- BloodHound integration with AI through MCP [MorDavid/BloodHound-MCP-AI](https://github.com/MorDavid/BloodHound-MCP-AI) ☆`387`
- CrowdStrike Falcon security analysis [CrowdStrike/falcon-mcp](https://github.com/CrowdStrike/falcon-mcp) ☆`296`
- MCP Server for Wazuh SIEM [gbrigandi/mcp-server-wazuh](https://github.com/gbrigandi/mcp-server-wazuh) ☆`243`
- Parse, lint and evaluate Sigma detection rules [timescale/rsigma](https://github.com/timescale/rsigma) ☆`208`
- Active Directory questions against BloodHound [stevenyu113228/BloodHound-MCP](https://github.com/stevenyu113228/BloodHound-MCP) ☆`165`
- Detections, alerts, and log queries [panther-labs/mcp-panther](https://github.com/panther-labs/mcp-panther) ☆`50`
- Read-only audit of a Supabase project for risky settings [Farenhytee/database-sentinel](https://github.com/Farenhytee/database-sentinel) ☆`52`
- Triages leaked-secret incidents and assigns the fix [GitGuardian/ggmcp](https://github.com/GitGuardian/ggmcp) ☆`44`
- CyberChef API MCP Server [slouchd/cyberchef-api-mcp-server](https://github.com/slouchd/cyberchef-api-mcp-server) ☆`44`
- MCP server for security auditing [qianniuspace/mcp-security-audit](https://github.com/qianniuspace/mcp-security-audit) ☆`59`
- Indicators, reports and threat actors in OpenCTI [zxzinn/opencti-mcp](https://github.com/zxzinn/opencti-mcp) ☆`44`
- This is a repository to experiment with MCP for security [fr0gger/MCP_Security](https://github.com/fr0gger/MCP_Security) ☆`52`
- MCP Server for Contrast Security [Contrast-Security-OSS/mcp-contrast](https://github.com/Contrast-Security-OSS/mcp-contrast) ☆`24`
- MCP server for controlling and accessing a video surveillance system [jyjune/mcp_vms](https://github.com/jyjune/mcp_vms) ☆`17`
- Interface to OTX feeds and threat intel. [mrwadams/otx-mcp](https://github.com/mrwadams/otx-mcp) ☆`21`
- MCP Server for Cortex [gbrigandi/mcp-server-cortex](https://github.com/gbrigandi/mcp-server-cortex) ☆`17`
- MCP Server for TheHive [gbrigandi/mcp-server-thehive](https://github.com/gbrigandi/mcp-server-thehive) ☆`16`
## Social Media


<a id="social-media--twitterx"></a>
**Twitter/X**

- Scrape and automate X without paying for the API [nirholas/XActions](https://github.com/nirholas/XActions) ☆`702`
- Post and search on Twitter [EnesCinr/twitter-mcp](https://github.com/EnesCinr/twitter-mcp) ☆`413`
- X/Twitter search, profiles, posting, and media download [Xquik-dev/x-twitter-scraper](https://github.com/Xquik-dev/x-twitter-scraper) ☆`240`
- Twitter interaction via MCP [adhikasp/mcp-twikit](https://github.com/adhikasp/mcp-twikit) ☆`237`
- Read X profiles, inboxes and posts without an X API key [ihuzaifashoukat/x-use](https://github.com/ihuzaifashoukat/x-use) ☆`192`
- Create and publish posts on X [vidhupv/x-mcp](https://github.com/vidhupv/x-mcp) ☆`61`
- MCP server to post on x.com with OAuth v1 and v2 [mbelinky/x-mcp-server](https://github.com/mbelinky/x-mcp-server) ☆`24`

<a id="social-media--reddit"></a>
**Reddit**

- Clean Reddit data: posts, search, users [karanb192/reddit-mcp-buddy](https://github.com/karanb192/reddit-mcp-buddy) ☆`934`
- Fetch and analyze Reddit posts and comments [adhikasp/mcp-reddit](https://github.com/adhikasp/mcp-reddit) ☆`448`
- Reddit research with structured insights [dialog-tools/reddit-research-mcp](https://github.com/dialog-tools/reddit-research-mcp) ☆`293`

<a id="social-media--instagram"></a>
**Instagram**

- Instagram Direct messages MCP [trypeggy/instagram_dm_mcp](https://github.com/trypeggy/instagram_dm_mcp) ☆`195`
- Instagram, Threads and other Meta platform APIs [mikusnuz/meta-mcp](https://github.com/mikusnuz/meta-mcp) ☆`43`

<a id="social-media--tiktok"></a>
**TikTok**

- Model Context Protocol (MCP) with TikTok integration [Seym0n/tiktok-mcp](https://github.com/Seym0n/tiktok-mcp) ☆`217`

<a id="social-media--linkedin"></a>
**LinkedIn**

- Search LinkedIn people, companies and jobs [eliasbiondo/linkedin-mcp-server](https://github.com/eliasbiondo/linkedin-mcp-server) ☆`230`
- LinkedIn account control and data retrieval [Linked-API/linkedapi-mcp](https://github.com/Linked-API/linkedapi-mcp) ☆`72`
- LinkedIn data access [anysiteio/anysite-mcp-server](https://github.com/anysiteio/anysite-mcp-server) ☆`65`
- HeyLead: AI agent for LinkedIn outreach [D4umak/linkedin-outreach-mcp](https://github.com/D4umak/linkedin-outreach-mcp) ☆`17`
- LinkedIn content analysis and posting [ertiqah/linkedin-mcp-runner](https://github.com/ertiqah/linkedin-mcp-runner) ☆`30`
- Drive LinkedHelper LinkedIn outreach from an assistant [alexey-pelykh/lhremote](https://github.com/alexey-pelykh/lhremote) ☆`23`

<a id="social-media--china-platforms"></a>
**China Platforms**

- MCP for xiaohongshu.com [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) ☆`17,906`
- MCP server for accessing RedNote(XiaoHongShu, xhs). [iFurySt/RedNote-MCP](https://github.com/iFurySt/RedNote-MCP) ☆`1,139`
- Bilibili video search MCP service [34892002/bilibili-mcp-js](https://github.com/34892002/bilibili-mcp-js) ☆`199`
- MCP server for Bilibili [XZXZZX-Ai/bilibili-mcp](https://github.com/XZXZZX-Ai/bilibili-mcp) ☆`59`

<a id="social-media--multi"></a>
**Multi**

- Create, adapt, schedule and track social posts [getopenpost/openpost](https://github.com/getopenpost/openpost) ☆`1,271`
- Facebook posts, comments, insights automation [HagaiHen/facebook-mcp-server](https://github.com/HagaiHen/facebook-mcp-server) ☆`242`
- Publish video to TikTok, Reels, Shorts, X and Facebook [taisly/agent](https://github.com/taisly/agent) ☆`216`
- Social media agent skills and MCP config [ScrapeAtlas/social-media-agent-skills](https://github.com/ScrapeAtlas/social-media-agent-skills) ☆`130`
- Draft Substack posts, Notes and consented subscriber tasks [conorbronsdon/substack-mcp](https://github.com/conorbronsdon/substack-mcp) ☆`57`
- Schedule posts on 30-plus networks, with an API and SDK [lumizone/postsider](https://github.com/lumizone/postsider) ☆`41`
- MCP server for Product Hunt data access [jaipandya/producthunt-mcp-server](https://github.com/jaipandya/producthunt-mcp-server) ☆`57`
- Schedule posts across social networks [AstaBlackClove/posthive](https://github.com/AstaBlackClove/posthive) ☆`32`
- Model Context Protocol (MCP) server for Upload-Post [Upload-Post/upload-post-mcp](https://github.com/Upload-Post/upload-post-mcp) ☆`24`
- Read and post on VK through its API [bulatko/vk-mcp-server](https://github.com/bulatko/vk-mcp-server) ☆`20`
- Fediverse browsing and interaction via ActivityPub [cameronrye/activitypub-mcp](https://github.com/cameronrye/activitypub-mcp) ☆`17`
- Nostr posting and interaction [AbdelStark/nostr-mcp](https://github.com/AbdelStark/nostr-mcp) ☆`39`
- The MCP for macrocosmos subnets. [macrocosm-os/macrocosmos-mcp](https://github.com/macrocosm-os/macrocosmos-mcp) ☆`29`
- Bluesky MCP server [laulauland/bluesky-context-server](https://github.com/laulauland/bluesky-context-server) ☆`35`
- Bridge Substack writings to Claude [jonathan-politzki/mcp-writer-substack](https://github.com/jonathan-politzki/mcp-writer-substack) ☆`34`
- A Bluesky MCP [gwbischof/bluesky-social-mcp](https://github.com/gwbischof/bluesky-social-mcp) ☆`17`
## Sports


<a id="sports--odds"></a>
**Odds**

- Live tennis scores, odds and model win probabilities [livetennisapi/livetennisapi-mcp](https://github.com/livetennisapi/livetennisapi-mcp) ☆`125`
- Scores, stats and odds from many sports APIs [lacausecrypto/mcp-sports-hub](https://github.com/lacausecrypto/mcp-sports-hub) ☆`47`
- Scores, odds and stats from many sports-data providers [DanielTomaro13/sportsdata-mcp](https://github.com/DanielTomaro13/sportsdata-mcp) ☆`45`

<a id="sports--fitness"></a>
**Fitness**

- Strava fitness data integration [r-huijts/strava-mcp](https://github.com/r-huijts/strava-mcp) ☆`516`
- Workouts and fitness metrics from TrainingPeaks [JamsusMaximus/trainingpeaks-mcp](https://github.com/JamsusMaximus/trainingpeaks-mcp) ☆`221`
- Read training data from a Suunto watch [googlarz/suunto-mcp](https://github.com/googlarz/suunto-mcp) ☆`44`
- MCP server with Strava OAuth on Cloudflare Workers [kw510/strava-mcp](https://github.com/kw510/strava-mcp) ☆`26`
- MCP server for Strava API integration [tomekkorbak/strava-mcp-server](https://github.com/tomekkorbak/strava-mcp-server) ☆`25`

<a id="sports--sports"></a>
**Sports**

- Fantasy Premier League MCP Server [rishijatia/fantasy-pl-mcp](https://github.com/rishijatia/fantasy-pl-mcp) ☆`81`
- ESPN fantasy drafts and lineups, with limits [krmisystems/fantasy-football-manager](https://github.com/krmisystems/fantasy-football-manager) ☆`48`
- MCP server for MLB baseball statistics [guillochon/mlb-api-mcp](https://github.com/guillochon/mlb-api-mcp) ☆`59`
- Matches, venues and city guides for the 2026 FIFA World Cup [jordanlyall/wc26-mcp](https://github.com/jordanlyall/wc26-mcp) ☆`33`
- Official TypeScript & Python SDKs + MCP integration [lumifyai/settlesports](https://github.com/lumifyai/settlesports) ☆`21`
- Python package and CLI for MultiViewer For F1 [RobSpectre/mvf1](https://github.com/RobSpectre/mvf1) ☆`20`
- Advanced Intervals.icu MCP server for ChatGPT & Claude [futureweb/intervals-mcp-server](https://github.com/futureweb/intervals-mcp-server) ☆`19`
- Real-time football data [yeonupark/mcp-soccer-data](https://github.com/yeonupark/mcp-soccer-data) ☆`40`
- MCP server exposing the free SportScore sports-data API [Backspace-me/sportscore-mcp](https://github.com/Backspace-me/sportscore-mcp) ☆`16`
- MCP server for NBA, NFL, MLB sports data [mikechao/balldontlie-mcp](https://github.com/mikechao/balldontlie-mcp) ☆`26`
- An MCP server enabling CFBD API queries within Claude Desktop. [lenwood/cfbd-mcp-server](https://github.com/lenwood/cfbd-mcp-server) ☆`27`
- MCP server for professional cycling data from FirstCycling [r-huijts/firstcycling-mcp](https://github.com/r-huijts/firstcycling-mcp) ☆`18`
- Australian Football League data from Squiggle [willvelida/mcp-afl-server](https://github.com/willvelida/mcp-afl-server) ☆`18`
## Text-to-Speech

- Natural voice conversations with Claude Code [mbailey/voicemode](https://github.com/mbailey/voicemode) ☆`1,545`
- ElevenLabs text-to-speech generation [mamertofabian/elevenlabs-mcp-server](https://github.com/mamertofabian/elevenlabs-mcp-server) ☆`119`
- Kokoro Text to Speech (TTS) MCP Server [mberg/kokoro-tts-mcp](https://github.com/mberg/kokoro-tts-mcp) ☆`83`
- Hear how developers pronounce kubectl, nginx and other terms [anzy-renlab-ai/pronounce](https://github.com/anzy-renlab-ai/pronounce) ☆`57`
- The official Cartesia MCP Server [cartesia-ai/cartesia-mcp](https://github.com/cartesia-ai/cartesia-mcp) ☆`21`
- Spoken feedback while Claude Code works [ybouhjira/claude-code-tts](https://github.com/ybouhjira/claude-code-tts) ☆`21`
- Text-to-speech through the Fish Audio API [da-okazaki/mcp-fish-audio-server](https://github.com/da-okazaki/mcp-fish-audio-server) ☆`17`
- MCP server for macOS text-to-speech functionality [bmorphism/say-mcp-server](https://github.com/bmorphism/say-mcp-server) ☆`20`
## Translation

- MCP server for Lingo localization platform [lingodotdev/lingo.dev](https://github.com/lingodotdev/lingo.dev) ☆`5,394`
- Markdown formatting and translation to Chinese [caol64/wenyan-mcp](https://github.com/caol64/wenyan-mcp) ☆`1,380`
- MCP server for Intlayer internationalization [aymericzip/intlayer](https://github.com/aymericzip/intlayer) ☆`879`
- Translation with DeepL API [DeepL/deepl-mcp-server](https://github.com/DeepL/deepl-mcp-server) ☆`125`
- Lara Translate API with language detection [translated/lara-mcp](https://github.com/translated/lara-mcp) ☆`100`
- Manage Weblate projects, components, and translations [mmntm/weblate-mcp](https://github.com/mmntm/weblate-mcp) ☆`24`
## Travel & Transport


<a id="travel--transport--flights"></a>
**Flights**

- Flight and hotel search and booking, with a reliability history [LetsFG/LetsFG](https://github.com/LetsFG/LetsFG) ☆`2,350`
- Variflight services implementation [variflight/variflight-mcp](https://github.com/variflight/variflight-mcp) ☆`35`
- MCP for AviationStack API - real-time flight data [Pradumnasaraf/aviationstack-mcp](https://github.com/Pradumnasaraf/aviationstack-mcp) ☆`31`
- Model Context Protocol server for Flight Tracking [sunsetcoder/flightradar24-mcp-server](https://github.com/sunsetcoder/flightradar24-mcp-server) ☆`48`
- MCP Server for Google Flights !! [smamidipaka6/flights-mcp-server](https://github.com/smamidipaka6/flights-mcp-server) ☆`30`
- Plan flights with the fast-flights API [salamentic/google-flights-mcp](https://github.com/salamentic/google-flights-mcp) ☆`23`

<a id="travel--transport--transit"></a>
**Transit**

- Search train tickets on 12306 [Joooook/12306-mcp](https://github.com/Joooook/12306-mcp) ☆`2,582`
- MCP server for Dutch Railways (NS) travel information [r-huijts/ns-mcp-server](https://github.com/r-huijts/ns-mcp-server) ☆`66`
- MCP server for Chelaile realtime bus data [PeanutSplash/chelaile-mcp](https://github.com/PeanutSplash/chelaile-mcp) ☆`50`
- Trains, seats, live status and delays on Indian Railways [amith-vp/indian-railway-mcp](https://github.com/amith-vp/indian-railway-mcp) ☆`28`

<a id="travel--transport--travel"></a>
**Travel**

- Searches Airbnb listings from a local MCP server [openbnb-org/mcp-server-airbnb](https://github.com/openbnb-org/mcp-server-airbnb) ☆`583`
- Build and edit a Wanderlog trip itinerary [shaikhspeare/wanderlog-mcp](https://github.com/shaikhspeare/wanderlog-mcp) ☆`204`
- MCP server for Tripadvisor location data and reviews [pab1it0/tripadvisor-mcp](https://github.com/pab1it0/tripadvisor-mcp) ☆`65`
- Amadeus MCP(Model Context Protocol) Server [donghyun-chae/mcp-amadeus](https://github.com/donghyun-chae/mcp-amadeus) ☆`61`
- Award Travel Finder MCP server [AwardTravelFinder/mcp](https://github.com/AwardTravelFinder/mcp) ☆`22`
- US National Parks info via NPS API [KyrieTangSheng/mcp-server-nationalparks](https://github.com/KyrieTangSheng/mcp-server-nationalparks) ☆`41`
- Virtual traveler library for MCP [mfukushim/map-traveler-mcp](https://github.com/mfukushim/map-traveler-mcp) ☆`24`
- Search campgrounds, check availability, and book campsites [campertunity/mcp-server](https://github.com/campertunity/mcp-server) ☆`17`
## Web Scraping


<a id="web-scraping--crawl"></a>
**Crawl**

- Web scraping and search for LLM clients [firecrawl/firecrawl-mcp-server](https://github.com/firecrawl/firecrawl-mcp-server) ☆`8,135`
- Local web search, fetch and crawl, with no API key [KnockOutEZ/wigolo](https://github.com/KnockOutEZ/wigolo) ☆`5,748`
- Local web scraper and crawler with a CLI, REST API and MCP server [0xMassi/webclaw](https://github.com/0xMassi/webclaw) ☆`2,527`
- Rust scraper, crawler and search API, with a Firecrawl-like API [fastcrw/crw](https://github.com/fastcrw/crw) ☆`1,413`
- Web crawler data and archives connection [pragmar/mcp-server-webcrawl](https://github.com/pragmar/mcp-server-webcrawl) ☆`47`
- Crawl pages and hand the text to an assistant [laurentvv/crawl4ai-mcp-llm](https://github.com/laurentvv/crawl4ai-mcp-llm) ☆`46`
- MCP server connecting AI agents with real-time web data [crawlbase/crawlbase-mcp](https://github.com/crawlbase/crawlbase-mcp) ☆`61`
- Live web scrape, crawl, batch extract, and search [olostep/olostep-mcp-server](https://github.com/olostep/olostep-mcp-server) ☆`25`
- Acrawl - LLM-powered web crawler [Mingye-Lu/AgenticCrawler](https://github.com/Mingye-Lu/AgenticCrawler) ☆`23`
- Local scrape, search and crawl, with a Firecrawl fallback [andyliszewski/webcrawl-mcp](https://github.com/andyliszewski/webcrawl-mcp) ☆`16`
- Self-hosted scrape, crawl, search and monitor, with no API key [SanggonBoy/PyreCrawl](https://github.com/SanggonBoy/PyreCrawl) ☆`27`

<a id="web-scraping--scraping"></a>
**Scraping**

- Python scraper based on AI [ScrapeGraphAI/Scrapegraph-ai](https://github.com/ScrapeGraphAI/Scrapegraph-ai) ☆`33,227`
- Self-hosted Douyin and TikTok download API [Evil0ctal/Douyin_TikTok_Download_API](https://github.com/Evil0ctal/Douyin_TikTok_Download_API) ☆`22,155`
- MCP server for Apify web scraping and data extraction [apify/apify-mcp-server](https://github.com/apify/apify-mcp-server) ☆`22,397`
- All-in-one public web access solution [brightdata/brightdata-mcp](https://github.com/brightdata/brightdata-mcp) ☆`2,814`
- AgentQL data extraction integration [tinyfish-io/agentql-mcp](https://github.com/tinyfish-io/agentql-mcp) ☆`185`
- Fast webpage to markdown conversion [just-every/mcp-read-website-fast](https://github.com/just-every/mcp-read-website-fast) ☆`164`
- Scrapeless Mcp Server [scrapeless-ai/scrapeless-mcp-server](https://github.com/scrapeless-ai/scrapeless-mcp-server) ☆`171`
- Access bot-protected websites [cyberchitta/scrapling-fetch-mcp](https://github.com/cyberchitta/scrapling-fetch-mcp) ☆`131`
- Fast webpage screenshots for LLMs [just-every/mcp-screenshot-website-fast](https://github.com/just-every/mcp-screenshot-website-fast) ☆`112`
- Official Oxylabs MCP integration [oxylabs/oxylabs-mcp](https://github.com/oxylabs/oxylabs-mcp) ☆`107`
- Video and web scraping for Claude [supadata-ai/mcp](https://github.com/supadata-ai/mcp) ☆`68`
- Query table from some websites, support MCP [wukan1986/mcp_query_table](https://github.com/wukan1986/mcp_query_table) ☆`61`
- Scrape sites, search and shops into structured results [Decodo/mcp-server](https://github.com/Decodo/mcp-server) ☆`46`
- MCP server for AI-powered web scraping [webscraping-ai/webscraping-ai-mcp-server](https://github.com/webscraping-ai/webscraping-ai-mcp-server) ☆`44`
- Reports proxy pool health and starts approved proxy checks [DavidVoitenko/proxy-workbench](https://github.com/DavidVoitenko/proxy-workbench) ☆`34`
- Unblock, scrape, and search tools for MCP clients [puremd/puremd-mcp](https://github.com/puremd/puremd-mcp) ☆`60`
- Save a web page as markdown for the editor [dazeb/markdown-downloader](https://github.com/dazeb/markdown-downloader) ☆`57`
- MCP server for webpage screenshot capture [ananddtyagi/webpage-screenshot-mcp](https://github.com/ananddtyagi/webpage-screenshot-mcp) ☆`54`
- Reads pages and search results locally, past anti-bot checks [illien-dev/svipall](https://github.com/illien-dev/svipall) ☆`24`
- Fetch a URL as clean markdown, using real browser cookies [MikkoParkkola/nab](https://github.com/MikkoParkkola/nab) ☆`20`
- MCP server for using ScrAPI to scrape web pages. [DevEnterpriseSoftware/scrapi-mcp](https://github.com/DevEnterpriseSoftware/scrapi-mcp) ☆`19`
- Fetch a page as HTML, JSON, markdown or plain text [tokenizin-agency/mcp-npx-fetch](https://github.com/tokenizin-agency/mcp-npx-fetch) ☆`42`
- Scrape Google, Amazon, Zillow, and other sites as JSON [HasData/hasdata-mcp](https://github.com/HasData/hasdata-mcp) ☆`17`
- Browse Gopher and Gemini sites [cameronrye/gopher-mcp](https://github.com/cameronrye/gopher-mcp) ☆`16`
- Screenshots of Mac windows the user has approved [rohanrav/screeny](https://github.com/rohanrav/screeny) ☆`18`
## E-Commerce

- Shopify API for Claude and Cursor [GeLi2001/shopify-mcp](https://github.com/GeLi2001/shopify-mcp) ☆`254`
- .NET reference store with semantic search and reasoning [Azure-Samples/eShopLite](https://github.com/Azure-Samples/eShopLite) ☆`172`
- Shop groceries on Rohlik Group platforms [tomaspavlin/rohlik-mcp](https://github.com/tomaspavlin/rohlik-mcp) ☆`121`
- Search Facebook Marketplace, eBay and Depop [jlsookiki/secondhand-mcp](https://github.com/jlsookiki/secondhand-mcp) ☆`119`
- Reads merchant data from Chinese commerce platforms [TonyWang-hub/mcp-cn-commerce](https://github.com/TonyWang-hub/mcp-cn-commerce) ☆`118`
- Wildberries, Ozon, Yandex Market and Avito seller data [ilyautov/marketplaces-mcp-ru](https://github.com/ilyautov/marketplaces-mcp-ru) ☆`83`
- Prices at Migros, Coop, Aldi, Denner and Lidl [nicktcode/swissgroceries-mcp](https://github.com/nicktcode/swissgroceries-mcp) ☆`55`
- Order Yandex Lavka groceries, after you confirm [Dudude-bit/yandex-lavka-mcp](https://github.com/Dudude-bit/yandex-lavka-mcp) ☆`32`
- Marketplace research, product images and video [nexscope-ai/nexscope-ecommerce-api](https://github.com/nexscope-ai/nexscope-ecommerce-api) ☆`20`
- Reads a public WooCommerce catalog and its pages [iOSDevSK/mcp-for-woocommerce](https://github.com/iOSDevSK/mcp-for-woocommerce) ☆`16`
- Seller and ads APIs for an Ozon shop [PCDCK/ozon-mcp](https://github.com/PCDCK/ozon-mcp) ☆`29`
- Adobe Commerce Dev MCP Server [rafaelstz/adobe-commerce-dev-mcp](https://github.com/rafaelstz/adobe-commerce-dev-mcp) ☆`27`
- MCP server for local life services in Greater China and Asia [arthurpanhku/DragonMCP](https://github.com/arthurpanhku/DragonMCP) ☆`22`
- MCP server for DoorDash delivery service integration [JordanDalton/DoorDash-MCP-Server](https://github.com/JordanDalton/DoorDash-MCP-Server) ☆`24`
- Search Coupang products, compare prices and see rocket delivery [uju777/coupang-mcp](https://github.com/uju777/coupang-mcp) ☆`19`
## Legal

- MCP server for Korean statutes, precedents and ordinances [chrisryugj/korean-law-mcp](https://github.com/chrisryugj/korean-law-mcp) ☆`3,049`
- Grounded lookup of Indonesian laws [ilhamfp/pasal](https://github.com/ilhamfp/pasal) ☆`295`
- Query Taiwan court rulings and statutes over MCP [lawchat-oss/mcp-taiwan-legal-db](https://github.com/lawchat-oss/mcp-taiwan-legal-db) ☆`241`
- Legal workspace for documents, reviewable edits and sources [AI-WorkDeck/aiworkdeck](https://github.com/AI-WorkDeck/aiworkdeck) ☆`204`
- An MCP server for German legal codes [ayunis-core/ayunis-legal-mcp](https://github.com/ayunis-core/ayunis-legal-mcp) ☆`91`
- Starter skills from Anthropic's legal webinar [sboghossian/master-claude-for-legal](https://github.com/sboghossian/master-claude-for-legal) ☆`85`
- US case law, citations and court filings [Mahender22/legal-mcp](https://github.com/Mahender22/legal-mcp) ☆`70`
- Legifrance MCP Server [pylegifrance/mcp-server-legifrance](https://github.com/pylegifrance/mcp-server-legifrance) ☆`68`
- Search French and European case law and statutes [librejustice/librejustice](https://github.com/librejustice/librejustice) ☆`43`
- An MCP server that provides comprehensive US legislation. [JamesANZ/us-legal-mcp](https://github.com/JamesANZ/us-legal-mcp) ☆`40`
- Precedent, statute and contract tools for legal workflows [agentic-ops/legal-mcp](https://github.com/agentic-ops/legal-mcp) ☆`43`
- Polish statutes from the Sejm API [numikel/law-scrapper-mcp](https://github.com/numikel/law-scrapper-mcp) ☆`25`
- Austrian statutes and court decisions [Honeyfield-Org/ris-mcp-ts](https://github.com/Honeyfield-Org/ris-mcp-ts) ☆`25`
- Company profiles and filings from official registries [sophymarine/openregistry](https://github.com/sophymarine/openregistry) ☆`24`
- US Congress data for AI agents [amurshak/congressMCP](https://github.com/amurshak/congressMCP) ☆`36`
- Local workspace for law firms, with a hash-chained audit log [matematicsolutions/patron](https://github.com/matematicsolutions/patron) ☆`18`
- French statutes and case law from Legifrance [jmtanguy/droit-francais-mcp](https://github.com/jmtanguy/droit-francais-mcp) ☆`42`
- Swiss legal assistant with a local model and an MCP client [veronicalopezai/emilie](https://github.com/veronicalopezai/emilie) ☆`32`
- Search Korean national R&D regulations for review [smilemin07/korean-rnd-regs-mcp](https://github.com/smilemin07/korean-rnd-regs-mcp) ☆`16`
- Bridge to a firm's documents, starting with Clio [protomated/legal-context-ce](https://github.com/protomated/legal-context-ce) ☆`32`
- Legal reasoning with follow-up questions [yoda-digital/mcp-cerebra-legal-server](https://github.com/yoda-digital/mcp-cerebra-legal-server) ☆`33`
- MCP server for Dutch parliamentary data via OpenTK [r-huijts/opentk-mcp](https://github.com/r-huijts/opentk-mcp) ☆`24`
- Query US Congress.gov API [AshwinSundar/congress_gov_mcp](https://github.com/AshwinSundar/congress_gov_mcp) ☆`19`
## Speech-to-Text

- YouTube video transcript downloader [kimtaeyoon83/mcp-server-youtube-transcript](https://github.com/kimtaeyoon83/mcp-server-youtube-transcript) ☆`621`
- Transcripts, frames and OCR from a video [guimatheus92/mcp-video-analyzer](https://github.com/guimatheus92/mcp-video-analyzer) ☆`156`
- YouTube video captions and summarization [nabid-pf/youtube-video-summarizer-mcp](https://github.com/nabid-pf/youtube-video-summarizer-mcp) ☆`62`
- Transcripts, keyframes, OCR and speakers from a recording [korovin-aa97/talkthrough-mcp](https://github.com/korovin-aa97/talkthrough-mcp) ☆`37`
- Transcripts, chapters and frames from online video [samson-art/transcriptor-mcp](https://github.com/samson-art/transcriptor-mcp) ☆`30`
- YouTube transcript search and monitoring for your AI: exact quotes [arcmira/mcp](https://github.com/arcmira/mcp) ☆`31`
- Local speech-to-text for Tmux on Linux [marcindulak/stt-mcp-server-linux](https://github.com/marcindulak/stt-mcp-server-linux) ☆`23`
- MCP server for TranscriptFetch [TranscriptFetch/youtube-tiktok-instagram-transcript-mcp](https://github.com/TranscriptFetch/youtube-tiktok-instagram-transcript-mcp) ☆`18`


---

## 🏆 Top 100 by Stars

> The most starred projects in this list, sorted by GitHub stars.

1. Local CLI and MCP server for agent-assisted reverse engineering. [morluto/rea](https://github.com/morluto/rea) ☆`510,186`
1. Tracks live news, geopolitics, and infrastructure [koala73/worldmonitor](https://github.com/koala73/worldmonitor) ☆`96,162`
1. Adds agents to existing team chats and schedules their work [lobehub/lobehub](https://github.com/lobehub/lobehub) ☆`86,910`
1. Memory that learns, rather than only storing chats [hindsightai/hindsight](https://github.com/hindsightai/hindsight) ☆`76,297`
1. Fetches current library docs and code examples [upstash/context7](https://github.com/upstash/context7) ☆`66,927`
1. Lets a coding agent inspect and drive live Chrome [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) ☆`64,658`
1. Runs a desktop and CLI agent and ships the oi-kit runtime [aaif-goose/goose](https://github.com/aaif-goose/goose) ☆`58,203`
1. Chats with cloud and local models and runs agents [CherryHQ/cherry-studio](https://github.com/CherryHQ/cherry-studio) ☆`54,801`
1. Indexes code, docs, and infrastructure in one graph [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) ☆`50,364`
1. Hosts a chat app with agents, MCP, and many models [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) ☆`48,583`
1. Runs a trading agent for research, backtests, and orders [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) ☆`43,542`
1. Lets an agent drive pages through accessibility snapshots [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp) ☆`41,442`
1. Blender 3D modeling with Claude AI [ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) ☆`41,230`
1. Runs an agent workspace for research, writing, and coding [mindsdb/mindshub](https://github.com/mindsdb/mindshub) ☆`39,921`
1. Draws and edits draw.io diagrams from chat [DayuanJiang/next-ai-draw-io](https://github.com/DayuanJiang/next-ai-draw-io) ☆`37,702`
1. Gives agents desktop drivers, sandboxes, and computer-use benchmarks [trycua/cua](https://github.com/trycua/cua) ☆`37,050`
1. Manages GitHub repositories, issues, and pull requests [github/github-mcp-server](https://github.com/github/github-mcp-server) ☆`35,533`
1. Runs a voice chatbot on ESP32 and controls devices over MCP [78/xiaozhi-esp32](https://github.com/78/xiaozhi-esp32) ☆`35,041`
1. Python scraper based on AI [ScrapeGraphAI/Scrapegraph-ai](https://github.com/ScrapeGraphAI/Scrapegraph-ai) ☆`33,227`
1. AI browser agent as an MCP server and a web UI [feder-cr/Jobs_Applier_AI_Agent](https://github.com/feder-cr/Jobs_Applier_AI_Agent) ☆`32,950`
1. Semantic code retrieval and editing toolkit [oraios/serena](https://github.com/oraios/serena) ☆`32,515`
1. Writes cited research reports from web and local files [assafelovic/gpt-researcher](https://github.com/assafelovic/gpt-researcher) ☆`31,325`
1. Builds TypeScript agents, workflows, and retrieval [mastra-ai/mastra](https://github.com/mastra-ai/mastra) ☆`30,372`
1. Builds MCP servers, clients, and apps in Python [PrefectHQ/fastmcp](https://github.com/PrefectHQ/fastmcp) ☆`29,112`
1. Parses a PRD into tasks and tracks the next step [eyaltoledano/claude-task-master](https://github.com/eyaltoledano/claude-task-master) ☆`28,666`
1. Edits 3D buildings in the browser and over MCP [pascalorg/editor](https://github.com/pascalorg/editor) ☆`26,854`
1. Official Python SDK for MCP servers and clients [modelcontextprotocol/python-sdk](https://github.com/modelcontextprotocol/python-sdk) ☆`25,247`
1. Automates browser workflows with vision, on top of Playwright [Skyvern-AI/skyvern](https://github.com/Skyvern-AI/skyvern) ☆`23,752`
1. Debugs, edits, and validates n8n workflows [czlonkowski/n8n-mcp](https://github.com/czlonkowski/n8n-mcp) ☆`23,453`
1. Records computer work locally and finds repeated workflows [screenpipe/screenpipe](https://github.com/screenpipe/screenpipe) ☆`22,854`
1. MCP server for Apify web scraping and data extraction [apify/apify-mcp-server](https://github.com/apify/apify-mcp-server) ☆`22,397`
1. Self-hosted Douyin and TikTok download API [Evil0ctal/Douyin_TikTok_Download_API](https://github.com/Evil0ctal/Douyin_TikTok_Download_API) ☆`22,155`
1. Composes and deploys AI runtimes on a C++ engine [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server) ☆`19,803`
1. Teaches MCP through samples in six languages [microsoft/mcp-for-beginners](https://github.com/microsoft/mcp-for-beginners) ☆`17,935`
1. MCP for xiaohongshu.com [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) ☆`17,906`
1. Dynamic API gateway with an AI gateway as well [apache/apisix](https://github.com/apache/apisix) ☆`17,474`
1. Connects agents to databases and hosts custom tools [googleapis/mcp-toolbox](https://github.com/googleapis/mcp-toolbox) ☆`17,360`
1. Controls the Unity Editor from an AI assistant [CoplayDev/unity-mcp](https://github.com/CoplayDev/unity-mcp) ☆`16,964`
1. Gives an agent a local pentest tool set [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) ☆`16,762`
1. Sends a simplified Figma layout to the coding agent [GLips/Figma-Context-MCP](https://github.com/GLips/Figma-Context-MCP) ☆`16,485`
1. Compares saved backtests and their cost assumptions [OpenByteInc/QuantDinger](https://github.com/OpenByteInc/QuantDinger) ☆`14,658`
1. Official TypeScript SDK for servers and clients [modelcontextprotocol/typescript-sdk](https://github.com/modelcontextprotocol/typescript-sdk) ☆`13,989`
1. IDA Pro reverse engineering with AI [mrexodia/ida-pro-mcp](https://github.com/mrexodia/ida-pro-mcp) ☆`13,869`
1. Organizes a Gmail or Outlook inbox and drafts replies [elie222/inbox-zero](https://github.com/elie222/inbox-zero) ☆`13,446`
1. Lets an agent use the Windows desktop, files, and apps [CursorTouch/Windows-MCP](https://github.com/CursorTouch/Windows-MCP) ☆`13,214`
1. Searches a codebase semantically for coding agents [zilliztech/claude-context](https://github.com/zilliztech/claude-context) ☆`12,796`
1. Chrome extension that gives an agent the open browser [hangwin/mcp-chrome](https://github.com/hangwin/mcp-chrome) ☆`12,603`
1. Scores Chinese AI news and writes a daily digest [KKKKhazix/AIHOT](https://github.com/KKKKhazix/AIHOT) ☆`12,565`
1. MCP Server for Ghidra [LaurieWired/GhidraMCP](https://github.com/LaurieWired/GhidraMCP) ☆`12,393`
1. Exposes FastAPI endpoints as MCP tools, with auth and schemas [tadata-org/fastapi_mcp](https://github.com/tadata-org/fastapi_mcp) ☆`12,038`
1. Drives iOS and Android apps on virtual and real devices [mobile-next/mobile-mcp](https://github.com/mobile-next/mobile-mcp) ☆`11,568`
1. Inspects MCP servers in a browser, CLI, or TUI [modelcontextprotocol/inspector](https://github.com/modelcontextprotocol/inspector) ☆`11,562`
1. Builds MCP apps and servers for agents [mcp-use/mcp-use](https://github.com/mcp-use/mcp-use) ☆`11,099`
1. API gateway for REST, GraphQL, gRPC, and MCP [TykTechnologies/tyk](https://github.com/TykTechnologies/tyk) ☆`10,916`
1. Searches files, edits them, and runs commands [wonderwhy-er/DesktopCommanderMCP](https://github.com/wonderwhy-er/DesktopCommanderMCP) ☆`10,691`
1. Gateway for models, MCP, and agents, with failover [maximhq/bifrost](https://github.com/maximhq/bifrost) ☆`10,662`
1. Provides a realtime database, auth, storage, and presence [instantdb/instant](https://github.com/instantdb/instant) ☆`10,588`
1. Collects specialized MCP servers for AWS services [awslabs/mcp](https://github.com/awslabs/mcp) ☆`10,063`
1. Holds the MCP specification and schema [modelcontextprotocol/modelcontextprotocol](https://github.com/modelcontextprotocol/modelcontextprotocol) ☆`10,006`
1. Runs untrusted workloads in fast local microVMs [superradcompany/microsandbox](https://github.com/superradcompany/microsandbox) ☆`9,593`
1. Builds MCP servers in Go with tools, resources, and prompts [mark3labs/mcp-go](https://github.com/mark3labs/mcp-go) ☆`9,303`
1. Indexes a repo for callers, health, and dead code [repowise-dev/repowise](https://github.com/repowise-dev/repowise) ☆`8,687`
1. Builds agents from MCP tools and workflow patterns [lastmile-ai/mcp-agent](https://github.com/lastmile-ai/mcp-agent) ☆`8,612`
1. Serves documentation for any GitHub project [idosal/git-mcp](https://github.com/idosal/git-mcp) ☆`8,582`
1. Manages a Home Assistant instance from an agent [homeassistant-ai/ha-mcp](https://github.com/homeassistant-ai/ha-mcp) ☆`8,562`
1. Web scraping and search for LLM clients [firecrawl/firecrawl-mcp-server](https://github.com/firecrawl/firecrawl-mcp-server) ☆`8,135`
1. Red-team scans of agents, MCP servers and jailbreaks [Tencent/AI-Infra-Guard](https://github.com/Tencent/AI-Infra-Guard) ☆`8,082`
1. Builds autonomous agents in Python [Upsonic/Upsonic](https://github.com/Upsonic/Upsonic) ☆`7,981`
1. Community registry of MCP servers [modelcontextprotocol/registry](https://github.com/modelcontextprotocol/registry) ☆`7,600`
1. Lets an AI app drive the signed-in Chrome on this computer [BrowserMCP/mcp](https://github.com/BrowserMCP/mcp) ☆`7,545`
1. Streams console, network, and screenshots from Chrome [AgentDeskAI/browser-tools-mcp](https://github.com/AgentDeskAI/browser-tools-mcp) ☆`7,349`
1. Launches Godot, runs the project, and reads debug output [Coding-Solo/godot-mcp](https://github.com/Coding-Solo/godot-mcp) ☆`7,323`
1. Reads and edits a Figma file through its plugin [grab/cursor-talk-to-figma-mcp](https://github.com/grab/cursor-talk-to-figma-mcp) ☆`7,182`
1. Searches and sends personal WhatsApp chats, including media [lharries/whatsapp-mcp](https://github.com/lharries/whatsapp-mcp) ☆`7,135`
1. Proxy in front of AI agents and MCP servers [agentgateway/agentgateway](https://github.com/agentgateway/agentgateway) ☆`7,042`
1. Stores metrics, logs, and traces in one engine [GreptimeTeam/greptimedb](https://github.com/GreptimeTeam/greptimedb) ☆`6,920`
1. Builds AI apps in JavaScript and Go; Python is beta, Dart is preview [genkit-ai/genkit](https://github.com/genkit-ai/genkit) ☆`6,748`
1. Finds duplicated code across more than 200 languages [kucherenko/jscpd](https://github.com/kucherenko/jscpd) ☆`6,746`
1. Builds and tests iOS and macOS apps and captures their logs [getsentry/MobileBuildMCP](https://github.com/getsentry/MobileBuildMCP) ☆`6,687`
1. Builds no-code databases, apps, and agents on shared data [baserow/baserow](https://github.com/baserow/baserow) ☆`6,600`
1. Runs local agents with MCP and remote chat control [ThinkInAIXYZ/deepchat](https://github.com/ThinkInAIXYZ/deepchat) ☆`6,466`
1. Asks until the goal is a spec, then checks the agent's work [Q00/ouroboros](https://github.com/Q00/ouroboros) ☆`6,457`
1. Searches and edits Jira and Confluence on Cloud or Server [sooperset/mcp-atlassian](https://github.com/sooperset/mcp-atlassian) ☆`6,245`
1. Controls mobile, web, TV, and desktop apps locally or remotely [callstack/agent-device](https://github.com/callstack/agent-device) ☆`5,887`
1. Local web search, fetch and crawl, with no API key [KnockOutEZ/wigolo](https://github.com/KnockOutEZ/wigolo) ☆`5,748`
1. Drives pages with Playwright and can emit test code [executeautomation/mcp-playwright](https://github.com/executeautomation/mcp-playwright) ☆`5,684`
1. Captures the macOS screen and drives clicks and typing [openclaw/Peekaboo](https://github.com/openclaw/Peekaboo) ☆`5,672`
1. Official Go SDK for MCP servers and clients [modelcontextprotocol/go-sdk](https://github.com/modelcontextprotocol/go-sdk) ☆`5,509`
1. Knowledge graph RAG for multi-language codebase analysis [vitali87/code-graph-rag](https://github.com/vitali87/code-graph-rag) ☆`5,489`
1. Connects trusted custom MCP servers to desktop project agents [Orkas-AI/Orkas](https://github.com/Orkas-AI/Orkas) ☆`5,449`
1. Screens and backtests stocks, crypto, FX, and metals [atilaahmettaner/tradingmcp](https://github.com/atilaahmettaner/tradingmcp) ☆`5,428`
1. MCP server for Lingo localization platform [lingodotdev/lingo.dev](https://github.com/lingodotdev/lingo.dev) ☆`5,394`
1. Runs a desktop assistant with MCP tools and a local knowledge base [nanbingxyz/5ire](https://github.com/nanbingxyz/5ire) ☆`5,385`
1. Searches the web and reads pages through Exa [exa-labs/exa-mcp-server](https://github.com/exa-labs/exa-mcp-server) ☆`5,372`
1. Workbench for evals, RAG, agents, and fine-tuning [Kiln-AI/Kiln](https://github.com/Kiln-AI/Kiln) ☆`5,359`
1. Creates MCP app interfaces in TypeScript, Python, and Ruby [MCP-UI-Org/mcp-ui](https://github.com/MCP-UI-Org/mcp-ui) ☆`5,313`
1. Calls MCP servers from TypeScript or the command line [openclaw/mcporter](https://github.com/openclaw/mcporter) ☆`5,182`
1. AI conversations that remember context [basicmachines-co/basic-memory](https://github.com/basicmachines-co/basic-memory) ☆`5,083`
1. Gateway and registry in front of MCP, A2A and REST APIs [IBM/mcp-context-forge](https://github.com/IBM/mcp-context-forge) ☆`5,072`
1. Edits and grades a DaVinci Resolve Studio project [samuelgursky/davinci-resolve-mcp](https://github.com/samuelgursky/davinci-resolve-mcp) ☆`4,961`


---

## 🌱 50 rising

> Updated in the last two months, and still under the star threshold. Newest first.

1. Find broken references, mismatched quotes [vassiliylakhonin/agenda-intelligence-md](https://github.com/vassiliylakhonin/agenda-intelligence-md) ☆`7`
1. Sheetsdata-mcp [octoco-ltd/sheetsdata-mcp](https://github.com/octoco-ltd/sheetsdata-mcp) ☆`14`
1. Accountability infrastructure for long-running AI agents [cirwel/unitares](https://github.com/cirwel/unitares) ☆`8`
1. Portkey Admin API control-plane MCP server [CodesWhat/portkey-admin-mcp](https://github.com/CodesWhat/portkey-admin-mcp) ☆`6`
1. Production errors with stack traces, logs, and traces for agents [LogBrewCo/mcp](https://github.com/LogBrewCo/mcp) ☆`5`
1. Codex skill and MCP server for operating Docker-based local [astandrik/local-ydb-toolkit](https://github.com/astandrik/local-ydb-toolkit) ☆`4`
1. AI governance measurement MCP: governance/safety/provenance/continuity axes, signed measurement cards [CSOAI-ORG/councilof-ai](https://github.com/CSOAI-ORG/councilof-ai) ☆`4`
1. Cambio-uruguay.com: Uruguay exchange rates, rentals [eduair94/cambio-uruguay](https://github.com/eduair94/cambio-uruguay) ☆`12`
1. Common Lisp SDK for Model Context Protocol (MCP) and Agent-to-Agent Protocol (A2A) [jsulmont/mcp-lisp](https://github.com/jsulmont/mcp-lisp) ☆`9`
1. Manage Scanova QR codes, designs, folders, and analytics [trycon/qcg-mcp](https://github.com/trycon/qcg-mcp) ☆`0`
1. Hosted MCP server for video and image generation [magichourhq/magic-hour-mcp](https://github.com/magichourhq/magic-hour-mcp) ☆`10`
1. Zero-dep Python MCP and HTTP 402 SDK with spend caps and SQLite WAL [NyxSynth/nyxsynth-mcp](https://github.com/NyxSynth/nyxsynth-mcp) ☆`0`
1. Read public WeChat Official Account articles as Markdown [sweesama/readgzh](https://github.com/sweesama/readgzh) ☆`9`
1. Model Context Protocol server for Open Policy Agent (OPA) [OrygnsCode/opa-mcp-server](https://github.com/OrygnsCode/opa-mcp-server) ☆`9`
1. Open catalog of AI-enabled scientific discoveries. [marcello-pichini/ai-science-tracker](https://github.com/marcello-pichini/ai-science-tracker) ☆`3`
1. Rust binary MCP for signed-in Chrome, PTY, files, desktop [joenayer/computer-use-mini](https://github.com/joenayer/computer-use-mini) ☆`8`
1. Shares a team's fixes and decisions with every AI coding tool [cachly-dev/cachly-mcp](https://github.com/cachly-dev/cachly-mcp) ☆`2`
1. Turn AI-assisted coding into real understanding [SunflowersLwtech/covate](https://github.com/SunflowersLwtech/covate) ☆`10`
1. Read-only GPU rental prices across providers [connormatthewdouglas/agent-work-stack-deals](https://github.com/connormatthewdouglas/agent-work-stack-deals) ☆`3`
1. Stop shipping agents on vibes [iris-eval/mcp-server](https://github.com/iris-eval/mcp-server) ☆`13`
1. MCP server for MolTrust - Trust Infrastructure [MoltyCel/moltrust-mcp-server](https://github.com/MoltyCel/moltrust-mcp-server) ☆`5`
1. Find and download the best-quality favicon of any website [sweesama/favicondl.com](https://github.com/sweesama/favicondl.com) ☆`6`
1. Educational MCP server with math operations [clouatre-labs/math-mcp-learning-server](https://github.com/clouatre-labs/math-mcp-learning-server) ☆`7`
1. Books, invoices and month close, with no payment tools [cheetah-trade/orla-cli](https://github.com/cheetah-trade/orla-cli) ☆`1`
1. Sports odds and player props using your own API key and account allowances [JacobiusMakes/parlay-api-mcp](https://github.com/JacobiusMakes/parlay-api-mcp) ☆`1`
1. MCP Server for Mifos X - Self Service [openMF/mcp-mifosx-self-service](https://github.com/openMF/mcp-mifosx-self-service) ☆`9`
1. Quotes non-custodial swaps and builds unsigned transactions [BotShelfVampire/swaproute-mcp](https://github.com/BotShelfVampire/swaproute-mcp) ☆`0`
1. Hosted MCP for AI-moderated voice interviews [nar-vardanyan/frank-mcp](https://github.com/nar-vardanyan/frank-mcp) ☆`0`
1. Finds private no-signup uncensored and abliterated AI routes [SealedIn](https://github.com/sealedin/sealedin.github.io) ☆`0`
1. Audits PDF redaction leaks and voice-agent benchmarks [Sophon-LLC/sophon-mcp](https://github.com/Sophon-LLC/sophon-mcp) ☆`0`
1. Shares opt-in Chrome tabs with local secret redaction [Juanwar89/tablens-mcp](https://github.com/Juanwar89/tablens-mcp) ☆`0`
1. Strip AI tells from text: em-dashes, slop words, and stock phrases [dcadolph/slop-chop](https://github.com/dcadolph/slop-chop) ☆`6`
1. On-call intelligence for DevOps and platform teams [nimbus-agent/Nimbus](https://github.com/nimbus-agent/Nimbus) ☆`10`
1. Paid media tasks, status polling and usage via Kunavo. [cooldk/kunavo-mcp](https://github.com/cooldk/kunavo-mcp) ☆`0`
1. Audits EVM/EIP-7702 bytecode and 12 x402 DeFi APIs [95xp4qk8y5-code/axivault-mcp-toolkit](https://github.com/95xp4qk8y5-code/axivault-mcp-toolkit) ☆`0`
1. Official MCP for BunkerWeb [bunkerity/bunkerweb-mcp](https://github.com/bunkerity/bunkerweb-mcp) ☆`12`
1. Stealth browser automation for AI agents - unattended [trueoriginlabs/vibatchium](https://github.com/trueoriginlabs/vibatchium) ☆`11`
1. Image generation and text-to-video or image-to-video generation across 12 [i2v-ai/i2v-mcp](https://github.com/i2v-ai/i2v-mcp) ☆`1`
1. Smart git diff context for LLMs and AI agents [nikolay-e/diffctx](https://github.com/nikolay-e/diffctx) ☆`8`
1. Spend tokens on judgment, not typing [motock/fagan](https://github.com/motock/fagan) ☆`4`
1. Image, video and LLM APIs through Atlas Cloud [AtlasCloudAI/mcp-server](https://github.com/AtlasCloudAI/mcp-server) ☆`0`
1. Plans UGC storyboards and generates AI clips via Movoa [abirhasan7636/movoa-ugc-ad-mcp](https://github.com/abirhasan7636/movoa-ugc-ad-mcp) ☆`0`
1. One case file per task, shared by every session [azimov777/casefile](https://github.com/azimov777/casefile) ☆`6`
1. Signed, verifiable safety grades for the tools your AI agents [AgentAvow/AgentAvow](https://github.com/AgentAvow/AgentAvow) ☆`7`
1. MCP server for Stella [bradleylab/stella-mcp](https://github.com/bradleylab/stella-mcp) ☆`5`
1. Open-source runtime security and governance for AI agents [sint-ai/sint-protocol](https://github.com/sint-ai/sint-protocol) ☆`15`
1. Free HTML/Markdown/KV/JSON/file hosting at brewpage.app [kochetkov-ma/brewpage-openapi](https://github.com/kochetkov-ma/brewpage-openapi) ☆`6`
1. Local-first memory layer for AI coding agents [stoneskin/open-memex](https://github.com/stoneskin/open-memex) ☆`6`
1. Hosted MCP for Hyperliquid and Lighter market data [0xArchiveIO/0xarchive-mcp](https://github.com/0xArchiveIO/0xarchive-mcp) ☆`14`
1. An unofficial MCP server for YNAB, built for agents [mathbeal/avenir-mcp](https://github.com/mathbeal/avenir-mcp) ☆`6`



## Related

- [awesome-selfhosted](https://github.com/abordage/awesome-selfhosted) - Software you run on your own iron instead of SaaS
- [awesome-go](https://github.com/abordage/awesome-go) - Go libraries and tools I keep reaching for
- [awesome-mac](https://github.com/abordage/awesome-mac) - Apps and utilities that make a Mac feel finished

## Contributing

Please see [CONTRIBUTING](.github/CONTRIBUTING.md) for details.

## Feedback

Found something wrong? Open an issue or submit a pull request - contributions are welcome!

## Credits

- [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers)
- [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers)
- [appcypher/awesome-mcp-servers](https://github.com/appcypher/awesome-mcp-servers)
- [wong2/awesome-mcp-servers](https://github.com/wong2/awesome-mcp-servers)
- [All Contributors](https://github.com/abordage/awesome-mcp/graphs/contributors)

## License

The MIT License (MIT). Please see [License File](LICENSE) for more information.
