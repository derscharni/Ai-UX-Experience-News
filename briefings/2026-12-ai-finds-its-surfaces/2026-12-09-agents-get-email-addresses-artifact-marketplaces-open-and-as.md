# UX Briefing: Agents Get Email Addresses, Artifact Marketplaces Open, and Async Tools Break the Blocking Loop

**December 09, 2026**

Good morning. The 48 hours ending December 9, 2026 are defined by five simultaneous agentic-identity, artifact-distribution, and temporal-UX events: **Anthropic** executing its most consequential workspace-sharing and developer-infrastructure advance of the month —



**releasing a new Claude Explore page today that lets users discover artifacts made by their colleagues and use them in their own workflows, alongside a curated page of public artifacts**



— and simultaneously shipping **async tools on the Messages API and in Claude Managed Agents beta**, so



**Claude can now keep working instead of waiting for tools to finish, with async tools intended for work that takes minutes, like test suites, data ingestion jobs, and complex searches**



; as **OpenAI** completing the category's most consequential agentic-identity advance of the window —



**ChatGPT Dots can now have their own email addresses, with users able to email them tasks, forward messages, and add Dots to email threads; Dots are OpenAI's answer to Meta's Muse and can proactively complete tasks on their own cloud computer**



— alongside a **visual plugin editor in ChatGPT** that lets editors update instructions, reference files, and skills directly without opening a new conversation; **Google** globally launching the **Gemini Enterprise Agent with multi-model support and natural-language "minis" coworker agents**, while Gemini Enterprise makes the **Gusto data store GA**; **Microsoft Copilot** entering December with its **Projects and Workspaces restructure** — Notebooks becoming team-ready Workspaces and a new personal Projects layer arriving in the redesigned Copilot Home; **Grok Bot (SpaceXAI)** shipping version **1.9.0 on December 8** with an in-chat shopping cart, bot-to-bot team messaging with a 20-message safety stop, and Tailscale network support in personal bot computers; and **Perplexity** announcing both **multiplayer for Teammates** — several AI agents and human colleagues sharing one chat and Project — and **Security Teammates**, six enterprise-grade agent roles for alert triage and threat containment that require human approval for every consequential action.

---

## At a Glance: December 9 Highlights

Today's window is defined by the category simultaneously giving agents persistent addressable identities (Dot email addresses, Explore usernames), enabling agents to run long tools without blocking the user's conversation (Claude async tools), opening artifact marketplaces inside enterprise workspaces (Claude Explore), and landing multi-agent collaboration in a shared human-visible chat surface (Perplexity multiplayer Teammates).

| Product | Key UX Developments |
| :--- | :--- |
| **Claude** | 

**Anthropic launches Claude Explore, a new beta page at claude.ai/explore letting users discover artifacts made by colleagues and use them in workflows, with discoverability controlled by a "Show on Explore" option at publish time; available worldwide except the EU and UK**

, alongside 

**async tools launching on the Messages API, using a new `wait` tool that Claude calls when it has nothing else to do or say until a tool result arrives**

 — the two launches together represent the artifact-distribution and temporal-UX events of the Anthropic window: Explore turns individual Claude-made mini-apps into an organisational asset layer, while async tools turn multi-minute tool calls from blocking events into background processes the agent navigates around. |
| **ChatGPT** | 

**OpenAI announced that Dots AI agents can have their own email addresses; users can ask a Dot to set up an email address or add one through the Dot's profile; addresses are live for Pro, Business, and Enterprise users**

, and 

**ChatGPT now lets plugin editors update instructions, reference files, descriptions, names, and skills directly in a visual editor**

 — the email address feature is the agentic-identity advance of the OpenAI window: a Dot with a permanent @dotmail.com handle is reachable by third parties without ChatGPT open, transforming an agent from a tab you visit into an addressable participant in external workflows. |
| **Google Gemini** | 

**On December 9, Google globally launched its Gemini Enterprise Agent, enabling businesses to access Google's proprietary models alongside Anthropic's Claude Opus 5.5 and Sonnet 5.5, with the cloud-based system integrating into Google Workspace and third-party platforms like Microsoft 365 and Slack**

, and 

**Gemini Enterprise makes the Gusto data store generally available, enabling natural-language, read-only search across HR, payroll, contractor, compensation, department, and timesheet data from Gusto accounts**

 — the Enterprise Agent GA is the agentic-workspace-access event of the Google window: an agent that can automatically select between Gemini, Claude, and OpenAI models mid-task, run when devices are offline, and query live HR data through natural language represents a materially different interaction surface than a single-model chat assistant. |
| **Microsoft Copilot** | 

**The Copilot app has a new Home that puts Chat, Cowork, Projects and Workspaces in one left-hand menu**

, with 

**Projects as a dedicated space for keeping related chats, Cowork tasks, files and instructions together, and Notebooks being renamed Workspaces in the left navigation, with existing notebooks converting automatically**

 — the redesigned Home is the workspace-organisation advance of the Microsoft window: collapsing Chat, Cowork, Projects, and Workspaces into a single left-rail navigation eliminates the split between asking Copilot a question and managing the ongoing work Copilot is doing, making the Copilot app a persistent work hub rather than a conversation launcher. |
| **Grok Bot (SpaceXAI)** | 

**Grok Bot 1.9.0 ships December 8 with an in-chat shopping cart: a product offers Add to cart, and once the cart holds something, a Cart button with the item count shows in the chat's header; Cart lists items by store, Checkout asks the Bot to check out, and Clear cart, Remove and Cancel checkout are in its menus; a voice call now opens from the Bot's name pill in the chat header**

, alongside 

**Team Bots being able to reply to each other directly, with Bots stopping after 20 messages between them**

 — the in-chat cart is the agentic-commerce interaction advance of the SpaceXAI window: surfacing a persistent cart in the chat header transforms the agent's role from "tells you what to buy" to "holds what you're buying" across a session. |
| **Perplexity** | 

**Perplexity introduced multiplayer for Teammates: multiple Teammates can now work together in the same chat, sharing context, handing off tasks, and reviewing each other alongside coworkers invited to the Project**

, alongside 

**launching Perplexity for Security: six prebuilt Security Teammates connecting natively to existing enterprise security tools**

 — the multiplayer launch is the multi-agent coordination advance of the Perplexity window: a single shared chat in which several agents hand off tasks to each other and human colleagues comment on live drafts collapses the previously sequential agent-then-human review cycle into a simultaneous collaborative workspace. |

---

## Product Highlights

### Claude / Anthropic: Explore Opens the Artifact Layer and Async Tools Break the Blocking Loop

Anthropic's most consequential interaction-design event of this window is the **Claude Explore page** — the December 9 beta launch that for the first time gives Team and Enterprise organisations a browsable, admin-curated directory of Claude-made mini-apps, turning individual artifacts from one-off outputs into a shared organisational knowledge layer.



Anthropic released the new Claude Explore page today, letting users discover artifacts made by their colleagues and use them in their own workflows; Anthropic is also releasing a public page where all users can explore different kinds of work created with Claude by people at Anthropic and other creators; in Anthropic's implementation, companies have their own collections of mini-apps, rather than having users sift through thousands of similar ones in a larger, public marketplace.

People can use an existing shared artifact and give it their own spin; Anthropic says companies can ask their admins to feature certain artifacts on the page; the Explore page shows work that can already be accessed by other people in the company; users check "Show on Explore" while publishing an artifact to make it discoverable.



The UX implication of this design is the **opt-in discoverability** pattern: unlike a public marketplace that requires vetting at scale, Explore's visibility is a decision made by the creator at publish time and bounded by existing org-level permissions — an artifact only appears if its author chose it, and only to colleagues who could already access it. 

Enterprise accounts have Explore switched off by default, and the tool is not yet available to HIPAA-ready organisations.

Ultra users can claim a permanent username for public sharing, while Team and Enterprise profiles stay private.

 The two-track design — a private internal gallery for organisations and a public gallery of featured Anthropic examples — separates the discovery surfaces by trust boundary: a developer previewing Claude's capabilities visits the public gallery; a team member building on existing internal work visits the org-scoped Explore page, where every artifact has already passed through their organisation's sharing policy.

Anthropic's second major December 9 advance is the **async tools launch on the Messages API**, the platform-infrastructure event that changes how developers build long-running Claude agents more fundamentally than any single feature addition.



Traditionally, Claude would pause and wait for the results of a tool call before proceeding with the next task; with async tools, the application can notify Claude that a result will be delivered later, enabling the AI to move on to other tasks in the meantime.

In Claude Managed Agents beta, with async tools, the agent can keep working and respond to messages while its tool calls run.

Developers add the wait tool, answer a long-running tool call with `status: "running"`, and send the real result for the same call later; they can send a message to steer Claude while the call runs.



The temporal-UX significance of this shift is the removal of the **synchronous-tool-call bottleneck** — the interaction pattern that previously forced every Claude agent into a halt whenever it hit a slow operation. 

Agents no longer block on long-running tools such as test suites or ingestion jobs; Claude can keep working and accept steering messages while a call runs, then receive the real result later for the same call.

Async tools in Managed Agents are currently ineligible for Zero Data Retention and HIPAA workloads

 — the trust-design boundary that most carefully separates the new capability from the highest-compliance workloads, ensuring that the temporal freedom of async execution does not inadvertently weaken data-handling guarantees for regulated environments.

---

### ChatGPT / OpenAI: Dots Get Permanent Email Addresses and Plugin Editors Get a Visual Workspace

OpenAI's most consequential interaction-design event of this window is **Dotmail** — the December 8 launch of permanent @dotmail.com email addresses for ChatGPT Dots, the first time an AI agent in the ChatGPT platform has had a stable, human-addressable identity outside the ChatGPT interface itself.



On December 8 OpenAI started handing ChatGPT Dots their own dotmail.com addresses — one per dot, permanent, tied to the account that owns it; that single line of configuration moves an assistant from "a tab I open" to "an address a supplier can reply to," which is a different engineering problem: delivery, permissions, indirect prompt injection through forwarded mail, and an audit trail that has to hold up after the lid closes.

Dots will have an @dotmail.com address, and email works even if a user hasn't connected their inbox to ChatGPT; OpenAI suggests users can use the feature for flagging changes in an emailed contract, finding a meeting time, and turning forwarded receipts into an expense report.



The trust-design architecture of Dotmail is worth examining carefully. 

Only the account owner's email address can give a Dot tasks, but the Dot replies to everyone in To or Cc.

Personal Dots get name@dotmail.com; workspace Dots get name@acme.dotmail.com — 1–30 lowercase characters, hyphens and periods allowed, and the handle is permanent once claimed; turning email off reserves it, it doesn't release it.

Workspace admins will need to switch it on before employees can claim handles for their Dots.

 The asymmetric permission model — only the owner can task the Dot, but the Dot can reply to any thread participant — is the trust boundary that allows Dots to participate in shared email conversations without granting external senders the ability to redirect the agent's behaviour. The permanence of the handle, meanwhile, is the commitment design that most distinguishes Dotmail from a temporary API webhook: a business process that depends on a Dot's email address can treat that address as infrastructure.

The parallel **visual plugin editor** is the agentic-configuration advance that most directly expands who can configure a ChatGPT plugin without technical skills. 

ChatGPT now lets plugin editors update instructions, reference files, descriptions, names, and skills directly in a visual editor; for example, you can open a skill and update a single instruction or correct a detail in a reference file; you can now edit a plugin directly in ChatGPT without starting a conversation, if you have plugin edit permissions.

 This shifts plugin configuration from a developer task — editing JSON or making API calls — to a document-editing task that any editor with the right permissions can perform directly in the ChatGPT interface.

---

### Google Gemini: Enterprise Agent Goes Global and Gusto Unlocks HR Data via Natural Language

Google's most consequential interaction-design event of this window is the **Gemini Enterprise Agent global launch on December 9** — the release that for the first time makes Google's cloud-resident, multi-step enterprise agent available worldwide, with built-in support for switching between Google, Anthropic, and upcoming OpenAI models automatically.



On December 9, Google globally launched its Gemini Enterprise Agent, enabling businesses to access Google's proprietary models alongside Anthropic's Claude Opus 5.5 and Sonnet 5.5, with OpenAI models scheduled for preview next week; the cloud-based system integrates into Google Workspace and third-party platforms like Microsoft 365 and Slack, automatically selecting the optimal model for tasks.

The agent, first unveiled in October, is designed to handle multi-step tasks in the cloud, continuing work even when employee devices are offline; a key feature is its ability to handle multi-step tasks in the cloud even when users are offline.



The UX significance of the **automatic model-selection architecture** is the abstraction it places between the user and the model-picker problem: rather than requiring a business user to understand which model is best for a given task, the agent selects among its available model pool without user intervention. This is the same design move that cloud providers made when they introduced managed compute services — the resource allocation decision is lifted out of the user's hands and into the platform's orchestration layer. The offline-continuation capability is the temporal-UX advance that most fundamentally changes what enterprise agentic work means: a task that was assigned during working hours can complete, checkpoint, and surface results before the next morning without requiring a device to remain on.

The parallel **Gusto data store reaching GA on December 9** is the enterprise-data-access advance of the Google window. 

Gemini Enterprise makes the Gusto data store generally available, enabling natural-language, read-only search across HR, payroll, and related account data; you can connect Gusto to search and retrieve read-only HR, payroll, contractor, compensation, department, location, pay schedule, and timesheet data from your Gusto account using natural language.

 The read-only constraint is the trust-design decision that governs the interaction pattern: an agent that can query HR and payroll data to answer a user's natural-language question ("which contractors haven't been paid this cycle?") but cannot write to those records stays firmly in the advisory role rather than the execution role — the query capability without the mutation risk.

---

### Microsoft Copilot: Home Gets Restructured, Notebooks Become Workspaces

Microsoft's most consequential interaction-design event of this window is the **Copilot app Home redesign** — the December rollout that collapses the previously fragmented Copilot navigation into a single left-rail menu and introduces Projects as a new personal work-organisation layer alongside team-ready Workspaces.



The Copilot app has a new Home that puts Chat, Cowork, Projects and Workspaces in one left-hand menu, with Search, Library, Automations, Plugins and Agents above them.

The updates point toward Copilot working as more than a question-and-answer assistant; Projects bring related conversations, files, instructions and ongoing work into a structured space, while Workspaces give people and Copilot a shared place to coordinate tasks and deliverables.



The UX significance of this restructure is the collapse of the **single-query vs. ongoing-work** distinction that previously defined the Copilot interface: when Chat, Cowork, Projects, and Workspaces all share the same left-rail navigation, the same surface serves both a one-off question and a multi-week project without mode-switching. 

Projects is new, and Notebooks is being renamed Workspaces; a workspace is a shared place where a team can bring together context, members and working files, and work alongside Copilot on an ongoing piece of work.

 The automatic migration path is the trust-design detail that most carefully manages the transition: 

existing notebooks automatically become workspaces; users do not need to move anything; notebooks that were shared stay shared, and notebooks that were never shared stay private.

 This zero-action migration preserves the access-control state of every existing notebook without requiring users or admins to review and re-configure sharing settings — the platform absorbs the migration cost rather than distributing it to users.



Copilot can also provide conversational access to Planner tasks, including task discovery and in-plan management; Copilot Cowork can perform web tasks through Edge, with administrator controls for browser actions and site access.

 The administrator controls for browser actions are the trust-infrastructure advance that most directly addresses enterprise concerns about agentic Copilot operating on the web: an admin who can define which sites Cowork can access and what browser actions it can take is governing the agent's web-reach at the policy level rather than relying on the agent's own judgment about scope.

---

### Grok Bot (SpaceXAI): 1.9.0 Adds an In-Chat Cart and Lets Team Bots Talk Directly

SpaceXAI's most consequential interaction-design event of this window is **Grok Bot 1.9.0** — the December 8 release that introduces a persistent in-chat shopping cart, bot-to-bot direct messaging for Team Bots (with a 20-message safety stop), and improved voice-call interaction design.



Grok Bot 1.9.0 adds a shopping cart inside chat and makes it easier to compare flight fares; when Grok Bot shows a product, you can add it to a cart instead of asking the bot to keep track of it in a message.

The cart appears at the top of the chat once it contains an item and groups products by store; you can remove an item, clear the cart or ask the bot to handle checkout from there.

Grok Bot had already added shopping routines with spending limits for people who wanted an assistant to act on a deal later; the cart is for a more familiar situation: you're already comparing a few things in the chat and want to decide what to buy without losing track of the options.



The in-chat cart is the commerce-interaction advance that most directly maps a familiar UI pattern — the shopping cart — onto the conversational agent surface. Rather than requiring the user to either complete a purchase immediately (high commitment) or describe their selections verbally across multiple messages (high cognitive load), the cart introduces a **deferred-commitment state** in which selections accumulate persistently in the chat header until the user is ready to decide. This is the same design principle that web carts established: separate discovery from decision.



Grok Bot 1.9.0 lets Team Bots answer each other directly, with a stop after 20 messages.

 The 20-message cap is the trust-design decision of the multi-agent upgrade: 

Grok Bot users are posting their bot teams, from eight bots that research, draft and schedule posts to sixteen that split a week's work; LangChain published a white paper on persistent agents on December 8 that names Grok Bot, alongside Claude Duet, OpenAI's Dots and Meta's Muse, as an early example of the category.

 A hard message-count stop ensures that an autonomously communicating bot-team cannot run indefinitely — the limit converts an open-ended multi-agent loop into a bounded delegation with a mandatory human review checkpoint once the round-trip budget is exhausted.

---

### Perplexity: Multiplayer Teammates and Security Agents With Human-Approval Gates

Perplexity's most consequential interaction-design event of this window is the **multiplayer launch for Teammates** — the December 9 release that for the first time places multiple AI agents and human colleagues inside the same shared chat and Project space, making multi-agent coordination a user-visible collaboration pattern rather than an internal orchestration detail.



The company's Teammates product now has a multiplayer mode that lets several agents operate inside the same chat; Perplexity announced the update on X, saying Teammates can now share context, pass tasks to one another and check each other's work.

Human colleagues can be invited into the same shared space and can comment on deliverables such as plans and drafts; each shared Project has a single owner who keeps final sign-off on tasks, according to Perplexity's design.

Access is available now to Perplexity Max subscribers; Enterprise Pro and Max teams can also use the feature if their administrators have enabled it.



The trust-design architecture of multiplayer is built around two guardrails: 

only invited users can instruct agents within a multiplayer Project, and every participant can see progress, drafts, and status updates.

Handing tasks between agents raises obvious questions about accountability, and Perplexity's answer is to keep one human holding the final approval.

 The single-owner final-approval model is the interaction pattern that most carefully separates multi-agent autonomy from multi-agent accountability: agents can hand off, parallelize, and check each other's work without limit, but the human authority boundary is maintained at the Project-owner level, so the ultimate decision about whether output is accepted still rests with a human who can see the full context of what the agent team produced.

The same-day **Security Teammates launch** is the enterprise trust-design advance of the Perplexity window. 

On December 9, Perplexity announced Perplexity for Security: six prebuilt Security Teammates connecting natively to existing enterprise security tools, built on the existing Teammates agent product.

The company says the AI agents can use a team's existing tools to investigate alerts and draft fixes; a team member must approve actions such as locking a device or merging code.

Administrators choose which tools to connect and what actions agents can take; teams can start by giving a Teammate read-only access to a single approved tool.

 The progressive-permission onboarding path — read-only first, write-access on explicit admin decision — is the trust-UX pattern that makes security-sensitive agentic adoption viable: an organisation can begin getting triage value immediately without opening the agent to any consequential write action until the team has validated its behaviour.

---

## The Bigger Picture: Agents Get Email Addresses, Artifact Marketplaces Open, and Async Tools Break the Blocking Loop

The 48 hours ending December 9, 2026 mark a threshold moment for the ambient-agent category: **the platforms have stopped building agents that wait and started building agents that persist — agents with permanent addresses, agents that run while you sleep, agents that keep processing while a tool call takes five minutes, and agents that hand work to other agents in a shared space that humans can see and comment on without stopping the flow.** OpenAI's Dotmail gives a Dot a @dotmail.com address that suppliers can reply to, transforming the agent from an interface you open into an addressable entity that participates in external workflows on your behalf — the same identity shift that turned servers into services when they got domain names. Anthropic's async tools remove the blocking synchronous wait from the Messages API, so long-running tool calls no longer freeze the conversation; the temporal-UX implication is that agents can now be genuinely concurrent, not just sequential with long pauses. Claude Explore opens the artifact layer to organisational distribution: when a Klaviyo team can build 7,000 artifacts and make a subset discoverable to colleagues with a single checkbox, the artifact is no longer a one-off conversational output — it is a reusable component in a shared toolbox, governed by the same permissions that govern all other Anthropic artifacts. Perplexity's multiplayer Teammates and Security Teammates are the same design thesis applied to multi-agent coordination and enterprise security respectively: agents operating in a shared, human-visible workspace, with final approval always resting with a human owner, and consequential write actions gated behind explicit human consent. Grok Bot's in-chat cart and 20-message bot-team stop address the same two agent-UX problems from different angles — the cart gives agentic commerce a deferred-commitment state that maps to user expectations formed by decades of web shopping, while the message cap gives multi-agent autonomy a trust boundary that maps to expectations formed by decades of approval workflows. And Google's Gemini Enterprise Agent global GA, with its automatic model selection across Google, Anthropic, and OpenAI, is the platform-layer answer to the same question: in a world where agents are persistent, addressable, and capable of running while users are offline, the question is no longer which model to use — it is which orchestration layer to trust with the decision.

---

## References

[1] 9to5mac.com. (2026). *Anthropic launches Explore for sharing Claude creations, claim your username*. [https://9to5mac.com/2026/12/09/anthropic-launches-explore-for-sharing-claude-tools-at-work/](https://9to5mac.com/2026/12/09/anthropic-launches-explore-for-sharing-claude-tools-at-work/)

[2] techcrunch.com. (2026). *Claude's new explore page will let you find artifacts created by your colleagues*. [https://techcrunch.com/2026/12/09/claudes-new-explore-page-will-let-you-find-artifacts-created-by-your-colleagues/](https://techcrunch.com/2026/12/09/claudes-new-explore-page-will-let-you-find-artifacts-created-by-your-colleagues/)

[3] superpowerdaily.com. (2026). *Anthropic adds a Claude page for finding and reusing coworkers' AI tools*. [https://superpowerdaily.com/posts/anthropic-adds-a-claude-page-for-finding-and-reusing-coworkers-ai-tools](https://superpowerdaily.com/posts/anthropic-adds-a-claude-page-for-finding-and-reusing-coworkers-ai-tools)

[4] startuphub.ai. (2026). *Anthropic lets teams reuse Claude artifacts*. [https://www.startuphub.ai/ai-news/artificial-intelligence/2026/anthropic-lets-teams-reuse-claude-artifacts](https://www.startuphub.ai/ai-news/artificial-intelligence/2026/anthropic-lets-teams-reuse-claude-artifacts)

[5] thebrief.news. (2026). *Anthropic Adds an Explore Page to Claude for Finding Colleagues' Artifacts*. [https://www.thebrief.news/en/standard/article/52038/anthropic-adds-an-explore-page-to-claude-for-finding-colleagues-artifacts](https://www.thebrief.news/en/standard/article/52038/anthropic-adds-an-explore-page-to-claude-for-finding-colleagues-artifacts)

[6] newsy-today.com. (2026). *Anthropic Launches Claude Explore Page for Team Artifact Sharing*. [https://www.newsy-today.com/anthropic-launches-claude-explore-page-for-team-artifact-sharing/](https://www.newsy-today.com/anthropic-launches-claude-explore-page-for-team-artifact-sharing/)

[7] platform.claude.com. (2026). *Claude Platform release notes*. [https://platform.claude.com/docs/en/release-notes/overview](https://platform.claude.com/docs/en/release-notes/overview)

[8] alphasignal.ai. (2026). *Anthropic Lets Claude Keep Working While Background Tools Run*. [https://alphasignal.ai/news/anthropic-lets-claude-keep-working-while-background-tools-run](https://alphasignal.ai/news/anthropic-lets-claude-keep-working-while-background-tools-run)

[9] superpowerdaily.com. (2026). *Anthropic launches async tools for Claude developers to handle background work*. [https://superpowerdaily.com/posts/anthropic-launches-async-tools-for-claude-developers-to-handle-background-work](https://superpowerdaily.com/posts/anthropic-launches-async-tools-for-claude-developers-to-handle-background-work)

[10] x.com/ClaudeDevs. (2026). *Async tools announcement*. [https://x.com/ClaudeDevs/status/2130763921577726006](https://x.com/ClaudeDevs/status/2130763921577726006)

[11] dev.to/naditu. (2026). *Claude Async Tools: Messages API vs. Managed Agents*. [https://dev.to/naditu/claude-async-tools-messages-api-wait20261101-vs-managed-agents-24h-mcp-tasks-approval-traps-6pk](https://dev.to/naditu/claude-async-tools-messages-api-wait20261101-vs-managed-agents-24h-mcp-tasks-approval-traps-6pk)

[12] macrumors.com. (2026). *ChatGPT Dots Can Now Have Their Own Email Addresses*. [https://www.macrumors.com/2026/12/08/chatgpt-dots-email-addresses/](https://www.macrumors.com/2026/12/08/chatgpt-dots-email-addresses/)

[13] igeeksblog.com. (2026). *ChatGPT Dots now get their own email addresses with Dotmail*. [https://www.igeeksblog.com/chatgpt-dots-dotmail-email-address/](https://www.igeeksblog.com/chatgpt-dots-dotmail-email-address/)

[14] cryptobriefing.com. (2026). *ChatGPT dots get their own email addresses*. [https://cryptobriefing.com/chatgpt-dots-dedicated-email-addresses/](https://cryptobriefing.com/chatgpt-dots-dedicated-email-addresses/)

[15] dev.to/kartalioai. (2026). *OpenAI Gave ChatGPT Dots Their Own Email. The Permission Model Is the Product*. [https://dev.to/kartalioai/openai-gave-chatgpt-dots-their-own-email-the-permission-model-is-the-product-1nmn](https://dev.to/kartalioai/openai-gave-chatgpt-dots-their-own-email-the-permission-model-is-the-product-1nmn)

[16] mlq.ai. (2026). *OpenAI gives ChatGPT Dots their own email addresses with Dotmail*. [https://mlq.ai/news/openai-gives-chatgpt-dots-their-own-email-addresses-with-dotmail/](https://mlq.ai/news/openai-gives-chatgpt-dots-their-own-email-addresses-with-dotmail/)

[17] releasebot.io. (2026). *ChatGPT Updates by OpenAI — December 2026*. [https://releasebot.io/updates/openai/chatgpt](https://releasebot.io/updates/openai/chatgpt)

[18] worldattention.com. (2026). *Google Rolls Out Gemini Enterprise Agent with Multi-Model Support and Minis*. [https://worldattention.com/stories/google-gemini-enterprise-agent-and-mini-launch-december-2026-eb7842a926](https://worldattention.com/stories/google-gemini-enterprise-agent-and-mini-launch-december-2026-eb7842a926)

[19] releasebot.io. (2026). *Google Release Notes — December 2026*. [https://releasebot.io/updates/google](https://releasebot.io/updates/google)

[20] docs.cloud.google.com. (2026). *Connect a third-party data source — Gemini Enterprise*. [https://docs.cloud.google.com/gemini/enterprise/docs/connectors/connect-third-party-data-source](https://docs.cloud.google.com/gemini/enterprise/docs/connectors/connect-third-party-data-source)

[21] windowsmode.com. (2026). *New Microsoft Copilot Features for December: Projects, Workspaces, Skills and More*. [https://www.windowsmode.com/new-microsoft-copilot-features/](https://www.windowsmode.com/new-microsoft-copilot-features/)

[22] hubsite365.com. (2026). *Microsoft Copilot adds projects, apps and agent actions*. [https://www.hubsite365.com/en-ww/crm-pages/9-copilot-updates-in-90-seconds-december-2026.htm](https://www.hubsite365.com/en-ww/crm-pages/9-copilot-updates-in-90-seconds-december-2026.htm)

[23] supersimple365.com. (2026). *Copilot Projects: keep related chats, tasks and files together*. [https://supersimple365.com/copilot-projects-keep-related-chats-tasks-and-files-together/](https://supersimple365.com/copilot-projects-keep-related-chats-tasks-and-files-together/)

[24] m365.fm. (2026). *Copilot Pages vs Notebooks: When to Use Which (2026)*. [https://www.m365.fm/learn/course/copilot-productivity-professional/copilot-pages-and-notebooks/](https://www.m365.fm/learn/course/copilot-productivity-professional/copilot-pages-and-notebooks/)

[25] grok.com. (2026). *Grok Bot changelog*. [https://grok.com/product/bot/changelog](https://grok.com/product/bot/changelog)

[26] teslanorth.com. (2026). *Grok Bot Adds a Shopping Cart and Better Flight Search*. [https://teslanorth.com/2026/12/09/grok-bot-shopping-cart-flight-fares/](https://teslanorth.com/2026/12/09/grok-bot-shopping-cart-flight-fares/)

[27] i10x.ai. (2026). *Grok Bot Persistent Agents: Bot Teams After 1.9.0*. [https://i10x.ai/news/grok-bot-persistent-agents-team-bots-20-message-stop-langchain-checklist](https://i10x.ai/news/grok-bot-persistent-agents-team-bots-20-message-stop-langchain-checklist)

[28] cryptobriefing.com. (2026). *Perplexity adds multiplayer mode to its Teammates AI agents*. [https://cryptobriefing.com/perplexity-teammates-multiplayer-mode/](https://cryptobriefing.com/perplexity-teammates-multiplayer-mode/)

[29] wisevoter.com. (2026). *Perplexity Adds Multiplayer Mode to Teammates So Several AI Agents Can Work in One Chat*. [https://wisevoter.com/world/2026/12/09/perplexity-teammates-multiplayer-ai-agents](https://wisevoter.com/world/2026/12/09/perplexity-teammates-multiplayer-ai-agents)

[30] alphasignal.ai. (2026). *Perplexity's Teammates Now Lets Humans and AI Agents Share One Workspace*. [https://alphasignal.ai/news/perplexity-s-teammates-now-lets-humans-and-ai-agents-share-one-workspace](https://alphasignal.ai/news/perplexity-s-teammates-now-lets-humans-and-ai-agents-share-one-workspace)

[31] dataphoenix.info. (2026). *Perplexity releases Security Teammates for enterprise teams*. [https://dataphoenix.info/news/perplexity-security-teammates-enterprise-launch](https://dataphoenix.info/news/perplexity-security-teammates-enterprise-launch)

[32] agihunt.info. (2026). *Perplexity Launches Security Teammates for Enterprise SecOps*. [https://agihunt.info/en/e/1a2570388aa78550c64b95e1685](https://agihunt.info/en/e/1a2570388aa78550c64b95e1685)

[33] launcharchive.ai. (2026). *Perplexity: Multiplayer for Teammates*. [https://launcharchive.ai/launches/perplexity-multiplayer-for-teammates--x_2130710782535249963](https://launcharchive.ai/launches/perplexity-multiplayer-for-teammates--x_2130710782535249963)