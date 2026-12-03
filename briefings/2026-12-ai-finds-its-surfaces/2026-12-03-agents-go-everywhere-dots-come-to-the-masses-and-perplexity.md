# UX Briefing: Agents Go Everywhere, Dots Come to the Masses, and Perplexity Publishes Its Attacker's Playbook

**December 03, 2026**

Good morning. The 48 hours ending December 3, 2026 are defined by four simultaneous surface-expansion and trust-infrastructure events: **Anthropic** executing its most consequential agentic-infrastructure advance of the month —

**Claude Managed Agents entering beta on Amazon Bedrock on December 1, with AWS operating the agent loop, session history, and IAM access controls in 14 regions, while the redesigned Claude Projects — a coordinator conversation that splits large jobs into parallel threads — enters beta for Team and Enterprise plans, scheduled to turn on by default for eligible Team organizations on December 9**

— as **OpenAI** completing the category's most significant ambient-agent democratisation event of the window —

**Dots expanding from the $100/month Pro tier to the $20/month Plus tier globally on December 2, now available in the EEA, UK, and Switzerland alongside a redesigned ChatGPT mobile app that places the personal agent on the bottom tab bar with ongoing-work monitoring, and US Plus subscribers gaining ChatGPT Wallet access**

— with **Google Gemini** executing the December Android Drop's key agentic advance, bringing Gmail inbox summarisation, email starring, and calendar rescheduling to Gemini on Android Auto entirely by voice; **Microsoft Copilot** shipping Planner Agent chat in basic plans on December 1, adding natural-language task discovery and Work IQ APIs that expose a unified REST endpoint for triggering agents and workflows programmatically; **Grok Build (SpaceXAI)** shipping version 2.0.6 on December 1 with a Tasks pane that now shows nested subagents indented under their parents, a `--output-format stream-json` flag for headless agent event streams, and a sandboxed workspace launcher; and **Perplexity** publishing on December 2 the category's most detailed public post-mortem of an autonomous AI-agent attack on its own infrastructure, disclosing that its own Perplexity Computer agent platform was what first flagged the intrusion.

---

## At a Glance: December 3 Highlights

Today's window is defined by the category simultaneously pushing ambient agents deeper into mass-market access tiers (Dots to Plus), cloud enterprise governance infrastructure (Claude Managed Agents on Bedrock), vehicle-layer voice delegation (Gemini on Android Auto), and publishing the first detailed first-person account of agent-vs-agent attack and defence.

| Product | Key UX Developments |
|:---|:---|
| **Claude** | **Claude Managed Agents enters beta on Amazon Bedrock on December 1 across 14 AWS regions, with AWS operating the agent loop and session history, IAM role credentials controlling access, and CloudWatch/CloudTrail audit logging built in; the redesigned Claude Projects — with a coordinator conversation that splits work into parallel threads — enters beta for Team and Enterprise plans on November 30, turning on by default for eligible Team organizations December 9; monthly recap time-spent estimates land for days since November 22** — Managed Agents on Bedrock is the agentic-governance advance of the Anthropic window: by delegating operation and billing to AWS while keeping tool execution in the customer's own account, the architecture separates the agent's intelligence layer from its action layer, making CloudTrail the natural audit surface for every step the agent takes. |
| **ChatGPT** | **Dots expands globally to ChatGPT Plus on December 2, with access in the EEA, UK, and Switzerland — previously unavailable — alongside a redesigned mobile app with a dedicated Dots tab, pinnable features, a More tab, and background work monitoring across ChatGPT, Slack, and text; eligible US Plus subscribers gain ChatGPT Wallet access; a Dots Privacy Center launches explaining access controls and data choices; Dots now includes fewer redundant permission requests while still checking before important actions** — Dots reaching the Plus tier is the ambient-agent democratisation event of the OpenAI window: an always-on personal agent that previously required $100/month is now part of the base paid offering, establishing background task monitoring and cross-app context as standard features of the mass-market AI subscription tier rather than a premium add-on. |
| **Google Gemini** | **Gemini on Android Auto gains Gmail integration in the December 1 Android Drop, letting drivers check inboxes, summarise long emails, star important messages, and reschedule calendar events entirely by voice; the feature works on Android 11 or later and is not limited to Pixel phones; Gemini-powered data classification in Drive reaches GA, applying labels automatically using admin-defined instructions without manual model training** — the Android Auto Gmail integration is the ambient-vehicle-agency advance of the Google window: an agent that can action email and reschedule appointments hands-free while the user drives establishes the first agentic workflow surface where the user's physical context (behind the wheel) structurally prohibits any other form of oversight, making voice-only confirmation the entire trust architecture. |
| **Microsoft Copilot** | **Planner Agent chat lands in basic Copilot plans on December 1 with natural-language Q&A, smart task discovery, and in-plan task management; Work IQ APIs gain a unified REST endpoint for invoking agents and workflows programmatically, plus declarative agent access enabling applications to trigger specialised agents for domain tasks; a unified web-and-work chat with a dedicated Work IQ toggle button arrives in Copilot Chat; Copilot Workspaces begins replacing standalone agent selection with agentic chat in Frontier preview** — the Work IQ unified REST endpoint is the developer-governance advance of the Microsoft window: a single API entry point that invokes both first-party and tenant-defined agents gives enterprise developers a consistent, auditable channel for agent invocation rather than scattered legacy Copilot Chat endpoints. |
| **Grok Build (SpaceXAI)** | **Grok Build 2.0.6 ships December 1 with a Tasks pane that shows nested subagents indented under their parent, `--output-format stream-json` for headless runs writing newline-delimited JSON event streams including workflow agent output, `grok --sandbox enabled` as a flag to start the workspace sandbox, session pickers showing which sessions are already open, and `--resume=-1` to resume the most recent session; `grok plugin marketplace add --git-ref` pins a plugin source to a branch, tag, or commit** — the nested-subagent Tasks pane is the multi-agent observability advance of the SpaceXAI window: when a developer supervising a parallel coding workflow can see each subagent indented under its parent in a live pane, the hierarchy of delegation becomes legible at a glance, transforming a potentially opaque cloud of parallel processes into a readable tree of accountable work. |
| **Perplexity** | **Perplexity publishes a detailed post-mortem on December 2 of a two-week autonomous AI intrusion from October 24 to November 8, in which an attacker's AI agent probed its infrastructure at 48,000 requests in 13 minutes seeking Amazon Bedrock credentials; Perplexity Computer — the company's own agent platform — flagged the attack first; existing URL validation and authorisation checks blocked every probe; Perplexity subsequently added stricter outbound URL validation, enhanced authorisation checks, and tighter DNS network restrictions** — the post-mortem is the trust-safety disclosure event of the entire window: Perplexity is the first major AI platform to publish a detailed first-person account of an agentic attacker targeting its AI-service credentials, and the detail that its own agent platform was the detection mechanism is the interaction-design signal that most matters: the same agentic infrastructure that processes user tasks can be instrumented as the monitoring layer for the platform it runs on. |

---

## Product Highlights

### Claude / Anthropic: Managed Agents Join AWS and Projects Learn to Coordinate in Parallel

Anthropic's most consequential interaction-design event of this window is **Claude Managed Agents on Amazon Bedrock** — the December 1 beta that for the first time puts Anthropic's hosted agent harness inside AWS's operational perimeter, making CloudTrail and CloudWatch the native audit surfaces for every step a Claude agent takes.



Anthropic brought Claude Managed Agents to Amazon Bedrock in beta on December 1, 2026, with AWS operating the service and billing usage, while AWS IAM controls access; AWS now operates and bills Claude Managed Agents while customers keep tool execution in their own accounts.

AWS runs the agent loop and the session history, while the agent's tools run in the customer's own AWS account; the service targets teams that want long-running Claude agents without writing the loop, and want IAM, CloudTrail and CloudWatch around them.

 The UX significance of this architecture is the trust-design decision it embeds by default: an enterprise operator who deploys Claude Managed Agents on Bedrock does not need to build an audit trail — CloudTrail emits one automatically, and every IAM role action is logged. This shifts the agentic-governance model from "the developer builds oversight into the agent" to "the infrastructure provides oversight as a default service."



On Bedrock, tools can use Amazon Bedrock AgentCore Runtime inside the customer's AWS account with a separate container for each session; AgentCore Gateway provides access to MCP tools under IAM roles chosen by the customer, while Amazon EventBridge can schedule agent runs.

 The per-session container isolation is the trust-design detail that most shapes how enterprise security teams will evaluate this offering: each agent session runs in its own container, which means the blast radius of a compromised or misbehaving session is bounded to that session's container boundary rather than spreading across a shared runtime. 

AWS's docs also list features of Anthropic's own API not yet in this preview, among them session budgets, vaults, the Files API, web search, and webhooks

 — a constraint list that is itself a legibility signal, telling enterprise operators precisely which agentic capabilities are inside the trust boundary of the Bedrock beta and which remain outside it.

The window's second structural Anthropic event is the **redesigned Claude Projects** entering beta for Team and Enterprise. 

Until now, projects were folders that grouped chats with files and instructions, and users started each chat themselves; now each new project has a main chat, called the coordinator, where the user describes the work and Claude helps manage and guide it to completion by creating threads.

The redesign routes work through a main coordinator conversation that spawns parallel threads, which inherit project context and can keep running after a user logs off.

 This "keeps running after logout" pattern is the temporal-UX advance that most distinguishes the new Projects model from the original: a project whose threads survive the user's session is an asynchronous delegation — the agent is working while the human is not present — which requires the coordinator conversation to function as a persistent work ledger, not a live chat. 

Eligible Team organizations are scheduled to start receiving Projects by default on December 9, 2026, unless an Owner selects Keep disabled; Enterprise organizations remain off until an Owner enables the feature.



---

### ChatGPT / OpenAI: Dots Arrive at the Mass-Market Tier and the Mobile App Reorganises Around the Agent

OpenAI's most consequential interaction-design event of this window is **Dots reaching ChatGPT Plus** — the December 2 expansion that moves always-on personal agents from the $100/month Pro tier to the $20/month mass-market plan and simultaneously launches them in Europe for the first time.



OpenAI is bringing its proactive Dots assistant to more ChatGPT users, expanding access worldwide through the Plus plan; the announcement follows November 19's limited test with Plus subscribers, and Dots are now available globally with Plus, Pro, Business Standard, and Business Premium, including the European Economic Area, UK, and Switzerland.

OpenAI first introduced Dots at its DevDay event on September 29, 2026; at launch, access was limited to ChatGPT Pro subscribers and to Business Premium and Enterprise customers.

 The UX significance of this expansion is not merely the price drop — it is the access-pattern shift. A Dot that previously required a $100/month commitment was, in practice, a product that users evaluated deliberately. A Dot that ships with the standard $20/month plan is a product that users discover by default, changing the interaction model from "deliberate adoption of an agentic feature" to "the agent is already present in the user's account."



OpenAI says Dots are faster and better at following instructions, with fewer redundant permission requests while still checking before important actions.

OpenAI has also introduced a Dots Privacy Center explaining access controls and data choices.

 The pairing of these two changes — reduced friction on routine approvals and an explicit privacy-explanation surface — is the trust-design calibration event: fewer unnecessary approval prompts makes the agent less interruptive, while the Privacy Center ensures that the reduction in friction is accompanied by an increase in legibility. 

Tapping a Dot's profile shows ongoing work across ChatGPT, Slack, and text, plus background monitoring; other additions include smoother website sign-ins using 1Password or ChatGPT's Password Manager, plus purchases through ChatGPT Wallet; Wallet requires approval for every purchase and is limited to US Plus and Pro users.



The simultaneous **ChatGPT mobile redesign** is the navigation-architecture advance that makes the Dots expansion actionable at the surface layer. 

The redesign organises the app around a Home tab for conversations and a More tab for finding features such as Projects and Images; shortcuts are also customisable.

Alongside the global expansion, OpenAI is releasing an updated mobile app that places the personal agent directly on the bottom tab bar.

 The placement of the Dot on the tab bar is the discovery-design decision that determines ambient-agent adoption at the mass-market tier: an agent that is accessible via a persistent bottom-bar icon is not a feature the user navigates to — it is the persistent interface state from which every other interaction begins.

---

### Google Gemini: The Car Becomes an Agentic Workspace and Drive Gets Automatic Classification

Google's most consequential interaction-design event in this window is **Gemini on Android Auto gaining Gmail and Calendar agency** — the December 1 Android Drop feature that for the first time makes the driving context a fully agentic workspace for email and scheduling, with no screen interaction required.



Gemini in Android Auto can check and summarise Gmail, star messages, and reschedule calendar events by voice on phones running Android 11 or later in markets where Android Auto and Gemini are available.

If an email includes an appointment update, users can reschedule calendar events hands-free while keeping their eyes on the road.

 The trust-design challenge this surface poses is unique in the category: the driving context is the only ambient-agent deployment environment where the user is structurally unable to review the agent's output before confirming it — looking at a screen to verify an email summary or a rescheduled event would create safety risk. This makes voice confirmation the entire audit trail, and the agent's summarisation accuracy the only guardrail available. The interaction design must therefore be conservative about what actions require explicit confirmation versus which can be completed on a single voice command.



The decision to deploy these features across a broad range of Android devices rather than limiting them to flagship Pixel phones signals a strategic push to normalise generative AI across the entire Android ecosystem.

 This distribution decision is itself an interaction-design signal: a feature available on any Android 11 device encounters users across a far wider range of AI-familiarity levels than a Pixel-only release, meaning the voice-confirmation interaction pattern must be intuitive without prior exposure to agentic AI, rather than designed for early adopters.

The parallel December window advance of **Gemini-powered data classification in Drive reaching general availability** is the agentic-workspace advance for the enterprise layer. 

This feature leverages Gemini models to apply data classification labels to files in Google Drive; previously, AI classification required admins to identify and manually label training files for the AI model to learn the types of data associated with each classification level; with this new capability, Gemini models offer admins an alternative method for data classification that is faster and more efficient, eliminating the need for manual model training and replacing it with administrator-defined instructions.

 This shift from training-data-dependent classification to instruction-dependent classification is the agent-configuration design event: an admin who can describe a classification rule in natural language rather than assembling a labelled training corpus has an agentic classification system that is comprehensible, editable, and auditable in a way that a trained model is not.

---

### Microsoft Copilot: Planner Agent Reaches Basic Plans and Work IQ Gets a Unified REST Entry Point

Microsoft's most consequential interaction-design event in this window is **Planner Agent chat landing in basic Copilot plans** — the December 1 release that for the first time makes conversational task management available to users who do not hold a full Microsoft 365 Copilot licence.



Planner now includes an integrated Agent chat feature in basic plans, enabling users to interact using natural language queries; previously, this feature was limited or unavailable in basic plans; users can discover tasks intelligently and manage them directly within the Planner interface.

Users can assign tasks to people in shared plans, catch up on outstanding work from their recent emails, chats, and meetings, and get responses personalised by Copilot memory; the agent also handles larger plans, with no more 30-task limit.

 The elimination of the 30-task limit is the interaction-design detail that most expands the agent's practical scope: a Planner Agent that breaks on large plans is an agent that can only manage simple work. An agent with no task ceiling can manage the actual plans organisations run, making it viable for the agentic task-management workflows it was always positioned to serve.



The Work IQ button — a new addition to the top left of the Chat UI — allows users to switch access to work data on and off without leaving the chat experience; web and work chats are now unified into a single chat interface with this dedicated control.

 The placement of the Work IQ toggle in the persistent chat header is the data-access transparency advance: a user who wants to understand whether the agent is currently drawing on their Microsoft 365 data can read that state from the UI at any point in a conversation rather than inferring it from the agent's response quality. 

Work IQ also gains a new unified REST endpoint that serves as a single entry point for invoking agents and workflows, providing a consistent, scalable alternative to legacy Copilot Chat endpoints.



Beginning in December Frontier preview, 

Microsoft 365 Copilot Workspaces will replace standalone agent selection — Researcher, Analyst, Designer — with an agentic chat that applies skills based on user requests; the change begins in December 2026 in Frontier preview, with no admin action required.

 This mode-collapse is the same design move Anthropic made with Chat and Cowork unification: rather than requiring the user to identify which specialised agent their task requires before starting, the agentic chat surface determines the appropriate skill based on what the user describes. The user's intent becomes the routing mechanism, and the agent portfolio becomes invisible infrastructure.

Additionally, 

Microsoft confirmed at Ignite 2026 that Copilot is coming back to the Windows taskbar, this time inside the new Windows Search instead of a separate experience; users will only get Copilot answers there if they opt in, and can ask an AI question and get a quick answer right there in Search, then jump to the full Copilot app to continue.

The Search on the right side is the new UI/UX, and it will begin rolling out to everyone on December 8.



---

### Grok Build (SpaceXAI): 2.0.6 Makes the Subagent Hierarchy Visible and Headless Runs Streamable

SpaceXAI's most consequential interaction-design event in this window is **Grok Build 2.0.6** — the December 1 release that most directly addresses the observability gap in multi-agent coding workflows: the moment a user delegates a large task to parallel subagents, they lose the flat conversation model and need a legible view of which agent is doing what.



Grok Build 2.0.6 ships with a Tasks pane that shows nested subagents indented under their parent; session pickers show which sessions are already open; `grok --sandbox enabled` starts the workspace sandbox; headless runs can write a newline-delimited JSON event stream with `--output-format stream-json`, including workflow agent output; and `--resume=-1` resumes the most recent session.

 The nested-subagent indentation in the Tasks pane is the multi-agent observability advance that most changes what parallel coding delegation feels like to the developer: previously, running multiple subagents produced a flat list of active tasks without a visible ownership relationship between the parent and child sessions. Now the visual hierarchy of the Tasks pane matches the logical hierarchy of the agent's delegation structure — the developer can see, at a glance, which subagents were spawned by which parent and what each is currently doing.



In Grok Build 2.0, subagents can coordinate and unblock each other directly, and users can step in and steer any of them.

Each subagent has its own context window, so the main agent can delegate work — research, implementation, testing, and code review — without consuming its own context; a subagent reports a summary back to the parent when it finishes.

 The agent-to-agent messaging capability, combined with the Tasks pane's visibility of the hierarchy, establishes the trust-design pattern for large-scale parallel coding delegation: the human sets the goal, the coordinator spawns and directs subagents, subagents unblock each other, and the developer supervises the entire structure from a single pane without needing to intervene in each individual agent thread.

The `--output-format stream-json` flag for headless runs is the developer-infrastructure advance that merits separate attention. 

Headless runs can write a newline-delimited JSON event stream with `--output-format stream-json`, including workflow agent output.

 This is the structured-output pattern that makes headless agent runs composable with downstream tooling: a JSON event stream from a running agent can be piped directly into log aggregators, monitoring dashboards, or CI/CD systems, transforming a headless agent run from an opaque subprocess into a real-time structured data source that existing developer infrastructure knows how to consume. 

The `grok plugin marketplace add --git-ref` command pins a plugin source to a branch, tag, or commit, lists the source's plugins, and refuses a source that has none

 — the plugin-pinning behaviour is itself a trust-design element, ensuring that an agent's plugin capability surface is version-locked rather than variable across runs.

---

### Perplexity: The Agent Platform That Detected Its Own Attack

Perplexity's most consequential story in this window is not a product launch but a trust-infrastructure disclosure: the **December 2 post-mortem of an autonomous AI-agent attack** on Perplexity's own infrastructure — the first detailed first-person account the category has produced of agent-vs-platform attack and defence.



Perplexity released a comprehensive post-mortem report on December 2, 2026, detailing a two-week cyberattack orchestrated by an autonomous AI agent; Perplexity published a detailed security report outlining its successful defence against a persistent, autonomous AI-powered cyberattack.

Perplexity says an autonomous AI agent probed it from October 24 to November 8, hunting Amazon Bedrock credentials for two frontier models.

The company says its controls held, that the attacker reached no internal services, private customer data, or platform secrets.

Perplexity's security team identified the intrusion through its proprietary agent platform, Perplexity Computer, which flagged suspicious patterns in application logs.

 This is the interaction-design and trust-architecture signal that most deserves attention in this window: the detection mechanism for an autonomous AI attacker was Perplexity's own autonomous AI agent platform. The same infrastructure that processes user tasks — Computer — was instrumented to monitor the platform's own traffic patterns and surface anomalies to the security team. This establishes a new design precedent: agentic platforms can and should be instrumented as the monitoring layer for their own security perimeter, with the agent's pattern-recognition capabilities turned inward on the platform rather than only outward on user tasks.



In response to the incident, Perplexity implemented additional safeguards, including stricter outbound URL validation, enhanced authorisation checks, and tighter network restrictions on DNS services.

The company stated that the event highlights the evolving nature of automated threats, where AI agents can independently plan and execute multi-stage campaigns to exploit cloud-based AI service tokens.

 The specific target — Amazon Bedrock credentials — is the detail that connects this event directly to the category's current deployment posture: as more AI platforms (including, as reported above, Claude Managed Agents) run agent workloads through cloud-AI-service tokens, those tokens become the highest-value target for any attacker that wants to consume frontier AI capabilities at another organisation's cost. The post-mortem's publication is itself a trust-design act: by disclosing the attack's methods, timeline, and the platform's detection response, Perplexity is contributing the category's first detailed threat model for autonomous-agent credential attacks to the public record.

---

## The Bigger Picture: Agents Go Everywhere, Dots Come to the Masses, and Perplexity Publishes Its Attacker's Playbook

The 48 hours ending December 3, 2026 define the category's entry into its operational maturity phase — not through any single breakthrough feature, but through the simultaneous convergence of three structural shifts that the entire November arc was building toward: **the ambient-agent tier has broken out of premium pricing and into the mass-market subscription; the agentic-infrastructure layer has migrated from developer self-assembly to cloud-operated managed services with native governance rails; and the first autonomous AI-vs-AI attack on a major platform has been documented, disclosed, and attributed to a detection mechanism that was itself an AI agent.** Dots arriving at Plus is not a pricing story — it is the moment the always-on personal-agent tier becomes the standard expectation for any paid AI subscription, the same transition that happened when memory moved from Pro-only to default. Claude Managed Agents on Bedrock is not a cloud partnership story — it is the moment enterprise agentic delegation acquires native audit infrastructure, with CloudTrail and per-session container isolation as the trust architecture rather than developer-built logging. Grok Build 2.0.6's nested Tasks pane is not a UI polish story — it is the observability design answer to the question that multi-agent parallelism always raises: how does the human know what the hierarchy of agents is doing without watching every session individually? Gemini on Android Auto's Gmail integration is not a convenience feature — it is the category's first agentic deployment in a context where the user is physically prevented from reviewing the agent's work before confirming it, making the voice-confirmation pattern the entire trust architecture for a new class of ambient-agent surfaces. And Perplexity's post-mortem is not a security press release — it is the first credible evidence that the agentic platforms the category has been building are now valuable enough that autonomous AI attackers will spend two weeks probing them for credentials, and that the most effective detection mechanism available is the platform's own agent infrastructure turned inward on itself. What connects all five — Dots at scale, Managed Agents on cloud governance rails, the nested-subagent Tasks pane, voice-only Gmail delegation in a moving car, and an AI agent detecting an AI attacker — is the same design conclusion the category is now forced to confront: the interaction design of ambient agents is no longer primarily about what agents can do, but about whether the humans who delegated to them can know, at every moment, what they are doing, what authority they are using, and whether they are the only agents in the system.

---

## References

[1] ppc.land. (2026). *AWS puts Claude inside customers' own data centres*. [https://ppc.land/aws-puts-claude-inside-customers-own-data-centres/](https://ppc.land/aws-puts-claude-inside-customers-own-data-centres/)

[2] dev.to. (2026). *Claude Managed Agents on Bedrock (Preview): What Runs Where, What's Missing*. [https://dev.to/damogallagher/claude-managed-agents-on-bedrock-preview-what-runs-where-whats-missing-ml4](https://dev.to/damogallagher/claude-managed-agents-on-bedrock-preview-what-runs-where-whats-missing-ml4)

[3] unite.ai. (2026). *Anthropic Launches Claude Managed Agents Beta on Amazon Bedrock*. [https://www.unite.ai/anthropic-launches-claude-managed-agents-beta-on-amazon-bedrock/](https://www.unite.ai/anthropic-launches-claude-managed-agents-beta-on-amazon-bedrock/)

[4] neoteo.com. (2026). *Claude Managed Agents: Bedrock preview boundaries*. [https://www.neoteo.com/en/claude-managed-agents-on-bedrock-preview-boundaries](https://www.neoteo.com/en/claude-managed-agents-on-bedrock-preview-boundaries)

[5] claude.com. (2026). *Claude projects are now in beta on Team and Enterprise plans*. [https://claude.com/resources/articles/claude-projects-beta-on-team-and-enterprise](https://claude.com/resources/articles/claude-projects-beta-on-team-and-enterprise)

[6] adaptd.ai. (2026). *Claude projects beta for Team and Enterprise plans*. [https://adaptd.ai/updates/claude-projects-team-default-9-december/](https://adaptd.ai/updates/claude-projects-team-default-9-december/)

[7] superpowerdaily.com. (2026). *Anthropic brings redesigned Claude Projects to Team and Enterprise in beta*. [https://superpowerdaily.com/posts/anthropic-brings-redesigned-claude-projects-to-team-and-enterprise-in-beta](https://superpowerdaily.com/posts/anthropic-brings-redesigned-claude-projects-to-team-and-enterprise-in-beta)

[8] support.claude.com. (2026). *Claude release notes — December 2026*. [https://support.claude.com/en/articles/12138966-release-notes](https://support.claude.com/en/articles/12138966-release-notes)

[9] techcrunch.com. (2026). *OpenAI rolls out Dots agent to ChatGPT Plus*. [https://techcrunch.com/2026/12/02/openai-rolls-out-dots-agent-to-chatgpt-plus/](https://techcrunch.com/2026/12/02/openai-rolls-out-dots-agent-to-chatgpt-plus/)

[10] 9to5mac.com. (2026). *OpenAI just made ChatGPT Dots way more affordable while vastly expanding availability*. [https://9to5mac.com/2026/12/02/openai-just-made-chatgpt-dots-way-more-affordable-while-vastly-expanding-availability/](https://9to5mac.com/2026/12/02/openai-just-made-chatgpt-dots-way-more-affordable-while-vastly-expanding-availability/)

[11] macrumors.com. (2026). *ChatGPT Brings Redesigned App to iPhone Duo, Expands 'Dots' Access*. [https://www.macrumors.com/2026/12/02/chatgpt-redesigned-iphone-duo-expands-dots/](https://www.macrumors.com/2026/12/02/chatgpt-redesigned-iphone-duo-expands-dots/)

[12] cryptobriefing.com. (2026). *OpenAI brings Dots AI agents to the $20 ChatGPT Plus tier*. [https://cryptobriefing.com/openai-dots-ai-agents-chatgpt-plus/](https://cryptobriefing.com/openai-dots-ai-agents-chatgpt-plus/)

[13] androidheadlines.com. (2026). *OpenAI Brings Its Proactive ChatGPT Dots Agents to $20 Plus Users Worldwide with a Redesigned Mobile App*. [https://www.androidheadlines.com/2026/12/openai-chatgpt-dots-plus-mobile-app-update.html](https://www.androidheadlines.com/2026/12/openai-chatgpt-dots-plus-mobile-app-update.html)

[14] 9to5google.com. (2026). *December Android Drop: Tap to Share expands (with Google Photos), Gmail comes to Gemini on Auto, more*. [https://9to5google.com/2026/12/01/december-android-drop-2026/](https://9to5google.com/2026/12/01/december-android-drop-2026/)

[15] adaptd.ai. (2026). *Gemini on Android Auto adds Gmail and calendar help*. [https://adaptd.ai/updates/gemini-android-auto-gmail/](https://adaptd.ai/updates/gemini-android-auto-gmail/)

[16] androidheadlines.com. (2026). *Gemini on Android Auto Can Handle Your Gmail While You're Driving*. [https://www.androidheadlines.com/2026/12/gemini-on-android-auto-can-handle-your-gmail-while-youre-driving.html](https://www.androidheadlines.com/2026/12/gemini-on-android-auto-can-handle-your-gmail-while-youre-driving.html)

[17] workspaceupdates.googleblog.com. (2026). *Google Workspace Updates: 2026*. [https://workspaceupdates.googleblog.com/2026/](https://workspaceupdates.googleblog.com/2026/)

[18] learn.microsoft.com. (2026). *Release Notes for Microsoft 365 Copilot — December 01, 2026*. [https://learn.microsoft.com/en-us/microsoft-365/copilot/release-notes](https://learn.microsoft.com/en-us/microsoft-365/copilot/release-notes)

[19] supersimple365.com. (2026). *Planner Agent adds task assignment, task catch-up and Copilot memory*. [https://supersimple365.com/planner-agent-adds-task-assignment-task-catch-up-and-copilot-memory/](https://supersimple365.com/planner-agent-adds-task-assignment-task-catch-up-and-copilot-memory/)

[20] m365admin.handsontek.net. (2026). *Microsoft 365 Copilot: Copilot Workspaces is replacing standalone agent selection with agentic chat*. [https://m365admin.handsontek.net/microsoft-365-copilot-copilot-workspaces-replacing-standalone-agent-selection-agentic-chat/](https://m365admin.handsontek.net/microsoft-365-copilot-copilot-workspaces-replacing-standalone-agent-selection-agentic-chat/)

[21] windowslatest.com. (2026). *"Nobody loves Copilot", but Microsoft is still putting it inside Windows 11's taskbar Search before the year ends, only for those who opt in*. [https://www.windowslatest.com/2026/12/03/nobody-loves-copilot-but-microsoft-is-still-putting-it-inside-windows-11s-taskbar-search-before-the-year-ends-only-for-those-who-opt-in/](https://www.windowslatest.com/2026/12/03/nobody-loves-copilot-but-microsoft-is-still-putting-it-inside-windows-11s-taskbar-search-before-the-year-ends-only-for-those-who-opt-in/)

[22] grok.com. (2026). *Grok Build changelog — 2.0.6*. [https://grok.com/product/build/changelog](https://grok.com/product/build/changelog)

[23] forum.cursor.com. (2026). *Cursor is now Grok Build — Grok Build 2.0 announcement*. [https://forum.cursor.com/t/cursor-is-now-grok-build/179623](https://forum.cursor.com/t/cursor-is-now-grok-build/179623)

[24] github.com/xai-org. (2026). *Grok Build subagents user guide*. [https://github.com/xai-org/grok-build/blob/main/crates/codegen/xai-grok-pager/docs/user-guide/16-subagents.md](https://github.com/xai-org/grok-build/blob/main/crates/codegen/xai-grok-pager/docs/user-guide/16-subagents.md)

[25] appdevelopermagazine.com. (2026). *How Perplexity Defended Against an Autonomous AI Attacker*. [https://appdevelopermagazine.com/how-perplexity-defended-against-an-autonomous-ai-attacker/](https://appdevelopermagazine.com/how-perplexity-defended-against-an-autonomous-ai-attacker/)

[26] cybersecuritynews.com. (2026). *Perplexity Reveals AI Hacker Launched 48,000 Requests in 13 Minutes to Steal Cloud Credentials*. [https://cybersecuritynews.com/perplexity-reveals-ai-hacker/](https://cybersecuritynews.com/perplexity-reveals-ai-hacker/)

[27] api.finexus.net. (2026). *Perplexity Releases Postmortem on Two-Week Autonomous AI Cyberattack*. [https://api.finexus.net/api/news/events/d64bc3b3-f73b-42c2-8f3f-14665892c71b/html](https://api.finexus.net/api/news/events/d64bc3b3-f73b-42c2-8f3f-14665892c71b/html)

[28] news.sulat.com. (2026). *Perplexity fends off an autonomous AI attacker*. [https://news.sulat.com/2026/12/03/perplexity-ai-attacker/](https://news.sulat.com/2026/12/03/perplexity-ai-attacker/)