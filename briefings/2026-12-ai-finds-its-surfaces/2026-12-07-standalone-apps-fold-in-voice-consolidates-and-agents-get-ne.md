# UX Briefing: Standalone Apps Fold In, Voice Consolidates, and Agents Get New Trust Gates

**December 07, 2026**

Good morning. The 48 hours ending December 7, 2026 are defined by four simultaneous surface-consolidation and trust-infrastructure events: **Anthropic** executing its most consequential interface-unification move of the month —



**Claude Science (beta) rolling out inside Claude on web and in the Claude desktop app, while access via the standalone Claude Science app closes — the second major standalone product, following Claude Design, to fold back into the main interface this week**



— alongside 

**Anthropic introducing file checks in beta for Inference hooks on Claude Enterprise on December 4, letting an organization's security endpoint deny covered claude.ai uploads before Claude stores them**

, and 

**rolling out a beta sidebar redesign for Claude on web and desktop**

; as **OpenAI** completing the category's most consequential voice-unification event of the window —



**Advanced and Standard voice modes retiring from ChatGPT on December 11, with GPT-Live becoming the default voice experience for all affected users**



— with **Grok Build (SpaceXAI)** shipping version 2.0.9 on December 3, improving cloud-send efficiency, session forking, and headless stream-json tool-call typing; **Microsoft Copilot** advancing its generative UI roadmap item to GA status for December while 

**Copilot in SharePoint gaining the ability to build interactive 3D scenes, animated reports, and HTML dashboards from plain-language requests**

; and **Perplexity** shipping 

**a `fetch_url` tool for the Agent API that lets AI agents pull and extract content from known web pages**

, alongside 

**a new capability for developers to register their own external tools — MCP servers — directly with the Perplexity Agent API**

.

---

## At a Glance: December 7 Highlights

Today's window is defined by the category simultaneously collapsing scattered standalone AI surfaces back into unified primary interfaces (Claude Science and Claude Design folding into Claude, voice modes consolidating into GPT-Live), introducing pre-storage security gates that intercept data before it reaches the agent (Claude Enterprise file checks), and extending the programmable tool surface of agent APIs outward to developer-owned MCP servers.

| Product | Key UX Developments |
| :--- | :--- |
| **Claude** | 

**Claude Science (beta) is rolling out inside Claude on web and in the Claude desktop app via a plugin, beginning with Pro, Max, and Ultra plans, while the standalone app closes December 16; Claude Design has already folded in by December 14; a new beta sidebar redesign introduces pinned items, a short Recents list, and a Library for older chats and artifacts; and Inference hooks gain beta file checks for Enterprise that let an organization's security server allow or deny uploads before Claude stores them**

 — the double standalone-app closure is the interface-consolidation event of the Anthropic window: two specialized surfaces (Science and Design) that launched as separate destinations are now plugins within Claude itself, establishing the design precedent that Anthropic's specialized tools converge into the main chat surface rather than fragment the user's workspace. |
| **ChatGPT** | 

**OpenAI retires ChatGPT's Advanced and Standard voice modes on December 11, shifting all users to GPT-Live as the platform's sole voice experience, a move that also affects custom GPTs currently using the older voice technology**

 — the voice consolidation is the interaction-pattern unification event of the OpenAI window: collapsing three voice modes into one removes the user's decision about which voice architecture to invoke and bets the entire conversational-voice UX on GPT-Live's simultaneous-listen-and-speak architecture. |
| **Google Gemini** | 

**Gemini API adds public preview support for updating system instructions and function tools mid-conversation without invalidating the prompt cache, letting developers send new system instructions or update function tools using `added_tools` and `removed_tools` mid-conversation**

 — mid-conversation system-instruction updates are the agentic-steering advance of the Google window: an agent whose instructions can be redirected without flushing conversation history can be corrected mid-task without losing the context that makes it effective. |
| **Microsoft Copilot** | 

**Microsoft's generative UI for Copilot in Microsoft 365 — richer, more visual and interactive responses — enters general availability in December CY2026**

, alongside 

**Copilot in SharePoint gaining the ability to build interactive 3D scenes and models (Babylon.js), animated reports (GSAP), HTML dashboards from list data, and interactive forms that turn SharePoint into a guided interface for AI-powered business processes**

 — the generative UI GA is the interface-evolution advance of the Microsoft window: Copilot responses that render as interactive, filterable data experiences rather than text blocks establish a new output modality in which the agent's answer is itself a navigable workspace. |
| **Grok Build (SpaceXAI)** | 

**Grok Build 2.0.9 ships December 3 with `grok about` displaying version, account, and system details in text or JSON; `grok generate-rule` for interactive creation of project or user rule files; `--resume=-N` to resume the Nth most recent session; cloud sends uploading far less data while explaining when a custom model endpoint cannot start a cloud session; and headless `--output-format stream-json` now writing file reads as `readToolCall` and shell commands as `shellToolCall`**

 — the cloud-send data-reduction and the typed headless stream events together are the agentic-transparency advance of the SpaceXAI window: a developer watching a cloud agent run from a remote terminal now receives both leaner payloads and semantically typed event entries, making headless agent output legible as structured data rather than raw text. |
| **Perplexity** | 

**Perplexity's Agent API gains a `fetch_url` tool that agents can use to pull and extract content from known web pages, and developers can now register their own external tools — MCP servers — directly with the Agent API**

 — the `fetch_url` tool and MCP server registration together are the agentic-tool-surface expansion of the Perplexity window: an agent that can read a specific known URL rather than only discovering content through search has deterministic document-access capability, and an API that accepts developer-registered MCP servers becomes extensible through the same tool-protocol layer the category is standardising on. |

---

## Product Highlights

### Claude / Anthropic: Science and Design Fold In, the Sidebar Gets a Library, and Enterprise Gets a DLP Gate

Anthropic's most consequential interaction-design event of this window is the **Claude Science plugin migration** — the December 2 rollout that for the first time brings the company's scientific research workbench into the main Claude interface as a plugin, closing the second major standalone product this week after Claude Design.



Access to Claude Science (beta) is rolling out inside Claude on the web and in the Claude desktop app; access via the standalone Claude Science app will close; once users add the Claude Science plugin, Science is accessible in chats in Claude on the web and the desktop app; this change is rolling out to Pro, Max, and Ultra plans first with Team and Enterprise plans to follow; existing users of the standalone app can continue using it where it's installed until December 16, 2026, or January 8, 2027 on Enterprise plans.

Claude Science isn't going away: users can still analyze data, connect to remote compute, search scientific databases, review the literature, and create reproducible figures.

 The UX significance of the migration is the **plugin-as-consolidation** design pattern it establishes: rather than maintaining a separate desktop application with its own authentication, window, and update cycle, Anthropic is routing a specialized domain capability through the same plugin mechanism that governs all Claude tool access. This makes the trust architecture for scientific data access — which organization can connect to what compute, under which plan — governed by the same admin controls and audit layer that governs every other Claude plugin, rather than a separate security perimeter that security teams must manage independently.



Claude Design went the same way a day earlier, with its standalone site closing on December 14; the pattern is clear — what launched as a separate app becomes a plugin inside Claude.

 The two simultaneous closures in the same week are the interface-consolidation signal of the Anthropic December arc: the company is actively reducing the number of distinct entry points a user must navigate and maintain, making the main Claude surface the universal workspace rather than a hub linking out to specialised destinations.

The window's second Anthropic advance is the **beta sidebar redesign** for Claude on web and desktop.



The beta redesign moves most changes into the sidebar, with pinned items, a short Recents list and a Library for older chats; a "Welcome to the new look" prompt offers "Try it out" and "Revert to old experience"; pinned items stay at the top, and scheduled tasks get a pin of their own; Recents now shows only the last day or the last three chats, and "Show All" opens a new Library that also holds artifacts and older chats; layout and sidebar choices are saved to the account.



The "Revert to old experience" opt-out mechanism is the trust-design detail that most distinguishes this rollout from a standard forced update: by giving users an explicit reversion path at the moment of introduction, Anthropic signals that the beta label is active rather than cosmetic — this is a layout being tested, not imposed. The separation of Recents (last 3 chats or 1 day) from the Library (all artifacts and older chats) is the information-architecture advance that scales with the growing volume of agentic work: a sidebar that shows only the most recent activity by default reduces cognitive noise for users doing multi-step tasks, while the Library provides access to the full history of artifacts and conversations without cluttering the working surface.

The window's third Anthropic advance is **Inference hook file checks for Enterprise** — the December 4 beta that extends Claude's existing prompt-interception infrastructure to file uploads.



File checks for Claude Inference hooks are in beta for Claude Enterprise; before a file uploaded on claude.ai is stored or reaches Claude, Anthropic sends its details to the company's AI security server, which allows or denies it; Claude Enterprise admins can let their own security server approve or refuse each file upload; file checks extend Claude Inference hooks from prompts to file uploads; when a member attaches a file on claude.ai, including in Claude Desktop and the mobile apps, the upload waits until the organization's AI security server returns a verdict; a deny means Anthropic does not store the file or pass it to Claude.

The Inference hooks documentation says a file check retains no copy of the file or its frame after the verdict, and its own records hold no file name, label or content; the broader system still stores hook configuration and activity metadata, including verdicts, timestamps and request identifiers.

 The UX implication is a new class of enterprise trust architecture: the agent's data-access surface is now governable at the upload boundary rather than only at the response boundary — an organization's DLP policy becomes enforced before the file exists in Claude's context, not after.

---

### ChatGPT / OpenAI: Two Voice Modes Retire and GPT-Live Inherits the Entire Voice Surface

OpenAI's most consequential interaction-design event of this window is the **GPT-Live voice consolidation** — the upcoming December 11 retirement of Advanced and Standard voice modes that will make GPT-Live the sole voice interface across all ChatGPT plans.



OpenAI will discontinue two legacy voice options in ChatGPT, leaving GPT-Live as the platform's default voice experience; Advanced and Standard voice will disappear from the model picker on December 11, 2026; OpenAI says nearly all ChatGPT voice users have already switched to GPT-Live since its introduction in July; the retirement also affects custom GPTs that currently use the older voice technology.



The UX significance of this consolidation is not the removal of features but the elimination of the voice-mode selection decision: when a user opens ChatGPT's voice interface after December 11, there is no longer a picker to navigate or a capability differential to understand. 

GPT-Live, the mode that will be available from now on, listens and talks at the same time

 — a simultaneous-duplex architecture that makes the interaction model closer to a phone call than to a push-to-talk transcript, fundamentally changing what users expect when they initiate a voice session.



The company plans to continue using Advanced voice for live video and screen sharing; however, that will also come to an end once GPT-Live gains this capability; OpenAI did not provide a timeframe for when live video and screen sharing will roll out to GPT-Live.

 This carve-out is the trust-design detail that most shapes the transition: Advanced voice's retention for visual-context tasks means that GPT-Live's voice unification has a known gap — the moment a user shares their screen or starts a video session, the underlying voice architecture silently shifts back to the legacy system. The interaction consistency that the consolidation promises is therefore conditional on the modality in use, a gap that GPT-Live's roadmap will need to close before the unification is architecturally complete.



While OpenAI notes that most users already rely on GPT-Live, a group of dedicated daily subscribers is speaking out against the move.

 The user resistance is itself an interaction-design signal: power users who chose Advanced voice specifically for its response style or timing characteristics are losing a configuration parameter with no clear migration path for their preference, only an assurance that GPT-Live will eventually absorb Advanced's capabilities.

---

### Google Gemini: Mid-Conversation Steering Without Cache Invalidation

Google's most consequential interaction-design event of this window is the **Gemini API mid-conversation system instruction update** capability entering public preview on December 3.



Gemini API adds public preview support for updating system instructions and function tools mid-conversation without invalidating the prompt cache; developers can send new system instructions or update function tools using `added_tools` and `removed_tools` mid-conversation.



The UX implication of this capability is the **agent-steering-without-restart** design pattern: in every agentic framework before this feature, correcting a running agent's behavior required either appending instructions to the conversation (which can be overridden by the original system prompt) or restarting the session (which loses all conversational context and cached computation). A system-instruction update that leaves the cache intact means the developer or operator can redirect the agent mid-task without discarding the work already completed or paying the latency cost of re-priming the model from scratch.



The API update also coincides with the December 4 changelog noting additional Gemini API changes.

 For multi-step agentic workflows that may run for minutes or hours, mid-task system-instruction updates open a new class of human-in-the-loop intervention: an operator monitoring a long-running agent can inject a scope change, a constraint, or a priority adjustment without killing the session. This is the temporal-UX equivalent of editing a running process rather than terminating and relaunching it — a supervision pattern that the category's move toward background, long-running agents makes increasingly necessary.

---

### Microsoft Copilot: Generative UI Reaches GA and SharePoint Becomes a 3D Report Surface

Microsoft's most consequential interaction-design event of this window is the **Generative UI GA** for Microsoft 365 Copilot — the December roadmap item that for the first time makes Copilot responses on the web interactive, visual experiences rather than text blocks.



Microsoft roadmap item 581864 targets visual, interactive Copilot answers for Microsoft 365 desktop and web in December 2026.

The roadmap entry describes experiences richer, more visual and interactive responses with generative UI designed to help users explore information, make informed decisions, and take action with ease.



The UX shift this represents is the collapse of the generate-then-read pattern: when a Copilot response renders as a filterable dashboard, an interactive chart, or a clickable 3D diagram rather than a text answer, the agent's output becomes a persistent artifact that users navigate rather than a reply that users read once and discard. 

Microsoft calls the approach generative UI; the idea is to give users more ways to explore information, weigh decisions, and act on an answer.

 This is the same design direction that Claude's Artifacts and ChatGPT's canvas surfaces have established — the agent's reply as a live, interactive document — now entering the M365 productivity layer where the majority of enterprise document work happens.

The parallel **Copilot in SharePoint December update** is the generative-UI advance that most directly expands the range of output types Copilot can generate in an enterprise content environment.



SharePoint can now turn data from any list or library into a rich, interactive HTML dashboard or report; Copilot can also draw process flows and diagrams (Mermaid), interactive 3D scenes and models (Babylon.js), and smooth animations (GSAP), as well as plot data on world or US county maps and use a consistent set of icons (Lucide).

With React and Fluent UI, a page can even work like a small interactive app with a familiar Microsoft 365 look; some ideas are easier to understand as a chart, diagram or animation; users can ask in plain language for a report people can click through, filter and explore, without writing code.

 The "without writing code" framing is the delegation-design signal: Copilot in SharePoint is now positioned as the agentic layer that converts a natural-language description of a data view into a fully interactive app-like page, eliminating the developer step that previously separated a business user's data insight from a publishable SharePoint experience.

---

### Grok Build (SpaceXAI): 2.0.9 Types the Headless Stream, Leaner Cloud Sends, and `grok about` for Diagnostics

SpaceXAI's most consequential interaction-design event of this window is **Grok Build 2.0.9** — the December 3 release whose changes converge on a single theme: making headless and cloud-delegated agent runs more legible, more efficient, and easier to diagnose.



Grok Build 2.0.9 ships with `grok about` showing version, account, and system details in text or JSON; `grok generate-rule` helping create project or user rule files interactively; `--resume=-N` resuming the Nth most recent session in the current directory; workflow naming in `--tools` and `--disallowed-tools` in Grok Build 2.0; cloud sends uploading far less data, and explaining when a custom model endpoint cannot start a cloud session; and headless `--output-format stream-json` writing file reads as `readToolCall` and shell commands as `shellToolCall`.



The headless stream-json typing is the developer-observability advance that most changes what it means to consume a running agent's output downstream. Previously, a headless Grok Build run's stream-json output treated all tool interactions as generic events — a file read and a shell command arrived in the same event envelope, requiring the consumer to parse content to understand what kind of operation occurred. 

Headless `--output-format stream-json` now writes file reads as `readToolCall` and shell commands as `shellToolCall`, and writes shell output as text.

 The semantic typing of event entries means that log aggregators, CI/CD pipelines, and monitoring dashboards receiving the stream can apply different handling rules to file reads versus shell executions without parsing the content of each event — the event type itself is the routing signal.



Cloud sends upload far less data, and explain when a custom model endpoint cannot start a cloud session.

 The cloud-send data-reduction is the temporal-UX advance for developers running agents on custom model endpoints: a cloud send that previously uploaded the full session context regardless of what the remote session needed now uploads only what is necessary, reducing both the latency of the cloud-session handoff and its bandwidth cost. The addition of an explicit error message when a custom model endpoint cannot start a session replaces a previously silent failure — a headless agent that would previously halt with no clear indication of why the cloud session did not initialize now surfaces the reason in the stream.



The 2.0 installer creates a cursor-agent command when that name is free, and the Windows installer includes Git.

 The installer's Git bundling is the onboarding-UX advance for new Windows users: a developer setting up Grok Build 2.0 on Windows for the first time no longer needs to have Git separately installed as a prerequisite, eliminating the most common first-run failure mode for a tool that is primarily useful in version-controlled repositories.

---

### Perplexity: The Agent API Gets Deterministic Web Access and Developer-Registered MCP Tools

Perplexity's most consequential interaction-design event of this window is the **`fetch_url` tool for the Agent API** — the December 6 addition that for the first time gives agents using Perplexity's managed runtime the ability to retrieve the full content of a known URL rather than only discovering content through search.



The `fetch_url` tool fetches and extracts content from specific URLs during an Agent API request; it should be used when an application already knows which page, article, document, or report the model should inspect; `fetch_url` is for when full page content from known URLs is needed; `web_search` is for when the model first needs to discover relevant pages.



The UX significance of this distinction is the two-mode retrieval design it formalizes: `web_search` and `fetch_url` are not competing tools but complementary phases of the same agentic research workflow — search to discover, fetch to read. 

The `fetch_url` tool retrieves and extracts the full content of a specific page, rather than just a search snippet; it is useful when an agent needs to actually read a document it found, not just know it exists.

 An agent that can search to identify relevant sources and then fetch their full content without leaving the Agent API runtime has a closed, managed retrieval loop — it does not need to route through external tools or browser-automation infrastructure to perform what is functionally a research workflow.

The simultaneous **developer MCP tool registration** capability is the agentic-extensibility advance that matters most for teams building on Perplexity's infrastructure.



Developers can now register their own external tools — MCP servers — directly with Perplexity; developers building AI agent applications can now register their own tools as custom connectors inside the Perplexity Agent API; no action is needed for website owners, but developers building AI agent tools can now register their own tools directly inside the Perplexity Agent API.

Code Mode lets models replace repeated tool-call round-trips with JavaScript programs that run enabled tools in parallel and filter results; Code Mode runs scripts inside an embedded QuickJS WebAssembly runtime within the agent loop; a single program can execute tool calls in parallel, branch on results, remove duplicates and filter raw payloads before selected output returns to the model's context.

 The pairing of MCP tool registration with Code Mode's parallel execution architecture is the agentic-composition advance of the Perplexity window: a developer who registers a custom MCP server and enables Code Mode can write a single JavaScript program that calls their tool, the `fetch_url` tool, and `web_search` in parallel, filters and deduplicates the results, and delivers a cleaned payload to the model — all within a single Agent API request, without round-tripping.

---

## The Bigger Picture: Standalone Apps Fold In, Voice Consolidates, and Agents Get New Trust Gates

The 48 hours ending December 7, 2026 reveal the category's current consolidation arc with unusual clarity: **the ambient-agent platforms that spent 2026 launching specialized surfaces are now pulling those surfaces back into unified interfaces, the voice interaction layer is completing its migration from a multi-mode picker to a single architecture, and the trust infrastructure around what agents can store, access, and execute is being hardened at the boundary — before data reaches the model — rather than after.** Claude Science and Claude Design folding into Claude as plugins is not a product sunsetting story — it is the interaction-design answer to a problem every agentic platform will eventually face: specialized tools that launched as destinations create workspace fragmentation, forcing users to maintain separate sessions, authentication states, and mental models for capabilities that share the same underlying model and context. By migrating them into the main interface as plugins, Anthropic establishes the main Claude surface as the universal workspace, with tool capability toggled rather than navigated to. OpenAI's voice consolidation into GPT-Live is the same design logic applied to voice interaction: a three-mode picker (Advanced, Standard, Live) that required users to understand architectural differences between voice implementations is being replaced by a single simultaneous-duplex voice surface that removes the decision entirely. Microsoft's Generative UI GA and SharePoint's 3D/animated report capabilities are the same consolidation story at the output layer: Copilot responses that render as interactive visual experiences rather than text collapse the generate-then-export workflow into a single step, making the agent's output the final artifact rather than raw material for a human to format. Anthropic's Enterprise file checks for Inference hooks, Perplexity's `fetch_url` tool with explicit search-vs-read semantics, and Grok Build 2.0.9's typed headless stream events all address the same underlying trust question from three different angles: what exactly did the agent touch, store, or execute, and can the platform tell you with enough precision to govern it? The inference hook that intercepts a file before storage, the fetch tool that reads a specific known URL rather than a search result, and the stream-json event that labels a file read differently from a shell command are all expressions of the same design thesis: ambient agents operating across enterprise data, web content, and developer infrastructure become trustworthy not through blanket restrictions but through granular, legible disclosure of exactly what action was taken at exactly which boundary.

---

## References

[1] claude.com. (2026). *Changelog — Access to Claude Science is moving into Claude*. [https://claude.com/changelog/claude-science-moving-into-claude](https://claude.com/changelog/claude-science-moving-into-claude)

[2] claude.com. (2026). *Claude Science migration FAQ*. [https://claude.com/docs/claude-science/migration-faq](https://claude.com/docs/claude-science/migration-faq)

[3] clauding.de. (2026). *Claude Science Moves Into Claude, and the Standalone App Winds Down on December 16*. [https://clauding.de/en/posts/claude-science-wechselt-in-claude/](https://clauding.de/en/posts/claude-science-wechselt-in-claude/)

[4] ventureatlas.org. (2026). *Anthropic starts closing the standalone Claude Science app*. [https://www.ventureatlas.org/news/2026-12-02-anthropic-claude-science-in-claude](https://www.ventureatlas.org/news/2026-12-02-anthropic-claude-science-in-claude)

[5] datastudios.org. (2026). *Claude Science app shuts down December 16: moving projects into Claude*. [https://www.datastudios.org/post/claude-science-app-shuts-down-december-16-moves-into-claude](https://www.datastudios.org/post/claude-science-app-shuts-down-december-16-moves-into-claude)

[6] cryptobriefing.com. (2026). *Anthropic rolls out a beta sidebar redesign for Claude on web and desktop*. [https://cryptobriefing.com/anthropic-claude-beta-sidebar-redesign/](https://cryptobriefing.com/anthropic-claude-beta-sidebar-redesign/)

[7] dailyaibrief.com. (2026). *Anthropic rolls out a new look for Claude on the web*. [https://dailyaibrief.com/news/anthropic-claude-web-new-look-beta-iyyQdRsl](https://dailyaibrief.com/news/anthropic-claude-web-new-look-beta-iyyQdRsl)

[8] unite.ai. (2026). *Anthropic Adds Pre-Storage File Checks to Claude Enterprise*. [https://www.unite.ai/anthropic-adds-pre-storage-file-checks-to-claude-enterprise/](https://www.unite.ai/anthropic-adds-pre-storage-file-checks-to-claude-enterprise/)

[9] ai-tldr.dev. (2026). *Claude Inference hooks file checks — security servers can block uploads*. [https://ai-tldr.dev/releases/anthropic-claude-inference-hooks-file-checks/](https://ai-tldr.dev/releases/anthropic-claude-inference-hooks-file-checks/)

[10] superpowerdaily.com. (2026). *Anthropic adds Enterprise file checks to block uploads before Claude stores them*. [https://superpowerdaily.com/posts/anthropic-adds-enterprise-file-checks-to-block-uploads-before-claude-stores-them](https://superpowerdaily.com/posts/anthropic-adds-enterprise-file-checks-to-block-uploads-before-claude-stores-them)

[11] releasebot.io. (2026). *Claude Updates by Anthropic — December 2026*. [https://releasebot.io/updates/anthropic/claude](https://releasebot.io/updates/anthropic/claude)

[12] releasebot.io. (2026). *Claude Developer Platform Updates by Anthropic — December 2026*. [https://releasebot.io/updates/anthropic/claude-developer-platform](https://releasebot.io/updates/anthropic/claude-developer-platform)

[13] interestingengineering.com. (2026). *OpenAI pulls the plug on two major voice modes as GPT-Live takes over*. [https://interestingengineering.com/ai-robotics/chatgpt-drops-two-voice-modes-december-2026](https://interestingengineering.com/ai-robotics/chatgpt-drops-two-voice-modes-december-2026)

[14] androidauthority.com. (2026). *OpenAI is sunsetting ChatGPT Advanced and Standard voice next month*. [https://www.androidauthority.com/openai-retiring-chatgpt-advanced-standard-voice-3733978/](https://www.androidauthority.com/openai-retiring-chatgpt-advanced-standard-voice-3733978/)

[15] androidheadlines.com. (2026). *ChatGPT Is Killing Off Standard Voice Modes and Users Are Frustrated*. [https://www.androidheadlines.com/2026/11/openai-retires-chatgpt-older-voice-modes.html](https://www.androidheadlines.com/2026/11/openai-retires-chatgpt-older-voice-modes.html)

[16] ai.google.dev. (2026). *Release notes — Gemini API*. [https://ai.google.dev/gemini-api/docs/changelog](https://ai.google.dev/gemini-api/docs/changelog)

[17] releasebot.io. (2026). *Gemini API Updates by Google — December 2026*. [https://releasebot.io/updates/google/gemini-api](https://releasebot.io/updates/google/gemini-api)

[18] m365admin.handsontek.net. (2026). *Microsoft Copilot (Microsoft 365): Richer, more visual responses with generative UI*. [https://m365admin.handsontek.net/microsoft-copilot-microsoft-365-richer-visual-responses-generative-ui/](https://m365admin.handsontek.net/microsoft-copilot-microsoft-365-richer-visual-responses-generative-ui/)

[19] windowsforum.com. (2026). *Microsoft 365 Copilot Plans Interactive Generative UI for Desktop and Web in December 2026*. [https://windowsforum.com/news/microsoft-365-copilot-plans-interactive-generative-ui-for-desktop-and-web-in-december-2026.455421/](https://windowsforum.com/news/microsoft-365-copilot-plans-interactive-generative-ui-for-desktop-and-web-in-december-2026.455421/)

[20] techcommunity.microsoft.com. (2026). *What's New in Copilot in SharePoint: December 2026*. [https://techcommunity.microsoft.com/blog/spblog/whats-new-in-copilot-in-sharepoint-december-2026/4535424](https://techcommunity.microsoft.com/blog/spblog/whats-new-in-copilot-in-sharepoint-december-2026/4535424)

[21] elevenforum.com. (2026). *What is New in Copilot in SharePoint and OneDrive for December 2026*. [https://www.elevenforum.com/t/what-is-new-in-copilot-in-sharepoint-and-onedrive-for-december-2026.51338/](https://www.elevenforum.com/t/what-is-new-in-copilot-in-sharepoint-and-onedrive-for-december-2026.51338/)

[22] grok.com. (2026). *Grok Build changelog — 2.0.9*. [https://grok.com/product/build/changelog](https://grok.com/product/build/changelog)

[23] releasebot.io. (2026). *Grok Build Updates by xAI — December 2026*. [https://releasebot.io/updates/xai/grok-build](https://releasebot.io/updates/xai/grok-build)

[24] github.com/pugport. (2026). *model-update: Grok Build 2.0 unifies the Grok and Cursor CLIs*. [https://github.com/pugport/pugport/issues/136](https://github.com/pugport/pugport/issues/136)

[25] docs.perplexity.ai. (2026). *Fetch URL Content — Perplexity Agent API*. [https://docs.perplexity.ai/docs/agent-api/tools/fetch-url-content](https://docs.perplexity.ai/docs/agent-api/tools/fetch-url-content)

[26] seocode.io. (2026). *What's new in SEO, Search and AI — December 6, 2026*. [https://seocode.io/whats-new/google-december-2026-core-update-preannounced-2026-12-06](https://seocode.io/whats-new/google-december-2026-core-update-preannounced-2026-12-06)

[27] unite.ai. (2026). *Perplexity Adds Code Mode to Agent API for Parallel Tool Calls*. [https://www.unite.ai/perplexity-adds-code-mode-to-agent-api-for-parallel-tool-calls/](https://www.unite.ai/perplexity-adds-code-mode-to-agent-api-for-parallel-tool-calls/)

[28] releases.sh. (2026). *Perplexity Release Notes & Changelog — December 2026*. [https://releases.sh/perplexity](https://releases.sh/perplexity)