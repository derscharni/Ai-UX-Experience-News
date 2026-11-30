# UX Briefing: Artifacts Become Apps, Agents Take the Desktop, and Copilot Gains a Governance Mirror

**November 30, 2026**

Good morning. The 48 hours ending November 30, 2026 are defined by four simultaneous surface-expansion and governance events: **Anthropic** completing the most consequential extension of its artifact model to date —

**the "Install as app" beta launching November 24, letting users turn any Claude-generated artifact into a fully installed Mac or Windows desktop application with its own icon, window, connectors, and tiered permission system — while monthly recaps exit beta across all plans with Claude Code and Cowork activity included, confirming the week's themes of agent-output permanence and longitudinal self-awareness**

— as **OpenAI** continues settling its **Live Dictation** global rollout and accounting workflow plugins into broad availability across all ChatGPT plans, while the iCloud Mail and Calendar connector integration deepens Dots' ambient grounding in Apple's personal data layer; **Google Gemini** completing the most consequential desktop-agency launch of the November window —

**computer use arriving in the Gemini Mac app on November 19, letting paid subscribers hand off multi-step tasks across local desktop apps and the web via an isolated background window with a live preview in the conversation, alongside shareable Skills with Drive file grounding continuing their rollout to all Workspace and personal accounts as Gems are retired**

— with **Microsoft Copilot**'s **Insights Agent** graduating from Frontier V2 preview to general availability on November 30 with usage analytics and agent-level feedback now queryable in plain English; **Grok (xAI)** shipping **Build 1.0.94** as its latest developer release, adding an `--image` flag for headless prompts and a `grok mcp list-tools` command for pre-flight MCP inspection; and **Perplexity** confirming that over 70 percent of its external token use now flows to Computer and Teammates agent products — the most consequential usage-mix signal the platform has disclosed.

---

## At a Glance: November 30 Highlights

Today's window is defined by the category simultaneously pushing agent outputs off the web and onto the desktop (Claude Install as app, Gemini computer use), hardening the governance layer that supervises those agents (Copilot Insights Agent GA, Grok's MCP inspection command), and surfacing evidence that ambient agents have crossed the majority threshold in real-world usage (Perplexity's 70/30 token split).

| Product | Key UX Developments |
| :--- | :--- |
| **Claude** | **"Install as app" beta launches November 24 for all plans in Claude Desktop, turning artifacts into Mac and Windows desktop apps with their own icons, windows, notification permissions, and optional full computer access; apps update automatically when the underlying artifact changes and each permission change requires a new approval; monthly recaps exit beta across all plans and apps on November 24, now drawing on Claude Code sessions and Cowork tasks** — Install as app is the generative-workspace advance of the Anthropic window: it dissolves the boundary between AI-generated tool and installed software, making every artifact a potential persistent productivity application rather than a scroll-away conversational output. |
| **ChatGPT** | **Live Dictation rolls out globally to all ChatGPT plans on iOS, Android, web, and desktop from November 18, transcribing speech in real time with no 10-minute recording limit and a toggle to show or hide live text; the Accounting plugin supporting transaction reconciliation, invoice entries, and month-end reports continues settling into availability; GPT-Live-1.1 arrives in the API for more natural multilingual voice agents with a new Standby mode** — Live Dictation's removal of the 10-minute recording cap is the voice-interaction advance of the OpenAI window: a dictation surface with no time ceiling stops being a quick-capture tool and starts being a viable primary input method for long-form agentic instruction. |
| **Google Gemini** | **Computer use lands in the Gemini Mac app on November 19 for Google AI Plus, Pro, and Ultra subscribers, running in an isolated background window with a live preview in chat; Gemini pauses for logins and payments and requires confirmation for sensitive actions; shareable Skills with Drive, Gemini Notebook, and Google Photos file grounding continue rolling out from November 12; a partial outage affects Gemini on November 30 with a rise in DownDetector reports from 4:40 AM ET** — Gemini's isolated background-window pattern is the agentic-transparency design decision of the Google window: by keeping Mac computer use inside a preview pane within the conversation, Google maintains conversational continuity and legibility simultaneously, letting users observe the agent's actions without switching contexts. |
| **Microsoft Copilot** | **Insights Agent usage analytics and feedback reach general availability on November 30 as the V2 Frontier preview is retired; agent owners can now query daily and monthly active users, adoption trends, agent comparisons, and thumbs-up/down feedback ratings in plain English from Copilot Chat; the Microsoft 365 Insights Agent for natural-language queries about AI adoption patterns is also confirmed in November rollout; Copilot app for Windows and Mac gains a built-in browser for opening web pages alongside the conversation** — Insights Agent GA is the governance-transparency advance of the Microsoft window: when the humans supervising a deployed agent portfolio can ask plain-English questions about which agents are being used, by whom, and with what sentiment, the administrative overhead of agent governance collapses from a data-engineering task into a conversational query. |
| **Grok (xAI)** | **Grok Build 1.0.94 ships as the latest CLI release, adding an `--image` flag that lets headless prompts attach image files, a `grok mcp list-tools <name>` command that prints the full tool list (with argument names) offered by a named MCP server, and a `grok mcp login <name>` command for browser-based MCP server sign-in; 1.0.93 also ships this window with collapsed shell rows now showing links from shell commands without requiring expansion; Grok 4.8 remains in multi-variant internal beta** — the `grok mcp list-tools` command is the agentic pre-flight trust-design advance of the xAI window: a developer who can inspect the exact tools — with their argument signatures — that a named MCP server exposes before the agent runs can verify the agent's capability surface without executing it, turning tool discovery from a runtime surprise into a pre-deployment audit. |
| **Perplexity** | **Perplexity CEO Aravind Srinivas discloses on November 29 that over 70 percent of external token use now goes to Computer and Teammates agent products, with only 30 percent to classic Ask search; the Teammates automation share doubled in a few days; Srinivas announces a forthcoming Computer skill that explains real engineering concepts in video for all users; Gemini 4 Carbon joins the Agent API at introductory pricing through November 30; the pplx-decider-v1.3 models continue their rollout in the Decisions API with the new locate span-extraction capability** — the 70/30 token split is the most significant usage-composition signal in the category this window: it confirms that the ambient-agent products Perplexity shipped in November have crossed the majority threshold not just in feature adoption, but in raw compute consumption — the agent tier is now the primary product, and search is the secondary one. |

---

## Product Highlights

### Claude / Anthropic: Artifacts Graduate to the Desktop and Recaps Tell You How You Work

Anthropic's most consequential interaction-design event of this window is **Install as app** — the beta that for the first time allows a Claude-generated artifact to leave the browser and become a persistent, installed desktop application on Mac or Windows.



Starting November 24, users can use Claude artifacts to create, run, and share desktop apps; the "Install as app" feature is rolling out in beta in Claude for Mac and Windows.

When an artifact is installed as a Mac or Windows app, it gets its own icon and opens in its own window instead of inside Claude.

 The UX shift this represents is categorical: artifacts were previously outputs — they existed inside the conversation panel, they scrolled away with the chat history, and their lifecycle was tied to the session that created them. Install as app severs that dependency entirely, promoting a generated tool from a conversational artifact into a first-class desktop application that persists across sessions, launches from the system dock, and runs alongside native software.



Apps default to sandbox mode — doing only what they'd be able to do in a browser — but can ask to use common features like creating always-on-top windows, listening for global shortcuts, or sending notifications; full computer access allows apps to run programs and read, change, or delete files without asking each time.

Apps also update automatically when the underlying artifact is edited, and each change prompts a new permissions request.

 This three-tier permission architecture — default browser-equivalent sandbox, app-level permissions requiring explicit approval, and full computer access requiring a separate grant — is the trust-design decision that makes Install as app viable at enterprise scale: rather than a binary choice between full access and no access, the system establishes a progressive delegation model where each additional capability requires an additional explicit consent event, making the agent's authority legible and incrementally governable.



Claude Docs, Slides, Sheets, legacy artifacts, and live Cowork artifacts cannot currently be installed this way

 — a constraint that is itself a trust-design signal. By carving out Cowork live artifacts from the installable set, Anthropic is distinguishing between static generative outputs (which can safely persist as standalone apps) and live collaborative artifacts whose data model is still coupled to an active Cowork session, preventing a class of data-synchronisation failures that would arise from a live artifact operating outside its parent context.

The window's second significant interaction-design event is the graduation of **monthly recaps** from beta. 

Claude brings monthly recaps out of beta across its plans and apps on November 24; recaps can now draw on Claude Code sessions and Claude Cowork tasks in the cloud, and users can delete stored recaps from the page.

 The UX significance of the Code and Cowork extension is the longitudinal-agency layer it adds: a recap that surfaces not just chat activity but the agent's work history across coding sessions and task completions transforms self-reflection from a conversational summary into a cross-modal audit of how the user delegates — which tools they reach for, which tasks they automate, and how their patterns shift month over month.

---

### ChatGPT / OpenAI: Live Dictation Goes Unlimited and Voice Agents Get a Standby Mode

OpenAI's most consequential interaction-design advance settling into broad availability in this window is **Live Dictation** — the November 18 upgrade to ChatGPT's dictation surface that eliminates the 10-minute recording cap and transitions from batch transcription to real-time text rendering.



On November 18, 2026, Live Dictation arrives in ChatGPT; with it, speech turns into text as the user talks, so they spend less time waiting for transcription to finish; users can tap or click on the waveform to show or hide text as they go; and the 10-minute recording limit has been removed.

Live Dictation is rolling out globally to all ChatGPT plans on iOS, Android, web, and the desktop app.

 The removal of the recording ceiling is the interaction-design event that most changes what voice input means in the ChatGPT workflow: a dictation feature bounded at 10 minutes is a note-capture tool — bounded by the same informal cognitive frame as a voice memo. An unlimited dictation surface is something categorically different: a primary input channel for long-form task specification, agentic briefing, and meeting transcription that can run for as long as a user needs to speak. This is the moment voice input becomes viable as an instruction channel for the class of complex, multi-step agentic tasks that would previously have required typed specification.

The **GPT-Live-1.1** release in the API is the developer-infrastructure advance that completes this window's voice-interaction story. 

OpenAI releases GPT-Live-1.1 in the API for more natural, reliable multilingual voice agents, and adds Standby mode for quieter moments; GPT-Live-1.1 has powered voice in ChatGPT Plus and Pro since October 15.

 Standby mode is the ambient-voice UX design signal that merits most attention: a voice agent that reduces its activity during quiet moments rather than terminating — and can re-engage when the user speaks again — establishes the persistent-presence pattern for voice-first agentic workflows, where the agent is always listening at low cost rather than requiring a deliberate activation gesture.



The Accounting plugin supports transaction reconciliation, invoice entries, and month-end reports, rolling out alongside Live Dictation.

 The pairing of a voice-first input surface with a structured financial-output plugin is itself an interaction-design signal: when a user can dictate "reconcile last month's transactions against this template" and receive a formatted output without typing, the agentic workflow for accounting tasks collapses from a multi-step form-filling exercise into a single voice command — a preview of the broader category direction toward voice-delegated agentic work.

---

### Google Gemini: Computer Use Comes to the Mac and Skills Learn to Share

Google's most consequential interaction-design event settling into broad availability in this window is **computer use in the Gemini Mac app** — the November 19 launch that for the first time allows the Gemini assistant to operate local desktop applications on the user's behalf, running in an isolated background window while the user's main screen and cursor remain free.



Google on November 19 announced that it is bringing computer use to its Gemini desktop application on macOS, allowing its AI to complete tasks on users' behalf, navigating native Mac apps, and browsing websites in the background.

Computer use lets Gemini for Mac click and type on behalf of the user to accomplish multi-step tasks in local desktop apps and the web, like navigating menus and filling out forms; Gemini works in an "isolated background window with a live preview right in your chat," while the main screen and cursor remain free.

 The isolated background-window pattern is the trust-design decision that most distinguishes Google's computer use implementation from a simple automation tool: by keeping the agent's actions visible in a live preview pane within the conversation, Google maintains both the ambient-transparency guarantee (the user can always see what the agent is doing) and the conversational continuity guarantee (the user does not need to leave the chat interface to supervise the agent's work). This is the agentic-transparency design pattern at the desktop layer.



On the safety front, users can stop Gemini at any time with one click while they choose what apps Gemini uses; Google will pause for logins and payments, with confirmation needed for sensitive actions.

The feature is initially available in English in the U.S. and requires the Gemini app for Mac and a Google AI Plus, Pro, or Ultra subscription.

 The login-and-payment pause is the irreversibility checkpoint that computer use at the desktop layer most requires: an agent that can navigate menus and fill forms but stops at credential entry and payment confirmation is an agent that cannot autonomously exhaust financial resources or access gated accounts — establishing the authority boundary at precisely the action category where unreviewed agent execution would carry the highest consequence.

The parallel settling of **shareable Gemini Skills** with live Drive file grounding is the agentic-configuration advance of the Google window. 

Users can now share any skill from the "Skills" page in the Gemini app with others and choose to grant them View or Edit permissions; when a skill is manually created, users can include files from Google Drive, Gemini Notebook, and Google Photos alongside device files, and Gemini can reference these files every time the skill runs in chats and tasks.

Gemini will "reference these files every time the skill runs in chats and tasks"; files from Drive and Notebooks "update in real time so your skill always works from the latest version."

 The live-updating file grounding is the interaction-design detail that makes shareable Skills more than a convenience feature: a team skill that references a Drive document updates automatically whenever the document changes, meaning the agent's behaviour evolves with organisational knowledge without requiring any reconfiguration — establishing the ambient skill-maintenance pattern where the human updates the source document and the agent's capability updates implicitly.

---

### Microsoft Copilot: The Insights Agent Graduates and the Built-in Browser Lands

Microsoft's most consequential interaction-design event in this window is the **Insights Agent** reaching general availability on November 30 — the moment when the tool for supervising an enterprise's agent portfolio transitions from an early-access preview to a production governance surface available to any agent owner in Microsoft 365 Copilot Chat.



On November 30, Microsoft 365 Copilot Chat retires the Insights Agent V2 preview as usage analytics and feedback features reach general availability; the announcement confirms GA of Insights Agent usage analytics and feedback, replacing the retired V2 Frontier preview.

Insights Agent enables agent owners to review shared thumbs-up and thumbs-down ratings and comments to understand what is working and identify areas for improvement; it also provides Usage Analytics, allowing agent owners, IT administrators, and business stakeholders to ask questions about active users, trends, growth, comparisons, and stickiness directly in Microsoft 365 Copilot Chat.

 The plain-English query interface is the governance-UX advance that makes this more than a reporting dashboard: when an agent owner can ask "which of my agents had the highest engagement last week?" and receive an answer in conversational prose rather than a SQL query or a pivot table, the act of governing an agent portfolio becomes as low-friction as asking an agent a question. The Insights Agent is itself an agent whose job is to make other agents governable.



Autopilot has its own mailbox, files and computer, remembers priorities across Microsoft 365, and can work with teammates where that's switched on; approval checkpoints keep any significant action under human control, and IT can see and govern who's using it through Agent 365.

 The Autopilot-plus-Insights-Agent pairing is the enterprise-trust-design event of the Microsoft window in its clearest form: Autopilot is the agent that runs background work, and the Insights Agent is the agent that tells administrators which background work is happening — together establishing a closed loop between autonomous execution and human oversight.



The Copilot app for Windows and Mac is adding a built-in browser so users can open web pages next to their Copilot conversation; it will be on by default.

 The in-app browser is the workspace-integration advance that most directly reduces the context-switching cost of Copilot's research workflows: when a Copilot-generated link opens inside the same application rather than launching an external browser, the agent's research output and the source material it references remain simultaneously visible — establishing the dual-pane information architecture that long-running agentic research tasks require.

---

### Grok (xAI): Build 1.0.94 Gives Headless Agents an Image Flag and MCP a Pre-Flight Inspector

xAI's interaction-design story in this window is defined by **Grok Build 1.0.94** — the latest CLI release, arriving with two additions that most directly address the information-gap problems that slow down headless agentic workflows and MCP server integration.



Grok Build 1.0.94 ships with an `--image` flag that lets headless prompts — including `-p`, `--prompt-file`, and similar modes — attach image files.

A new `grok mcp list-tools <name>` command prints the tools (with argument names) offered by the named MCP server; a new `grok mcp login <name>` command lets users sign in to an MCP server in the browser.

 The `grok mcp list-tools` command is the pre-flight trust-design advance that merits most attention: a developer who wants to understand what an MCP server exposes to an agent previously had to run a session and observe what tools appeared at runtime, or consult external documentation that may have been out of date. A single command that prints the full tool list — with argument names — before execution gives the developer a verifiable, current view of the agent's available action surface at the moment of integration, transforming MCP onboarding from an exploratory exercise into an auditable inspection.



Grok Build 1.0.93 also ships this window with collapsed shell rows now showing links printed by shell commands so users can copy or open them without expanding the row.

 This detail is a micro-UX fix that addresses a specific class of headless workflow friction: when a shell command outputs a URL as part of its result and that URL was previously hidden inside a collapsed row, the developer had to expand and scroll to access it — adding a manual retrieval step between the agent's output and the developer's next action. The fix eliminates that gap by surfacing actionable links at the collapsed-row level, keeping the headless agent's output immediately usable without additional navigation.



Grok Build 1.0.92 established the `--image` pipeline's MCP image foundation from November 19

, making 1.0.94's `--image` flag the natural completion of the arc: headless agents can now both receive image inputs via flag and emit image outputs via MCP tool results, closing the visual-data loop for fully unattended agentic runs. Grok 4.8 remains in multi-variant internal beta with no general availability date in this window, as xAI's current developer-surface investment continues to be in the reliability and observability infrastructure around existing agentic capabilities.

---

### Perplexity: The 70/30 Signal and the Context API's Prompt-Injection Screen

Perplexity's most consequential story in this window is not a product launch but a usage-composition disclosure: **70 percent of external token consumption now flows to Computer and Teammates**, with classic Ask search accounting for the remaining 30 percent — a distribution shift that redefines which product is Perplexity's core offering.



According to CEO Aravind Srinivas, over the past full week about 70 percent of external token use went to the Computer and Teammates agent products, and only about 30 percent to classic Ask search; the share of the recently launched Teammates doubled in a few days.

 The UX significance of this metric is structural: it confirms that the ambient agent products Perplexity launched in November — Teammates, Computer, Multiagent — have not merely been adopted as supplemental features but have displaced search as the primary mode of interaction by compute volume. The product that was the core offering a month ago is now the minority use case. For interaction designers, this is the signal that the category has crossed a threshold: users reaching for Perplexity are more often reaching for an agent to own ongoing work than for a search to answer a point question.



Srinivas also announced that next week every user will receive a skill (a pre-packaged capability) with which Computer explains real engineering concepts in video.

 This forthcoming Computer skill is the ambient-capability-distribution advance: a skill pushed to all users without requiring installation or discovery is the proactive-agency pattern applied to the capability layer itself — Perplexity is not waiting for users to find and configure a video-explanation skill, but depositing it into every user's Computer environment as a default capability.

The **Context API prompt-injection scoring** feature, which reached general availability in mid-November, continues settling into enterprise operator workflows this window. 

Perplexity's Context API can now ask yes/no questions about each fetched page and score it from 0 to 1; Perplexity's headline use is screening pages for prompt injection before an agent reads them; the API takes up to five yes/no questions per request, and Decider returns a probability from 0 to 1 for each fetched page.

Scoring never filters results, so the caller sets the cutoff in code.

 This design decision — returning scores rather than applying automatic filters — is the trust-design choice that keeps the developer in the authority chain: the agent surfaces the probability, but the human-written threshold determines the action. A system that filters automatically would remove the developer's ability to tune the tradeoff between safety and recall; a system that scores gives the developer the information needed to make that tradeoff explicitly, in code, with full visibility into which pages were flagged and why.

---

## The Bigger Picture: Artifacts Become Apps, Agents Take the Desktop, and Copilot Gains a Governance Mirror

The 48 hours ending November 30, 2026 close out November with a single macro signal that the month has been building toward: **the AI agent category has completed its migration from the browser to the desktop, from the session to the persistent installation, and from capability expansion to governance infrastructure — and every significant interaction-design event in this window is an answer to the same underlying question: now that agents are running in the background of users' desktops, owning ongoing work, and consuming the majority of compute, what are the design primitives that make that delegation legible, auditable, and reversible?** Claude's Install as app answers the question at the output layer: a generated tool that escapes the conversation panel and installs as a native application carries a three-tier permission architecture — sandbox, app-permissions, full computer access — where each additional capability requires an explicit, logged approval event, making the agent's authority legible at every boundary. Gemini's Mac computer use answers it at the action layer: by running desktop automation in an isolated background window with a live preview in the conversation, Google establishes that the agent's work is always observable without being interruptive, and that the irreversibility checkpoint — the login pause, the payment confirmation — sits precisely at the category of action where unreviewed execution carries the highest consequence. Microsoft's Insights Agent reaching GA answers it at the governance layer: when enterprise administrators can query agent adoption, usage trends, and sentiment ratings in plain English from within Copilot Chat, the overhead of governing a deployed agent portfolio collapses to the same cognitive cost as asking an agent a question — which is the only sustainable governance model for a world where agent deployments scale faster than administrator capacity. Grok Build's `grok mcp list-tools` command answers it at the developer layer: a pre-flight tool inspector that reveals an MCP server's full action surface before any session begins is the agentic-configuration audit that shifts tool discovery from a runtime surprise to a pre-deployment review. And Perplexity's 70/30 token split answers it at the usage layer: when the majority of a platform's compute is consumed by agents doing ongoing work rather than humans doing point queries, the platform's trust architecture is no longer optional — it is the product. What connects all five — Claude's permission tiers, Gemini's background preview, Copilot's plain-English governance query, Grok's MCP inspector, and Perplexity's usage composition — is the same design conclusion November 2026 has been building toward all month: the platforms that will earn the deepest delegation in 2027 are not the ones adding the most capable agents, but the ones making the most legible the boundary between what the agent can do, what it is doing, and what it has already done.

---

## References

[1] releasebot.io. (2026). *Claude Updates by Anthropic — November 2026*. [https://releasebot.io/updates/anthropic/claude](https://releasebot.io/updates/anthropic/claude)

[2] claude.com. (2026). *Turn artifacts into Mac and Windows apps*. [https://claude.com/resources/articles/install-as-app](https://claude.com/resources/articles/install-as-app)

[3] macrumors.com. (2026). *Claude Now Lets You Install Artifacts as Desktop Apps*. [https://www.macrumors.com/2026/11/25/claude-install-artifacts-desktop-apps/](https://www.macrumors.com/2026/11/25/claude-install-artifacts-desktop-apps/)

[4] eweek.com. (2026). *Claude Artifacts Can Now Become Mac and Windows Desktop Apps*. [https://www.eweek.com/news/claude-artifacts-install-as-app-mac-windows/](https://www.eweek.com/news/claude-artifacts-install-as-app-mac-windows/)

[5] nacionale.com. (2026). *Can Claude make desktop apps? Yes: 'Install as app' turns Claude artifacts into Mac and Windows apps*. [https://www.nacionale.com/en/articles/can-claude-make-desktop-apps-install-as-app-artifacts-mac-windows-how-it-works](https://www.nacionale.com/en/articles/can-claude-make-desktop-apps-install-as-app-artifacts-mac-windows-how-it-works)

[6] testingcatalog.com. (2026). *Anthropic now allows installing artifacts as desktop apps*. [https://www.testingcatalog.com/anthropic-now-allows-installing-artifacts-as-desktop-apps/](https://www.testingcatalog.com/anthropic-now-allows-installing-artifacts-as-desktop-apps/)

[7] gradually.ai. (2026). *Claude Desktop Changelog (November 2026)*. [https://www.gradually.ai/en/changelogs/claude-desktop/](https://www.gradually.ai/en/changelogs/claude-desktop/)

[8] releasebot.io. (2026). *ChatGPT Updates by OpenAI — November 2026*. [https://releasebot.io/updates/openai/chatgpt](https://releasebot.io/updates/openai/chatgpt)

[9] help.openai.com. (2026). *ChatGPT release notes — November 18, 2026*. [https://help.openai.com/en/articles/6825453-chatgpt-release-notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)

[10] releasebot.io. (2026). *OpenAI Release Notes — November 2026*. [https://releasebot.io/updates/openai](https://releasebot.io/updates/openai)

[11] techcrunch.com. (2026). *Google gives Gemini the ability to use your Mac for you*. [https://techcrunch.com/2026/11/19/google-gives-gemini-the-ability-to-use-your-mac-for-you/](https://techcrunch.com/2026/11/19/google-gives-gemini-the-ability-to-use-your-mac-for-you/)

[12] 9to5google.com. (2026). *Gemini app for Mac adds computer use to control desktop apps*. [https://9to5google.com/2026/11/19/gemini-mac-computer-use/](https://9to5google.com/2026/11/19/gemini-mac-computer-use/)

[13] ghacks.net. (2026). *Gemini for Mac Can Now Click, Type and Run Your Desktop Apps for You*. [https://www.ghacks.net/2026/11/24/gemini-for-mac-can-now-click-type-and-run-your-desktop-apps-for-you/](https://www.ghacks.net/2026/11/24/gemini-for-mac-can-now-click-type-and-run-your-desktop-apps-for-you/)

[14] workspaceupdates.googleblog.com. (2026). *Share skills and add files from Google Drive, Gemini Notebook and Google Photos to your skills in the Gemini app*. [https://workspaceupdates.googleblog.com/2026/11/share-skills-add-files-from-Drive-Notebook-Photos-to-skills-Gemini-app.html](https://workspaceupdates.googleblog.com/2026/11/share-skills-add-files-from-Drive-Notebook-Photos-to-skills-Gemini-app.html)

[15] adaptd.ai. (2026). *Gemini app skills can now be shared and use Drive files*. [https://adaptd.ai/updates/gemini-skills-share-with-team/](https://adaptd.ai/updates/gemini-skills-share-with-team/)

[16] mwpro.co.uk. (2026). *MC1520901: Microsoft 365 Copilot Chat Insights Update*. [https://mwpro.co.uk/blog/2026/11/30/mc1520901-microsoft-365-copilot-chat-retires-insights-agent-v2-preview-and-releases-general-availability-for-usage-analytics-and-feedback/](https://mwpro.co.uk/blog/2026/11/30/mc1520901-microsoft-365-copilot-chat-retires-insights-agent-v2-preview-and-releases-general-availability-for-usage-analytics-and-feedback/)

[17] neowin.net. (2026). *Here are all the new features Microsoft added to Copilot in November 2026*. [https://www.neowin.net/news/here-are-all-the-new-features-microsoft-added-to-copilot-in-november-2026/](https://www.neowin.net/news/here-are-all-the-new-features-microsoft-added-to-copilot-in-november-2026/)

[18] changingsocial.com. (2026). *What's new in Microsoft Copilot — November 2026*. [https://www.changingsocial.com/blog/whats-new-in-microsoft-copilot-november-2026/](https://www.changingsocial.com/blog/whats-new-in-microsoft-copilot-november-2026/)

[19] tminus365.com. (2026). *Microsoft 365 November 2026 Updates: What's New*. [https://tminus365.com/whats-new-in-microsoft-365-november-2026-updates/](https://tminus365.com/whats-new-in-microsoft-365-november-2026-updates/)

[20] x.com. (2026). *Puck on X: Grok Build CLI v1.0.93 and v1.0.94 changelogs*. [https://x.com/GrokInsider/status/2125637155380687020](https://x.com/GrokInsider/status/2125637155380687020)

[21] releasebot.io. (2026). *Grok Build Updates by xAI — November 2026*. [https://releasebot.io/updates/xai/grok-build](https://releasebot.io/updates/xai/grok-build)

[22] grok.com. (2026). *Grok Build: Autonomous AI coding agents — Latest updates*. [https://grok.com/product/build](https://grok.com/product/build)

[23] eyssen.ai. (2026). *Latest AI news — November 29, 2026*. [https://www.eyssen.ai/blog/latest-ai-news-35/latest-ai-news-november-29-2026-572](https://www.eyssen.ai/blog/latest-ai-news-35/latest-ai-news-november-29-2026-572)

[24] docs.perplexity.ai. (2026). *Changelog — November 2026*. [https://docs.perplexity.ai/docs/resources/changelog/rss.xml](https://docs.perplexity.ai/docs/resources/changelog/rss.xml)

[25] news.sulat.com. (2026). *Perplexity's Context API can now score each fetched page for prompt injection*. [https://news.sulat.com/2026/11/20/perplexity-context-api-decider/](https://news.sulat.com/2026/11/20/perplexity-context-api-decider/)