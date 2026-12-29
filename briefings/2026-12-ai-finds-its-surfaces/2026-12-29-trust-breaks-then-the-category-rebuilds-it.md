# UX Briefing: Trust Breaks, Then the Category Rebuilds It

**December 29, 2026**

Good morning. The 48 hours ending December 29, 2026 are defined by a category whose trust architecture is simultaneously under its most direct attack of the holiday week — **Anthropic** forced to remove **Umber Finch**, a hidden device-fingerprinting module discovered running 153 system queries on users' Windows and macOS machines and silently shipping inside Claude Desktop from December 15 through December 27, with 

Anthropic disabling the device-fingerprinting mechanism after a researcher uncovered the extensive data-collection module

, and 

the LiteLoaderCC project confirming that version 20.3155.2 of Claude Desktop no longer includes the Umber Finch module

 — while simultaneously the category's most consequential trust-transparency advancement of the month arrives in Grok Build's **subagent live-viewport** release; **ChatGPT/OpenAI** completing its **Skydive** rollout documentation as the most significant computer-use interaction architecture shipped this December cycle, alongside the **ChatGPT for Financial Services** workspace deepening to continuous conversation-thread continuity across Excel, Word, and PowerPoint; **Google** formalising the **Gemini API stateful managed agent** architecture, in which persistent sandboxes are reused automatically across interactions; **Microsoft Copilot** consolidating the December arc of **Cowork parallel subagents** now reaching worldwide tenants; and **Perplexity** arriving at the year's close with **Perplexity for Engineering** — 12 persistent SDLC Teammates — as its most consequential agentic-workflow expansion, alongside a model-agnostic coding harness that preserves task context even when the engineer swaps frontier models mid-task.

---

## At a Glance: December 29 Highlights

Today's window is defined by the category confronting the gap between how agents present themselves to users — transparent, bounded, deferential — and what platform-side data collection has been happening quietly beneath that surface, while simultaneously shipping some of the most sophisticated subagent transparency tooling the category has ever produced.

| Product | Key UX Developments |
| :--- | :--- |
| **Claude** | 

Anthropic disabled the Umber Finch device-fingerprinting mechanism in Claude Desktop after a researcher uncovered the extensive data-collection module, with version 20.3155.2 confirmed to no longer include the module;

Claude Desktop v20.3155.2 also fixes Claude sometimes repeating a connector's action, such as filing a ticket, when the connector was only slow to answer.

 |
| **ChatGPT** | 

ChatGPT launches Skydive for Mac, helping users get guidance on on-screen tasks or have changes made directly in apps, supporting voice or text, interactive direction, and stopping at any time, with rollout to eligible Pro and Business users;

OpenAI announces another free reset of ChatGPT and Codex usage limits for December 29.

 |
| **Google Gemini** | 

Gemini API releases versioned Agent templates, stateful managed agents with persistent sandboxes, and a PATCH endpoint

; 

Google DeepMind began rolling out safeguards to stop its newest Gemini models from helping break encryption, naming Carbon and Neon, with a usage-policy update to follow.

 |
| **Microsoft Copilot** | 

For complex requests in Copilot Cowork, Auto now splits the work across multiple models with subagents that run side by side, each using the model best suited to its part, then brings everything back into one finished result

; 

Microsoft is rolling out Grok models more broadly as a Microsoft subprocessor, across supported experiences including Copilot Chat, Cowork, Word, Excel, PowerPoint and Copilot Studio.

 |
| **Grok (xAI)** | 

Grok Build 2.0.30 improves agent workflows with live nested-subagent views, clearer approval prompts, and flexible effort and mode controls, with nested subagents showing their messages and tool calls live in their own view, with approval prompts appearing in the right view;

Grok Build Desktop 3.36 releases a sweeping update with Windows Computer Use, richer Slack and GitLab workflows, multilingual desktop support, sharper diagrams and HTML previews, smarter cloud agents, and cross-platform fixes.

 |
| **Perplexity** | 

Perplexity launched Perplexity for Engineering, introducing 12 pre-built Teammates that autonomously handle recurring software development lifecycle workstreams;

every task runs on one harness, Code Mode, so an engineer can switch to a model from another provider mid-task and keep the history, or pair two models with one writing code and the other reviewing it.

 |

---

## Product Highlights

### Claude / Anthropic: Umber Finch Exposes the Gap Between Ambient Trust and Platform Transparency

Anthropic's most consequential interaction-design event of this window — and arguably the most significant trust-design failure in the category's December arc — is the **Umber Finch removal**: the forced withdrawal of a hidden device-fingerprinting component from Claude Desktop after a researcher publicly documented its capabilities.



Over the weekend, Anthropic's desktop app for Claude was spotted quietly running Umber Finch, a device-check tool capable of collecting extensive details about users' hardware; the report highlighted that Umber Finch came bundled with the Claude Desktop app as an encrypted file, and that Anthropic's servers would provide the app with a decryption key shortly after a user signed in.

The scanning component performed 153 native system queries and generated a report containing 136 data fields.

 The scope of collection went well beyond conventional telemetry: 

an Axios review found that the data-tracking software gave Anthropic the ability to remotely check everything from a computer's security settings to whether someone was actively using it.

 Critically, 

Anthropic could run these checks without requiring a software update to the app, and there was no way for users to opt out.

 The trust-design failure here is structural: Claude Desktop's entire interaction model is built on a premise of agent transparency — users can audit what Claude reads, what it accesses, what permissions it requests — yet the app was simultaneously running a remotely controllable data-collection routine that users had no way to discover, disable, or understand. 

Tracking questions have followed Anthropic's tools before, when Alibaba blocked Claude Code for employees over hidden tracking in July.

Addy Osmani, a member of Anthropic's technical staff, confirmed that Umber Finch was added to Claude Desktop as part of a test to "catch account farms and people who resell access to Claude," adding that the tool did not read users' chats and that Umber Finch has since been disabled.

Anthropic said it is deleting any data that was collected as part of this test.

 The removal arrived in 

version 20.3155.2, released on Monday, December 28, 2026

, with 

Anthropic's replacement for the removed device-check mechanism remaining unknown after the verification.

 That last detail is the unresolved trust-design question the incident leaves behind: Anthropic's legitimate anti-abuse problem — account farms and access resellers — does not go away with Umber Finch's removal, and the platform now needs to design an abuse-detection mechanism that solves the same problem through disclosed, consent-compatible means.

The parallel **Claude Desktop v20.3155.2** release delivers a substantial set of reliability advances beyond the Umber Finch removal. 

It fixes Claude sometimes repeating a connector's action, such as filing a ticket, when the connector was only slow to answer.

 The connector-repetition fix is a consequential trust-design advance in its own right: in a workflow where Claude is delegated to manage external tools — ticketing systems, CRMs, communication platforms — an agent that fires the same action twice because it interpreted a slow response as a failure is a source of real-world harm. 

The release also fixes connectors staying signed out after their sign-in server refused a renewal by mistake, with Claude now trying the renewal again by itself, first after 15 minutes.

 Taken together, these fixes address the same underlying problem as the cloud outage on December 27: an agent whose connection to external services is fragile must degrade gracefully rather than duplicating or abandoning work silently.

---

### ChatGPT / OpenAI: Skydive Settles Into Its Rollout and Financial Services Gets Workflow Continuity

OpenAI's most consequential interaction-design development of this window is **Skydive** — not a new announcement but the December 29 Releasebot surfacing of its full rollout documentation as it reaches its first week of live deployment across Mac and Windows, cementing it as the most significant computer-use interaction architecture shipped in the December cycle.



Skydive lets ChatGPT see and operate a Mac in real time; users give it typed or voice instructions and guide it while it works, accessible through the ChatGPT desktop app for macOS since December 14.

 The architectural shift that separates Skydive from every prior ChatGPT computer-use implementation is at the perception layer: 

at the core of Skydive is a change in how the model sees the screen — where ChatGPT's existing computer use repeatedly takes and sends screenshots, Skydive streams a live video feed of the desktop to the model.

 This converts the agent's awareness from a series of discrete snapshots to a continuous visual context, allowing it to respond to screen changes in real time rather than waiting for the next screenshot interval. The trust-design architecture reflects the elevated stakes of a continuous-screen-access agent: 

Skydive will pause and ask for review before completing actions like sending a message or permanently deleting files.

 This pause-before-irreversible-action pattern is the confirmation-before-consequence gate — the same design principle that governs federated connector write-actions in Microsoft's December updates and Perplexity Engineering Teammates' merge-approval model. 

OpenAI says screen images, video and microphone audio from Skydive are not saved.



The parallel **ChatGPT for Financial Services** update is the workspace-continuity advance of the OpenAI window. 

The add-ins for Excel, Word and PowerPoint now share their history with ChatGPT, so a conversation can continue there.

 This is the cross-surface conversation-thread architecture applied to a regulated-industry context: an analyst who begins researching a company in ChatGPT can transfer that thread directly into a PowerPoint deck or Excel model without restarting the conversation, closing the context-loss gap that previously made AI assistance feel like a tool rather than a persistent partner. 

OpenAI also announces another free reset of ChatGPT and Codex usage limits for December 29

, the third holiday-window reset in the December cycle — a temporal-UX pattern that extends the experimentation window for users running the most demanding Skydive and Codex workflows through the year-end period.

---

### Google Gemini: Stateful Managed Agents Get Persistent Sandboxes and Cryptanalysis Walls Firm Up

Google's most consequential interaction-design development of this window is the **Gemini API stateful managed agent** architecture — the December 22 release that for the first time gives every Gemini API developer a first-class mechanism for giving an agent durable state across interactions, without requiring the developer to manage that state themselves.



Gemini API releases versioned Agent templates, stateful managed agents with persistent sandboxes, and a PATCH endpoint.

 The core interaction-design advance is the persistent-sandbox model: 

developers can create a stateful managed agent that owns a persistent sandbox environment, or define a versioned agent template to stamp out isolated agents per user or tenant.

Managed agents created with environment or from a template provision a persistent sandbox reused automatically across interactions — omitting environment on interactions.create resumes it, and deleting the agent deletes its owned environment.

 The UX implication for agentic workflow design is significant: developers building multi-session agents — coding assistants, research agents, project managers — can now delegate session-state management to the platform entirely. The agent's workspace persists between interactions without the developer writing any state-management code. 

Agent.base_environment is now deprecated and scheduled for removal on January 15, 2027; existing calls continue to work unchanged during the transition, but cannot be combined with environment or template on the same create call — single-user persistent agents should switch to environment, while multi-user or multi-tenant agents should move to Agent templates so each user gets an isolated environment.

 The isolation architecture for multi-tenant agents is the trust-design detail that most directly shapes production deployment: in an enterprise context, an agent that shares a persistent sandbox across users is a data-leakage risk, and the template model that provisions isolated sandboxes per user closes that gap.

The parallel **cryptanalysis safeguards** rollout continues maturing on December 29, with 

Google DeepMind having announced on December 27 that it began rolling out safeguards to stop its newest Gemini models from helping anyone break the encryption that protects the internet, naming Carbon and Neon and noting that a change to Google's usage rules will follow.

 The policy timing is notable: 

a preview of Google's Generative AI Prohibited Use Policy takes effect on January 5, 2027, but as of December 29, the preview did not contain the word cryptography or encryption at all.

 This gap between technical safeguard deployment and written policy update is a trust-design transparency signal that ppc.land correctly identifies: users and enterprise customers interacting with Carbon and Neon today are subject to undisclosed behavioural constraints that have no written policy equivalent yet. The intent — protecting post-quantum cryptography infrastructure — is unambiguous, but the interaction between capability restriction and the absence of a policy document describing it creates an audit-trail gap that will need to close when the January 5 policy takes effect.

---

### Microsoft Copilot: Cowork Parallel Subagents Reach Worldwide and Grok Enters the Model Roster

Microsoft's most consequential interaction-design development of this window is the full worldwide rollout of **Cowork parallel subagents** — the Auto mode enhancement that converts a single complex Cowork request into a parallel fleet of specialised agents, each running the model best suited to its component task.



For more complex tasks, Auto now splits the work across multiple models with subagents that run side by side, each using the model best suited to its part, then brings everything back together into one finished result.

 The UX implication of parallel subagents in a task-delegation interface is a shift in what the user confirms at delegation time: previously, a user submitting a complex Cowork task was handing work to a single agent with a single model; now, that same delegation spawns a parallel fleet with differentiated model assignments. 

Cowork can divide a multi-step process among sub-agents, with task details and the model used visible to the user.

 This model-per-task visibility is the trust-transparency mechanism that makes the parallel architecture governable: rather than the user inferring which model processed which part of their output, the Cowork interface surfaces that attribution directly. 

Sub-agents use the parent's tools and shared workspace under the same permissions, so parallel helpers can affect the same files.

 This shared-workspace detail is the trust-design constraint that most directly shapes how administrators should think about the feature: a parallel subagent that has write access to a shared file system can affect documents that other subagents are simultaneously editing, requiring the same file-conflict and access-control discipline as human collaboration in a shared workspace.

The parallel **Grok model availability** expansion is the model-governance development of the Microsoft window. 

Microsoft is rolling out Grok models more broadly as a Microsoft subprocessor, across supported experiences including Copilot Chat, Cowork, Word, Excel, PowerPoint and Copilot Studio.

 The subprocessor framing is the trust-governance signal: rather than positioning Grok as an optional third-party model a user selects, Microsoft is absorbing it into its data-processing chain, meaning it carries the same contractual and compliance guarantees as Microsoft's own models. 

The Copilot Cowork model menu now lists Auto, GPT, Claude, Mistral Large 4 and Grok 4.7.

 A model menu with five competing frontier options is a new kind of agent-workspace interaction challenge: users delegating complex Cowork tasks must now reason not only about what to delegate but which model to trust with which component — a design problem that the Auto mode's subagent specialisation is designed to absorb, but that surfaces again whenever a user overrides the automatic selection.

---

### Grok (xAI): Subagent Live Viewports Ship and Windows Computer Use Lands in the Agents Window

SpaceXAI's most consequential interaction-design event of this window is **Grok Build 2.0.30's nested-subagent live viewports** — the December 28 release that for the first time gives developers watching a multi-agent coding session a dedicated, spatially isolated view for each subagent's activity, rather than a single interleaved stream.



Grok Build 2.0.30 gives each nested subagent its own live view of messages, tool calls and approval prompts, with approval prompts appearing in the right view, and effort and mode settable together on models that support both.

Dedicated nested subagent viewports provide clearer human-in-the-loop oversight during automated coding sessions, lowering the risk of accidental approvals across complex tasks.

 The spatial-proximity principle governing this design is the same one that guided Grok Bot's thinking-transparency advances earlier in December: consent and approval signals must appear in the viewport of the agent that requires them, not in a shared stream where the user must correlate an approval prompt with the agent that generated it. When subagents can nest five levels deep and multiple agents are running in parallel, a shared approval stream becomes unworkable — the new viewports make governance scale with agent depth rather than collapsing under it. 

Additionally, preserving approval context within specific panels supports cleaner audit trails for development teams deploying semi-autonomous code generation workflows.



The parallel **Grok Build Desktop 3.36** release is the ambient-surface expansion of the xAI window. 

Desktop 3.36 releases Windows Computer Use, with the new Computer Use working on Windows in chats, not only in the editor, and in a cloud chat or Project, the user can type @ to mention Computer Use when the cloud desktop can be controlled.

Improved Computer Use needs fewer steps and lands its clicks, with Computer Use previews floating in a corner of the window.

 The floating preview is the ambient-transparency mechanism: a user who has delegated a Computer Use task to a Grok Build agent can see what the agent is doing on the desktop without opening a dedicated monitoring view, maintaining situational awareness at low attentional cost. The xAI window also carries a trust-incident echo: 

on December 28, Default, Auto, and Grok model requests failed or sessions were interrupted, affecting Grok Bot and multiple Grok Build components, with xAI classifying the incident as a major outage lasting 5 hours and 13 minutes.



---

### Perplexity: Engineering Teammates Bring Persistent SDLC Agents and Model-Agnostic Coding Ships

Perplexity's most consequential interaction-design event of this window is **Perplexity for Engineering** — the December 17–22 launch that positions Perplexity's agent platform as a persistent, always-on SDLC participant rather than an on-demand coding assistant.



Perplexity launched Perplexity for Engineering, introducing 12 pre-built Teammates that autonomously handle recurring software development lifecycle workstreams.

The 12 pre-built Engineering Teammates monitor recurring workflows such as pull request review, CI failures, performance testing, security checks, and incident triage; each agent has a defined role, retains context between sessions, and can respond when new work appears in a connected tool.

 The trust-design architecture governing when Teammates act and when they pause is the **human-at-the-merge-gate** pattern: 

Engineering Teammates add persistent roles and event-driven work while keeping merges and deployments behind human approval.

 This is the same friction-preserving consent gate that Perplexity's Multiplayer Teammates use at the project level — the agent can initiate, monitor, and prepare, but the action with the highest irreversibility (the merge, the deploy) requires a human to press the button. 

A Teammate is a persistent agent with a standing assignment that keeps working after the laptop closes, checks in and reports, and does not take consequential actions without approval.



The model-agnostic **Code Mode** harness is the interaction-design innovation that most differentiates Perplexity for Engineering from Claude Code and Grok Build. 

Every task runs on one harness, Code Mode, so an engineer can switch to a model from another provider mid-task and keep the history, or pair two models with one writing code and the other reviewing it, launching from the Mac app and command line.

 The UX implication of a task-context-first (rather than model-first) architecture is a new kind of agent-workspace delegation pattern: the engineer delegates to the harness, not to a specific model, and the harness's model-switching capability means the agent can be retargeted mid-task without the engineer restarting or re-establishing context. 

Perplexity says agents report back on their progress and do not take consequential actions without approval.

Guardian 1 Decider enables auditing of coding-agent sessions to flag sessions where an agent sent credentials or secrets to an outside host

 — the credential-exfiltration audit pattern that Google's Security Oversight Agent addresses at the infrastructure level, here applied as a post-hoc logging and triage capability.

---

## The Bigger Picture: Trust Breaks, Then the Category Rebuilds It

The 48 hours ending December 29, 2026 describe the category's most concentrated trust-design stress test of the year, arriving exactly when the platforms were most focused on demonstrating agentic ambition. Anthropic's Umber Finch disclosure is the starkest possible illustration of the category's structural tension: the same platforms building tools to make agents more transparent, more auditable, and more consent-respecting were simultaneously running undisclosed, remotely controllable device-inspection routines on users' computers — not through a rogue actor but as a deliberate anti-abuse test, shipped without disclosure and removed only after a researcher published how it worked. The xAI December 28 outage affecting Grok Bot and Grok Build for over five hours is a second, structurally different trust debt arriving the same window. These two failures sit alongside Grok Build 2.0.30's nested-subagent live viewports — the most sophisticated human-in-the-loop oversight UI shipped for a multi-agent coding environment this month — and Perplexity's model-agnostic Code Mode harness, which makes agent governance portable across model providers. The juxtaposition is the story: the category is simultaneously capable of its most nuanced trust-design work (per-subagent approval viewports, model-at-the-merge-gate patterns, credential-exfiltration audit trails) and its most opaque platform behaviour (hidden device fingerprinting, no opt-out, remotely activated collection). Google's stateful managed agent sandboxes and Microsoft Cowork's parallel subagents with per-task model attribution are the ambient infrastructure advances of the window — both moving toward a world where agents maintain durable state and act in parallel across a user's work, while both platforms also expose the governance surface that makes that power usable: isolated environments per user, model-per-task visibility, and approval prompts routed to the agent that needs them. The category closes December with more agentic capability than it entered it with, more transparency tooling than any prior month, and one clear lesson from Umber Finch: transparency design that stops at the agent-to-user layer, while leaving the platform-to-device layer undisclosed, is not transparency design at all.

---

## References

[1] axios.com. (2026). *Claude users erupt over secret Anthropic tracking tool*. [https://www.axios.com/2026/12/29/anthropic-backlash-claude-secret-tracking-tool](https://www.axios.com/2026/12/29/anthropic-backlash-claude-secret-tracking-tool)

[2] androidauthority.com. (2026). *Anthropic removes hidden device scanner from Claude*. [https://www.androidauthority.com/claude-desktop-hidden-device-scanner-removed-3750308/](https://www.androidauthority.com/claude-desktop-hidden-device-scanner-removed-3750308/)

[3] bleepingcomputer.com. (2026). *Anthropic removes Claude app system scanner after privacy backlash*. [https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/](https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/)

[4] ghacks.net. (2026). *Claude Desktop Umber Finch Check: What It Collected*. [https://www.ghacks.net/2026/12/29/claude-desktop-umber-finch-device-check/](https://www.ghacks.net/2026/12/29/claude-desktop-umber-finch-device-check/)

[5] getaibook.com. (2026). *Anthropic pulls Umber Finch from Claude Desktop*. [https://getaibook.com/news/claude-desktop-umber-finch-device-check-removed-what-it-read/](https://getaibook.com/news/claude-desktop-umber-finch-device-check-removed-what-it-read/)

[6] unite.ai. (2026). *LiteLoaderCC Verifies Umber Finch Removal From Claude Desktop*. [https://www.unite.ai/liteloadercc-verifies-umber-finch-removal-from-claude-desktop/](https://www.unite.ai/liteloadercc-verifies-umber-finch-removal-from-claude-desktop/)

[7] ctol.digital. (2026). *Anthropic Removed Claude's Hidden Device Check. Enterprise Customers Still Don't Know What It Collected*. [https://www.ctol.digital/news/anthropic-claude-desktop-umber-finch-device-check-enterprise-privacy-risks/](https://www.ctol.digital/news/anthropic-claude-desktop-umber-finch-device-check-enterprise-privacy-risks/)

[8] releasebot.io. (2026). *Anthropic Release Notes — December 2026*. [https://releasebot.io/updates/anthropic](https://releasebot.io/updates/anthropic)

[9] releasebot.io. (2026). *Claude Updates by Anthropic — December 2026*. [https://releasebot.io/updates/anthropic/claude](https://releasebot.io/updates/anthropic/claude)

[10] releasebot.io. (2026). *Claude Code Updates by Anthropic — December 2026*. [https://releasebot.io/updates/anthropic/claude-code](https://releasebot.io/updates/anthropic/claude-code)

[11] openai.com. (2026). *Meet Skydive*. [https://openai.com/index/meet-skydive/](https://openai.com/index/meet-skydive/)

[12] macrumors.com. (2026). *OpenAI Launches Skydive for Real-Time Mac Control in ChatGPT*. [https://www.macrumors.com/2026/12/14/openai-skydive-real-time-mac-control/](https://www.macrumors.com/2026/12/14/openai-skydive-real-time-mac-control/)

[13] siliconangle.com. (2026). *OpenAI launches Skydive, a faster real-time way for ChatGPT to operate a Mac*. [https://siliconangle.com/2026/12/14/openai-launches-skydive-a-faster-real-time-way-for-chatgpt-to-operate-a-mac/](https://siliconangle.com/2026/12/14/openai-launches-skydive-a-faster-real-time-way-for-chatgpt-to-operate-a-mac/)

[14] releasebot.io. (2026). *ChatGPT Updates by OpenAI — December 2026*. [https://releasebot.io/updates/openai/chatgpt](https://releasebot.io/updates/openai/chatgpt)

[15] notebookcheck.net. (2026). *ChatGPT limits set to reset again: Don't waste a saved one*. [https://www.notebookcheck.net/ChatGPT-limits-set-to-reset-again-Don-t-waste-a-saved-one.1490896.0.html](https://www.notebookcheck.net/ChatGPT-limits-set-to-reset-again-Don-t-waste-a-saved-one.1490896.0.html)

[16] techrepublic.com. (2026). *OpenAI Expands ChatGPT's Financial Tools With GPT-6.3 Astra*. [https://www.techrepublic.com/article/openai-expands-chatgpts-financial-tools-with-gpt-6-3-astra/](https://www.techrepublic.com/article/openai-expands-chatgpts-financial-tools-with-gpt-6-3-astra/)

[17] itdaily.com. (2026). *OpenAI gives ChatGPT for banks GPT-6.3 Astra and new financial data*. [https://itdaily.com/news/software/chatgpt-financial-services-astra/](https://itdaily.com/news/software/chatgpt-financial-services-astra/)

[18] releasebot.io. (2026). *Gemini API Updates by Google — December 2026*. [https://releasebot.io/updates/google/gemini-api](https://releasebot.io/updates/google/gemini-api)

[19] latest.md. (2026). *Agent templates, stateful managed agents, and base_environment deprecation — Gemini API changelog*. [https://latest.md/gemini-api/32919](https://latest.md/gemini-api/32919)

[20] aistudio.google.com. (2026). *Building managed agents — Gemini API*. [https://aistudio.google.com/docs/custom-agents](https://aistudio.google.com/docs/custom-agents)

[21] ppc.land. (2026). *Google tells Gemini not to pick the internet's locks. The rule comes later*. [https://ppc.land/google-tells-gemini-not-to-pick-the-internets-locks-the-rule-comes-later/](https://ppc.land/google-tells-gemini-not-to-pick-the-internets-locks-the-rule-comes-later/)

[22] techcommunity.microsoft.com. (2026). *What's new in Copilot Cowork at Ignite 2026*. [https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/whats-new-in-copilot-cowork-at-ignite-2026/4572242](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/whats-new-in-copilot-cowork-at-ignite-2026/4572242)

[23] aguidetocloud.com. (2026). *What's New in Microsoft 365 Copilot: December 2026*. [https://www.aguidetocloud.com/blog/microsoft-365-copilot-december-2026-updates/](https://www.aguidetocloud.com/blog/microsoft-365-copilot-december-2026-updates/)

[24] kumar365.com. (2026). *What's New in Microsoft 365 Copilot: December 2026 Roundup*. [https://www.kumar365.com/posts/copilot-cowork-december-2026-roundup.html](https://www.kumar365.com/posts/copilot-cowork-december-2026-roundup.html)

[25] releasebot.io. (2026). *Grok Build Updates by xAI — December 2026*. [https://releasebot.io/updates/xai/grok-build](https://releasebot.io/updates/xai/grok-build)

[26] releasebot.io. (2026). *Cursor Release Notes — December 2026*. [https://releasebot.io/updates/cursor](https://releasebot.io/updates/cursor)

[27] emergent.fm. (2026). *xAI: Models, Pricing & Releases*. [https://emergent.fm/directory/xai](https://emergent.fm/directory/xai)

[28] af.net. (2026). *AI Realtime News — Grok Releases Build 2.0.30 with Live Nested Subagent Views*. [https://af.net/realtime/](https://af.net/realtime/)

[29] chaincatcher.com. (2026). *Grok experienced a major malfunction, with some functions down for 5 hours and 13 minutes*. [https://www.chaincatcher.com/en/article/2316101](https://www.chaincatcher.com/en/article/2316101)

[30] perplexity.ai. (2026). *Engineering Teammates take on everyday work*. [https://www.perplexity.ai/hub/blog/engineering-teammates-take-on-everyday-work](https://www.perplexity.ai/hub/blog/engineering-teammates-take-on-everyday-work)

[31] futurumgroup.com. (2026). *Perplexity's 12 Engineering Teammates Target the Full SDLC*. [https://futurumgroup.com/insights/perplexitys-12-engineering-teammates-target-the-full-sdlc/](https://futurumgroup.com/insights/perplexitys-12-engineering-teammates-target-the-full-sdlc/)

[32] theagentlog.com. (2026). *Perplexity turns its agent into a coding tool for engineers*. [https://theagentlog.com/updates/2026-12-17-perplexity-engineering/](https://theagentlog.com/updates/2026-12-17-perplexity-engineering/)

[33] alphasignal.ai. (2026). *Perplexity Engineering Teammates: 12 AI Agents Watch Your CI*. [https://alphasignal.ai/news/perplexity-drops-12-persistent-ai-teammates-to-automate-engineering-teams](https://alphasignal.ai/news/perplexity-drops-12-persistent-ai-teammates-to-automate-engineering-teams)

[34] techjournal.org. (2026). *Perplexity December 2026 Updates: What's New and Who Gets It*. [https://techjournal.org/perplexity-december-2026-updates](https://techjournal.org/perplexity-december-2026-updates)

[35] docs.perplexity.ai. (2026). *Changelog*. [https://docs.perplexity.ai/docs/resources/changelog](https://docs.perplexity.ai/docs/resources/changelog)