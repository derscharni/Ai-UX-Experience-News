# UX Briefing: Agents Escape the Chat Box and Dictate the Desktop

**December 18, 2026**

Good morning. The 48 hours ending December 18, 2026 are defined by three simultaneous surface-expansion and ambient-agent events: **Anthropic** completing its most consequential canvas-consolidation and ambient-input week of the quarter — 

Anthropic began rolling out **Claude quick write** in beta on December 17, 2026, for Claude Desktop on Mac, Windows and Linux — once it is on, you hold one key, talk, and your words appear where your cursor sits in almost any app, not just Claude's own chat box, whether that is an email draft, a document or a message box

 — alongside 

Anthropic taking Claude Sheets, Whiteboards, Motion and Claude Data's certified queries and live sharing out of beta on December 17

, and 

OpenTelemetry tracing reaching general availability on the Claude Platform on December 16, 2026

; **Google Gemini** completing its most consequential voice-agent UX advance of the December window — 

on December 14, 2026, Google began rolling out a new version of Gemini Live that carries out several tasks during a spoken conversation, turns what a phone camera or shared screen shows into Google Sheets and Google Docs files, and keeps working after the user ends the call

; **OpenAI** shipping its first ChatGPT surface on the wrist — 

OpenAI launched its first ChatGPT app for Apple Watch on December 17, built for dots

; and **Perplexity** completing a double-shot advance — 

Perplexity for Engineering, a coding agent that switches frontier models mid-task, runs on any machine, and keeps working after the laptop closes, with Perplexity for Engineering letting engineers orchestrate frontier models from one workspace, in the Mac app or the Perplexity CLI

 — alongside 

Perplexity integrating CrowdStrike Falcon to run a Falcon sensor inside Perplexity Computer sandboxes and review each agent session in the Falcon console the security team already uses

.

---

## At a Glance: December 18 Highlights

Today's window is defined by the category simultaneously breaking the agent out of the chat box and into every native app on the user's desktop (Claude quick write), collapsing the spoken voice session boundary so that agents keep working after the user hangs up (Gemini Live post-hang-up tasks), bringing the persistent AI teammate to the developer's coding environment across machines (Perplexity for Engineering), and reaching the user's wrist for the first time as a Dot-first interface (ChatGPT Apple Watch).

| Product | Key UX Developments |
| :--- | :--- |
| **Claude** | 

Launched December 17, Claude quick write lets users hold a shortcut to dictate text directly in emails, documents, Slack, or websites, with Claude also drafting or editing based on context, supporting 60 languages for dictation and working on Free, Pro, Max, and Ultra plans, only listening while the shortcut is held and storing no audio

, alongside 

Claude Sheets, Whiteboards, Motion and Claude Data's certified queries and live sharing all leaving beta on December 17

, and 

Claude for PowerPoint building several slides at once so users get a full deck back sooner, and sign-in to supported plugins with a Claude account reaching beta

. |
| **ChatGPT** | 

OpenAI launched its first ChatGPT app for Apple Watch on December 17, built for dots, with the app only talking to the user's dot, not ordinary ChatGPT chats

, alongside 

ChatGPT and the user's Dot now adding items to Reminders, controlling lights in the Home app, updating a contact, and setting alarms on iPhone

, with 

ChatGPT letting plugin editors update instructions, reference files, descriptions, names, and skills directly in a visual editor

. |
| **Google Gemini** | 

Google began rolling out a new version of Gemini Live that carries out several tasks during a spoken conversation, turns camera or shared-screen input into Google Sheets and Google Docs files, and keeps working after the user ends the call, with the update described as: "Gemini Live can now work on several tasks while you talk, act on what you show it, and finish the job after you hang up"

, alongside 

Gemini Live 1 lifting the Tau-Bench 3.0 Voice task completion rate to 88.0% and powering a major update to Gemini Live in the Gemini app enabling more fluid conversations while handling tasks asynchronously

. |
| **Microsoft Copilot** | 

Microsoft introduced a branded footer in the Microsoft Copilot app across Windows, Web, Android, iOS and Mac — a co-branding experience that enables administrators to leverage the organisation-supported logo already managed in the Microsoft Admin Center theme settings and display it in the footer of the Chat screen, paired with a fixed label: "Approved by"

, continuing the broader December 15 release that includes Researcher export formats and Outlook mobile UX improvements. |
| **Grok (SpaceXAI)** | 

The Grok Bot changelog adds a December 16 entry in which Confirm Purchases moves to Settings › Permissions, voice calls redial when they drop while connecting, and recover a microphone that stopped

, with 

Grok Build shipping MCP tooling updates including `grok mcp list-tools` to print tools offered by a named MCP server and `grok mcp login` for browser-based sign-in

. |
| **Perplexity** | 

Perplexity for Engineering, a coding agent that switches frontier models mid-task and runs on any machine, launching with Connected Devices so a task can run on a laptop, a workstation, or a remote Linux or GPU server, and Perplexity Teammates, persistent agents, taking on long-running work and keeping going after the laptop closes

, alongside 

Perplexity integrating CrowdStrike Falcon to run a Falcon sensor inside Computer sandboxes, letting teams review activity inside each sandbox and investigate potential threats using existing tools and workflows

. |

---

## Product Highlights

### Claude / Anthropic: The Desktop Becomes the Canvas, and the Artifact Suite Goes GA

Anthropic's most consequential interaction-design event of this window is a surface-boundary collapse: **Claude quick write** is the first Claude feature that places the assistant's output capability at the cursor position of any third-party app on the user's computer — a move that dissolves the interaction constraint that has governed every AI assistant since the category began, which is that the user must bring their context to the AI's input box rather than the reverse.



Claude can now take dictation in almost any app on the user's computer: Anthropic began rolling out quick write in beta on December 17, 2026, for Claude Desktop on Mac, Windows and Linux; once it is on, the user holds one key, talks, and the words appear where the cursor sits, whether that is an email draft, a document or a message box — and Claude tidies up what is said by default, so a sentence where the user changes their mind halfway comes out clean.

 The trust-design boundary that most carefully scopes this integration is the hold-to-activate model: 

the feature listens only while the user holds down the keyboard shortcut

, and 

quick write only listens while the user holds the shortcut and does not take screenshots; if Claude needs to read text in a window the user has not selected, it asks first, unless the user has chosen to always allow it for that app or site

. The consent-at-activation design is the trust pattern that makes system-wide dictation safe at this stage of ambient AI rollout: unlike a background listener that stays open continuously, the hold-key model means the microphone's scope is bounded by the duration of a deliberate physical gesture rather than an ambient permission grant.

The parallel **Claude Sheets, Whiteboards, Motion, and Claude Data GA** wave is the collaborative-canvas advance of the Anthropic window. 

Claude Sheets reached general availability with users asking for a tracker, budget, or financial model and Claude building a working sheet that the user, their team, and Claude can edit together; Claude Whiteboards went generally available on the same date, as did Claude Motion on Team and Enterprise plans, which lets users animate their charts, text, shapes, and images and change any word, number, or timing.

 The governance detail that matters for Enterprise admins is a time-bounded default-on flip: 

on Enterprise, Sheets, Whiteboards and Motion turn on by default on January 6, 2027 for eligible organisations whose owner has not chosen a setting

 — the same inversion-of-consent pattern that Claude Duet's December 17 Team auto-activate demonstrated, now applied to the artifact canvas surface. Meanwhile, 

OpenTelemetry tracing reaching general availability on December 16, 2026 on the Claude Platform — including Claude Platform on AWS and Claude Models on Google Cloud — means that if teams already send Claude Code or Cowork traces to their observability tool, the agents they build on the Claude Platform can also show up in the same place

. This is the **trust-infrastructure maturation** event of the developer window: agentic workflows that previously ran opaquely are now first-class observable spans in Datadog, Grafana, PostHog, or any OpenTelemetry-compatible tool an enterprise already operates.

---

### Google Gemini: Live Becomes a Background Agent That Outlasts the Conversation

Google's most consequential interaction-design event of this window is not the full-duplex Duplex 1 model (covered in yesterday's briefing) but rather the **Gemini Live post-hang-up task engine** — the December 14 rollout that for the first time turns a spoken voice session into an instruction event whose execution extends past the moment the user ends the call, fundamentally rewriting the temporal assumption that a voice assistant's work is bounded by the duration of the conversation.



Google says the improved Gemini Live is able to hold a natural voice conversation while juggling multiple tasks; Google's group product manager for Gemini Live confirmed that the new capabilities are rolling out for free on Android and iOS in more than 70 languages and dialects; before this update, to get Gemini to do something, the user had to stop the conversation and wait for it to finish — users can now ask Gemini to find a restaurant, write an email, set a calendar reminder, and keep talking about something else.

 The temporal-UX significance of this shift is the **decoupling of instruction time from execution time**: the user's spoken request is now a task-initiation event rather than a task-completion trigger, and the conversation can continue — or end entirely — while the work proceeds. 

Gemini Live can find somewhere to eat near an upcoming appointment, answer an email or create a calendar reminder, then report progress during conversational pauses; work can continue with the phone locked or another app open, with a notification when it finishes.



The trust-design detail that bounds this expansion is the notification-on-completion model: 

work continues after the user hangs up — the phone can be locked and Gemini keeps going across Gmail, Calendar, Drive, Docs, Sheets and the web, then sends a notification; with Memory turned on, it picks up where the user left off and mentions finished tasks

. This notification-at-completion gate is the asynchronous-UX equivalent of the synchronous approval prompts that govern Gemini Agent's purchase confirmations: rather than pausing to ask permission mid-task, the system completes the work and surfaces the result at a natural attention moment. The camera-to-document path is the interaction-creativity advance within this release: 

the new feature lets users assign tasks like ordering tickets from a movie poster photo, creating a shopping list from a fridge snapshot, or even starting a shopping order

 — camera input becoming an instruction primitive rather than a query surface.

---

### ChatGPT / OpenAI: Dots Reach the Wrist and the Plugin Authoring Surface Opens

OpenAI's most consequential interaction-design event of this window is the **ChatGPT Apple Watch app** — the December 17 release that gives Dots their first wrist-native surface, reducing the interaction cost of reaching a persistent AI teammate from "unlock phone, open app" to "raise wrist."



OpenAI is rolling out its first ChatGPT app for Apple Watch; users can now reach their Dot from their watch face or their Mac's menu bar.

 The design scope of the Watch app is tightly Dot-specific: 

the Apple Watch app is not a general-purpose ChatGPT client; OpenAI demonstrated three ways to reach a ChatGPT Dot from the watch face

, with 

users able to read the Dot's messages, respond by typing or speaking, or even place a voice call inside the app — it also allows users to add shortcuts for chat, dictation, and calls right on the watch face

. The deliberate constraint — only Dots, not general ChatGPT chats — is an **interaction-scoping decision** that reflects the same delegation-first design philosophy that animated Dots' original launch: a wrist surface is optimised for fast, task-oriented exchanges with a persistent agent rather than open-ended exploratory conversation. 

Apple Watch is collecting AI apps quickly — Meta brought Muse to the watch in November, Anthropic released a Claude app with voice mode on December 1, and Grok Bot added voice calls on December 10

 — the Watch is becoming the ambient-reach surface for AI agents at the same pace that smartphones became the ambient-reach surface for the web.

The parallel **plugin visual editor** is the authoring-surface advance of the OpenAI window. 

ChatGPT now lets plugin editors update instructions, reference files, descriptions, names, and skills directly in a visual editor — for example, opening a skill and updating a single instruction or correcting a detail in a reference file.

 This shifts the plugin authoring model from a text-configuration workflow to a structured-editing surface — the same visual-editor pattern that Claude's MCP plugin developer tools introduced earlier this month, now expressed in ChatGPT's plugin ecosystem. The UX implication for teams managing internal ChatGPT plugins is a reduction in the skill-configuration tax: a product manager can now correct a plugin's behaviour without editing raw instruction text.

---

### Perplexity: The Coding Agent Goes Async Across Machines and Its Sandbox Gets a Security Sensor

Perplexity's most consequential interaction-design event of this window is the **Perplexity for Engineering** December 17 launch — the release that moves Perplexity from a search-and-research tool into a persistent coding-agent environment where work continues across machines and outlasts any individual session.



With Teammates, engineers can give persistent agents standing assignments and the agents can follow up on their own; a Teammate lives in the sidebar next to the engineer's projects and history, and it keeps working on long-running tasks after the laptop closes; engineers hand off work to a Teammate in Perplexity or in Slack; Teammates check in and report on their work, and they do not take consequential actions without approval; a Teammate stays on its assignment and keeps a history of what it has done and when.

 The trust-design detail embedded in the Teammate architecture is the **approval-before-consequential-action** gate that runs in parallel with the async-execution model: an agent that keeps working after the laptop closes could in principle act on the user's behalf indefinitely without oversight; the explicit check-in-and-approval loop is the design constraint that bounds this autonomy to reversible work unless the user has explicitly authorised the next irreversible step. 

The launch was described as a move away from Perplexity's conversational search roots and into direct competition with Cursor, Claude Code and Codex; Perplexity for Engineering can import SSH configurations, MCP servers and skills from Cursor, Claude Code and Codex

 — the import capability is the **migration-friction eliminator** that most directly removes the switching cost for developers who have already configured toolchains in competing environments.

The simultaneous **CrowdStrike Falcon integration** is the sandbox-security advance of the Perplexity window. 

The integration lets teams run a CrowdStrike Falcon sensor inside Perplexity Computer sandboxes and review activity inside each sandbox and investigate potential threats using the same tools and workflows they already rely on.

 The architectural significance of this release is the **continuous security visibility inside the agent execution environment**: 

for added visibility, an enterprise administrator adds the organisation's CrowdStrike customer ID and turns on the integration; when a user starts a session, Perplexity retrieves the CID, creates the sandbox, and starts the Falcon sensor inside it

. This is the trust-design precedent that moves sandbox-level agent observability from an Anthropic or OpenTelemetry signal (what the model did) to a security-stack signal (what the sandbox process did) — a qualitatively different audit layer that enterprise security teams can operate through tools and runbooks they already own.

---

### Microsoft Copilot: The Branded Footer as a Trust-Identity Primitive

Microsoft's most consequential interaction-design event of this window is not a new agent capability but a **trust-provenance signal** surfaced at the chat-screen level: the branded footer that administrators can now enable inside the Microsoft 365 Copilot app, which turns every conversation with the enterprise's Copilot deployment into a visually certified interaction.



The December 15 release introduces a custom organisation branding experience in the Microsoft Copilot app that helps organisations present an admin-approved visual identifier directly within the Chat screen — specifically, enabling administrators to leverage the organisation-supported logo already managed in the Microsoft Admin Center theme settings and display it in the footer of the Chat screen, paired with a fixed label: "Approved by"; administrators can now configure the Microsoft Copilot app for their organisation to show their organisation logo in the Chat screen footer.

 The governance design is opt-in and admin-controlled: 

global admins can now show their organisation's logo, optionally with a label like "Managed by", in the footer of Copilot Chat; it is off by default.



The UX significance of this release is the **anti-impersonation signal** it establishes at the conversation layer. As AI agents become addressable via email (ChatGPT Dots email), voice calls (Gemini Agent), and wrist surfaces (ChatGPT Apple Watch), the risk of AI phishing — a fake Copilot surface harvesting sensitive employee inputs — scales proportionally. A branded footer that only an organisation's global admin can enable, drawing from the same logo asset used across all Microsoft 365 apps, creates a visual trust anchor that is difficult to spoof without admin-level access. 

This change helps users verify that they are using their organisation-approved AI tool; organisations need a clear, consistent way to display their branding and approval within the Copilot experience; this update improves trust and recognition by integrating existing admin-managed logos directly in the Chat module.

 This is the same design principle that browser padlocks established for HTTPS — a persistent, low-friction visual signal that the channel the user is operating in is the authenticated, enterprise-controlled one.

---

### Grok (SpaceXAI): Bot UX Tightens Purchase Controls and Build Extends MCP Tooling

SpaceXAI's interaction-design story in this window is incremental rather than landmark — the Grok Bot changelog's most recent entry after the 1.11.3 app-publishing release addresses trust-sensitive settings organisation rather than new capability. 

The December 16 Grok Bot changelog entry moves Confirm Purchases to Settings › Permissions

 — a settings-architecture change that re-classifies the purchase-confirmation toggle as a permissions-level control rather than a preference, surfacing it alongside other high-stakes authorisations rather than burying it in general settings. This is a **trust-surface taxonomy** correction: placing purchase confirmation inside Permissions rather than Settings signals to users (and enterprise administrators reviewing access controls) that approving or disabling purchase confirmation is a governance decision, not a UI preference. 

Voice calls now redial when they drop while connecting, recover a microphone that stopped, and keep the voice the user saved

 — continuity fixes that reduce the interruption surface in voice-approval workflows that 1.11.2 introduced for pending action cards.

On the developer side, 

Grok Build now includes `grok mcp list-tools <name>` to print the tools (with argument names) offered by a named MCP server, and `grok mcp login <name>` to let users sign in through the browser

 — the MCP tooling introspection advance that closes a developer-experience gap: an engineer configuring an agentic workflow who needs to verify which tools a given MCP server exposes no longer needs to read server documentation separately; the tool inventory is surfaced at the CLI level where the workflow is being assembled.

---

## The Bigger Picture: Agents Escape the Chat Box and Dictate the Desktop

The 48 hours ending December 18, 2026 mark the week the leading AI platforms resolved a constraint that has defined every AI interaction surface since the category began: **the user must bring their context to the AI**. Claude quick write inverts this by placing the assistant's output capability at the cursor position of any app on the desktop, with a held key as the activation gesture. Gemini Live's post-hang-up task engine inverts it in the temporal dimension: the user no longer needs to maintain an open session for the agent to keep working — a voice conversation becomes a task-initiation event whose execution extends past the moment the call ends. Perplexity for Engineering's async Teammates invert it at the machine-and-session boundary: a coding agent that keeps working after the laptop closes does not require the developer's sustained presence to make progress. These are three expressions of the same design principle: **the agent's operational boundary has decoupled from the user's attention boundary**. The trust-design implications are proportional. Claude quick write's hold-to-activate model is the deliberate physical gate that keeps the ambient-dictation surface from becoming a continuous listener. Gemini Live's notification-on-completion model is the asynchronous-accountability layer that surfaces completed actions at a natural attention moment rather than demanding that the user watch the agent work. Perplexity Teammates' approval-before-consequential-action gate is the check-in pattern that keeps long-running async agents from accumulating irreversible actions without oversight. ChatGPT's Apple Watch Dot app and Microsoft's branded Copilot footer are the same week's contributions to a different layer of the same problem: when AI agents are reachable from the wrist and visually indistinguishable from each other on a screen, the interaction surface must carry its own trust identity — through watch-face complications that identify the specific Dot the user has authorised, and through admin-managed branded footers that certify the enterprise-controlled AI channel at the conversation level. The window's macro signal is a category that has simultaneously expanded the agent's output footprint to every desktop application, every Google service that persists past a voice call, and every development machine a Teammate can reach — and is visibly scrambling to build the trust primitives that keep those expanded footprints governable.

---

## References

[1] x.com/i/trending/2133635615686357136. (2026). *Anthropic's Claude Adds Voice Dictation to Any Desktop App*. [https://x.com/i/trending/2133635615686357136](https://x.com/i/trending/2133635615686357136)

[2] adigitalboom.com. (2026). *Claude Dictation Shortcut: How Quick Write Works on Desktop*. [https://adigitalboom.com/news/claude-dictation-shortcut/](https://adigitalboom.com/news/claude-dictation-shortcut/)

[3] notebookcheck.net. (2026). *Claude quick write dictates into any app: What Anthropic keeps*. [https://www.notebookcheck.net/Claude-quick-write-dictates-into-any-app-What-Anthropic-keeps.1482408.0.html](https://www.notebookcheck.net/Claude-quick-write-dictates-into-any-app-What-Anthropic-keeps.1482408.0.html)

[4] news.lavx.hu. (2026). *Claude quick write brings system-wide dictation to desktop, with privacy caveats*. [https://news.lavx.hu/article/claude-quick-write-brings-system-wide-dictation-to-desktop-with-privacy-caveats](https://news.lavx.hu/article/claude-quick-write-brings-system-wide-dictation-to-desktop-with-privacy-caveats)

[5] explainx.ai. (2026). *Claude Quick Write: Dictate Into Almost Any Desktop App, Plus Live Translation and 60 Dictation Languages*. [https://explainx.ai/blog/claude-quick-write-dictation-any-desktop-app-live-translation-60-languages-privacy-plans-december-2026](https://explainx.ai/blog/claude-quick-write-dictation-any-desktop-app-live-translation-60-languages-privacy-plans-december-2026)

[6] claude.com. (2026). *Changelog — Claude quick write, Sheets, Whiteboards, Motion GA*. [https://claude.com/changelog](https://claude.com/changelog)

[7] fourweekmba.com. (2026). *Claude Sheets Leaves Beta After 37 Days, Now on Free Plans*. [https://fourweekmba.com/ai-claude-sheets-leaves-beta-after-37-days-now-on-free-plans/](https://fourweekmba.com/ai-claude-sheets-leaves-beta-after-37-days-now-on-free-plans/)

[8] superpowerdaily.com. (2026). *Anthropic adds free access to Claude Whiteboards, but keeps sharing restricted*. [https://superpowerdaily.com/posts/anthropic-adds-free-access-to-claude-whiteboards-but-keeps-sharing-restricted](https://superpowerdaily.com/posts/anthropic-adds-free-access-to-claude-whiteboards-but-keeps-sharing-restricted)

[9] claude.com. (2026). *Claude Whiteboards is now generally available*. [https://claude.com/changelog/claude-whiteboards-is-now-generally-available](https://claude.com/changelog/claude-whiteboards-is-now-generally-available)

[10] windowsforum.com. (2026). *Claude for Microsoft 365: Word Gets Edit Review, PowerPoint Builds Slides in Parallel*. [https://windowsforum.com/news/claude-for-microsoft-365-word-gets-edit-review-powerpoint-builds-slides-in-parallel.457273/](https://windowsforum.com/news/claude-for-microsoft-365-word-gets-edit-review-powerpoint-builds-slides-in-parallel.457273/)

[11] claude.com. (2026). *OpenTelemetry for the Claude Platform is generally available*. [https://claude.com/resources/articles/agent-observability-on-the-claude-platform](https://claude.com/resources/articles/agent-observability-on-the-claude-platform)

[12] remio.ai. (2026). *Claude OpenTelemetry Tracing Goes GA*. [https://www.remio.ai/articles/claude-opentelemetry-tracing-goes-ga](https://www.remio.ai/articles/claude-opentelemetry-tracing-goes-ga)

[13] superpowerdaily.com. (2026). *Claude tracing leaves beta with batch-request and per-user tracking*. [https://superpowerdaily.com/posts/claude-tracing-leaves-beta-with-batch-request-and-per-user-tracking](https://superpowerdaily.com/posts/claude-tracing-leaves-beta-with-batch-request-and-per-user-tracking)

[14] ppc.land. (2026). *Gemini Live keeps working after users hang up, free in 70+ languages*. [https://ppc.land/gemini-live-keeps-working-after-users-hang-up-free-in-70-languages/](https://ppc.land/gemini-live-keeps-working-after-users-hang-up-free-in-70-languages/)

[15] letsdatascience.com. (2026). *Google Upgrades Gemini Live to Run Parallel Tasks After Hang-Up*. [https://letsdatascience.com/news/google-upgrades-gemini-live-to-run-parallel-tasks-after-hang-85f0f22f](https://letsdatascience.com/news/google-upgrades-gemini-live-to-run-parallel-tasks-after-hang-85f0f22f)

[16] opentools.ai. (2026). *Gemini Live now does tasks while you talk: what's new, how to use it and what it costs*. [https://opentools.ai/news/gemini-live-update-background-tasks-camera-screen-sharing-how-to-use-free-guide](https://opentools.ai/news/gemini-live-update-background-tasks-camera-screen-sharing-how-to-use-free-guide)

[17] technobezz.com. (2026). *Google Gemini Live Adds Parallel Tasks and Work After Calls End*. [https://www.technobezz.com/news/google-gemini-live-parallel-tasks-background-work](https://www.technobezz.com/news/google-gemini-live-parallel-tasks-background-work)

[18] adaptd.ai. (2026). *Gemini Live now takes your errands and keeps working after you hang up*. [https://adaptd.ai/updates/gemini-live-hands-off-tasks/](https://adaptd.ai/updates/gemini-live-hands-off-tasks/)

[19] jqjo.com. (2026). *Gemini Live Adds Background Task Support*. [https://jqjo.com/2026-12-14/us/technology/en/Gemini-Live-Adds-Background-Task-Support/1348417](https://jqjo.com/2026-12-14/us/technology/en/Gemini-Live-Adds-Background-Task-Support/1348417)

[20] releasebot.io. (2026). *Gemini Updates by Google — December 2026*. [https://releasebot.io/updates/google/gemini](https://releasebot.io/updates/google/gemini)

[21] 9to5mac.com. (2026). *ChatGPT for Apple Watch lets you call or message your Dot from your watch face*. [https://9to5mac.com/2026/12/17/chatgpt-apple-watch-dots-mac-menu-bar/](https://9to5mac.com/2026/12/17/chatgpt-apple-watch-dots-mac-menu-bar/)

[22] adigitalboom.com. (2026). *ChatGPT Apple Watch App: What It Does and Who Can Get It*. [https://adigitalboom.com/news/chatgpt-apple-watch-app/](https://adigitalboom.com/news/chatgpt-apple-watch-app/)

[23] digitaltrends.com. (2026). *ChatGPT on Apple Watch is finally real until you hit the one catch blocking you*. [https://www.digitaltrends.com/phones/chatgpt-on-apple-watch-is-finally-real-until-you-hit-the-one-catch-blocking-you/](https://www.digitaltrends.com/phones/chatgpt-on-apple-watch-is-finally-real-until-you-hit-the-one-catch-blocking-you/)

[24] talkandroid.com. (2026). *ChatGPT Gets Its First Apple Watch App Built Around Dots, With No Wear OS Version Yet*. [https://www.talkandroid.com/541308-chatgpt-apple-watch-app-dots/](https://www.talkandroid.com/541308-chatgpt-apple-watch-app-dots/)

[25] igeeksblog.com. (2026). *ChatGPT launches its first Apple Watch app with Dot support*. [https://www.igeeksblog.com/chatgpt-apple-watch-app-dots/](https://www.igeeksblog.com/chatgpt-apple-watch-app-dots/)

[26] releasebot.io. (2026). *ChatGPT Updates by OpenAI — December 2026*. [https://releasebot.io/updates/openai/chatgpt](https://releasebot.io/updates/openai/chatgpt)

[27] perplexity.ai. (2026). *Introducing Perplexity for Engineering*. [https://www.perplexity.ai/hub/blog/introducing-perplexity-for-engineering](https://www.perplexity.ai/hub/blog/introducing-perplexity-for-engineering)

[28] wpnews.pro. (2026). *Perplexity moves into vibe coding with its rival to Claude Code and Cursor*. [https://wpnews.pro/news/perplexity-moves-into-vibe-coding-with-its-rival-to-claude-code-and-cursor](https://wpnews.pro/news/perplexity-moves-into-vibe-coding-with-its-rival-to-claude-code-and-cursor)

[29] dev.to/paullovelace. (2026). *Perplexity for Engineering Is Live: One Coding Agent, Every Frontier Model, $10.92 a Task*. [https://dev.to/paullovelace/perplexity-for-engineering-is-live-one-coding-agent-every-frontier-model-1092-a-task-56lh](https://dev.to/paullovelace/perplexity-for-engineering-is-live-one-coding-agent-every-frontier-model-1092-a-task-56lh)

[30] news.sulat.com. (2026). *Perplexity for Engineering: the coding agent and CLI*. [https://news.sulat.com/2026/12/18/perplexity-for-engineering/](https://news.sulat.com/2026/12/18/perplexity-for-engineering/)

[31] pivotnews.ai. (2026). *Perplexity Launches a coding agent and claims a top benchmark score*. [https://pivotnews.ai/five/perplexity-launches-a-coding-agent-and-claims-a-top](https://pivotnews.ai/five/perplexity-launches-a-coding-agent-and-claims-a-top)

[32] perplexity.ai. (2026). *Perplexity integrates with CrowdStrike Falcon for added sandbox visibility*. [https://www.perplexity.ai/hub/blog/crowdstrike-falcon-adds-sandbox-visibility](https://www.perplexity.ai/hub/blog/crowdstrike-falcon-adds-sandbox-visibility)

[33] ir.crowdstrike.com. (2026). *CrowdStrike Brings the Falcon Platform to Perplexity Computer*. [https://ir.crowdstrike.com/news-releases/news-release-details/crowdstrike-brings-falcon-platform-perplexity-computer](https://ir.crowdstrike.com/news-releases/news-release-details/crowdstrike-brings-falcon-platform-perplexity-computer)

[34] fourweekmba.com. (2026). *CrowdStrike Goes Inside Perplexity's 1M+ a Day AI Sandboxes*. [https://fourweekmba.com/ai-crowdstrike-goes-inside-perplexitys-1m-a-day-ai-sandboxes/](https://fourweekmba.com/ai-crowdstrike-goes-inside-perplexitys-1m-a-day-ai-sandboxes/)

[35] learn.microsoft.com. (2026). *Release Notes for Microsoft 365 Copilot — December 15, 2026*. [https://learn.microsoft.com/en-us/microsoft-365/copilot/release-notes](https://learn.microsoft.com/en-us/microsoft-365/copilot/release-notes)

[36] releasebot.io. (2026). *Microsoft Copilot Updates by Microsoft — December 2026*. [https://releasebot.io/updates/microsoft/microsoft-copilot](https://releasebot.io/updates/microsoft/microsoft-copilot)

[37] neowin.net. (2026). *Microsoft set to add two Copilot features to reduce phishing and fight fakery*. [https://www.neowin.net/news/microsoft-set-to-add-two-copilot-features-to-reduce-phishing-and-fight-fakery/](https://www.neowin.net/news/microsoft-set-to-add-two-copilot-features-to-reduce-phishing-and-fight-fakery/)

[38] blog.topedia.com. (2026). *Add your organization's logo to the Copilot Chat footer*. [https://blog.topedia.com/posts/add-your-organizations-logo-to-the-copilot-chat-footer](https://blog.topedia.com/posts/add-your-organizations-logo-to-the-copilot-chat-footer)

[39] grok.com. (2026). *Grok Bot changelog*. [https://grok.com/product/bot/changelog](https://grok.com/product/bot/changelog)

[40] releasebot.io. (2026). *Grok Build Updates by xAI — December 2026*. [https://releasebot.io/updates/xai/grok-build](https://releasebot.io/updates/xai/grok-build)