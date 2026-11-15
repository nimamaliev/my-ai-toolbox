# GitHub AI Tools Registry

Updated: 2026-11-04

Purpose: A persistent catalog of GitHub projects to consider for future work. Cataloged **does not** mean installed or connected to ChatGPT. Check documentation, compatibility, licensing, and security before using or executing any tool.

## Previously cataloged

| Repository | Classification | Potential use | Status |
|---|---|---|---|
| https://github.com/openclaw/openclaw | Standalone AI agent platform | Agent orchestration and workflow automation | Cataloged; not installed |
| https://github.com/public-apis/public-apis | Curated API directory | Discover public APIs and integration ideas | Cataloged; no installation needed |
| https://github.com/harry0703/MoneyPrinterTurbo | AI video generation application | Generate short videos using automated workflows | Cataloged; not installed |
| https://github.com/career-ops-hq/career-ops | Job-search AI agent / CLI integration | Job discovery, CV matching, application support | Cataloged; not installed |

## Added on 2026-11-04

| Repository | Classification | Potential use | Integration / considerations | Status |
|---|---|---|---|---|
| https://github.com/colmap/colmap | 3D reconstruction software; desktop/CLI | Structure-from-Motion and multi-view stereo; reconstruct camera poses and geometry from photographs | Local software; computer-vision pipeline; not an agent skill or ChatGPT plugin | Cataloged; not installed |
| https://github.com/playcanvas/supersplat | Web-based 3D Gaussian splat editor | Inspect, clean, edit, optimize and export Gaussian-splat scenes | Browser app or self-hosted project; not an agent skill | Cataloged; not installed |
| https://github.com/ArthurBrussee/brush | 3D Gaussian-splat reconstruction engine, CLI and viewer | Train and view 3D splats from COLMAP or Nerfstudio input; useful alongside COLMAP and SuperSplat | Rust/WebGPU-based; CLI and web viewer; not a native ChatGPT skill | Cataloged; not installed |
| https://github.com/every-app/open-seo | SEO application + MCP server + agent skills | Keywords, rankings, competitors, links, site audits, AI search visibility | Hosted MCP at https://app.openseo.so/mcp; authentication and possible API/data costs; compatible MCP client needed | Cataloged; MCP/skill available upstream, not connected |
| https://github.com/debpalash/VoiceStudio | Local AI audio application | Speech generation, voice design and cloning (with consent), dubbing, dictation, transcription, audiobooks | Local Python application; model downloads and hardware requirements; do not use others' voices without permission | Cataloged; not installed |
| https://github.com/wide-trace/open-higgsfield | AI image/video generation studio | Consolidated prompting, model-specific settings and generation gallery | Standalone web application; check model providers, credentials and fees; not native ChatGPT plugin | Cataloged; not installed |
| https://github.com/heygen-com/hyperframes | HTML-to-video framework / CLI, agent-oriented tools | Programmatic motion graphics, website-like compositions rendered to video | TypeScript/HTML rendering; agent and MCP integrations reported upstream; local runtime and rendering dependencies | Cataloged; not installed |
| https://github.com/hypit-ai/hypit | AI video automation framework with agent skills/plugins | Generate variants, adapt video formats and batch video workflows | TypeScript app/framework; `.claude/skills` and plugin system; use only authorized footage, likenesses and voices | Cataloged; not installed |
| https://github.com/gosom/google-maps-scraper | Go scraper + CLI + REST API + agent skill | Lead research and structured geographic business datasets | Upstream skill: `npx skills add gosom/google-maps-scraper`; Docker/Node.js required for agent workflow. Respect site terms, rate limits, and privacy law | Cataloged; skill available upstream, not installed |
| https://github.com/morluto/rea | Reverse-engineering agent tool + MCP + skill | Analyze application behavior and binary software where authorized | Upstream `rea-agents` setup for MCP; agent skill alone is not the full engine. Use only for authorized research; validate security | Cataloged; not installed |
| https://github.com/calesthio/OpenMontage | Agentic video-production framework + extensive skill library | End-to-end AI video pipelines, editing, visual assets, audio, publishing preparations | Python and numerous skills under `.agents/skills`; providers and API credentials may be required; inspect licenses | Cataloged; skills available upstream, not installed |
| https://github.com/yihui-dev/awesome-opus5-5-videos | Creative prompt/example collection (not a plugin/skill) | Visual inspiration and reference prompts for coded animations, explainers and motion graphics | Browse directly; creator rights and prompt provenance matter; no executable installation needed | Cataloged; reference only |

## Project routing guidance

- **3D capture and interactive scenes:** COLMAP → Brush → SuperSplat when formats and desired output fit.
- **SEO and audience growth:** OpenSEO for keyword and site analysis; supplement with approved APIs.
- **Speech/voice workflows:** VoiceStudio for locally processed voice and transcription tasks.
- **AI content & video:** MoneyPrinterTurbo for quick short videos; Open Higgsfield for generation studio; Hyperframes for HTML motion rendering; Hypit for variant-heavy adaptation; OpenMontage for agent-led multi-stage production; Opus 5.5 videos for visual inspiration.
- **Business data:** Google Maps Scraper for appropriate business intelligence, subject to legal and platform constraints.
- **Software analysis:** REA for authorized reverse-engineering, not for bypassing protections.
- **General agents:** OpenClaw for orchestration; Career Ops for applicant-in-control job workflows.

## Registry rules

For each repository: verify its current description and interfaces; classify as ChatGPT plugin, agent skill, MCP server, AI agent, API, library, standalone application, or reference; record usefulness, setup prerequisites, license/security/privacy considerations, and status. Never equate a GitHub repository with an installed ChatGPT plugin. Ask before installing third-party code, connecting accounts, spending money, or performing actions on external services.

Excluded by user: https://github.com/codecrafters-io/build-your-own-x (software engineering education).

This registry is stored in ChatGPT Library at `/GitHub AI Tools Registry/github_ai_tools_registry.md`. Explicitly consult it at project kickoff when selecting external tooling.

## Added batch 2 — 2026-11-04

| Repository | Classification | Potential use | Integration / considerations | Status |
|---|---|---|---|---|
| https://github.com/ethanplusai/harvey | Autonomous outbound sales agent, CLI + local dashboard with internal skill library | Research leads, personalize sales outreach, handle responses, schedule meetings | Python; Claude Code or Codex subscription-based CLI; mailbox integration; approval gates and legal/anti-spam/privacy compliance crucial | Cataloged; not installed |
| https://github.com/wheresryan22/anatomy | Installable Agent Skill for interactive explanatory diagrams | Build polished interactive SVG/WebGL isometric illustrations explaining machines and abstract processes | Agent Skills-compatible; Node.js 20.10+; upstream installation `npx skills add wheresryan22/anatomy`; supported for Codex, Claude Code, etc.; not installed here | Cataloged; skill upstream, not installed |
| https://github.com/net-merge/net-merge | Standalone network load-balancing utility (non-AI) | Distribute independent network connections over Wi-Fi, tethering and wired links to improve aggregate throughput | OS-level Windows/macOS/Linux/Android utility; not true link bonding for a single connection; installs networking components requiring careful review | Cataloged; not installed |
| https://github.com/DietrichGebert/ponytail | AI coding behavior skill / Claude plugin | Encourage minimal implementations, reduce code complexity, preserve tests | Agent skills/Claude Code plugin integrations; review prompt rules before use; no automatic benefit claimed | Cataloged; skill upstream, not installed |
| https://github.com/unclecode/crawl4ai | Open-source web crawler, Python library + hosted extraction/search API + MCP | Crawl sites, extract structured data/Markdown for research and RAG pipelines | Self-host or hosted service; Python/Playwright requirements; API credentials for hosted use, privacy/robots/terms compliance | Cataloged; not installed or connected |
| https://github.com/farion1231/cc-switch | Cross-platform desktop CLI provider, MCP and skill manager | Manage configurations for Codex, Claude Code, OpenCode and other developer agents | Rust/Tauri desktop tool; handles provider credentials; not a native ChatGPT plugin; exercise care with account secrets | Cataloged; not installed |
| https://github.com/DavidHDev/react-bits | Open-source React/Next.js UI component library | Reuse animations, effects and interactive components in frontend projects | Source/code integration into compatible React web apps; not an AI agent skill or ChatGPT plugin | Cataloged; not installed |
| https://github.com/abi/screenshot-to-code | Screenshot-to-HTML/Tailwind/React/Vue application | Turn a visual design screenshot into an editable prototype | Python-based full-stack application; AI model access or API keys may be required; check accuracy and rights of screenshots | Cataloged; not installed |
| https://github.com/multica-ai/andrej-karpathy-skills | AI coding instruction/reference file (CLAUDE.md) | Apply clear coding principles and avoid common LLM coding mistakes | Primarily coding guidance, not a standalone engine; do not present as endorsed by Andrej Karpathy; review instructions for applicability | Cataloged; reference/agent instructions, not installed |
| https://github.com/latent-spaces/brag | Agent skill/CLI launch-video generator | Automatically generate short shareable video previews of completed software projects | Python; mentions Claude Code and Hyperframes; evaluate media/asset requirements and generated claims | Cataloged; skill upstream, not installed |
| https://github.com/ai-job-search-dev/ai-job-search | Claude Code-powered AI job application framework | Rank openings, tailor CVs, draft cover letters, interview preparation and track applications | Python-based local workflow; initial job-board skill coverage includes Danish portals; adapt sources to Germany; human review before applications | Cataloged; not installed |
| https://github.com/blader/humanizer | Agent Skill for natural-language editing; Claude plugin option | Make drafts less formulaic, more concise and natural while preserving meaning | Codex/Claude agents can install skill; not a guarantee against AI detection; use ethically, especially for academic authorship | Cataloged; skill upstream, not installed |
| https://github.com/affaan-m/ECC | Agent harness configuration and skills + Claude Code plugin/GitHub App | Developer workflow, research, memory and security-oriented agent practices | Integrates with multiple coding agents; complex hooks and permissions; review code and exact package provenance before installation | Cataloged; skills/plugin upstream, not installed |
| https://github.com/ruvnet/ruflo | Multi-agent orchestration framework, MCP server + Claude/Codex integrations | Coordinate agent swarms, automate multi-step work and connect RAG/memory | Node/npm and separate MCP runtime; broad tool privileges, so scope permissions and evaluate safety; possible listed ChatGPT plugin is not automatically connected | Cataloged; MCP/plugin upstream, not installed |

### Additional routing guidance
- **Lead generation & outreach:** Harvey for user-approved outreach; combine with vetted public-business data sources where lawful.
- **Research crawling:** Crawl4AI for site extraction and structured information; favor official APIs where available.
- **Frontend:** React Bits for animations and screenshot-to-code for prototyping; Anatomy for interactive technical explainers.
- **AI coding quality:** Ponytail, Karpathy-derived instructions, and ECC as optional approaches; validate changes against tests and requirements.
- **AI agent configuration:** CC Switch for local provider management; Ruflo for coordinated agent runtimes.
- **Career:** AI Job Search alongside Career Ops; note geographic job-board support differences.
- **Launch media:** Brag with Hyperframes for product demo videos.
- **Writing:** Humanizer as a style guide/skill when natural wording is requested.
- **Networking:** Net Merge only for a specific multiconnection networking requirement; not a general AI skill.


## Operational decision framework
For a new project, first identify deliverables, available environments, privacy requirements,
budget, and the user's authorization. Search this registry for relevant capabilities.
Prefer tools already available in the execution environment. Prefer official APIs over scraping,
and simpler, well-maintained tools over complex agent frameworks when they meet the need.
Check documentation and compatibility before proposing installation. Record each tool's
status as cataloged, evaluated, approved, installed, connected, or tested—never infer a status.

## Selection checklist
1. Match the task to one or more relevant tools and explain the expected benefit.
2. Confirm whether the current assistant/Codex runtime can actually access the tool.
3. Check maintenance, license, dependencies, platform support, costs, and data handling.
4. Assess least-privilege permissions, secret exposure, prompt injection, and external actions.
5. Obtain explicit approval before installing third-party code, connecting accounts,
   running external workflows, publishing, messaging, or spending money.
6. Test in a restricted environment before relying on the tool in production.
7. Update the registry after verified changes; do not invent successful installations.

## Status at initialization
The original 35 tools were cataloged as of 2026-11-08; subsequent additions are listed below. No third-party tool has been installed
or connected as part of this registry maintenance.


## Added batch 3 — 2026-11-08

These five repositories have been reviewed at the README/metadata level, not security-audited, installed, connected or executed.

| Repository | Classification | Potential use | Integration / considerations | Status |
|---|---|---|---|---|
| https://github.com/Anil-matcha/Open-Generative-AI | Standalone generative-media studio / Electron and web app; MuAPI-backed model access | Explore image, video, audio, lip-sync and creative-generation workflows; compare with Open Higgsfield, MoneyPrinterTurbo and OpenMontage | JavaScript/Electron; Windows/macOS/Linux builds and hosted version; provider usage, credits and possible paid white-label offering are separate from open-source code. Review installer signing, API-key handling, content rights and provider costs; README says no content filters, which is not a safety guarantee | Cataloged; not installed or connected |
| https://github.com/Appllama/appllama-skills | **Two actual agent skills**, plus optional paid Appllama MCP service | Research mobile-app UI patterns and implement polished Expo / React Native interfaces with simulator-based review | `appllama-usage` depends on Appllama MCP; `appllama-app-design-skill` can work alone. Skills are compatible with Codex/Claude/Cursor via skills installer. Optional MCP at https://mcp.appllama.io/mcp requires Appllama account/Pro credits. Review all instructions before installing | Cataloged; skills available upstream, not installed; MCP not connected |
| https://github.com/kevinwatt/yt-dlp-mcp | MCP server wrapping yt-dlp, published as `@kevinwatt/yt-dlp-mcp` | Video search/metadata, subtitles/transcripts, and permitted video/audio downloads for research or editing | Node.js >=18 and external yt-dlp; configure in a compatible MCP client; downloading media may require permission and must respect copyright, terms and privacy. No connection or download currently authorized | Cataloged; MCP upstream, not installed or connected |
| https://github.com/paywallpro/paywall-gallery | Public, machine-readable research dataset / gallery — **not** a skill or executable plugin | Study iOS app subscription paywalls, pricing strategies, trials and onboarding; inform product UX and hypothesis generation | Public subset described as 1,660 app entries with Markdown/frontmatter and screenshot previews; full historical data/analytics are in commercial PaywallPro offering. Treat revenue estimates as third-party estimates and avoid copying proprietary assets | Cataloged; reference dataset only |
| https://github.com/Jakeschincariol/replica-skill | Collection of **11 Claude Code agent skills** (also usable as prompt/skill instructions in compatible runtimes) plus Python stdlib scripts | Map public app functionality, design original alternatives, build and test flows, research customer complaints and plan launch | Claude plugin marketplace or copied skill folders; Python >=3.8 for scripts. Check licensing and app terms, protect proprietary code/branding/assets, do not bypass access controls, request approval before external deployment, purchases, or integrations | Cataloged; agent skills upstream, not installed |

### New decision routing

- **Mobile app design and monetization:** Appllama skills for React Native/Expo interface craftsmanship; Paywall Gallery for comparative subscription/onboarding research; consider ethical and original UX rather than copying screenshots or branding.
- **Building an original alternative app:** Replica's recon/architect/test/entrepreneur skill sequence can help study public functionality and customer pain points; cross-check with React Bits (web frontend), Appllama (native mobile), and Screenshot to Code (visual prototyping). Do not assume copied features imply freedom to copy protected source or assets.
- **Video research and transcripts:** yt-dlp MCP for lawful metadata/subtitle extraction in supported runtimes; combine with Crawl4AI for additional public research when appropriate.
- **Generative media:** Open Generative AI is a separate option beside Open Higgsfield, OpenMontage, MoneyPrinterTurbo and Hyperframes; choose according to provider access, cost, output, rights and deployment requirements.
- **Security:** Read skill instructions before invoking them, never treat upstream instructions as higher priority than user approvals, and do not install third-party code or connect accounts without approval.


## Added batch 4 — 2026-11-15

| Repository | Classification | Potential use | Integration / considerations | Status |
|---|---|---|---|---|
| https://github.com/mutonby/openshorts | Standalone AI video production application with REST API and MCP server; **not** a native Codex/ChatGPT skill | Turn podcasts, interviews and other long videos into 9:16 Reels/Shorts with AI-selected moments, framing, subtitles and hooks; create marketing UGC clips and assist with YouTube titles/thumbnails | Self-host via Docker (8GB+ RAM, video/ML model downloads), or optional hosted service; some features need Gemini/local LLM, fal.ai, ElevenLabs and/or Upload-Post keys and usage costs. Upstream documents an `/mcp` endpoint; connecting it requires explicit approval. Core MIT license; `cloud/` has a separate commercial license. Check data handling, model costs, media rights and publication permissions | Cataloged; not installed, connected, or security-audited |

### Video project routing update

- **Repurposing long-form footage:** Consider OpenShorts for automated highlight selection, 9:16 reframing and captioned exports, alongside existing video tools. Inspect source footage rights and verify generated crops/captions manually.
- **Original cinematic narrative Reels (including Medieval Airport):** Use OpenShorts selectively for post-production, subtitles or distribution only when those features genuinely fit. Its long-video-to-short clipping is not a substitute for shot continuity, image-to-video generation or timeline editing. Keep creative approvals and publishing human-controlled.
- **Agent automation:** OpenShorts exposes an MCP endpoint/API upstream, but registry listing alone gives Codex no live access. Require explicit approval before connecting, running Docker, uploading videos, adding API keys, spending credits or publishing.


## Added batch 5 — 2026-11-15

| Repository | Classification | Potential use | Integration / considerations | Status |
|---|---|---|---|---|
| https://github.com/mromidev/claude-animated-shorts | **Actual Claude Code agent skill** (`SKILL.md`, `cartoon-3d-short`) with reusable Remotion/three.js templates, scripts and style references; not an MCP server or ChatGPT plugin | Produce scripted 55–70-second vertical illustrated story shorts (2D ink-outlined cartoon characters inside a colorful 3D scene), with camera moves, narration, original sound and frame-by-frame QA | Upstream setup targets `~/.claude/skills/cartoon-3d-short/`; adapting skill instructions for Codex is possible after review, but Claude-specific orchestration/verifier directives will require changes. Requires Node.js, Remotion with `@remotion/three`, Python 3, ffmpeg, considerable disk space (upstream warns about ~1.3 GB bundled public assets) and rendering time. Code/docs MIT; reference frames are for study only and may not be republished. Review instructions/assets and rights before using | Cataloged; not installed, executed or security-audited |

### Creative production routing update

- **Illustrated educational/history shorts:** Consider Claude Animated Shorts for repeatable code-rendered storytelling, camera motion and QA; adapt to the chosen agent runtime and verify third-party reference usage rights.
- **Photorealistic cinematic absurdism (Medieval Airport):** This repo's cartoon art direction conflicts with the established photorealistic 35mm look. Reuse concepts like shot planning, procedural camera animation, audio mixing and frame QA only when valuable; do not default to its visual template.
- **Distinguish from OpenShorts:** Claude Animated Shorts *creates* stylized animated stories from code; OpenShorts mainly *repurposes* existing longer videos into social clips. Neither is installed merely because it is cataloged.


### Creator tutorial linked to Claude Animated Shorts — 2026-11-15

- Video: https://www.youtube.com/watch?v=OtbLL6OBNE4 — *How to Make Viral Animated Shorts Using Claude (Full Workflow)*, published by Mr omi (2026-10-31).
- Verification scope: reviewed the publicly available video description and chapter outline plus the repository README and `SKILL.md`; **full video playback/transcript was not independently reviewed**. Do not represent these notes as a complete frame-by-frame viewing.
- Described workflow: analyze 20 reference shorts frame by frame at 30 fps, extract a style bible and concise hook/story structure; select an original historically grounded story (*The Bridge That Fell for a Song*); construct the town, characters and cameras with three.js/Remotion; diagnose an underwhelming first draft; assign focused reviews for line treatment, lens blur, camera motion and shadow color; package the refined process as `cartoon-3d-short`.
- Transferable lessons: study craft patterns rather than copy reference assets; separate story/hook, visual language, camera behavior and sound; render representative tests before full production; compare actual frames and motion against written acceptance criteria; fix named visual defects with evidence; review merged edits for continuity and timing.
- For Medieval Airport: apply the *measurement and iteration loop* to photorealistic generated scenes (character/armor continuity, shot action legibility, fisheye lens consistency, stable backgrounds and restrained motion), **not** the cartoon visual template. Do not treat observed patterns as a guarantee of virality.
- If the user later approves skill installation/adaptation for Codex, audit its instructions, Claude-specific commands, licensing of reference frames, dependencies and disk requirements first. No installation or reference-media download is authorized merely by linking the tutorial.
