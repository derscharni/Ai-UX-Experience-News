# UX Briefing: Agents Lose Their Bloat, Get Local Legs, and Learn When to Stop and Ask

**December 10, 2026**

Good morning. The 48 hours ending December 10, 2026 are defined by five simultaneous agentic-configuration, local-deployment, and clarification-interaction events: **Anthropic** publishing its most consequential prompt-engineering guidance of the month — "Unhobbling agent harnesses" — arguing that rules written for weaker models now actively slow Claude down, while also shipping a **Claude Enterprise Admin API for project-tag management** and a **Claude Code 2.1.341 broad reliability update** with stronger sandbox and trust controls; **OpenAI** completing its most consequential mobile-interface advance of the window, with **the redesigned ChatGPT mobile app** — featuring a customisable tab bar, pinnable features, and a dedicated Dots tab — now fully rolling out to Plus, Pro, and Business users globally after the December 2 Dots worldwide expansion, while a **December 10 incident affecting ChatGPT web conversations, Dots chatrooms, and ChatGPT Work** was identified, deployed against, and resolved the same day; **Google** shipping the **Gemini API Managed Agents Dashboard on December 8** inside Google AI Studio, giving developers a five-tab per-project surface to observe, configure, trigger, and debug deployed agents, alongside the **Gemini Enterprise Agent Platform's Verify AI image check reaching GA on December 9**; **Microsoft Copilot** completing its **SharePoint December 2026 update** — including a clarifying-question card for ambiguous requests, interactive forms over lists, and live HTML dashboard views — while the **Copilot UX components** built with SPFx 1.24 also reached GA for embedding interactive dashboards and business-action forms directly into the Copilot conversation canvas; **Grok Bot (SpaceXAI)** shipping version **1.10.0 on December 9** with Hidden Bots roster management, animated working-state avatars, team-admin ownership transfer, and Private Inference locking; and **Perplexity** announcing **Perplexity Computer** — a local-first agent platform running on NVIDIA DGX Spark and RTX GPUs with Nemotron open models and an OpenShell sandbox for Windows — validated in an internal NVIDIA pilot of over two million sessions averaging 15 agent actions each.

---

## At a Glance: December 10 Highlights

Today's window is defined by the category simultaneously shedding the prompt-debt that accumulated during the weaker-model era (Anthropic's harness-pruning guidance), landing agentic workflows on local hardware for the first time at scale (Perplexity Portable Computer), giving developers a first-class observability surface for deployed agents (Google AI Studio Managed Agents Dashboard), adding structured clarification gates before destructive actions (Microsoft Copilot in SharePoint), and redesigning the mobile surface through which most users reach their agents (ChatGPT's tabbed mobile UI).

| Product | Key UX Developments |
| :--- | :--- |
| **Claude** | 

**Anthropic publishes "Unhobbling agent harnesses"** — guidance that rules and checks written for weaker models now slow Claude down and raise costs, with Claude Code itself having cut more than 80% of its system prompt with no measurable loss on coding tests, and a reviewer on every tool call raising cost per support ticket by ~89% with no accuracy gain.

On the same day, the Admin API gains the ability to manage project tags that classify Claude Enterprise organisation usage and cost — listing tag keys, adding values, and setting tags on claude.ai projects, currently in beta.

 |
| **ChatGPT** | 

**OpenAI's redesigned ChatGPT mobile app** rolls out globally to Plus, Pro, and Business users with a pinnable tab bar and a new More tab to discover ChatGPT features, following the December 2 worldwide Dots expansion to Plus.

A December 10 incident affecting ChatGPT web conversations, Dots, ChatGPT Work, and Codex Web was identified and resolved the same day, with error rates returning to normal.

 |
| **Google Gemini** | 

**The Gemini API Managed Agents Dashboard launches on December 8 inside Google AI Studio** under Observe > Agents, letting developers observe, configure, trigger, and debug API-deployed Gemini Managed Agents per Google Cloud project.

The Gemini Enterprise Agent Platform also adds generally available Verify AI image checks with AI-generation likelihood and C2PA credential verification on December 9.

 |
| **Microsoft Copilot** | 

**Copilot in SharePoint ships a clarifying-question card**: when a request is ambiguous, Copilot pauses and asks for the missing details before continuing — specifically before it changes content.

Copilot UX components also reach GA with SPFx 1.24, letting developers bring interactive dashboards, forms, and business actions directly into the Copilot conversation.

 |
| **Grok Bot (SpaceXAI)** | 

**Grok Bot 1.10.0 ships December 9** with Hidden Bots roster management — drag a Bot onto Hidden Bots to remove it from the main list without deleting its work or pausing its routines — and animated custom pictures that play while the Bot works, thinks, and listens.

Team admins also gain the ability to transfer ownership of Team Bots, and admins can lock Private Inference for the whole team.

 |
| **Perplexity** | 

**Perplexity Computer launches**, extending agents from the cloud to users' local machines with NVIDIA accelerated computing and Nemotron open models, running locally on NVIDIA DGX Spark, RTX Spark PCs, and RTX GPUs.

On Windows, Perplexity uses OpenShell secure runtime to enforce isolated sandbox execution and policy governance for Portable Computer.

 |

---

## Product Highlights

### Claude / Anthropic: The Harness Gets Unhobbled and Enterprise Gets Tag-Level Cost Governance

Anthropic's most consequential interaction-design event of this window is not a new feature but a published audit of existing ones: the **"Unhobbling agent harnesses"** developer blog post — the December 10 release that for the first time gives every Claude developer explicit, Anthropic-sanctioned permission to delete the instructions they spent the past two years accumulating.



In the post, Lance Martin lists the instructions that now hold Claude back: "double-check your work" rituals, a reviewer on every step, forced hand-offs to helper agents, and all-caps words like IMPORTANT and MUST — with Claude Code itself having removed "over 80% of its system prompt" with "no measurable loss on coding evaluations."

Anthropic also shipped prompt-audit and harness-audit skills that review a developer's setup and propose changes without making them.

 This is the trust-design detail that makes the guidance adoptable at scale: an enterprise developer who cannot afford to delete instructions without evidence first runs the audit skill, reviews the proposed removals, and then acts — the same review-before-delete pattern that good infrastructure automation has always required.

The UX implication of this guidance is the **prompt-debt reckoning** it triggers: every agentic system deployed on a generation-4 or earlier Claude carries instructions that were fixes for failure modes those models had, not the models currently running. 

Accumulated prompt rules create structural debt — old instructions linger in the context window, consume tokens, and directly conflict with newer behavioral directives, and prompts designed to patch previous limitations become dead weight.

On Anthropic's own toy support-desk test, a "look the order up again" ritual raised cost per ticket by about 23% with no gain in accuracy, and a reviewer checking every tool call raised it by about 89%.

 The guidance's framing — that the harness is "hobbling" the agent — is the interaction-design language shift that matters most: it reframes over-specified prompts not as safety measures but as constraints, positioning developers who do not audit their rules as the authors of their own agents' performance degradation.

Anthropic's parallel **Admin API project-tag launch** is the enterprise-governance advance that most directly extends yesterday's Claude Explore artifact layer with a cost-attribution companion. 

The Admin API now lets organisations manage the project tags that classify their Claude Enterprise usage and cost — listing tag keys, adding values to a tag key's list, and setting tags on claude.ai projects from their own systems; the feature is in beta.

 The UX significance of programmable cost tags is the same observability surface that cloud FinOps platforms established for compute: a tag attached to every Claude project at the Admin API level can flow through to cost dashboards, letting a CFO answer "which team's agents are spending the most" without asking each team to report manually.



Claude Code 2.1.341 also ships today with faster compaction, stronger sandbox and trust controls, and major reliability fixes across sessions, tools, Remote Control, cloud, and VS Code.

Specific fixes include conversations being lost at exit when Claude ran in a terminal opened by another Claude Code session, and read-only side chats in the desktop app's Code tab incorrectly telling Claude that CLAUDE.md and rules files were no longer present.

 The sandbox and trust controls tightening in 2.1.341 — arriving the same day that Anthropic publishes guidance to delete over-specified safety prompts — is the trust-design pairing that characterises mature agentic platform development: reduce the instructions the model carries while simultaneously hardening the execution boundary it operates inside.

---

### ChatGPT / OpenAI: Mobile Navigation Becomes a Personal Shortcut Surface and a Reliability Test Is Resolved

OpenAI's most consequential interaction-design event of this window is the **redesigned ChatGPT mobile app** — the rollout completing across Plus, Pro, and Business users globally this week that for the first time turns the ChatGPT mobile bottom bar from a fixed navigation into a user-customisable shortcut surface.



In the new design, conversations live under a Home tab, the sidebar from Home shows recent and archived chats, and Projects, Images, and other tools move to a new More tab; users can touch and hold any tool in More and choose "Pin to tab bar," with the app asking which shortcut to replace when the bar is full.

For users 18 or older and eligible for Dots, their Dot gets a tab of its own; tapping that tab opens the conversation with the Dot, while users on the classic layout still reach their Dot from the sidebar.



The UX significance of a **pinnable tab bar** is the same design move that iOS home-screen customisation made when it allowed app placement by use frequency: it acknowledges that different users have fundamentally different high-frequency workflows and stops imposing a universal navigation hierarchy on all of them. A developer who primarily uses Codex pins it; a creative who primarily uses Images pins that; an enterprise user who primarily works in Projects pins Projects to the first position. The tab bar stops being a product-manager's statement about which features matter and becomes a user's statement about which features matter to them. 

The aim is to put frequently used features up front and reduce menu switching; access to Projects has also been improved, moving from a previously hard-to-find location on mobile to the More menu where it can be pinned to the bottom navigation bar.

Tapping a Dot's profile shows ongoing work across ChatGPT, Slack, and text, plus background monitoring — users can review results and delete unwanted tasks.

 This Dot-status surface is the **ambient-agent transparency** pattern that most directly addresses the trust gap created by background agents: a user who cannot see what their Dot is doing cannot verify that it has not overreached; a Dot-profile tab that surfaces active tasks on tap converts the Dot from an opaque background process into a reviewable work queue.



A December 10 incident affecting ChatGPT web conversations, Dots, ChatGPT Work, and Codex Web was identified and deployed against; OpenAI marked it resolved with error rates returning to normal.

During the incident, affected users saw errors loading existing conversations on the web, with some seeing a "you don't have access to this conversation" message on chats they own, plus setup failures specifically in ChatGPT Work.

 The incident's scope — simultaneously affecting Dots chatrooms, Projects, ChatGPT Work, and Codex Web — is the reliability-design signal that most characterises a platform in the midst of a large-footprint rollout: when a single infrastructure event can touch every agentic surface at once, the blast radius of a disruption is proportional to the degree of platform unification that the new navigation is meant to celebrate.

---

### Google Gemini: Agents Get a Debug Console and Image Provenance Becomes GA

Google's most consequential interaction-design event of this window is the **Gemini API Managed Agents Dashboard** — the December 8 launch that for the first time gives developers a single visual surface inside Google AI Studio to manage every Gemini Managed Agent deployed against a Google Cloud project, without piecing together monitoring from separate logging services.



The Managed Agents Dashboard is a new page in Google AI Studio, at Observe > Agents, for agents deployed through the Interactions API or the Gemini API SDKs, scoped to one Google Cloud project; each agent opens into five tabs: Configuration, Triggers, Interactions, Files & environment, and Network & credentials.

Gemini Managed Agents run in short-lived Linux sandboxes shaped by files such as AGENTS.md and SKILL.md; the dashboard shows a step-by-step trace of each run with status, token use, and tool calls, lets developers edit the model, system instructions, built-in tools, and function schemas inline, and lets them create, pause, or delete scheduled (cron) and webhook triggers or fire a scheduled one with "Run now."



The UX significance of the Managed Agents Dashboard is the **observability-to-action collapse** it delivers: previously, a developer debugging a misbehaving agent had to cross-reference Cloud Logging output, manually re-trigger the agent, and edit its configuration through separate API calls or SDK scripts. 

Those agents run inside secure Linux sandboxes that Google provides; until now, monitoring them took more manual logging and monitoring work.

 A dashboard that shows the trace, allows inline configuration editing, and exposes trigger management on the same screen is the developer-experience advance that transforms agent debugging from a multi-tool investigation into a single-panel workflow — the same consolidation that application performance monitoring tools made when they embedded deployment controls next to error traces.



The Gemini API also recently added public preview support for updating system instructions and function tools mid-conversation without invalidating the prompt cache

 — a capability that pairs directly with the Managed Agents Dashboard's inline editing: a developer who can change a deployed agent's system instructions from the dashboard without cache invalidation can iterate on a live agent's behaviour without paying the latency and cost penalty of a cold cache restart.



The Gemini Enterprise Agent Platform separately adds generally available Verify AI image checks on December 9, with AI-generation likelihood scoring and C2PA credential verification.

 The GA of provenance verification — arriving the same week that EU AI Act Article 50 obligations are universally active — is the trust-design event that most directly addresses the enterprise content-authenticity question: an agent that generates or processes images in a workflow can now surface a verifiable signal about whether that image was AI-generated and whether its C2PA chain of custody is intact, before that image reaches a decision-maker.

---

### Microsoft Copilot: SharePoint Gets a Clarification Gate and UX Components Reach Production

Microsoft's most consequential interaction-design event of this window is the **Copilot in SharePoint clarifying-question card** — the December 2026 update that for the first time inserts a structured disambiguation step between an ambiguous user request and any Copilot action that might modify content.



When a request is ambiguous, Copilot now pauses and asks for the missing details in a question card before it continues — specifically before it changes content, with the rationale being that better questions up front mean better results, since Copilot checks the details that matter instead of guessing and leaving the user to fix it afterward.



The trust-design significance of this pattern is the **intent-verification gate** it establishes at the most dangerous moment in an agentic document workflow — the point just before irreversible action. An agent that asks "do you want to update all records or just the ones from this quarter?" before writing back to a SharePoint list is not interrupting the workflow; it is preventing the class of error that agentic systems are most criticised for: confident wrong action taken at scale on ambiguous input. 

Copilot can also ask clarifying questions before completing ambiguous requests, particularly when users want to modify existing files or records

 — the trust-design detail that most carefully scopes the clarification trigger to the highest-risk operations, avoiding interruptions for read-only queries while inserting a checkpoint before writes.



The broader December 2026 SharePoint update is about putting existing content to work: users can now save live dashboards as views in lists and libraries, and reports Copilot builds can include charts, diagrams, and 3D graphics.

Any list or library can be turned into a rich, interactive HTML dashboard or report, saved as a view that stays connected to live data.

 These live-view capabilities close the gap between Copilot-as-report-generator and Copilot-as-dashboard-maintainer: when a Copilot-built HTML view updates automatically as underlying list data changes, the agent's output is no longer a document snapshot but a persistent information surface.

The parallel **Copilot UX Components GA** is the developer-platform advance that most extends today's SharePoint update into third-party integrations. 

Copilot UX components reach production-ready status with SPFx 1.24, letting developers bring interactive dashboards, forms, and business actions directly into the Copilot conversation — built with familiar web technologies, with component hosting handled by Microsoft 365, and including a predictable default display mode in the Copilot canvas and declarative agent manifest validation at build time.

 When a business-action form can be embedded directly in the Copilot conversation by any developer using existing web skills, the boundary between "talking to Copilot" and "completing a workflow inside Copilot" collapses — the same design shift that Microsoft made when it embedded Office documents in Teams tabs.

---

### Grok Bot (SpaceXAI): 1.10.0 Introduces Roster Hygiene, Animated Working-State Signals, and Team Governance Controls

SpaceXAI's most consequential interaction-design event of this window is **Grok Bot 1.10.0** — the December 9 release that most directly addresses the roster-management and working-state-transparency problems that emerge when users operate multiple persistent bots simultaneously.



The update adds Hidden Bots — drag a Bot onto Hidden Bots to hide it, or drag it back onto the list to show it again — alongside animated custom pictures that play while the Bot works, thinks, and listens, and a trust boundary for voice calls: the Bot will not call a number on the Do Not Call list, and tells the user that the person asked not to be called.

Hidden Bots stay active and keep their history — hiding a Bot removes it from the main list without deleting its work or pausing its routines.



The UX significance of **Hidden Bots** is the **sidebar-debt problem** it solves: a user who has accumulated dozens of persistent bots — each representing an ongoing agentic workflow — faces the same cognitive-load issue that browser-tab hoarders face. A bot that runs weekly financial reports does not need to appear in the sidebar on the other six days; Hidden Bots let users declutter the roster without the trust risk of stopping an active agent. The critical design decision — that hidden bots stay active and keep their history — is the trust guarantee that makes the feature safe to use: hiding a bot is a UI operation, not an operational one.

The **animated working-state avatar** is the ambient-transparency advance that most directly addresses the user's question "is my bot doing anything right now?" A custom picture that animates during active processing, thinking, and listening converts a static avatar — which signals identity but not state — into a living status indicator that surfaces agent activity without requiring a separate progress view. This is the same design move that spinning progress indicators made in the early web era, now applied to persistent agent identities.



Team admins gain the ability to transfer ownership of Team Bots, and admins can lock Private Inference for the whole team.

 The Private Inference lock is the team-governance advance that most directly addresses enterprise concerns about data leaving sanctioned inference infrastructure: an admin who can lock Private Inference for the entire team prevents individual bot owners from routing agent calls through external model providers, keeping inference within the boundary the enterprise has approved — the same perimeter-governance pattern that IT departments applied to application-layer network controls.



Grok Build 2.0.13 also ships this window, improving session reliability and workflow clarity with better prompt queuing, rewind and fork behaviour, clearer startup and plugin errors, refreshed model listings, and expanded MCP and project-rule visibility.



---

### Perplexity: Portable Computer Brings the Agent Off the Cloud and OpenShell Governs What It Can Touch

Perplexity's most consequential interaction-design event of this window is **Perplexity Computer** — the December 8 launch that for the first time makes a production-grade agentic computer-use platform available on local NVIDIA hardware, with a trust architecture built around sandboxed execution and voice-based local prompting that never leaves the device.



Perplexity is extending agents from the cloud to users' local machines with Perplexity Computer, running NVIDIA accelerated computing and NVIDIA Nemotron open models; agents run on NVIDIA GPUs in the cloud and, through Portable Computer, locally on NVIDIA DGX Spark, RTX Spark PCs, and RTX GPUs, with NVIDIA Nemotron powering multi-model orchestration and the on-device agent.

On NVIDIA DGX Spark, Portable Computer supports Nemotron 3.5 Bolt for local agent orchestration alongside the NVIDIA Nemotron 3.5 ASR model, allowing users to dictate prompts over private codebases and documents without data ever leaving the device.



The UX significance of **local-first agent execution** is the data-residency guarantee it provides for the class of enterprise workloads — legal review, healthcare records, proprietary code — where the cloud-agent model is institutionally blocked. An agent that runs inference on-device, accepts voice prompts via a local ASR model, and never routes sensitive content through a cloud API endpoint is not simply a faster agent; it is an agent that can operate in environments where cloud agents cannot operate at all. 

For operations and compliance leads, local-only execution with OpenShell sandboxing answers the data-residency and audit questions that typically stall agent adoption.

Perplexity is using NVIDIA's OpenShell secure runtime to enforce isolated sandbox execution and policy governance for Perplexity Portable Computer on Windows.

Perplexity is using OpenShell to restrict what Portable Computer can access on Windows, including files and network connections.

 The OpenShell sandbox is the trust-design decision that most carefully separates the agent's execution boundary from the host machine: a local agent that can read any file or make any network call is not more trustworthy than a cloud agent — it is less, because it operates inside the enterprise perimeter without the cloud provider's own isolation layer. OpenShell's file and network access controls re-establish the permission boundary at the local execution level, making the agent's scope of action auditable and policy-governable regardless of where it runs.



NVIDIA ran an internal pilot of more than two million sessions, averaging 15 agent actions each.

NVIDIA's own teams logged those sessions before launch, cutting weekly reporting from over an hour to minutes.

 The scale of the internal pilot — two million sessions at 15 actions each — is the trust signal that makes local-agent adoption credible for enterprise procurement teams: an agent workflow documented at this scale, by the hardware manufacturer running it on their own infrastructure, provides the kind of operational evidence that proof-of-concept demos cannot.

---

## The Bigger Picture: Agents Lose Their Bloat, Get Local Legs, and Learn When to Stop and Ask

The 48 hours ending December 10, 2026 are defined by a category that is simultaneously shedding the scaffolding that accumulated during its weaker-model era, pushing its execution boundary off the cloud and onto local hardware, and inserting structured human-verification points at the moments of highest risk — all in the same window. **Anthropic's harness-pruning guidance, Perplexity's local-first deployment, Microsoft's clarification gates, and Google's agent-debug dashboard are four expressions of the same underlying maturation arc: the platforms are no longer asking "what can the agent do?" but "what should the agent do, where should it run, how should a human stay informed, and what happens when the instructions tell it the wrong thing?"** Anthropic's finding that Claude Code deleted 80% of its system prompt without measurable regression is not a data point about Claude — it is a data point about the entire category's prompt-engineering practices: every enterprise agentic deployment built on a 2024 or early-2025 mental model of AI capability is carrying dead weight, and the cost of that weight is now measurable in token spend and latency. Perplexity Portable Computer's local-first architecture with OpenShell sandboxing is the trust-architecture answer to the data-residency objection that has stalled enterprise agentic adoption in regulated industries: not "trust the cloud provider," but "run it on your hardware, govern what it can touch, and audit the sessions." Google's Managed Agents Dashboard answers the developer's parallel question — "what did my agent do, and can I change it without redeploying?" — by collapsing trace visibility, inline configuration editing, and trigger management into a single project-scoped console. And Microsoft's clarification-question card in SharePoint is the interaction-design decision that most directly addresses the agentic-action trust failure mode that every enterprise deployment team fears: a Copilot that pauses to ask "which records?" before it modifies any of them is not a less capable Copilot — it is a Copilot that makes the human authority boundary explicit at exactly the right moment, rather than acting confidently and leaving the user to find out what it decided on their behalf. The OpenAI mobile redesign — Dots with their own tab, features pinned by user choice, Dot-profile transparency on tap — is the consumer-side expression of the same theme: agents that are visible, navigable, and shaped by user preference rather than by platform defaults. Together, these five threads define the category's December thesis: the agent era's current work is not building new capabilities but making every capability already deployed legible, governable, local-optionable, and prompt-auditable enough to survive contact with the enterprise environments it was built to serve.

---

## References

[1] malwarebytes.com. (2026). *Anthropic reins in Claude as Microsoft urges Congress to head off AI doomsday*. [https://www.malwarebytes.com/blog/ai/2026/12/anthropic-reins-in-claude-as-microsoft-urges-congress-to-head-off-ai-doomsday](https://www.malwarebytes.com/blog/ai/2026/12/anthropic-reins-in-claude-as-microsoft-urges-congress-to-head-off-ai-doomsday)

[2] releasebot.io. (2026). *Claude Code Updates by Anthropic — December 2026*. [https://releasebot.io/updates/anthropic/claude-code](https://releasebot.io/updates/anthropic/claude-code)

[3] platform.claude.com. (2026). *Claude Platform release notes — December 10, 2026*. [https://platform.claude.com/docs/en/release-notes/overview](https://platform.claude.com/docs/en/release-notes/overview)

[4] claudenetwork.com. (2026). *Claude news — every update, dated*. [https://claudenetwork.com/news](https://claudenetwork.com/news)

[5] artificiallyintimidating.com. (2026). *The Best AI Instructions Are the Ones You Delete — AI Brief December 10*. [https://artificiallyintimidating.com/p/ai-brief-december-10-2026](https://artificiallyintimidating.com/p/ai-brief-december-10-2026)

[6] theindependentai.com. (2026). *Anthropic: strip the old rules out of your agents*. [https://theindependentai.com/news/2026-12-10/anthropic-unhobbling-agent-harnesses](https://theindependentai.com/news/2026-12-10/anthropic-unhobbling-agent-harnesses)

[7] stork.ai. (2026). *Claude Code Cut 80% of Its Instructions*. [https://www.stork.ai/blog/claude-code-cut-80-of-its-instructions](https://www.stork.ai/blog/claude-code-cut-80-of-its-instructions)

[8] rahuulmiishra.medium.com. (2026). *Which Old Claude Prompt Rules to Delete, and Which to Keep*. [https://rahuulmiishra.medium.com/which-old-claude-prompt-rules-to-delete-and-which-to-keep-b27a42ed3fe1](https://rahuulmiishra.medium.com/which-old-claude-prompt-rules-to-delete-and-which-to-keep-b27a42ed3fe1)

[9] esecurityplanet.com. (2026). *ChatGPT Down for Some Users? OpenAI Deploys Fix for Web, Projects, and Work Errors*. [https://www.esecurityplanet.com/threats/news-chatgpt-down-openai-web-dots-work-errors-december-10-2026/](https://www.esecurityplanet.com/threats/news-chatgpt-down-openai-web-dots-work-errors-december-10-2026/)

[10] rudrakasturi.com. (2026). *ChatGPT Outage Resolved: Conversations, Dots Chatrooms and ChatGPT Work Back to Normal*. [https://blog.rudrakasturi.com/chatgpt-outage-web-conversations-dots-work-december-2026/](https://blog.rudrakasturi.com/chatgpt-outage-web-conversations-dots-work-december-2026/)

[11] openai.com. (2026). *Bringing dots to more people in ChatGPT*. [https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/)

[12] 9to5mac.com. (2026). *OpenAI just made ChatGPT Dots way more affordable while vastly expanding availability*. [https://9to5mac.com/2026/12/02/openai-just-made-chatgpt-dots-way-more-affordable-while-vastly-expanding-availability/](https://9to5mac.com/2026/12/02/openai-just-made-chatgpt-dots-way-more-affordable-while-vastly-expanding-availability/)

[13] ithinkdiff.com. (2026). *Redesigned ChatGPT Mobile App and Dots Reach ChatGPT Plus*. [https://www.ithinkdiff.com/redesigned-chatgpt-mobile-app-plus-iphone-duo/](https://www.ithinkdiff.com/redesigned-chatgpt-mobile-app-plus-iphone-duo/)

[14] digitaltoday.co.kr. (2026). *ChatGPT mobile app overhauled, lets users customise bottom menu and improves access to Work and Dots*. [https://www.digitaltoday.co.kr/en/view/136382/chatgpt-mobile-app-overhaul-customise-bottom-menu-improves-work-and-dots-access](https://www.digitaltoday.co.kr/en/view/136382/chatgpt-mobile-app-overhaul-customise-bottom-menu-improves-work-and-dots-access)

[15] releasebot.io. (2026). *ChatGPT Updates by OpenAI — December 2026*. [https://releasebot.io/updates/openai/chatgpt](https://releasebot.io/updates/openai/chatgpt)

[16] ai.google.dev. (2026). *Release notes — Gemini API*. [https://ai.google.dev/gemini-api/docs/changelog](https://ai.google.dev/gemini-api/docs/changelog)

[17] cryptobriefing.com. (2026). *Google adds Managed Agents Dashboard to Google AI Studio*. [https://cryptobriefing.com/google-ai-studio-managed-agents-dashboard/](https://cryptobriefing.com/google-ai-studio-managed-agents-dashboard/)

[18] ai-tldr.dev. (2026). *Managed Agents Dashboard — watch and fix Gemini agents in AI Studio*. [https://ai-tldr.dev/releases/google-ai-studio-managed-agents-dashboard/](https://ai-tldr.dev/releases/google-ai-studio-managed-agents-dashboard/)

[19] aistudio.google.com. (2026). *Agents in Google AI Studio — Gemini API*. [https://aistudio.google.com/docs/aistudio-agents](https://aistudio.google.com/docs/aistudio-agents)

[20] releasebot.io. (2026). *Gemini Enterprise Agent Platform Updates by Google — December 2026*. [https://releasebot.io/updates/google/gemini-enterprise-agent-platform](https://releasebot.io/updates/google/gemini-enterprise-agent-platform)

[21] droid-life.com. (2026). *Gemini and Google Home Pick Up Big December Update*. [https://www.droid-life.com/2026/12/09/gemini-and-google-home-pick-up-big-december-update/](https://www.droid-life.com/2026/12/09/gemini-and-google-home-pick-up-big-december-update/)

[22] techcommunity.microsoft.com. (2026). *What's New in Copilot in SharePoint: December 2026*. [https://techcommunity.microsoft.com/blog/spblog/whats-new-in-copilot-in-sharepoint-december-2026/4535424](https://techcommunity.microsoft.com/blog/spblog/whats-new-in-copilot-in-sharepoint-december-2026/4535424)

[23] windowsreport.com. (2026). *SharePoint Gets New Copilot Features for Interactive Dashboards and Workflow Automation*. [https://windowsreport.com/sharepoint-gets-new-copilot-features-for-interactive-dashboards-and-workflow-automation/](https://windowsreport.com/sharepoint-gets-new-copilot-features-for-interactive-dashboards-and-workflow-automation/)

[24] devblogs.microsoft.com. (2026). *Copilot UX components are generally available: bring interactive experiences into Copilot*. [https://devblogs.microsoft.com/microsoft365dev/copilot-ux-components-are-generally-available-bring-interactive-experiences-into-copilot/](https://devblogs.microsoft.com/microsoft365dev/copilot-ux-components-are-generally-available-bring-interactive-experiences-into-copilot/)

[25] windowsmode.com. (2026). *9 New Microsoft Copilot Features: December Roundup*. [https://www.windowsmode.com/new-microsoft-copilot-features/](https://www.windowsmode.com/new-microsoft-copilot-features/)

[26] grok.com. (2026). *Grok Bot changelog*. [https://grok.com/product/bot/changelog](https://grok.com/product/bot/changelog)

[27] teslanorth.com. (2026). *Grok Bot 1.10.0 Adds Animated Profiles and Inbox Cleanup*. [https://teslanorth.com/2026/12/09/grok-bot-1-10-0-animated-profiles-inbox-cleanup/](https://teslanorth.com/2026/12/09/grok-bot-1-10-0-animated-profiles-inbox-cleanup/)

[28] aicrier.com. (2026). *Grok Bot roundup spotlights X Wrapped, 1.10 update*. [https://aicrier.com/post/x3v4dklunczixuskv4pe](https://aicrier.com/post/x3v4dklunczixuskv4pe)

[29] docs.grok.com. (2026). *Create and manage Bots*. [https://docs.grok.com/grok-bot/bots](https://docs.grok.com/grok-bot/bots)

[30] x.ai. (2026). *Grok Build changelog*. [https://x.ai/changelog/build](https://x.ai/changelog/build)

[31] hpcwire.com. (2026). *Perplexity Extends AI Agents from the Cloud to NVIDIA-Powered Desktops*. [https://www.hpcwire.com/aiwire/2026/12/09/perplexity-extends-ai-agents-from-the-cloud-to-nvidia-powered-desktops/](https://www.hpcwire.com/aiwire/2026/12/09/perplexity-extends-ai-agents-from-the-cloud-to-nvidia-powered-desktops/)

[32] technobezz.com. (2026). *Perplexity Computer Uses NVIDIA Nemotron for Local Agents*. [https://www.technobezz.com/news/perplexity-computer-nvidia-nemotron-local-agents](https://www.technobezz.com/news/perplexity-computer-nvidia-nemotron-local-agents)

[33] inite.ai. (2026). *Perplexity Portable Computer: local agents on NVIDIA*. [https://inite.ai/en/news/perplexity-brings-its-computer-agent-to-local-nvidia](https://inite.ai/en/news/perplexity-brings-its-computer-agent-to-local-nvidia)

[34] explainx.ai. (2026). *NVIDIA Rolls Out Perplexity Computer Internally: 2 Million Pilot Sessions, OpenShell on Windows*. [https://explainx.ai/blog/nvidia-perplexity-computer-internal-pilot-2-million-sessions-openshell-windows-portable-computer-december-2026](https://explainx.ai/blog/nvidia-perplexity-computer-internal-pilot-2-million-sessions-openshell-windows-portable-computer-december-2026)

[35] completeaitraining.com. (2026). *Perplexity Computer runs on Nvidia accelerated computing, speeding productivity at Nvidia*. [https://completeaitraining.com/news/perplexity-computer-runs-on-nvidia-accelerated-computing/](https://completeaitraining.com/news/perplexity-computer-runs-on-nvidia-accelerated-computing/)