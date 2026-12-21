# UX Briefing: The Chat Box Learns to Build Its Own Interface

**December 21, 2026**

Good morning. The 48 hours ending December 21, 2026 are defined by four simultaneous surface-reinvention and agent-credential events: **OpenAI** completing its most consequential interface-architecture advance of the quarter —



OpenAI introducing **Intelligent UI**, a new ChatGPT response system that creates fast, interactive, and platform-native interfaces tailored to each answer, built on a server-side compiler that turns the model's response into a JavaScript program, a client runtime that handles user interactions, and platform-native renderers that produce the interface users see and use



— alongside



**Skydive** completing its platform expansion to Windows on December 18, four days after its macOS debut, with the feature streaming a live video feed of the desktop and clicking, typing and moving between apps on spoken or typed instructions



— and



**GPT-Live-1.2** adding native full-duplex video to ChatGPT across iOS and Android for paid tiers, with the camera active only when the user turns on live video



; **Anthropic** completing its most consequential browser-agent credential and financial-privacy cluster of the month —



Claude expanding finance privacy, file transfers through connected apps, and browser automation with saved logins, letting the cloud browser sign in to saved sites while keeping password fields hidden from Claude



— alongside



**Claude Code 2.1.353** releasing MCP server skills to general availability, adding transcript and workflow improvements, and delivering broad fixes across auto mode, sandboxing, plugins, background work, VS Code and cloud sessions



; **Google** shipping **Gemini Helium** as



the new default for Gemini agent and the speed-optimised model targeting coding, document work, and tasks requiring several connected actions



; and **Grok (xAI)** shipping **Grok Bot 1.14.0** with



PR cards, 3D cross-sections, and exit shortcuts, alongside voice call reliability fixes and new app-connecting capabilities in the December 20 desktop release



.

---

## At a Glance: December 21 Highlights

Today's window is defined by the category simultaneously breaking the response format out of static Markdown into model-generated interactive interfaces (ChatGPT Intelligent UI), making the AI agent's browser session a credentialled, persistent automation actor (Claude saved logins), extending real-time computer control to the Windows platform (Skydive on Windows), and swapping in a faster default model for the entire Gemini agent tier (Gemini Helium).

| Product | Key UX Developments |
| :--- | :--- |
| **Claude** | 

Claude expands browser automation with **saved logins** (beta, US Pro/Max/Ultra), adding secure forms for PINs and API keys during browser tasks so credentials stay out of the chat transcript, alongside privacy mode for Personal Finance and file transfers through connected apps

; 

Claude Code 2.1.353 ships MCP server skills to GA and delivers broad fixes across auto mode, sandboxing, and cloud sessions

. |
| **ChatGPT** | 

**Intelligent UI** ships as a new ChatGPT response system that creates fast, interactive, and platform-native interfaces tailored to each answer

; 

Skydive reaches Windows on December 18 for Pro outside the EEA/UK/Switzerland and Business Premium everywhere

; 

GPT-Live-1.2 brings full-duplex video to voice mode on iOS and Android for paid tiers

. |
| **Google Gemini** | 

**Gemini Helium** rolls out to Workspace customers in the Gemini app and select features across Docs, Sheets, Slides and Apps Script from December 18

; 

Helium becomes the default model for the new Gemini agent, bringing quicker help on multi-step to-dos and stronger reasoning

; 

Workspace Studio gains per-step human approvals alongside expanded MCP controls across Google Tasks and Chat

. |
| **Microsoft Copilot** | 

The **Planner Agent** (formerly Project Manager) now generates automated status reports for basic plan users, surfacing progress, milestones and upcoming tasks previously available only in premium plans

; 

Copilot Studio gains an **agent node** allowing an agent to reason over information, use tools and return a response as a step in a Power Platform workflow

; 

personal Copilot users face a December 31 deadline to sign in to the updated app or lose unmigrated chats and content

. |
| **Grok (xAI)** | 

**Grok Bot 1.14.0** ships on December 20 with PR cards, 3D cross-sections, voice call stability fixes and new app-connecting capabilities for the Desktop app

; 

the fullscreen 3D viewer gains Cross-section tools along X, Y or Z axes with comment pins, while voice calls post helpful cards and maps alongside spoken replies

. |
| **Perplexity** | 

The **Perplexity Agent and Orchestrator APIs** now support Google's Gemini Helium model with a 1,048,576-token context window

; 

**Genie One artifacts** gain live data beta, with metric views running upon opening based on the viewer's access permissions

; 

Perplexity for Engineering's model-switching architecture — letting one model write code and another review it mid-task — continues its rollout

. |

---

## Product Highlights

### ChatGPT / OpenAI: The Response Becomes the Interface, Video Enters the Voice Channel, and Skydive Crosses to Windows

OpenAI's most consequential interaction-design event of this window is not Skydive's Windows expansion — it is the **Intelligent UI** architecture revealed on December 18, which reframes every ChatGPT response as a potential software artefact rather than a formatted text string.



ChatGPT can now answer with a fully interactive interface, right inside the conversation — instead of describing how to split a bill, it can build a bill splitter; instead of explaining a calculation, it can hand the user a working calculator.

The interfaces can include graphics, tappable buttons, forms and charts, and are interactive experiences, not screenshots; under the hood, Intelligent UI is built on a library of native, streamable components plus a compiler that streams the interface as the model generates it, so the interface does not arrive as a finished page after a long wait.



The UX implication is a category-defining shift in what a "response" means. For the entire history of conversational AI, the response format has been text — structured by Markdown headings, bullet lists, and code blocks, but always a document rather than an application. 

Intelligent UI opens up the possibility of software that adapts to users in the moment, with the model designing its own interfaces once it understands what the user is trying to do — described by OpenAI as "the first step toward this interface to AGI."

 The practical interaction pattern that follows is that the user's prompt becomes a brief rather than a question: describe the outcome, receive the tool. The trust-design question this opens — who controls what a model-generated interactive UI can do, what permissions it can request, what data it can read — will define the governance layer for generative UI for the next twelve months.

The parallel **Skydive on Windows** expansion and **GPT-Live-1.2 video** release are the ambient-channel advances of the OpenAI window. 

Skydive feeds the model a continuous stream of video from the computer's screen while simultaneously processing audio from the user's microphone, allowing the model to interpret new information and execute actions without waiting for a fresh screenshot after each step.

Alongside the Windows rollout, OpenAI temporarily expanded access to Skydive to ChatGPT Plus and Business Standard customers on both platforms for up to an hour a week through January 2, 2027.

 The holiday-preview access model is a trust-design mechanism: by giving lower-tier subscribers a time-boxed trial, OpenAI can gather real-world usage data before committing to a broader default-access policy, while ensuring that the initial exposure stays bounded in both duration and depth of access. On voice, 

GPT-Live-1.2 is OpenAI's first model to offer native full-duplex video support — unlike early AI models that required a walkie-talkie-like turn-taking approach, the model can simultaneously listen to the user, talk to the user, and register and process what the smartphone camera is pointed at.

ChatGPT Enterprise and EDU also gains Managed Authorization for Plugins in beta this window, letting workspace admins configure automatic sign-in and default plugin installation so members can access supported work tools from their first chat.



---

### Claude / Anthropic: The Browser Agent Gains a Credential Store and Code Gets MCP Skills at Scale

Anthropic's most consequential interaction-design event of this window is the **Claude saved logins** beta — the December 18 release that for the first time gives Claude's cloud browser a persistent credential store, transforming the browser automation surface from a session-scoped visitor into a site-authenticated returning user.



Anthropic introduced saved logins for Claude's browser tasks in beta on December 18, 2026, letting users store website credentials once so Claude's cloud browser and the built-in browser in Claude for Mac can sign in on future visits, including during background scheduled tasks.

Claude now supports saved logins in its cloud browser beta, letting it enter passwords during future sign-ins while keeping password fields hidden; some logins cannot be saved, including many banks and single sign-on providers.



The trust-design architecture of saved logins is the most carefully bounded element of this release. 

Claude's cloud browser can save a login and sign in to a site for you on later browser tasks, but saved logins are in beta, rolling out gradually on paid individual plans in the US, and not yet available in Australia.

 The default setting is per-sign-in approval — the user must explicitly authorise each reuse, with an "Always allow" option available for high-trust contexts. 

Saved logins work in the cloud browser on the web and in the Mac and iOS apps, in both Claude and Claude Duet, but businesses should only let Claude save logins with the default setting requiring approval for each sign-in.

 This per-login-approval default is the same consent pattern that governs Claude's other agentic access expansions: the credential is stored once, but each reuse requires a deliberate authorisation rather than a standing permission — a friction-preserving design that keeps the most dangerous form of scope creep (silent credential reuse) behind a user gate.

The parallel **privacy mode for Personal Finance** and **secure credential forms** are the same window's complementary trust advances. 

Claude adds privacy mode to the Personal Finance beta, allowing users to open Personal Finance without showing balances to everyone nearby — though chats are not hidden.

PINs and API keys can now be entered into a secure form during a browser task, keeping them out of the chat transcript rather than requiring users to paste sensitive credentials into the conversation.

 The credential-form advance closes a significant trust gap in the previous browser-task design: the moment a user pastes an API key into a chat message, that key is part of the conversation history, potentially subject to retention, logging, and model training policies in ways that a secure input field — rendered by the browser rather than stored in the chat — is not.



Claude Code 2.1.353 releases MCP server skills to general availability, adds transcript and workflow improvements, and delivers broad fixes across auto mode, sandboxing, plugins, background work, VS Code and cloud sessions

 — with 

a new warning from December 21 also alerting admins where `coworkEgressAllowedHosts` lists hosts without the Admin Console, with a flag to suppress the warning until its last day.

 The MCP skills GA is the developer-infrastructure maturation event: skills built from MCP servers are no longer experimental, meaning plugin authors can now publish and distribute MCP-grounded skills with the support guarantees and stability commitments that GA status implies.

---

### Google Gemini: Helium Becomes the Agent Default and Workspace Gets Per-Step Approvals

Google's most consequential interaction-design event of this window is the **Gemini Helium** December 18 rollout — not primarily as a faster model, but as the design decision to make Helium the new default for Gemini agent, which means that every delegated multi-step task a Workspace user issues now runs on a different model than it did last week.



Gemini Helium, announced December 18, is Google's newest model built for speed and lower cost, bringing quicker help on multi-step to-dos, more reliable replies and stronger reasoning to the Gemini app, and it is now the default model for the new Gemini agent and rolling out in AI Mode in Google Search for Google AI Pro and Ultra subscribers.

Google is bringing Helium to Workspace customers in the Gemini app and across select features in Google Docs, Sheets, Slides, and Apps Script, including co-editing in Docs with Gemini.



The UX significance of a default-model swap at the agent layer is distinct from the same swap at the conversation layer. When an agent defaults to a faster model, the impact propagates across every multi-step workflow that the user has previously configured or habituated to: the agent's decision-making cadence, its verbosity in check-ins, and its tendency to surface clarifying questions can all shift without the user changing any explicit settings. 

A default has practical consequences — users who delegate a task generally evaluate the assistant they encounter rather than the model architecture underneath it, making model selection a product decision as much as a technical one, with Google putting Helium in a position where ordinary interactions can reveal its strengths and weaknesses.

 The governance implication for Workspace admins is that 

the rollout started December 18 and Google says it may take longer than 15 days to show up, with users getting it automatically and admins keeping the same Gemini controls they already have.



The parallel trust-design advance is the **Workspace Studio per-step human approvals** capability. 

Google shipped Workspace Studio per-step human approvals alongside expanded Model Context Protocol (MCP) controls across Google Tasks and Chat

 — and the Gemini Enterprise Agent Platform separately added 

preview support for deterministic CEL-based semantic governance policies, bringing Gemini Helium to CodeMender and making Gemini Helium generally available to verified enterprise customers in select regions.

 Per-step human approvals at the Workspace Studio level is the enterprise-governance pattern that most directly responds to the trust-design challenge created by Helium becoming the agent default: when a faster model default means more autonomous action per unit of time, the approval gate at each workflow step is the structural counterweight that keeps the agent's expanded throughput from outpacing the user's oversight capacity.

---

### ChatGPT / OpenAI Skydive: Windows Arrival and the Holiday-Preview Trust Pattern

The **Skydive on Windows** story warrants its own closer look as a deployment-UX case study, beyond the platform-parity news.



The big change in how Skydive sees is that instead of a loop of screenshots, it streams a live video feed of the entire desktop, with voice going in as live audio, so it often starts the first step while the user is still talking.

Powered by GPT-6.1 Terra, the system allows users to interrupt the AI, correct its actions, and change instructions mid-task — it can even start working before a user finishes describing a task.

Alongside the Windows rollout, Skydive now supports on-screen annotations to guide users through unfamiliar applications, and can display annotations while performing tasks.



The access-tier design of the Windows rollout is a trust-deployment choice that mirrors Anthropic's approach to Claude Duet's Team auto-activate: rather than making Skydive uniformly available to all subscribers at once, OpenAI has structured a three-tier access model — Pro/Business Premium at full access, Plus/Business Standard at a time-boxed holiday trial of 60 minutes per week through January 2, and free users excluded entirely. 

The rollout matters because it shifts the feature from a narrow, premium-only debut toward broader availability across major desktop systems and lower-priced plans.

 The 60-minute weekly cap for the holiday trial is not merely a business-tier boundary — it is a consent-design signal: a user who exhausts their hour gets a natural opportunity to reflect on what the agent did with their machine before authorising more time.

---

### Microsoft Copilot: The Agent Node Enters Workflows and the Personal App Migration Clock Runs Out

Microsoft's most consequential interaction-design event of this window is not the Planner Agent's status report expansion — it is the **Copilot Studio agent node**, which embeds an agent as a reasoning step inside a Power Platform workflow.



The agent node can reason over information, use tools and return a response as a workflow step, with the option to choose an existing published agent or create one inside the node with its own instructions, tools and knowledge.

In plain terms, this means putting an agent inside a workflow step or calling a published agent — for example, a workflow asking an agent to classify an incoming request before routing it for review.

 This shifts the Copilot UX paradigm from chat-first (the user opens Copilot and asks a question) to workflow-embedded (the agent activates inside an existing process without any user initiation). The interaction-design implication is that agents stop being surfaces the user visits and become reasoning steps the user's existing automations can call — the same invisible-infrastructure pattern that Gemini Live's post-hang-up task engine and Perplexity for Engineering's async Teammates express.

The parallel **MCP apps in preview** for Copilot Studio closes a different gap. 

MCP apps bring interactive tools into agent conversations, allowing a supported agent conversation to display an interactive view supplied by an MCP tool — for example, a project manager could explore a milestone dashboard while discussing a project with an agent.

 This is the Copilot Studio expression of the same generative-UI thesis that OpenAI's Intelligent UI advances: rather than the agent describing data in text, the MCP tool surfaces an interactive data view inline in the conversation.

The **personal Copilot migration deadline** is the trust-timeline event of the Microsoft window. 

Microsoft's support documentation tells personal Copilot users to sign in to the updated Copilot app by December 31, 2026 to preserve eligible chats and content, with content that hasn't been migrated unable to be migrated after that date.

 The 10-day window ending on New Year's Eve is the kind of deadline that surfaces only when users try to retrieve an old chat in January — a data-permanence risk that the platform surfaced through correction and update articles rather than proactive in-app prompting at scale.

---

### Grok (xAI): Bot 1.14.0 Brings 3D Inspection to Agentic Sessions and Voice Calls Get Richer Cards

xAI's most consequential interaction-design event of this window is **Grok Bot 1.14.0** — the December 20 Desktop release that deepens the Bot's design and engineering workflow surface with two parallel advances: 3D cross-section inspection in the fullscreen viewer, and richer contextual cards alongside voice calls.



In the fullscreen 3D viewer, Cross-section cuts a model along X, Y, or Z so users can look inside it and place a comment pin on the cut face; enterprise team and organisation admins can also set desktop local connector modes, the localhost allowlist, and remote triggers, with a team under an organisation policy seeing those values as "Managed by your organization."

 The 3D cross-section advance is a **specialised workspace** addition in the agent-interaction pattern: a user who asks their Bot to review a mechanical component or architectural model can now interrogate the 3D artefact directly in the same Desktop session rather than switching to a separate CAD viewer. The comment-pin-on-cut-face interaction is the agent-specific expression of this capability — it allows the Bot to annotate a cross-section view at exactly the location under discussion, grounding the conversation in the visual geometry.



During a voice call, the Bot now posts helpful cards, links, and maps in the chat beside its short spoken reply, and speaks updates and errors in the call's language.

 The dual-channel voice-card pattern is an interaction-design advance that addresses a fundamental limitation of voice-only agent interactions: speech is linear and ephemeral, while reference information (a map, a product link, an error code) is spatial and persistent. By posting structured cards in the parallel chat while the Bot speaks a summary, Grok Bot 1.14.0 delivers the best of both channels without forcing the user to choose. 

Voice call reliability also improves in this release, with calls redialling when they drop while connecting, recovering a stopped microphone, and keeping the saved voice setting.



---

### Perplexity: The Agent API Expands Model Choice and Genie One Gets Live Data

Perplexity's most consequential interaction-design event of this window is the **Genie One live-data beta** — the December 18 feature that allows artefacts created in the Genie One workspace to display real-time data rather than the static snapshots that prior artefact creation produced.



Genie One artifacts can now display live data, with metric views running upon opening based on the viewer's access permissions.

 The UX implication is the difference between a report and a dashboard: a Genie One artefact that opens to live data is a persistent monitoring surface rather than a time-stamped document. The access-permissions scoping of which metrics a viewer sees when they open the artefact is the trust-design detail that makes this safe for multi-stakeholder sharing: an artefact shared with a colleague who has fewer data permissions does not leak data the creator had access to at creation time.

The parallel **API model expansion** — 

the Perplexity Agent and Orchestrator APIs now supporting Google's Gemini Helium model with a 1,048,576-token context window

 — is the platform-composition story of the Perplexity window: by adding Helium to the Agent API within 24 hours of Google's launch, Perplexity signals that its orchestration layer is designed to surface new model options faster than any single vendor's native deployment can. 

Perplexity for Engineering's core multi-model proposition — letting one model write code and another review it mid-task, with work running on a Mac, remote workstation or cloud machine and carrying on after the laptop closes — continues its rollout

, with the model-choice breadth of the Agent API now one of the product's clearest competitive differentiators versus single-vendor coding agents.

---

## The Bigger Picture: The Chat Box Learns to Build Its Own Interface

The 48 hours ending December 21, 2026 mark the week the leading AI platforms resolved a constraint that has shaped every conversational AI response since the category began: **the response format is text**. OpenAI's Intelligent UI is the most direct repudiation of that constraint — a system in which the model compiles a question into an interactive artefact rather than a text answer, with the interface streamed to the user as it is generated rather than arrived at as a finished document. The same week, Claude's saved logins gave the browser agent a persistent credential identity — transforming it from a session-scoped automation into a site-authenticated actor capable of returning to the same workflows across tasks and time. Skydive's Windows arrival made OpenAI's computer-use agent a cross-platform default for Pro and Business Premium subscribers rather than a macOS-exclusive beta. Gemini Helium became the default model powering every Gemini agent action across Workspace — a silent infrastructure swap whose user-facing consequences will emerge in the cadence, verbosity, and decision-making behaviour of agents users already trust. These four advances share a common design logic: they each lower the barrier between what the agent knows and what the agent can do in the user's existing environment. Intelligent UI removes the barrier between the model's reasoning and an interactive tool. Saved logins remove the authentication barrier between the agent and a site the user has already accessed. Skydive on Windows removes the platform barrier between voice-controlled computer use and the majority of desktop users. Helium as the agent default removes the latency barrier between a Workspace user's delegated task and its execution. The trust-design responses are proportional: OpenAI gates Skydive access behind plan tiers and a time-boxed holiday trial; Anthropic defaults saved logins to per-sign-in approval; Google preserves existing admin controls as Helium rolls out automatically. The window's macro signal is a category that has simultaneously made the AI response a first-class software artefact, made the browser agent a credentialled citizen of the user's web, and made computer control available on every major desktop platform — while quietly preserving the per-action approval gates that keep the expanded footprint governable.

---

## References

[1] releasebot.io. (2026). *Claude Updates by Anthropic — December 2026*. [https://releasebot.io/updates/anthropic/claude](https://releasebot.io/updates/anthropic/claude)

[2] claude.com. (2026). *Privacy mode for Personal Finance is now available*. [https://claude.com/changelog/personal-finance-privacy-mode](https://claude.com/changelog/personal-finance-privacy-mode)

[3] releasebot.io. (2026). *Anthropic Release Notes — December 2026*. [https://releasebot.io/updates/anthropic](https://releasebot.io/updates/anthropic)

[4] adaptd.ai. (2026). *Claude can now remember your logins for browser tasks*. [https://adaptd.ai/updates/claude-saved-logins-browser-tasks/](https://adaptd.ai/updates/claude-saved-logins-browser-tasks/)

[5] i10x.ai. (2026). *Claude Saved Logins Beta: Passkeys, Encryption and Limits*. [https://i10x.ai/news/claude-saved-logins-browser-tasks-beta-passkey-always-allow-us](https://i10x.ai/news/claude-saved-logins-browser-tasks-beta-passkey-always-allow-us)

[6] aicodex.to. (2026). *What changed in Claude this week*. [https://www.aicodex.to/articles/what-changed-in-claude-this-week](https://www.aicodex.to/articles/what-changed-in-claude-this-week)

[7] releasebot.io. (2026). *Claude Code Updates by Anthropic — December 2026*. [https://releasebot.io/updates/anthropic/claude-code](https://releasebot.io/updates/anthropic/claude-code)

[8] claude.com. (2026). *Also shipped this week: December 14–18*. [https://claude.com/changelog/also-shipped-december-14-2026](https://claude.com/changelog/also-shipped-december-14-2026)

[9] openai.com. (2026). *How we built Intelligent UI in ChatGPT*. [https://openai.com/index/how-we-built-intelligent-ui/](https://openai.com/index/how-we-built-intelligent-ui/)

[10] releasebot.io. (2026). *OpenAI Release Notes — December 2026*. [https://releasebot.io/updates/openai](https://releasebot.io/updates/openai)

[11] dev.to/paullovelace. (2026). *OpenAI GPT-6 Is Rolling Out to Everyone: ChatGPT Now Answers With Interactive Interfaces*. [https://dev.to/paullovelace/openai-gpt-6-is-rolling-out-to-everyone-chatgpt-now-answers-with-interactive-interfaces-100p](https://dev.to/paullovelace/openai-gpt-6-is-rolling-out-to-everyone-chatgpt-now-answers-with-interactive-interfaces-100p)

[12] thenewstack.io. (2026). *ChatGPT outgrew Markdown, and HTML was too slow. So OpenAI built a compiler for a more intelligent UI*. [https://thenewstack.io/chatgpt-intelligent-ui-compiler/](https://thenewstack.io/chatgpt-intelligent-ui-compiler/)

[13] openai.com. (2026). *Introducing GPT-Live-1.2 with full-duplex video*. [https://openai.com/index/introducing-gpt-live-1-2/](https://openai.com/index/introducing-gpt-live-1-2/)

[14] techcrunch.com. (2026). *OpenAI adds live video chat to ChatGPT*. [https://techcrunch.com/2026/12/18/openai-adds-live-video-chat-to-chatgpt/](https://techcrunch.com/2026/12/18/openai-adds-live-video-chat-to-chatgpt/)

[15] androidauthority.com. (2026). *ChatGPT gets full-duplex video with GPT-Live-1.2*. [https://www.androidauthority.com/chatgpt-gpt-live-1-2-full-duplex-video-3748446/](https://www.androidauthority.com/chatgpt-gpt-live-1-2-full-duplex-video-3748446/)

[16] testingcatalog.com. (2026). *OpenAI launches GPT-Live-1.2 with full-duplex video*. [https://www.testingcatalog.com/openai-launches-gpt-live-1-2-with-full-duplex-video/](https://www.testingcatalog.com/openai-launches-gpt-live-1-2-with-full-duplex-video/)

[17] tech.yahoo.com. (2026). *OpenAI Launches Skydive, Letting ChatGPT Control Your Computer in Real Time*. [https://tech.yahoo.com/ai/chatgpt/articles/openai-launches-skydive-letting-chatgpt-203602960.html](https://tech.yahoo.com/ai/chatgpt/articles/openai-launches-skydive-letting-chatgpt-203602960.html)

[18] applescoop.org. (2026). *ChatGPT Skydive: what it is, who gets it and how to use it*. [https://applescoop.org/story/chatgpt-skydive-mac-what-it-is-who-gets-it-how-to-use](https://applescoop.org/story/chatgpt-skydive-mac-what-it-is-who-gets-it-how-to-use)

[19] neowin.net. (2026). *OpenAI brings ChatGPT's Skydive to Windows, offers free access to Plus users*. [https://www.neowin.net/news/openai-brings-chatgpts-skydive-to-windows-offers-free-access-to-plus-users/](https://www.neowin.net/news/openai-brings-chatgpts-skydive-to-windows-offers-free-access-to-plus-users/)

[20] contextbolt.com. (2026). *ChatGPT Skydive on Windows: Out Now, Who Gets It and Setup*. [https://contextbolt.com/blog/chatgpt-skydive-windows/](https://contextbolt.com/blog/chatgpt-skydive-windows/)

[21] itechify.com. (2026). *ChatGPT Skydive Windows: Plans, Setup and Free Trial*. [https://itechify.com/2026/12/20/chatgpt-skydive-windows-voice-control-setup-free-trial/](https://itechify.com/2026/12/20/chatgpt-skydive-windows-voice-control-setup-free-trial/)

[22] releasebot.io. (2026). *Gemini Updates by Google — December 2026*. [https://releasebot.io/updates/google/gemini](https://releasebot.io/updates/google/gemini)

[23] adaptd.ai. (2026). *Gemini Helium comes to Google Workspace and Gemini app*. [https://adaptd.ai/updates/gemini-helium-google-workspace/](https://adaptd.ai/updates/gemini-helium-google-workspace/)

[24] remio.ai. (2026). *Google Launches Gemini Helium for Gemini Agent*. [https://www.remio.ai/articles/google-launches-gemini-helium-for-gemini-agent](https://www.remio.ai/articles/google-launches-gemini-helium-for-gemini-agent)

[25] cloud-captains.com. (2026). *Introducing Gemini Helium in Google Workspace*. [https://cloud-captains.com/en/update/introducing-gemini-helium-google-workspace](https://cloud-captains.com/en/update/introducing-gemini-helium-google-workspace)

[26] adigitalboom.com. (2026). *Gemini New Features: The Gemini Agent, New Live and Helium*. [https://adigitalboom.com/insights/gemini-new-features-december-2026/](https://adigitalboom.com/insights/gemini-new-features-december-2026/)

[27] releasebot.io. (2026). *Gemini Enterprise Agent Platform Updates by Google — December 2026*. [https://releasebot.io/updates/google/gemini-enterprise-agent-platform](https://releasebot.io/updates/google/gemini-enterprise-agent-platform)

[28] martyau79.substack.com. (2026). *19Dec2026 - Daily Advice for Navigating the Singularity*. [https://martyau79.substack.com/p/19dec2026-daily-advice-for-navigating](https://martyau79.substack.com/p/19dec2026-daily-advice-for-navigating)

[29] aguidetocloud.com. (2026). *What's New in Microsoft 365 Copilot: December 2026*. [https://www.aguidetocloud.com/blog/microsoft-365-copilot-december-2026-updates/](https://www.aguidetocloud.com/blog/microsoft-365-copilot-december-2026-updates/)

[30] releasebot.io. (2026). *Microsoft Copilot Updates by Microsoft — December 2026*. [https://releasebot.io/updates/microsoft/microsoft-copilot](https://releasebot.io/updates/microsoft/microsoft-copilot)

[31] windowsforum.com. (2026). *Microsoft Copilot: Sign In by Dec. 31, 2026 to Migrate Eligible Personal Chats*. [https://windowsforum.com/news/microsoft-copilot-sign-in-by-dec-31-2026-to-migrate-eligible-personal-chats.457895/](https://windowsforum.com/news/microsoft-copilot-sign-in-by-dec-31-2026-to-migrate-eligible-personal-chats.457895/)

[32] grok.com. (2026). *Grok Release notes*. [https://grok.com/product/changelog](https://grok.com/product/changelog)

[33] grok.com. (2026). *Grok Bot changelog*. [https://grok.com/product/bot/changelog](https://grok.com/product/bot/changelog)

[34] releasebot.io. (2026). *Grok Bot Updates by xAI — December 2026*. [https://releasebot.io/updates/xai/grok-bot](https://releasebot.io/updates/xai/grok-bot)

[35] releases.fru.dev. (2026). *Perplexity: December 2026 (Dec 19, 2026)*. [https://releases.fru.dev/releases/perplexity-api-2026-12-19-december-2026](https://releases.fru.dev/releases/perplexity-api-2026-12-19-december-2026)

[36] releases.fru.dev. (2026). *Perplexity: December 2026 (Dec 18, 2026)*. [https://releases.fru.dev/releases/perplexity-api-2026-12-18-december-2026](https://releases.fru.dev/releases/perplexity-api-2026-12-18-december-2026)

[37] goolamabbas.substack.com. (2026). *This Week in All Things AI - Week 51-2026*. [https://goolamabbas.substack.com/p/this-week-in-all-things-ai-week-51](https://goolamabbas.substack.com/p/this-week-in-all-things-ai-week-51)