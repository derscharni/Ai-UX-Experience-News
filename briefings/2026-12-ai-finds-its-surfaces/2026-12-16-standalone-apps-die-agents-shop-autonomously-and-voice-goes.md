# UX Briefing: Standalone Apps Die, Agents Shop Autonomously, and Voice Goes Bimodal

**December 16, 2026**

Good morning. The 48 hours ending December 16, 2026 are defined by four simultaneous surface-consolidation, ambient-agent, and interaction-modality events: **Anthropic** completing its most consequential app-consolidation event of the month — 

the Claude Science standalone desktop app closing on 16 December 2026 for Pro, Max, Ultra and Team users, with the tool moving into the main Claude app as a beta plugin

 — alongside 

Claude Code 2.1.346 shipping safer repository cloning in macOS sandboxed projects, expanded OpenTelemetry insights, and a wide-ranging fix across session, agent, sandbox, and VS Code issues

; **Google Gemini** completing a double-shot advance — 

adding agentic capabilities to its Gemini iOS app, introducing an agent that works through a single conversation and completes tasks in the background on a hardware-isolated virtual machine

, with 

the rollout pairing with an upgrade to Gemini Live switching to Gemini 4 Live, whose time to first audio is more than three times shorter than its predecessor

 — alongside **Google**'s separate rollout of a redesigned **Gemini Live** that 

lets users both speak and type in real time with no need to switch between modes

; **Grok Bot (SpaceXAI)** shipping two back-to-back releases — 

version 1.11.2 on December 14, with spoken approval of pending actions and email attachment downloads

, and 

version 1.11.3 on December 14, letting Bots build and publish web apps from chat with a Publish card, an App secrets card, and an Apps section in the Library

; and **Microsoft Copilot** completing the global rollout of **Work IQ memory** to agents — 

giving authorized agents read-only access to a user's personalized memory profile, including Custom Instructions, Saved Memories, and chat history insights, via a new `/memory/me/coreMemories` MCP path

.

---

## At a Glance: December 16 Highlights

Today's window is defined by the category simultaneously collapsing its own specialist app footprint into unified chat canvases (Claude Science), enabling agents to transact with real money and credentials without leaving a conversation (Gemini Agent), letting voice sessions absorb typed input without ending (Gemini Live), giving Bots the ability to build and publish full web apps from a single chat (Grok Bot), and opening Copilot's personal memory layer to authorized agents via a governed API (Work IQ MCP).

| Product | Key UX Developments |
| :--- | :--- |
| **Claude** | 

The standalone Claude Science app closes on 16 December for Pro, Max, Ultra and Team plans, with the tool folding into Claude as a beta plugin

, alongside 

Claude Code 2.1.346 shipping safer repository cloning in macOS sandboxed projects and expanded OpenTelemetry insights, with a wide-ranging fix batch across session, agent, sandbox, and VS Code issues

 — the Science consolidation is the app-surface-reduction event of the Anthropic window: a research workbench that once required a separate install now lives as a toggleable plugin inside the same canvas researchers already use for all other Claude work. |
| **ChatGPT** | 

ChatGPT brings Chat and Work into one conversation, with automatic access to higher reasoning and shared usage allowances, and removes the separate Chat and Work tabs

, with 

Codex 0.177.4 shipping and 0.177.3 making GPT-6.3 Astra the bundled catalog default and adding it to Amazon Bedrock and Google Vertex AI

 — the Chat/Work unification (covered fully in yesterday's briefing) continues rolling out to Plus and Business subscribers in this window, deepening its UX impact as the week closes. |
| **Google Gemini** | 

Google added an agentic capability to its Gemini iOS app: each morning, the agent reads through Gmail and Calendar to create a list of priorities and flag scheduling conflicts, and can securely sign in to third-party sites and use Google Pay to make purchases in the US

, alongside 

a redesigned Gemini Live that lets users type requests as well as speak them during the same chat, available when launching from the Gemini homepage

 — both represent a step-change in what Gemini can initiate and transact on behalf of a user. |
| **Microsoft Copilot** | 

Work IQ MCP begins worldwide general availability in December 2026, giving authorized agents read-only access to a user's memory profile — including Custom Instructions, Saved Memories, and chat history insights — through the new `/memory/me/coreMemories` path

, alongside 

Microsoft replacing standalone agent selection in Copilot Workspaces with a more integrated agentic-chat experience, reinforcing the shift away from agents as separate tools users must find and launch

. |
| **Grok Bot (SpaceXAI)** | 

Grok Bot 1.11.3, released December 14, lets Bots build and publish web apps from chat, with a Publish card, an App secrets card, and an Apps section in the Library

, preceded by 

Grok Bot 1.11.2 adding chat-based approvals, email and Greenhouse attachment downloads, repository access prompts, and richer voice and screen sharing

 — two releases in a single day that push the Bot from task-runner to full-stack web app builder. |
| **Perplexity** | 

Perplexity published its AI Content Marking & Detection page on its Legal Hub, explaining how AI-generated outputs are marked under Article 50 of the EU AI Act

 — a trust-layer compliance event rather than a feature launch; no new interaction-pattern changes in this window. |

---

## Product Highlights

### Claude / Anthropic: Science Leaves Its App and the Sandbox Gets Harder

Anthropic's most consequential interaction-design event of this window is the **Claude Science plugin migration** — a consolidation event rather than a launch, but one that closes a chapter in Anthropic's specialist-app experiment and completes the same surface-reduction logic that shut down the standalone Claude Design site two days prior.



Anthropic launched Claude Science on June 30, 2026 as a beta AI workbench for scientists, with a coordinating agent, a life sciences plugin covering genomics, single-cell analysis, proteomics, structural biology and cheminformatics, and a reviewer agent that checks citations and calculations.

Claude Science started as a standalone desktop application that bundled scientific literature search, data analysis and figure generation; as of December 15, 2026, those features are part of the main Claude platform, covering Pro, Max, Ultra, Team and Enterprise subscribers.

 The migration is not automatic: 

the app keeps everything on the computer or server where it runs, not in a Claude account, which is why Anthropic cannot move it for users.



The UX significance of this consolidation is the **single-canvas research surface** it creates: a scientist who previously maintained two active Anthropic sessions — a Claude chat window and a Claude Science app — can now invoke the science toolkit from within a conversation, switching it on with a plugin toggle rather than opening a second application. 

With Claude Design closing two days earlier, Anthropic is plainly turning its separate tools into parts of one Claude app.

 The trust-design detail that most carefully bounds this integration is the project-type constraint: 

projects from the app become classic projects, and Claude Science does not work in the new projects (beta).

 This compatibility limit is the **migration friction surface** that most directly affects teams mid-workflow — a constraint worth surfacing clearly in Anthropic's admin documentation before December 16 cutoff for most plans.

The parallel **Claude Code 2.1.346** is the security-infrastructure advance of the Anthropic window. 

Claude Code 2.1.346 continues the sandbox hardening of the past few weeks, with two script-breaking changes: `claude mcp get` now hides secrets it used to print, and `claude -p` changes its exit code when a command or skill cannot build its prompt.

On Linux, sandboxed commands were silently losing what they wrote to hidden `~/.ssh`, `~/.aws`, or `~/.okta` paths; most such writes now fail with an error instead of quietly vanishing.

 The credential-masking change and the silent-write fix are the **trust-infrastructure advance** that most directly reduces the blast radius of a compromised agentic session: an agent that previously could have exfiltrated tokens through `claude mcp get` output now returns `[REDACTED]` instead, closing a credential-leakage path that scales dangerously in multi-agent pipelines.

---

### Google Gemini: The Agent Shops with Your Wallet and Live Absorbs Text Mid-Conversation

Google's most consequential interaction-design event of this window is the **Gemini Agent launch** — the December 14 rollout that for the first time gives every free Gemini user a proactive background agent capable not only of reading their calendar and inbox but of spending their money and calling businesses on their behalf.



Google is rolling out a free Gemini Agent experience that can proactively reach out to users and complete multiple tasks in the background within one continuous conversation; the agent taps into Google's ecosystem of apps and services to deliver personalised morning briefings, flag urgent updates, sign into websites, and complete purchases — rolling out across Android, iOS, web, macOS, and Windows in the US, Canada, Australia, and South Korea.

An Activity view shows users what Gemini is doing, and an animated icon shows whether Gemini is listening, thinking, working, or waiting, and which app it is using.

 The trust-design scope controls are graduated by action type: 

purchases and sent messages need a voice or one-tap approval.



The UX significance of **Google Pay integration** is the first time a free, general-purpose AI agent has embedded a live payment path behind a conversational permission gate. 

With Google Pay integration, users can have Gemini Agent monitor a product for potential discounts and have it complete the purchase if and when the deal lands.

 This is a qualitatively different trust surface from prior agent actions: an agent that sends a draft email can be recalled; an agent that completes a purchase cannot. The one-tap or voice approval gate is the **irreversibility checkpoint** design that most directly answers this risk — the same design move that Skydive introduced for file deletions — but at the commerce layer where the stakes are financial rather than computational. 

Users can also message the agent through iMessage, RCS or email, with a beta link to Google Messages on Android coming soon

 — an out-of-app reach pattern that extends the agent's presence beyond the Gemini app itself.

The simultaneous **Gemini Live bimodal redesign** is the voice-interface advance of the Google window. 

Google is rolling out a redesigned Gemini Live inside the Gemini app that accepts typed prompts without ending a voice session.

While voice input remains primary, a central "Ask Gemini" tap enables typing prompts even while the app listens; Gemini can also vocalise responses to typed queries, and if a user jumps from typing to voice, Gemini transitions smoothly without forcing them to end one mode before starting another.

 This is the same interaction-unification move that OpenAI made when it merged Chat and Work tabs — but applied to the voice/text modality boundary rather than the reasoning-level boundary. The Gemini Live upgrade to 

Gemini 4 Live, introduced earlier this month, whose time to first audio is more than three times shorter than its predecessor and is better at performing multistep tasks

, provides the latency floor that makes bimodal interaction feel fluid rather than laggy.

---

### Grok Bot (SpaceXAI): 1.11.2 and 1.11.3 Ship on the Same Day, Adding App Publishing and Voice Approvals

SpaceXAI's most consequential interaction-design event of this window is a double release — **Grok Bot 1.11.2 and 1.11.3**, both shipped on December 14 — that together move the Bot from a task-completion surface to a full-stack application-building and deployment environment.



SpaceXAI released Grok Bot version 1.11.2, whose headline feature is that users can now build a full web app by talking to the Bot; according to the release notes, the Bot handles code generation, sets up the database, hosts the result and adds user sign-in, then publishes the app.

 This was followed hours later by 

Grok Bot 1.11.3, which lets Bots build and publish web apps from chat, with a Publish card, an App secrets card, and an Apps section in the Library.

 The trust-design detail embedded in the deployment flow is the **Publish card** — an explicit, named approval step that prevents the Bot from publishing a web application without a user-visible confirmation event, applying the same pre-irreversibility gate design that Gemini uses for purchases and Skydive uses for file deletions.

The 1.11.2 release simultaneously advances two trust-sensitive interaction patterns that underpin the app-building workflow. 

Saying yes in chat approves a single open approval card, the same as tapping Yes or Pay

 — introducing **natural-language approval** as a first-class interaction primitive: a user watching the Bot assemble a web app no longer needs to reach for a button to greenlight the next step; spoken or typed confirmation is sufficient. 

Voice chats now support screen sharing, so users can show the Bot a broken page or a spreadsheet while talking through it; voice approvals let users say yes to an action out loud, which matters if the Bot is going to publish things on their behalf and ask permission along the way.



The UX significance of this double release is the **agent-builds-deployable-artifact** pattern it introduces for the first time in the Grok ecosystem. Prior Grok Bot outputs — documents, slides, Pages — were consumable artefacts the user then had to host or distribute themselves. An app with its own database, user sign-in, and hosting, delivered from a conversational request, moves the Bot's output footprint from "file I received" to "service that runs" — the same leap from document generation to application generation that Microsoft's Copilot Code GA represented for the enterprise context, now expressed in Grok Bot's consumer-teammate channel. 

"Grok Bot can now build and deploy apps, with hosting, a database, and user sign-in built in," its X account @bot posted on December 14.



---

### Microsoft Copilot: Work IQ Memory Reaches Agents via a Governed MCP Path

Microsoft's most consequential interaction-design event of this window is the **Work IQ `/memory/me/coreMemories` MCP path reaching general availability** — the December rollout that for the first time allows authorised Copilot Studio agents to read a user's personal memory profile, extending the persistent-memory that Copilot has built up in Workspaces out to the broader agent ecosystem.



Work IQ MCP begins worldwide general availability in December 2026, giving authorized agents read-only access to a user's memory profile — including Custom Instructions, Saved Memories, and chat history insights — via the new `/memory/me/coreMemories` path; rollout is expected to complete by late December 2026.

 The governance design is explicitly scoped: 

memory cannot be written or modified through Work IQ MCP, and Work IQ MCP has a new policy controlling memory access at the Microsoft 365 Admin center under Agents > Tools > Registry > Work IQ MCP > Policies.



The UX significance of this release is the **agent-personalisation-at-delegation** pattern it enables: an agent that can read a user's saved working preferences, their recurring instructions, and their Custom Instructions before beginning a task does not need to ask "how would you like me to handle this?" at the start of every new session — it already knows. 

With Work IQ, Copilot can retain useful context from how users work in Workspaces, so future responses are more relevant, consistent, and personalised; Copilot can use saved memory such as workspace details, working preferences, and recurring instructions to reduce repeated setup and help users continue working more efficiently across workspace sessions.

 The trust-design detail that most carefully bounds this capability is the read-only constraint: an agent that can read memory but cannot write it cannot manipulate or corrupt the user's preference store — a critical separation given that memory poisoning (an agent writing false preferences to steer future agent behaviour) is one of the highest-risk attack vectors in multi-agent architectures.

The parallel **Copilot Workspaces agent-selection redesign** is the navigation-simplification advance of the Microsoft window. 

Microsoft is replacing standalone agent selection in Copilot Workspaces with a more integrated agentic-chat experience, reinforcing the shift away from thinking about agents as separate tools that users must find and launch.

 This is the same design principle that Gemini's Agent tab expresses — a conversation-first surface where the agent's capabilities emerge from context rather than from an explicit app-picker step — applied to the enterprise workspace layer where Copilot users spend their collaborative working time.

---

### Perplexity: EU AI Act Transparency Layer Surfaces as a Product Feature

Perplexity has no major new UX feature launch in this 48-hour window, but its compliance publication is editorially significant for the interaction-transparency architecture it reveals. 

As of December 2, 2026, Perplexity published its AI Content Marking & Detection page explaining how content is marked as AI-generated and how to check for those marks — providing information relevant to Article 50 of the EU AI Act.



The UX implication of EU AI Act Article 50 compliance as a published product feature is that **content provenance becomes a user-visible layer**, not just a regulatory checkbox. 

For open-weight models hosted by or for Perplexity, organisations with qualifying use cases such as research and academic institutions can apply for text detector access; enterprises obligated to verify watermarking for their own EU AI Act compliance may also request detector access.

 This detector-access model is a trust-design precedent: it positions Perplexity not merely as a content generator but as an infrastructure provider that exposes verifiability as a service to its enterprise downstream — the same transparency-layer architecture that SynthID established for image provenance, now applied to Perplexity's text outputs.

---

## The Bigger Picture: Standalone Apps Die, Agents Shop Autonomously, and Voice Goes Bimodal

The 48 hours ending December 16, 2026 crystallise the category's end-of-year design thesis in four simultaneous moves: **the standalone specialist app is being retired in favour of the unified chat canvas (Claude Science → plugin); the proactive agent is crossing the threshold from task-manager to transaction-executor (Gemini Agent + Google Pay); the voice interface is absorbing text input so that modality switching no longer requires ending a session (Gemini Live bimodal); and the in-chat agent is gaining a full-stack deployment path so that its output can be a running web service rather than a file (Grok Bot 1.11.3).** These are not coincidentally timed — they are parallel resolutions of the same underlying tension that the category has been navigating all fourth quarter: the agent's output footprint keeps expanding, and the interaction surfaces that govern it must expand at the same rate. Claude Science folding into Claude as a plugin follows the same logic as Claude Design's closure two days earlier — specialised surfaces that require a separate context switch introduce cognitive overhead that generalised agents with pluggable capabilities eliminate. The Gemini Agent's Google Pay integration is the most consequential trust-design event of the window: an agent that can initiate a purchase represents the moment when the user's permission model shifts from "approve content" to "approve financial commitment," and the one-tap or voice approval gate that Google has deployed is the minimum viable checkpoint for that responsibility level. Grok Bot's simultaneous 1.11.2 and 1.11.3 releases — verbal approval of pending cards, then chat-initiated app building and publishing with its own Publish card — are the two steps in a single session that collapse the distance between "ask the agent to build something" and "that thing is live on the internet." Microsoft's Work IQ `/memory/me/coreMemories` MCP path completes the picture: when authorised agents can read a user's persistent memory profile before beginning work, the per-session onboarding friction that has characterised agentic delegation since the first Operator demos disappears — but only if the read-only governance boundary is enforced rigorously enough to prevent the memory layer from becoming an attack surface for preference poisoning. The window's macro signal is a category that has resolved the question of whether agents can do the work and is now actively negotiating the terms on which the user's money, identity, and accumulated preferences can be handed over.

---

## References

[1] freakyjolly.com. (2026). *Claude Science App Shutdown (16 Dec): How to Move Your Work*. [https://freakyjolly.com/claude-science-app-shutdown-guide/](https://freakyjolly.com/claude-science-app-shutdown-guide/)

[2] cryptobriefing.com. (2026). *Anthropic brings Claude Science beta to paid Claude plans*. [https://cryptobriefing.com/anthropic-claude-science-beta-paid-plans/](https://cryptobriefing.com/anthropic-claude-science-beta-paid-plans/)

[3] madrobot.blog. (2026). *Anthropic is closing its Claude Science app for scientists on December 16*. [https://madrobot.blog/2026/12/04/claude-science-app-closing-december-16/](https://madrobot.blog/2026/12/04/claude-science-app-closing-december-16/)

[4] alphasignal.ai. (2026). *Claude Science Moves Into Claude App, Standalone Ends Dec 16*. [https://alphasignal.ai/news/anthropic-folds-claude-science-into-its-main-app-for-researchers](https://alphasignal.ai/news/anthropic-folds-claude-science-into-its-main-app-for-researchers)

[5] datastudios.org. (2026). *Claude Science app shuts down December 16: moving projects into Claude*. [https://www.datastudios.org/post/claude-science-app-shuts-down-december-16-moves-into-claude](https://www.datastudios.org/post/claude-science-app-shuts-down-december-16-moves-into-claude)

[6] news.sulat.com. (2026). *Claude Science moves into Claude as the app closes*. [https://news.sulat.com/2026/12/16/claude-science-move/](https://news.sulat.com/2026/12/16/claude-science-move/)

[7] releasebot.io. (2026). *Claude Code Updates by Anthropic — December 2026*. [https://releasebot.io/updates/anthropic/claude-code](https://releasebot.io/updates/anthropic/claude-code)

[8] claudehub.fr. (2026). *Claude Code 2.1.346: the sandbox tightens again, two commands break scripts*. [https://www.claudehub.fr/en/blog/claude-code-2-1-346-sandbox-tightens-commands-break/](https://www.claudehub.fr/en/blog/claude-code-2-1-346-sandbox-tightens-commands-break/)

[9] gradually.ai. (2026). *Claude Code Changelog (December 2026)*. [https://www.gradually.ai/en/changelogs/claude-code/](https://www.gradually.ai/en/changelogs/claude-code/)

[10] clockedcode.com. (2026). *Claude Code Changelog: Every Release Explained in Plain English*. [https://clockedcode.com/blog/claude-code-changelog](https://clockedcode.com/blog/claude-code-changelog)

[11] macrumors.com. (2026). *Gemini for iPhone Gets an Agent That Shops, Calls Businesses, and More*. [https://www.macrumors.com/2026/12/14/gemini-ios-agent/](https://www.macrumors.com/2026/12/14/gemini-ios-agent/)

[12] androidauthority.com. (2026). *Google takes on ChatGPT Dots and Claude Duet with its free Gemini Agent*. [https://www.androidauthority.com/google-gemini-agent-launch-3746276/](https://www.androidauthority.com/google-gemini-agent-launch-3746276/)

[13] thenextweb.com. (2026). *Google turns Gemini into a free agent that shops, calls and nudges you*. [https://thenextweb.com/news/google-gemini-agent-free-shops-calls-businesses](https://thenextweb.com/news/google-gemini-agent-free-shops-calls-businesses)

[14] nowosci.ai. (2026). *Google Rolls Out Free Proactive Gemini Agent in US, Canada, Australia and South Korea*. [https://nowosci.ai/en/article/google-free-proactive-gemini-agent-us-canada-australia-korea](https://nowosci.ai/en/article/google-free-proactive-gemini-agent-us-canada-australia-korea)

[15] siliconangle.com. (2026). *Google releases new Gemini agent, major Gemini Live upgrade*. [https://siliconangle.com/2026/12/14/google-releases-new-gemini-agent-major-gemini-live-upgrade/](https://siliconangle.com/2026/12/14/google-releases-new-gemini-agent-major-gemini-live-upgrade/)

[16] dataconomy.com. (2026). *Gemini Live Now Lets Users Type And Speak In The Same Chat*. [https://dataconomy.com/2026/12/14/gemini-live-now-lets-users-type-and-speak-in-the-same-chat/](https://dataconomy.com/2026/12/14/gemini-live-now-lets-users-type-and-speak-in-the-same-chat/)

[17] thedailytechfeed.com. (2026). *Gemini Live Revamp Lets You Talk AND Type Without Switching Modes*. [https://thedailytechfeed.com/gemini-live-revamp-lets-you-talk-and-type-without-switching-modes/](https://thedailytechfeed.com/gemini-live-revamp-lets-you-talk-and-type-without-switching-modes/)

[18] itechify.com. (2026). *Gemini Live Type and Talk: How the New Screen Works*. [https://itechify.com/2026/12/13/gemini-live-type-and-talk-redesign/](https://itechify.com/2026/12/13/gemini-live-type-and-talk-redesign/)

[19] grok.com. (2026). *Grok Bot changelog*. [https://grok.com/product/bot/changelog](https://grok.com/product/bot/changelog)

[20] grok.com. (2026). *Grok Release notes*. [https://grok.com/product/changelog](https://grok.com/product/changelog)

[21] startupfortune.com. (2026). *SpaceXSI turns Grok Bot 1.11.2 into a bid to own app building from a single conversation*. [https://startupfortune.com/spacexsi-turns-grok-bot-1112-into-a-bid-to-own-app-building-from-a-single-conversation/](https://startupfortune.com/spacexsi-turns-grok-bot-1112-into-a-bid-to-own-app-building-from-a-single-conversation/)

[22] fourweekmba.com. (2026). *Grok Bot Now Builds and Hosts Apps, Its 75th Release*. [https://fourweekmba.com/ai-grok-bot-now-builds-and-hosts-apps-its-75th-release/](https://fourweekmba.com/ai-grok-bot-now-builds-and-hosts-apps-its-75th-release/)

[23] releasebot.io. (2026). *Grok Bot Updates by xAI — December 2026*. [https://releasebot.io/updates/xai/grok-bot](https://releasebot.io/updates/xai/grok-bot)

[24] m365admin.handsontek.net. (2026). *Work IQ expands memory capabilities to agents*. [https://m365admin.handsontek.net/work-iq-expands-memory-capabilities-agents/](https://m365admin.handsontek.net/work-iq-expands-memory-capabilities-agents/)

[25] mwpro.co.uk. (2026). *MC1584668: Copilot Workspaces Adds Memory*. [https://mwpro.co.uk/blog/2026/12/09/mc1584668-copilot-workspaces-adds-memory-for-more-relevant-and-personalized-responses/](https://mwpro.co.uk/blog/2026/12/09/mc1584668-copilot-workspaces-adds-memory-for-more-relevant-and-personalized-responses/)

[26] levelupm365.com. (2026). *Microsoft 365 Roadmap Updates December 2026*. [https://levelupm365.com/2026/12/14/microsoft-365-roadmap-updates-december-2026/](https://levelupm365.com/2026/12/14/microsoft-365-roadmap-updates-december-2026/)

[27] windowsforum.com. (2026). *Microsoft Work IQ MCP to Let AI Agents Read Copilot Memory: Admin Policy and Privacy Controls*. [https://windowsforum.com/news/microsoft-work-iq-mcp-to-let-ai-agents-read-copilot-memory-admin-policy-and-privacy-controls.451137/](https://windowsforum.com/news/microsoft-work-iq-mcp-to-let-ai-agents-read-copilot-memory-admin-policy-and-privacy-controls.451137/)

[28] cryptobriefing.com. (2026). *OpenAI merges Chat and Work into one ChatGPT experience for Pro users*. [https://cryptobriefing.com/openai-merges-chat-work-chatgpt-pro/](https://cryptobriefing.com/openai-merges-chat-work-chatgpt-pro/)

[29] releasebot.io. (2026). *Codex Updates by OpenAI — December 2026*. [https://releasebot.io/updates/openai/codex](https://releasebot.io/updates/openai/codex)

[30] perplexity.ai. (2026). *AI Content Marking & Detection*. [https://www.perplexity.ai/hub/legal/ai-content-marking-detection](https://www.perplexity.ai/hub/legal/ai-content-marking-detection)