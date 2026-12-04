# UX Briefing: Voice Goes Everywhere, Copilot Collapses Its Navigation, and Grok Build Firms Up Its MCP Handshake

**December 04, 2026**

Good morning. The 48 hours ending December 4, 2026 are defined by four simultaneous surface-expansion and infrastructure-hardening events: **Google** executing its most consequential multi-surface voice-agent launch of the month —

**Gemini 4 Live and Gemini 4 Live Translate shipping on December 2 across the Gemini app, Search Live, Google Translate, Google Meet, and AI Studio, cutting first-reply latency to 0.39 seconds and translation start from 3.2 seconds to 1.83, with Gemini 4 Live Translate deploying across 70+ languages and both models scheduled to run on Google's smart glasses launching December 10**

— as **Anthropic**'s **Claude Code 2.1.335** ships the terminal's most consequential MCP-infrastructure change of the window, adding `claude mcp add --web` to register remote MCP servers as claude.ai connectors without leaving the CLI, alongside a new `/claude-api harness-audit` command that surfaces agent code written for older models and proposes fixes as a diff; **Microsoft Copilot** completing its most significant app-navigation consolidation of the year —

**The Copilot app's new Home unifying Chat, Cowork, Projects, and Workspaces in a single menu completing its worldwide rollout, with Workspaces replacing Notebooks in the left navigation and entering Frontier preview in December, and Copilot in SharePoint gaining in-place preview of Copilot-generated HTML, pages, and cards before publish or confirmation**

— with **Grok Build (SpaceXAI)** shipping version 2.0.7 on December 2, making headless mode start faster by listing MCP servers without waiting for connections, hardening SSH sign-in URL copying inside tmux, and clarifying update-server diagnostic messaging; and **Perplexity** publishing its **AI Content Marking & Detection** Legal Hub page on December 2 — the category's first fully detailed public compliance surface documenting how AI-generated outputs are marked under Article 50 of the EU AI Act and how to verify those marks, coinciding exactly with the December 2 grace-period deadline for pre-August generative AI systems.

---

## At a Glance: December 4 Highlights

Today's window is defined by the category simultaneously accelerating real-time voice interaction into every ambient surface (Gemini 4 Live across six products and smart glasses), hardening the developer-infrastructure plumbing that ambient agents depend on (Claude Code's terminal MCP connector, Grok Build's headless-startup and SSH fixes), consolidating competing navigation layers into single unified entry points (Copilot's new Home), and publishing the first fully detailed public compliance surfaces for EU AI Act content-marking obligations.

| Product | Key UX Developments |
| :--- | :--- |
| **Claude** | **Claude Code 2.1.335 ships on December 3 with `claude mcp add --web` to register remote MCP servers as claude.ai connectors from the terminal on paid plans, a new `/claude-api harness-audit` command that finds agent harness code written for older models and proposes fixes as a diff, tab completion for `/model`, `/effort`, `/mcp`, and four other command menus, Linux desktop support via `/desktop` and `claude --desktop`, and an `Interrupt` hook event that lets agent code detect interrupted turns and their cause; Claude Design standalone (claude.ai/design) is confirmed closing December 14, 2026** — the terminal MCP connector command is the developer-trust-infrastructure advance of the Anthropic window: eliminating the browser detour to register a remote connector removes the context-switch that most disrupts an agentic coding workflow mid-session, making MCP configuration a first-class terminal operation rather than a web settings task. |
| **ChatGPT** | **ChatGPT adds in-place plugin editing on December 3 — users with plugin edit permissions can now open a plugin and update an instruction or reference file directly in ChatGPT without starting a conversation; movie and showtime search rolls out December 1 to US Free, Go, and Plus users, finding nearby theaters and linking to Fandango; gift card purchase launches December 1 on ChatGPT web and desktop in the US; Salesforce plugin updates bring sales, marketing, and revenue operations work into ChatGPT Work in beta; 1Password sign-in launches for ChatGPT Work on Plus, Pro, and Business** — the in-place plugin editor is the agent-configuration UX advance of the OpenAI window: a Dot owner who can fix a single instruction in a plugin without initiating a full conversation has a configuration surface that respects the difference between deploying an agent and operating one. |
| **Google Gemini** | **Gemini 4 Live and Gemini 4 Live Translate launch on December 2, with Gemini 4 Live delivering first-audio replies in 0.39 seconds across the Gemini app, Search Live, and AI Studio, while Gemini 4 Live Translate starts translation in 1.83 seconds across 70+ languages in Google Translate and Google Meet for eligible subscribers; both models ship in Google AI Studio and the Gemini Live API; both are scheduled for Google's smart glasses on December 10; Gemini API adds mid-conversation system-instruction updates on December 3 without invalidating the prompt cache; the Gemini CLI v0.72.0 ships with A2A server authentication and input validation fixes** — Gemini 4 Live's deployment across six simultaneous surfaces in one day is the ambient-voice-presence advance of the Google window: a voice model that is already in every surface a user might open — conversation, search, translation, meeting, glasses — establishes voice-agent presence as a default state of every Google product rather than a feature within any one of them. |
| **Microsoft Copilot** | **The Copilot app's new Home, unifying Chat, Cowork, Projects, and Workspaces in a single navigation menu, completes its worldwide rollout in December with Workspaces replacing Notebooks in the left nav and entering Frontier preview; Word, Excel, and PowerPoint files now open and edit inside the Copilot app beside the chat; skills can be saved from chat or recorded from an Excel task; Copilot in SharePoint gains in-place preview of Copilot-generated HTML, pages, and cards before publish or confirmation; Copilot now pauses and asks for missing details in an ambiguity question card rather than proceeding with assumptions; Copilot's thumbs-down feedback completes its update to selectable categories and optional comments** — the Copilot Home consolidation is the navigation-architecture advance of the Microsoft window: a user who previously navigated between Chat, Cowork, Notebooks, and standalone agents across separate surfaces now encounters all four work modes from a single starting screen, eliminating the cognitive overhead of choosing an entry point before understanding the task. |
| **Grok Build (SpaceXAI)** | **Grok Build 2.0.7 ships on December 2 with headless mode starting faster by listing MCP servers without waiting for connections, MCP sign-in URLs made easier to copy over SSH or inside tmux, repeated flags now accepted with consistent resolution rules, `--stream-partial-output` now failing early with a clear error in text and JSON headless runs, and `grok plugin marketplace list --format json` now outputting gitUrl, gitRef, and scope; additionally, OpenAI's full GPT-6 family including Astra and Sol 6.2 is confirmed available in Grok Build via `/model` on Premium, Teams, and Enterprise plans** — the headless-startup optimisation is the temporal-UX advance of the SpaceXAI window: a headless agent run that blocks on MCP server connections during startup turns what should be a background process into a foreground wait; removing that dependency collapses the latency between agent invocation and first useful output. |
| **Perplexity** | **Perplexity publishes its AI Content Marking & Detection page on the Legal Hub on December 2 — the same day the EU AI Act Article 50(2) grace period expires for pre-August generative systems — explaining how text, images, audio, and video outputs are marked as AI-generated and how to verify those marks per model; the page documents that amazon/ergo-1.0 does not currently support watermarking; `xhigh` and `ultra` effort levels on the Agent API now select versioned configurations (`xhigh@2026-12-01.0` and `ultra@2026-12-01.0`) with Code Mode enabled, so responses can include `program` and `program_output` items** — the Legal Hub content-marking page is the trust-transparency advance of the Perplexity window: publishing a per-model, per-modality compliance surface on the exact day the regulatory obligation becomes universal is the strongest possible signal that the agentic platform's trust architecture exists in its documentation layer as well as its technical one. |

---

## Product Highlights

### Claude / Anthropic: The Terminal Becomes the MCP Configuration Surface and Agent Code Gets Its First Audit Tool

Anthropic's most consequential interaction-design event of this window is **Claude Code 2.1.335** — the December 3 release that for the first time makes the terminal the primary surface for registering remote MCP servers as claude.ai connectors, without requiring a browser detour to connector settings.



Claude Code 2.1.335 shipped December 3, adding `/claude-api harness-audit` to flag agent code built for older models; `claude mcp add --web` now adds a remote MCP server as a connector straight from the terminal on paid plans.

Before this release, adding a remote MCP server meant leaving your terminal, going to claude.ai's connector settings, and clicking through there. Now `claude mcp add --web` does it from the command line, on paid plans — you type the command, it adds the server as a connector, and you're back to work without switching windows.

 The UX significance of this is the developer-flow-continuity advance: an agent developer who is mid-session configuring a new MCP tool integration has historically been forced out of their terminal context to complete what is functionally an infrastructure step — registering a connector. Making that registration a CLI command turns MCP onboarding into an in-flow operation, the same quality-of-life shift that `git` commands inside the terminal represented over browser-based repository management.

The window's second Anthropic advance is the `/claude-api harness-audit` command — the category's first agent-code quality scanner built directly into an agentic coding environment. 

A new `/claude-api harness-audit` command looks for agent harness code written for older models, such as loop limits or injected reminders, and proposes fixes as a diff; tab completion now covers `/model`, `/effort`, `/mcp`, and other command arguments.

 The UX implication of a harness-audit command is the agent-maintenance design event that the category has not yet formalised: as AI agents proliferate and are updated independently of the harness code that runs them, the harness code accumulates patterns optimised for model capabilities that no longer exist. An audit command that surfaces those patterns and proposes a diff treats harness code as a first-class maintenance target rather than a one-time setup artifact — establishing the same update-and-review loop for agent infrastructure that linters and dependency auditors provide for application code.



Also shipping on December 3: Claude Code added a notice to `/design-sync` and `/design-login` that standalone Claude Design (`claude.ai/design`) closes by December 14, 2026.

 This closure notice is itself a trust-design element within the developer tool: surfacing the deprecation deadline directly at the commands a developer would use to access that feature, rather than as a separate announcement, ensures that a developer's interaction with the affected command includes the information they need to migrate — making the deprecation legible at the point of action.

---

### ChatGPT / OpenAI: The Plugin Becomes Directly Editable and Commerce Keeps Expanding

OpenAI's most consequential interaction-design event of this window is **in-place plugin editing** — the December 3 release that for the first time separates the act of configuring an agent capability from the act of running a conversation.



On December 3, users can now edit a plugin directly in ChatGPT without starting a conversation, if they have plugin edit permissions — for example, opening a skill and updating a single instruction or correcting a detail in a reference file; users can still describe changes in chat.

 The UX shift this represents is the separation of configuration mode from delegation mode: previously, a Dot owner who wanted to edit a plugin's instructions had to initiate a conversation to do so, conflating the administrative act of refining an agent capability with the operational act of using it. A direct-edit surface that is accessible outside of a conversation treats the plugin as a persistent configured object — one that can be maintained like any other software artifact — rather than something that only exists in the context of a live exchange.



Also shipping on December 2: users can now use 1Password with ChatGPT Work on ChatGPT Plus, Pro, and Business.

A user's Dot can access their password through password managers like 1Password to sign in to a website on their behalf.

 The trust-design significance of 1Password integration is the credential-delegation design event: an agent that uses a password manager to sign in on the user's behalf has access to credentials through a trusted vault, rather than requiring the user to share raw credentials with the agent directly. This establishes the same separation of authority that ChatGPT Wallet's payment-token architecture established for commerce: the agent acts with credential-class access without possessing the credentials themselves.



On December 1, OpenAI began rolling out movie search in ChatGPT, which finds nearby showtimes, compares theaters, and links to ticket pages on Fandango.

Also on December 1, OpenAI introduced a new way to buy digital gift cards directly in ChatGPT, rolling out in the United States on ChatGPT web and desktop; recipients can redeem their gift card at chatgpt.com/redeem and use the balance for eligible subscription and credit purchases.

 These two commerce additions together are the agentic-commerce surface-expansion pattern of the OpenAI window: each extends ChatGPT's ability to complete a transaction loop within the conversation rather than handing off to an external platform, gradually collapsing the boundary between assistant and storefront.

---

### Google Gemini: Voice Becomes Instantaneous Across Every Surface and Meet Translation Halves Its Wait

Google's most consequential interaction-design event of this window is the **Gemini 4 Live and Gemini 4 Live Translate launch** — the December 2 release that simultaneously deploys a new real-time voice model and a new real-time translation model across every surface a Google user might inhabit.



On December 2, Google released Gemini 4 Live, a voice model it says answers more than three times faster than Gemini 3.8 Live; a second model, Gemini 4 Live Translate, nearly halves the wait before a spoken translation begins, covering more than 70 languages; both models are rolling out in the Gemini app, Search, Google Translate, and Google Meet.

Gemini 4 Live Translate covers more than 70 languages, cuts translation start from 3.20 seconds to 1.83, and raises translation accuracy from 0.54 to 0.64.

 The UX significance of the first-reply latency drop is the voice-agent usability threshold it crosses: a conversational voice agent that replies in 0.39 seconds is operating below the threshold of perceptible AI latency for most users, which shifts the interaction model from "waiting for the agent to respond" to "talking to something that is already in the conversation." This is the same temporal-presence shift that sub-100ms keystroke latency created for text input, now applied to voice.



Building on a recent expansion to 63 languages across web, Android, and iOS, this update cuts initial translation wait times nearly in half, with faster translation start times that cut the typical wait before translated speech begins from over three seconds to under two seconds, helping listeners stay in step with the speaker and reducing awkward pauses or accidental interruptions.

The models will also run on the Gemini smart glasses Google makes with Samsung, which go on sale on December 10.

 The simultaneous deployment to smart glasses is the ambient-voice-interface design signal that most distinguishes this release from a standard model upgrade: a voice agent that runs on eyewear operates at a surface level where text input is entirely unavailable and screen review of agent output is secondary to the spoken exchange — making the response latency and translation accuracy the entire UX of the product.

The parallel December 3 Gemini API advance of **mid-conversation system instruction updates** is the agentic-infrastructure design event for developers. 

The Gemini API adds public preview support for updating system instructions and function tools mid-conversation without invalidating the prompt cache; developers can send new system instructions or update function tools using `added_tools` and `removed_tools` mid-conversation.

 This capability is the agent-steering design pattern that multi-turn agentic workflows require: an agent whose system instructions can be updated during a session, without flushing the conversation history that gives it context, can be redirected mid-task without losing the work it has already done — the same restart-free steering that experienced developers have requested since multi-step agent conversations first became practical.

---

### Microsoft Copilot: Home Consolidates Four Work Modes Into One Starting Screen and SharePoint Gets a Preview Gate

Microsoft's most consequential interaction-design event of this window is the **Copilot app's new Home** completing its worldwide rollout — the navigation consolidation that for the first time places Chat, Cowork, Projects, and Workspaces under a single starting screen, eliminating the need to choose an entry point before understanding a task.



The Microsoft Copilot app updates include a new Home integrating Chat, Cowork, Projects, and Workspaces; Projects organize related tasks and files without storing content, while Workspaces replace Notebooks for team collaboration.

Projects provides a dedicated space in Home for organizing related chats, Cowork tasks, and everything they share: files, instructions, and outputs; users can create a new project, add files and context, and start chats or Cowork tasks inside it; responses are grounded in the project's context first, then in the user's broader Microsoft 365 work context; Projects are accessible from the Home navigation pane.

 The UX shift this represents is the collapse of the product-selection moment: a user who previously had to choose between Notebooks, Chat, and Cowork as separate entry points now starts from Home and lets the type of work determine which layer activates. This is the same design philosophy Anthropic applied to the Chat and Cowork unification — the user describes intent, the system selects execution environment — but applied to the navigation architecture rather than the session model.



Workspaces is due in December 2026; Microsoft is adding both Projects and the renamed Workspaces to the Home view of the Copilot app; Projects is new, and Notebooks is being renamed Workspaces.

Projects does not store content itself, and files stay in OneDrive under the same permissions, sensitivity labels, and retention policies already in use; Word, Excel, and PowerPoint files that Copilot creates are saved to the user's OneDrive.

 This "no new data store" architecture for Projects is the enterprise-trust design decision that makes the consolidation viable for organisations with existing compliance and data-governance policies: by keeping files where they already live and applying existing sensitivity labels, Projects inherits the trust architecture of the existing M365 storage layer rather than creating a new one to govern.

The window's parallel SharePoint advance is the **in-place preview gate** — the December trust-design element that most directly changes how users evaluate Copilot-generated content before committing to it. 

What's new in Copilot in SharePoint: users can now preview Copilot-generated HTML, pages, and cards in place before they publish them or confirm an action.

When a request is ambiguous, Copilot now pauses and asks for the missing details in a question card before it continues.

 These two additions share a single trust-design logic: both interpose a human-review moment between the agent's generative action and its commitment to the production environment. The in-place preview is the "see before publish" gate; the ambiguity question card is the "clarify before act" gate — together they establish a two-stage confirmation pattern for Copilot content operations that makes the agent's intent visible before it becomes irreversible.

---

### Grok Build (SpaceXAI): 2.0.7 Makes Headless Starts Faster, SSH Sign-In Legible, and GPT-6 Lands in `/model`

SpaceXAI's most consequential interaction-design event of this window is **Grok Build 2.0.7** — the December 2 release whose changes are individually small but collectively address the class of UX friction that most erodes confidence in headless and remote agentic workflows: the hidden wait, the uncopiable URL, and the ambiguous flag.



Grok Build 2.0.7 ships with headless mode starting faster by listing MCP servers without waiting for connections; MCP sign-in URLs are easier to copy over SSH or inside tmux; `grok plugin marketplace list --format json` includes gitUrl, gitRef, and scope; repeated flags are accepted — switches turn on, a single-value flag keeps the last value, and tool lists join; `--stream-partial-output` fails early in text and JSON headless runs with a clear error.

 The headless-startup optimisation is the temporal-UX advance that most directly serves developers running agents in CI/CD pipelines or background automation: a headless run that must wait for every MCP server connection to resolve before beginning is a run whose startup time scales with the least reliable connection in the set. Removing that blocking dependency decouples startup latency from connection health.



The fix that makes MCP sign-in URLs easier to copy over SSH or inside tmux addresses a scenario where `--stream-partial-output` now refuses early in text/JSON headless runs with a clear error.

 The SSH/tmux sign-in URL fix is the remote-developer-experience advance that the category's shift to headless agent operation makes increasingly relevant: a developer who is running Grok Build over SSH inside a multiplexed terminal session and needs to authenticate an MCP server cannot rely on a clickable link — they need a URL they can copy and open separately. When that URL is not copyable in the terminal environment, the authentication step becomes a manual workaround rather than a designed flow. 

Headless mode now starts faster by listing MCP servers without waiting for connections.

Grok Build, the terminal-based autonomous coding agent, now supports OpenAI models, including the full GPT-6 family.

The GPT-6 lineup in Grok Build includes models named Astra and Sol 6.2; developers can pick these alongside options from Anthropic and Google, both of which were already in the tool's roster.

 The UX significance of the GPT-6 addition is the model-selection interaction pattern it establishes for the category's first true multi-vendor agentic IDE: a developer who can switch between Grok 4.7, Claude Fable 5.2, Gemini 4 Carbon, and now GPT-6 Astra within a single terminal session using `/model` has a capability-routing interface that treats model selection as a task-level decision rather than a product-level commitment — the same composability that Grok Build 2.0's third-party model support set up, now extended to the GPT-6 tier.

---

### Perplexity: The Legal Hub Becomes a Trust-Design Surface and Agent API Gets Versioned Effort Configurations

Perplexity's most consequential interaction-design event of this window is not a product feature but a compliance-architecture publication: the **AI Content Marking & Detection Legal Hub page**, published on December 2 — precisely the day the EU AI Act Article 50(2) grace period expired for generative AI systems already on market before August 2026.



Last updated December 2, 2026, Perplexity uses AI models to generate text, images, audio, and video; the page explains how that content is marked as AI-generated and how to check for those marks; it provides information relevant to Article 50 of the EU Artificial Intelligence Act.

Perplexity has published AI Content Marking & Detection on the Legal Hub, explaining how AI-generated outputs are marked under Article 50 of the EU AI Act and how to check content using provider and Perplexity detection tools; marking support varies by model.

 The trust-design significance of this page is categorical: Article 50 of the EU AI Act makes AI-content marking a legal infrastructure requirement, but whether that infrastructure is legible to users and developers depends entirely on the product's transparency design. A Legal Hub page that documents, per model and per modality, how outputs are marked and how to verify those marks is not a compliance checkbox — it is an audit interface, the equivalent of a certificate transparency log for AI-generated content.



On the Orchestrator API, amazon/ergo-1.0 does not currently support watermarking.

 The disclosure that a specific model lacks watermarking support is the trust-design detail that most distinguishes this publication from a generic compliance statement: rather than asserting that "AI-generated content is marked," the page documents the specific gaps in coverage, giving developers and deployers the information they need to make informed decisions about which model choices create compliance risk. This is the same legibility principle that Claude Managed Agents' constraint list on Bedrock established — a transparency surface that documents what is not yet covered is more trustworthy than one that only lists what is.



The `xhigh` effort level on the Agent API now selects `xhigh@2026-12-01.0` and `ultra` selects `ultra@2026-12-01.0`, both of which turn on Code Mode so responses can include `program` and `program_output` items.

 The versioned-configuration design for effort levels is the agentic-reproducibility advance of the Perplexity developer window: pinning an effort level to a dated configuration identifier means that an agentic workflow that relied on `ultra` behaving a specific way does not silently change behaviour when Perplexity updates that effort level's underlying selection. This is the semantic-versioning pattern applied to agent-execution configuration — the same reproducibility guarantee that pinned model IDs provide for model behaviour, now extended to effort-level behaviour.

---

## The Bigger Picture: Voice Goes Everywhere, Copilot Collapses Its Navigation, and Grok Build Firms Up Its MCP Handshake

The 48 hours ending December 4, 2026 crystallise the category's current maturity arc into a single design thesis: **the category is no longer primarily building new agentic capabilities — it is engineering the interaction reliability and regulatory legibility that ambient agents require to be trusted at scale across every surface they have already reached.** Google's Gemini 4 Live launch is the most visible instance of this: six simultaneous surface deployments in one day is not new-capability expansion, it is infrastructure maturation — a voice agent whose latency has dropped below the perceptibility threshold becomes a qualitatively different interaction primitive, one that can serve as the ambient interface for glasses, cars, meetings, and translation without requiring the user to adjust their communication cadence to the technology. Claude Code 2.1.335's `claude mcp add --web` command is the same infrastructure-maturation story at the developer layer: MCP server registration moving from browser settings to a terminal command is a workflow-friction reduction that determines whether MCP adoption scales beyond early adopters who tolerate configuration overhead. Grok Build 2.0.7's headless-startup optimisation and SSH sign-in URL fix are the agentic-reliability advances that the shift to background and remote agent execution requires: a headless agent that blocks on connection resolution and an MCP URL that cannot be copied in tmux are not features missing from a roadmap — they are friction in an already-deployed interaction pattern. The Microsoft Copilot Home consolidation is the same reliability story at the navigation layer: four work modes under one menu is not new functionality, it is the elimination of a user decision that should never have been required. And Perplexity's AI Content Marking Legal Hub page — published on the exact day the EU AI Act's grace period expired — is the category's clearest demonstration that trust architecture at scale requires legibility as much as it requires technical implementation: a marking system that works but cannot be audited by developers and compliance teams is an infrastructure that only the company can verify, while a Legal Hub page that documents per-model coverage and explicitly names the gaps is an infrastructure the entire ecosystem can reason about. What connects all five — sub-second voice, terminal MCP registration, headless startup speed, unified navigation, and per-model compliance documentation — is the same design conclusion: the ambient-agent category's next growth phase depends not on reaching new surfaces, but on making every surface it has already reached reliable, composable, and transparent enough to be trusted without constant human oversight.

---

## References

[1] gradually.ai. (2026). *Claude Code Changelog (December 2026)*. [https://www.gradually.ai/en/changelogs/claude-code/](https://www.gradually.ai/en/changelogs/claude-code/)

[2] dev.to. (2026). *Claude Code 2.1.335 Adds an Audit for Outdated Agent Code*. [https://dev.to/raxxostudios/claude-code-21335-adds-an-audit-for-outdated-agent-code-1629](https://dev.to/raxxostudios/claude-code-21335-adds-an-audit-for-outdated-agent-code-1629)

[3] ai-tldr.dev. (2026). *Claude Code 2.1.335 — add claude.ai connectors from the terminal, Linux desktop*. [https://ai-tldr.dev/releases/anthropic-claude-code-2-1-335/](https://ai-tldr.dev/releases/anthropic-claude-code-2-1-335/)

[4] clockedcode.com. (2026). *Claude Code Changelog: Every Release Explained in Plain English*. [https://clockedcode.com/blog/claude-code-changelog](https://clockedcode.com/blog/claude-code-changelog)

[5] code.claude.com. (2026). *Claude Code changelog*. [https://code.claude.com/docs/en/changelog](https://code.claude.com/docs/en/changelog)

[6] help.openai.com. (2026). *ChatGPT release notes*. [https://help.openai.com/en/articles/6825453-chatgpt-release-notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)

[7] momenticmarketing.com. (2026). *ChatGPT updates and release history*. [https://momenticmarketing.com/ai-platforms/chatgpt](https://momenticmarketing.com/ai-platforms/chatgpt)

[8] techcrunch.com. (2026). *OpenAI rolls out Dots agent to ChatGPT Plus*. [https://techcrunch.com/2026/12/02/openai-rolls-out-dots-agent-to-chatgpt-plus/](https://techcrunch.com/2026/12/02/openai-rolls-out-dots-agent-to-chatgpt-plus/)

[9] 9to5mac.com. (2026). *OpenAI just made ChatGPT Dots way more affordable while vastly expanding availability*. [https://9to5mac.com/2026/12/02/openai-just-made-chatgpt-dots-way-more-affordable-while-vastly-expanding-availability/](https://9to5mac.com/2026/12/02/openai-just-made-chatgpt-dots-way-more-affordable-while-vastly-expanding-availability/)

[10] workspaceupdates.googleblog.com. (2026). *Faster, more accurate real-time speech translation in Google Meet with Gemini 4 Live Translate*. [https://workspaceupdates.googleblog.com/2026/12/faster-more-accurate-real-time-speech-translation-in-Google-Meet-with-Gemini-4-Live-Translate.html](https://workspaceupdates.googleblog.com/2026/12/faster-more-accurate-real-time-speech-translation-in-Google-Meet-with-Gemini-4-Live-Translate.html)

[11] thenextweb.com. (2026). *Google's Gemini 4 Live answers 3x faster, Live Translate halves the wait*. [https://thenextweb.com/news/gemini-4-live-translate-google-voice-models](https://thenextweb.com/news/gemini-4-live-translate-google-voice-models)

[12] testingcatalog.com. (2026). *Google launches Gemini 4 Live and Gemini 4 Live Translate*. [https://www.testingcatalog.com/google-launches-gemini-4-live-and-gemini-4-live-translate/](https://www.testingcatalog.com/google-launches-gemini-4-live-and-gemini-4-live-translate/)

[13] knowflowhub.com. (2026). *Google ships Gemini 4 Live and Live Translate: 0.39-second first audio, translation start down to 1.83 seconds*. [https://www.knowflowhub.com/en/content/news/2026-12-04/gemini-4-live-2026-12-03](https://www.knowflowhub.com/en/content/news/2026-12-04/gemini-4-live-2026-12-03)

[14] releasebot.io. (2026). *Gemini API Updates by Google — December 2026*. [https://releasebot.io/updates/google/gemini-api](https://releasebot.io/updates/google/gemini-api)

[15] releasebot.io. (2026). *Gemini Updates by Google — December 2026*. [https://releasebot.io/updates/google/gemini](https://releasebot.io/updates/google/gemini)

[16] mc.merill.net. (2026). *MC1535647 — Microsoft Copilot app: Updates to Home and navigation*. [https://mc.merill.net/message/MC1535647](https://mc.merill.net/message/MC1535647)

[17] m365admin.handsontek.net. (2026). *Microsoft Copilot app: Updates to Home and navigation*. [https://m365admin.handsontek.net/microsoft-copilot-app-updates-home-navigation/](https://m365admin.handsontek.net/microsoft-copilot-app-updates-home-navigation/)

[18] supersimple365.com. (2026). *Copilot Projects: keep related chats, tasks and files together*. [https://supersimple365.com/copilot-projects-keep-related-chats-tasks-and-files-together/](https://supersimple365.com/copilot-projects-keep-related-chats-tasks-and-files-together/)

[19] windowsmode.com. (2026). *New Microsoft Copilot Features for December: Projects, Workspaces, Skills and More*. [https://www.windowsmode.com/new-microsoft-copilot-features/](https://www.windowsmode.com/new-microsoft-copilot-features/)

[20] techcommunity.microsoft.com. (2026). *What's New in Copilot in SharePoint: December 2026*. [https://techcommunity.microsoft.com/blog/spblog/whats-new-in-copilot-in-sharepoint-december-2026/4535424](https://techcommunity.microsoft.com/blog/spblog/whats-new-in-copilot-in-sharepoint-december-2026/4535424)

[21] elevenforum.com. (2026). *What is New in Copilot in SharePoint and OneDrive for December 2026*. [https://www.elevenforum.com/t/what-is-new-in-copilot-in-sharepoint-and-onedrive-for-december-2026.51338/](https://www.elevenforum.com/t/what-is-new-in-copilot-in-sharepoint-and-onedrive-for-december-2026.51338/)

[22] grok.com. (2026). *Grok Build changelog*. [https://grok.com/product/build/changelog](https://grok.com/product/build/changelog)

[23] releasebot.io. (2026). *Grok Build Updates by xAI — December 2026*. [https://releasebot.io/updates/xai/grok-build](https://releasebot.io/updates/xai/grok-build)

[24] cryptobriefing.com. (2026). *Grok Build adds OpenAI's GPT-6 models to its AI coding agent*. [https://cryptobriefing.com/grok-build-adds-openai-gpt-6-models/](https://cryptobriefing.com/grok-build-adds-openai-gpt-6-models/)

[25] docs.perplexity.ai. (2026). *Changelog — Perplexity*. [https://docs.perplexity.ai/docs/resources/changelog](https://docs.perplexity.ai/docs/resources/changelog)

[26] perplexity.ai. (2026). *AI Content Marking & Detection*. [https://www.perplexity.ai/hub/legal/ai-content-marking-detection](https://www.perplexity.ai/hub/legal/ai-content-marking-detection)

[27] releases.sh. (2026). *Perplexity Release Notes & Changelog — December 2026*. [https://releases.sh/perplexity](https://releases.sh/perplexity)

[28] releasebot.io. (2026). *Anthropic Release Notes — December 2026*. [https://releasebot.io/updates/anthropic](https://releasebot.io/updates/anthropic)