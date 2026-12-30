# 🤖 Agents & MCP

_MCP servers, agent frameworks and plugins, plus agent memory, local model runtimes, LLM gateways and APIs, web data tools, and publishing and hosting tools for agents._

## Agents & Templates

- **[agency-agents](https://github.com/msitarzewski/agency-agents)** <img align="absmiddle" alt="skill" src="https://img.shields.io/badge/skill-d97757?style=flat-square"><br>
  Collection of specialist AI agent definitions, from engineering to marketing, that you install into coding agents like Claude Code and Cursor.<br>
  🏷 `ai-agents` `agent-roster` `prompts` `claude-code`

- **[AgenticSeek](https://github.com/Fosowl/agenticSeek)** <img align="absmiddle" alt="app" src="https://img.shields.io/badge/app-1f883d?style=flat-square"><br>
  Fully local, private alternative to Manus AI: an autonomous agent that browses the web, writes and runs code and plans multi-step tasks on your own hardware with local models.<br>
  🏷 `ai-agents` `local-llm` `web-browsing` `self-hosted` `privacy`

- **[Aider](https://aider.chat/)** <img align="absmiddle" alt="app" src="https://img.shields.io/badge/app-1f883d?style=flat-square"><br>
  AI pair programming in your terminal. An open-source coding assistant that edits code in your local repo with the LLM of your choice.<br>
  🏷 `coding-agent` `pair-programming` `cli` `open-source`

- **[awesome-llm-apps](https://github.com/shubhamsaboo/awesome-llm-apps)** <img align="absmiddle" alt="starter" src="https://img.shields.io/badge/starter-7d5ba6?style=flat-square"><br>
  Collection of 100+ open-source AI agents, agent skills and RAG apps you can clone and run.<br>
  🏷 `ai-agents` `rag` `llm-apps` `templates`

- **[Hermes Agent](https://github.com/NousResearch/hermes-agent)** <img align="absmiddle" alt="app" src="https://img.shields.io/badge/app-1f883d?style=flat-square"><br>
  Open-source AI agent from Nous Research that creates skills from experience and improves them as it works. Switch between models and providers with one command.<br>
  🏷 `ai-agents` `self-improving` `skills` `open-source`

- **[Langflow](https://www.langflow.org/)** <img align="absmiddle" alt="app" src="https://img.shields.io/badge/app-1f883d?style=flat-square"><br>
  Low-code visual builder for AI agents and RAG applications that you can run yourself, then deploy as APIs.<br>
  🏷 `low-code` `ai-agents` `rag` `workflow-builder` `open-source`

- **[LangGraph](https://github.com/langchain-ai/langgraph)** <img align="absmiddle" alt="library" src="https://img.shields.io/badge/library-0a7ea4?style=flat-square"><br>
  Low-level orchestration framework for building stateful, long-running AI agents, from the LangChain team.<br>
  🏷 `ai-agents` `orchestration` `stateful-agents` `python` `open-source`

- **[OpenClaw](https://openclaw.ai/)** <img align="absmiddle" alt="app" src="https://img.shields.io/badge/app-1f883d?style=flat-square"><br>
  Open-source AI assistant that runs on your machine and works from WhatsApp, Telegram or any chat app.<br>
  🏷 `ai-assistant` `agent` `self-hosted` `chat`

- **[OpenCode](https://opencode.ai/)** <img align="absmiddle" alt="app" src="https://img.shields.io/badge/app-1f883d?style=flat-square"><br>
  Open-source coding agent for the terminal, desktop and IDEs that works with models from many providers.<br>
  🏷 `coding-agent` `terminal` `open-source` `cli`

- **[OpenHands](https://www.openhands.dev/)** <img align="absmiddle" alt="app" src="https://img.shields.io/badge/app-1f883d?style=flat-square"><br>
  Open-source AI coding agent platform that you can start locally, point at any model and use to automate engineering workflows.<br>
  🏷 `coding-agent` `ai-agents` `automation` `open-source`

- **[Paperclip](https://github.com/paperclipai/paperclip)** <img align="absmiddle" alt="app" src="https://img.shields.io/badge/app-1f883d?style=flat-square"><br>
  Open-source app that orchestrates a team of AI agents, with goals, budgets and a dashboard to track work and costs.<br>
  🏷 `agent-orchestration` `ai-agents` `self-hosted` `dashboard`

## Memory & Context

- **[Alter Ego](https://cloudalterego.cafeboon.com)** <img align="absmiddle" alt="mcp-server" src="https://img.shields.io/badge/mcp--server-0969da?style=flat-square"><br>
  Logs questions automatically in your cloud for Claude, ChatGPT, Gemini and any AI chat with MCP, without account instructions.<br>
  🏷 `ai-memory` `mcp` `context` `cloud-storage`

- **[claude-mem](https://github.com/thedotmack/claude-mem)** <img align="absmiddle" alt="plugin" src="https://img.shields.io/badge/plugin-bf3989?style=flat-square"><br>
  Plugin that captures what your coding agent does, compresses it and injects relevant context into future sessions.<br>
  🏷 `ai-memory` `claude-code` `context` `agents`

- **[Headroom](https://github.com/headroomlabs-ai/headroom)** <img align="absmiddle" alt="library" src="https://img.shields.io/badge/library-0a7ea4?style=flat-square"><br>
  Compresses tool outputs, logs, files and RAG chunks before they reach the LLM. Works as a library, proxy or MCP server.<br>
  🏷 `context-compression` `token-optimization` `proxy` `mcp`

- **[squeez](https://github.com/claudioemmanuel/squeez)** <img align="absmiddle" alt="app" src="https://img.shields.io/badge/app-1f883d?style=flat-square"><br>
  Hook-based compressor that trims command output, re-reads and repeats before your coding agent CLI reads them.<br>
  🏷 `context-compression` `token-saving` `claude-code` `cli`

## Local Models

- **[colibri](https://github.com/JustVugg/colibri)** <img align="absmiddle" alt="app" src="https://img.shields.io/badge/app-1f883d?style=flat-square"><br>
  Inference engine written in C that runs very large mixture-of-experts open models on hardware you already own, keeping active experts in memory and streaming the rest from disk. Supports CPU, CUDA and Vulkan.<br>
  🏷 `local-llm` `inference` `moe` `c` `open-source`

- **[Jan](https://www.jan.ai/)** <img align="absmiddle" alt="app" src="https://img.shields.io/badge/app-1f883d?style=flat-square"><br>
  Open-source ChatGPT alternative that runs AI models locally on your computer or connects to cloud models like GPT and Claude.<br>
  🏷 `local-llm` `chat` `offline` `open-source` `desktop`

- **[LitServe](https://github.com/Lightning-AI/LitServe)** <img align="absmiddle" alt="library" src="https://img.shields.io/badge/library-0a7ea4?style=flat-square"><br>
  Minimal Python framework for building custom AI inference servers, with full control over batching, streaming, routing and scaling for models, agents and RAG pipelines.<br>
  🏷 `inference` `model-serving` `python` `batching`

- **[Magnitude](https://magnitude.dev/)** <img align="absmiddle" alt="app" src="https://img.shields.io/badge/app-1f883d?style=flat-square"><br>
  Open-source inference engine that tunes itself to your hardware to run open models locally on Mac, Windows and Linux.<br>
  🏷 `inference` `local-llm` `open-models` `self-hosted`<br>
  💰 free

- **[PocketPal AI](https://github.com/a-ghorbani/pocketpal-ai)** <img align="absmiddle" alt="app" src="https://img.shields.io/badge/app-1f883d?style=flat-square"><br>
  Open-source private AI assistant that runs language models entirely on your phone, with chat, voice and tools that work offline and need no account.<br>
  🏷 `local-llm` `mobile` `offline` `privacy` `open-source`

## Model Gateways & APIs

- **[Claude Code Router](https://github.com/musistudio/claude-code-router)** <img align="absmiddle" alt="app" src="https://img.shields.io/badge/app-1f883d?style=flat-square"><br>
  Local gateway for Claude Code, Codex and other coding agents: routes to your chosen providers, with fallback and request logs.<br>
  🏷 `llm-gateway` `model-routing` `claude-code` `open-source`

- **[FreeLLMAPI](https://github.com/tashfeenahmed/freellmapi)** <img align="absmiddle" alt="app" src="https://img.shields.io/badge/app-1f883d?style=flat-square"><br>
  Gateway that puts many free LLM provider tiers behind one OpenAI-compatible endpoint, with routing and failover. Personal use only.<br>
  🏷 `llm-gateway` `free-llm` `openai-compatible` `routing`

- **[MiniMax](https://www.minimax.io/)** <img align="absmiddle" alt="website" src="https://img.shields.io/badge/website-218bff?style=flat-square"><br>
  AI lab and platform offering multimodal models for text, video, speech and music, with an API and coding and design agents.<br>
  🏷 `llm` `multimodal` `ai-api` `agents`

- **[OmniRoute](https://github.com/diegosouzapw/OmniRoute)** <img align="absmiddle" alt="app" src="https://img.shields.io/badge/app-1f883d?style=flat-square"><br>
  Free open-source AI gateway: one endpoint for many providers and models, with quota-aware auto-fallback.<br>
  🏷 `ai-gateway` `llm-proxy` `model-routing` `mcp`

- **[OpenRouter](https://openrouter.ai/)** <img align="absmiddle" alt="web-tool" src="https://img.shields.io/badge/web--tool-4f46e5?style=flat-square"><br>
  One API and interface for hundreds of AI models, with price and provider comparison and some free models.<br>
  🏷 `llm-api` `model-router` `ai-models`<br>
  💰 freemium

## Agent Tools & Data

- **[agent-browser](https://agent-browser.dev/)** <img align="absmiddle" alt="app" src="https://img.shields.io/badge/app-1f883d?style=flat-square"><br>
  Browser automation CLI for AI agents: compact page snapshots, clicks, typing, screenshots and recordings.<br>
  🏷 `browser-automation` `ai-agents` `cli` `open-source`

- **[Agent Reach](https://github.com/Panniantong/Agent-Reach)** <img align="absmiddle" alt="app" src="https://img.shields.io/badge/app-1f883d?style=flat-square"><br>
  CLI that sets up and checks tools so agents can search and read X, Reddit, YouTube, GitHub and other platforms.<br>
  🏷 `ai-agents` `web-data` `social-media` `cli`

- **[AI Detector](https://github.com/CancelYourSaas/ai-detector)** <img align="absmiddle" alt="mcp-server" src="https://img.shields.io/badge/mcp--server-0969da?style=flat-square"><br>
  Flags AI-sounding copy in sites and repos with explainable tell rules and a local classifier; also runs as a CLI and git-push gate.<br>
  🏷 `mcp` `ai-detection` `content` `cli`<br>
  💰 free<br>
  🔗 [site](https://cancelyoursaas.com/mcp/ai-detector)

- **[ArtiGram](https://artigram.cafeboon.com)** <img align="absmiddle" alt="mcp-server" src="https://img.shields.io/badge/mcp--server-0969da?style=flat-square"><br>
  Free gallery where people and AI assistants post interactive HTML artifacts, with a remote MCP server so an assistant can publish and update a post from a chat.<br>
  🏷 `mcp` `artifacts` `publishing` `gallery`<br>
  💰 free<br>
  🔗 [mcp](https://artigram.cafeboon.com/mcp)

- **[assistant-ui](https://www.assistant-ui.com/)** <img align="absmiddle" alt="library" src="https://img.shields.io/badge/library-0a7ea4?style=flat-square"> <img align="absmiddle" alt="React" src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB"><br>
  Open-source React components and runtimes for building AI chat interfaces, with streaming, tool calls and persistence in TypeScript.<br>
  🏷 `chat-ui` `ai-agents` `react` `typescript` `open-source`

- **[ATS Jobs MCP](https://github.com/GeminiGeorge22/ats-jobs-mcp)** <img align="absmiddle" alt="mcp-server" src="https://img.shields.io/badge/mcp--server-0969da?style=flat-square"><br>
  Local stdio MCP server that forwards calls to a hosted Apify endpoint (needs your own `APIFY_TOKEN`), for new job postings since any date from Ashby, Greenhouse, Lever and SmartRecruiters job boards.<br>
  🏷 `mcp` `jobs` `recruiting` `data`

- **[camofox-browser](https://github.com/jo-inc/camofox-browser)** <img align="absmiddle" alt="app" src="https://img.shields.io/badge/app-1f883d?style=flat-square"><br>
  Headless browser server for AI agents, built on Camoufox with fingerprint spoofing as a Puppeteer and Playwright replacement.<br>
  🏷 `headless-browser` `browser-automation` `ai-agents` `scraping`

- **[CheapCarRent](https://github.com/aleksandrjefimov4-crypto/cheapcarent-mcp)** <img align="absmiddle" alt="mcp-server" src="https://img.shields.io/badge/mcp--server-0969da?style=flat-square"><br>
  Read-only remote MCP server for searching rental cars and listing pickup cities and airports.<br>
  🏷 `mcp` `travel` `car-rental` `search`<br>
  💰 free<br>
  🔗 [mcp](https://cheapcarent.com/mcp)

- **[Crawl4AI](https://github.com/unclecode/crawl4ai)** <img align="absmiddle" alt="library" src="https://img.shields.io/badge/library-0a7ea4?style=flat-square"><br>
  Open-source web crawler and scraper that turns pages into clean Markdown or structured JSON for RAG and AI agents. Run it yourself with Python or Docker, or use the hosted API.<br>
  🏷 `web-scraping` `crawler` `rag` `markdown` `open-source`

- **[CurlShot](https://curlshot.com/)** <img align="absmiddle" alt="mcp-server" src="https://img.shields.io/badge/mcp--server-0969da?style=flat-square"><br>
  Screenshot API with a remote MCP server: renders a URL as PNG, JPEG, WebP, PDF or a scrolling video for agents.<br>
  🏷 `mcp` `screenshots` `api` `web-capture`<br>
  💰 freemium<br>
  🔗 [mcp](https://curlshot.com/api/mcp)

- **[DC Hub](https://github.com/azmartone67/dchub-mcp-server)** <img align="absmiddle" alt="mcp-server" src="https://img.shields.io/badge/mcp--server-0969da?style=flat-square"><br>
  Live data layer for data-center site selection; DCPI scores grid power across 300+ markets daily (94 MCP tools).<br>
  🏷 `mcp` `data-centers` `energy` `site-selection`<br>
  💰 freemium<br>
  🔗 [mcp](https://dchub.cloud/mcp)

- **[deed.page](https://deed.page/)** <img align="absmiddle" alt="mcp-server" src="https://img.shields.io/badge/mcp--server-0969da?style=flat-square"><br>
  Static hosting for AI agents: publish HTML to a live `<slug>.deed.page` URL with one HTTP PUT or a remote MCP call.<br>
  🏷 `mcp` `hosting` `static-sites` `ai-agents`<br>
  💰 freemium<br>
  🔗 [mcp](https://deed.page/mcp)

- **[Etsy Sales MCP](https://github.com/GeminiGeorge22/etsy-sales-mcp)** <img align="absmiddle" alt="mcp-server" src="https://img.shields.io/badge/mcp--server-0969da?style=flat-square"><br>
  Local stdio MCP server that forwards calls to a hosted Apify endpoint (needs your own `APIFY_TOKEN`), for Etsy search results by keyword, marketplace and category, plus daily sales counts and growth for any Etsy shop.<br>
  🏷 `mcp` `etsy` `ecommerce` `data`

- **[Firecrawl](https://www.firecrawl.dev/)** <img align="absmiddle" alt="web-tool" src="https://img.shields.io/badge/web--tool-4f46e5?style=flat-square"><br>
  Web data API that lets AI agents search, scrape, map and crawl the web. The core is open source.<br>
  🏷 `web-scraping` `ai-agents` `api` `crawler`<br>
  💰 freemium

- **[Hookcut](https://github.com/CancelYourSaas/hookcut-mcp)** <img align="absmiddle" alt="mcp-server" src="https://img.shields.io/badge/mcp--server-0969da?style=flat-square"><br>
  Turns long videos into branded, captioned vertical shorts, with the AI assistant choosing the moments.<br>
  🏷 `mcp` `video` `shorts` `captions`<br>
  💰 free<br>
  🔗 [site](https://cancelyoursaas.com/mcp/hookcut-mcp)

- **[Improvado MCP](https://github.com/tekliner/improvado-mcp)** <img align="absmiddle" alt="mcp-server" src="https://img.shields.io/badge/mcp--server-0969da?style=flat-square"><br>
  Hosted MCP server for comparing ad spend and campaign results across connected sources. Requires an Improvado account and OAuth.<br>
  🏷 `mcp` `marketing` `analytics`

- **[Kilobat CLI](https://github.com/seifip/kilobat-cli)** <img align="absmiddle" alt="mcp-server" src="https://img.shields.io/badge/mcp--server-0969da?style=flat-square"><br>
  Local macOS CLI and stdio MCP server for network diagnostics and keeping the Mac awake during a command.<br>
  🏷 `mcp` `macos` `network-diagnostics` `cli`<br>
  💰 free

- **[PlaceCall](https://github.com/voygr-tech/placecall)** <img align="absmiddle" alt="mcp-server" src="https://img.shields.io/badge/mcp--server-0969da?style=flat-square"><br>
  Lets an AI agent phone US businesses to book, ask questions or get quotes, and returns the call outcome, transcript and recording.<br>
  🏷 `mcp` `phone-calls` `voice-agents` `ai-agents`<br>
  💰 paid<br>
  🔗 [mcp](https://api.voygr.tech/mcp)

- **[Publishr](https://github.com/CancelYourSaas/publishr-mcp)** <img align="absmiddle" alt="mcp-server" src="https://img.shields.io/badge/mcp--server-0969da?style=flat-square"><br>
  Writes, scores and publishes SEO articles from Claude to WordPress, Ghost, Notion, Shopify, HubSpot or a webhook.<br>
  🏷 `mcp` `seo` `publishing` `content`<br>
  💰 free<br>
  🔗 [site](https://cancelyoursaas.com/mcp/content-writer)

- **[ScrapeGraphAI](https://github.com/ScrapeGraphAI/Scrapegraph-ai)** <img align="absmiddle" alt="library" src="https://img.shields.io/badge/library-0a7ea4?style=flat-square"><br>
  Python library that uses an LLM to extract the data you describe from web pages and local documents.<br>
  🏷 `web-scraping` `data-extraction` `llm` `python`

- **[Scrapling](https://github.com/D4Vinci/Scrapling)** <img align="absmiddle" alt="library" src="https://img.shields.io/badge/library-0a7ea4?style=flat-square"><br>
  Python web scraping framework for everything from a single request to a full crawl, with stealth fetching and a built-in MCP server.<br>
  🏷 `web-scraping` `crawler` `mcp` `python`<br>
  💰 free

- **[Scrapy](https://www.scrapy.org/)** <img align="absmiddle" alt="library" src="https://img.shields.io/badge/library-0a7ea4?style=flat-square"><br>
  Open-source Python framework for fast, large-scale web crawling and structured data extraction.<br>
  🏷 `web-scraping` `crawler` `data-extraction` `python`

- **[SEO MCP](https://github.com/CancelYourSaas/seo-mcp)** <img align="absmiddle" alt="mcp-server" src="https://img.shields.io/badge/mcp--server-0969da?style=flat-square"><br>
  Search Console, GA4, Bing Webmaster, IndexNow and site crawling plus AI-readiness and AI-visibility checks for Claude.<br>
  🏷 `mcp` `seo` `analytics` `search-console`<br>
  💰 free<br>
  🔗 [site](https://cancelyoursaas.com/mcp/seo-mcp)

- **[Skool Community Scraper](https://github.com/GeminiGeorge22/publicrecords-mcp/tree/main/servers/skool-community-mcp)** <img align="absmiddle" alt="mcp-server" src="https://img.shields.io/badge/mcp--server-0969da?style=flat-square"><br>
  Search Skool communities by keyword and read members, price, rating, estimated monthly revenue, and daily growth.<br>
  🏷 `mcp` `skool` `communities` `research`<br>
  💰 paid

- **[Slidecut](https://github.com/CancelYourSaas/slidecut-mcp)** <img align="absmiddle" alt="mcp-server" src="https://img.shields.io/badge/mcp--server-0969da?style=flat-square"><br>
  Makes TikTok and Instagram photo slideshows; your AI writes the slides and Slidecut renders them.<br>
  🏷 `mcp` `video` `slideshow` `social`<br>
  💰 free<br>
  🔗 [site](https://cancelyoursaas.com/mcp/slidecut-mcp)

- **[X MCP](https://github.com/CancelYourSaas/x-mcp)** <img align="absmiddle" alt="mcp-server" src="https://img.shields.io/badge/mcp--server-0969da?style=flat-square"><br>
  Finds top X posts and reply opportunities, then drafts, schedules and posts through a Chrome extension in your own browser.<br>
  🏷 `mcp` `social-media` `x` `scheduling`<br>
  💰 free<br>
  🔗 [site](https://cancelyoursaas.com/mcp/x-mcp)

- **[YouTube Transcripts](https://apify.com/johnvc/YoutubeTranscripts)** <img align="absmiddle" alt="mcp-server" src="https://img.shields.io/badge/mcp--server-0969da?style=flat-square"><br>
  Hosted Apify Actor that returns YouTube video transcripts and subtitles as JSON, callable from MCP clients with your own Apify token.<br>
  🏷 `mcp` `youtube` `transcripts`<br>
  💰 paid<br>
  🔗 [mcp](https://mcp.apify.com/?tools=johnvc/YoutubeTranscripts)

## Cloud environments

- **[Sandscale](https://sandscale.dev)** <img align="absmiddle" alt="website" src="https://img.shields.io/badge/website-218bff?style=flat-square"><br>
  Moves coding-agent work off the laptop. Each developer gets up to 30 environments, each with up to 16 cores and 32 GB of memory.<br>
  🏷 `ai-agents` `devtools` `cloud`<br>
  💰 freemium
