# UX Briefing: Agents Get Eyes Inside Meetings, and a Guard Between Themselves and the World

**December 23, 2026**

Good morning. The 48 hours ending December 23, 2026 are defined by three simultaneous advances in how agents observe, communicate, and are governed: **Anthropic** completing its most consequential multi-agent coordination advance of the month —



Anthropic now lets Claude in one project send messages to another of a user's projects, after asking permission, in beta on Pro, Max and Ultra plans; the first time one project tries to message another, Claude asks the user for permission with "Allow once" and "Always allow" options



— alongside



Claude Code 2.1.354, also first seen December 23, adding Shift+Up/Down effort controls for the newest cloud models and multiple fixes to gateway model routing and artifact publishing



; **OpenAI** completing its most consequential ambient-agent expansion of the month —



ChatGPT now lets its dot follow meetings with permission, using computer audio to transcribe conversations, answer private questions, suggest follow-ups, and create notes and action items in ChatGPT Space, with the dot giving meeting notes and a list of action items when recording stops



— alongside



a major update to ChatGPT for Financial Services, building a dedicated financial search index on the same infrastructure that powers ChatGPT's web search and changing the pipeline so models spend more time processing and summarizing financial documents before a user ever searches them



; **Google DeepMind** shipping its **security oversight agent** —



a runtime security oversight agent that intercepts autonomous agent tool calls with Allow, Ask or Deny verdicts, combining sub-millisecond deterministic rules, live Safe Browsing and Open Source Insights checks, and selective language-model judgment



— now rolling out to Antigravity and the Gemini app; **Microsoft** arriving at its **Copilot Studio Defender retirement** deadline, as the legacy onboarding experience for real-time agent protection sunsets today; and **Perplexity** shipping its most consequential workspace-bridging advance of the month —



Perplexity for Engineering, letting developers code with any model on their machines, and editing Computer files directly in Google Workspace and Microsoft Office



; and **Grok Bot 1.14.0** deepening its Slack integration with Point and Chat enhancements and cross-platform app-connecting capabilities.

---

## At a Glance: December 23 Highlights

Today's window is defined by the category simultaneously pushing agents into the ambient audio of live meetings, standing a real-time security intermediary between agents and the actions they would take, and letting agents pass context across previously isolated project workspaces — three parallel moves that expand what agents can observe, constrain what they can do, and loosen the silos that kept them separate.

| Product | Key UX Developments |
| :--- | :--- |
| **Claude** | 

Claude now supports project-to-project messaging in beta on Pro, Max, and Ultra plans; the first time a project messages another project, the user is asked for permission with Allow once and Always allow options, and messaging can be turned off for a project in its settings

 ; 

Claude Code 2.1.354 ships effort-level controls for the newest cloud models and fixes to gateway routing, artifact publishing limits, and connector authentication

. |
| **ChatGPT** | 

The dot can now follow along and transcribe meetings with everyone's permission, using the computer's audio so it doesn't join the meeting as a participant

; 

ChatGPT for Financial Services gains a dedicated financial search index and enhanced pre-processing of financial documents

; 

GPT-5.6 Sol retires from Chat and GPT-5.6 Sol and Terra retire from ChatGPT Work and Codex today

. |
| **Google Gemini** | 

Google DeepMind began rolling out a security oversight agent that checks AI agent actions before they run, starting in Antigravity and the Gemini app

; 

Google Home's December update adds Gemini Saved info, voice-built automations, camera search, and digital home keys

. |
| **Microsoft Copilot** | 

The existing agent onboarding experience in Copilot Studio retires today on December 23, 2026, and blocking settings will not be carried over

; 

unmigrated agents will silently fall back to audit mode, logging alerts to BehaviorInfo while letting risky tool calls, secret leaks, and unsafe emails execute

. |
| **Grok (xAI)** | 

Grok Bot 1.14.0 releases broad Slack improvements, including @Bot conversations, personalized thread replies, task handoffs, teammate follow-ups, voice and file support, and smarter context awareness

; 

after sending from Point and Chat, users can keep working in other apps while the chat stays on top

. |
| **Perplexity** | 

Perplexity for Engineering lets developers pick the right frontier model for each step, follow progress from the web or mobile after closing their laptop, and is available to Pro and Max subscribers

; 

editing in Google Workspace and Microsoft Office lets users open Computer files in Docs, Sheets, Slides, Word, Excel, or PowerPoint, make their own changes, and bring them back as a new version

. |

---

## Product Highlights

### Claude / Anthropic: Projects Gain Voices, and Code Ships Effort Controls

Anthropic's most consequential interaction-design event of this window is **project-to-project messaging** — the December 22 beta that for the first time allows the Claude instances running inside a user's separate projects to coordinate directly, without the user acting as a manual relay between them.



Since December 22, Claude working inside one project can send a message to Claude in another of the same user's projects, to pass on a decision, ask a question, or hand over a piece of work, with any reply coming back into the conversation that sent it; until now, each of those projects worked as a closed unit with its own repositories, instructions, memory and threads.

 The trust-design architecture that governs the new capability is consent-at-first-contact: 

Claude shows the proposed message before sending it, and a decision, question or work item can cross that boundary; if Claude in the receiving project replies, its answer appears in the conversation that sent the message.

 The opt-out path is per-project and permanent: 

to withdraw that trust, the user opens Project settings, then General, and turns off the switch labelled "Let this project and other projects message each other."



The UX implication is a category shift in what a Claude "project" can do. Prior to this release, Anthropic's September redesign had turned each project from a folder into a single long-running conversation — but those conversations remained hermetically sealed from each other, leaving the user as the only information bridge. Project-to-project messaging opens a lateral communication channel that maps directly onto how most knowledge workers actually organise their work: a marketing project that needs to inform a sales project, or a research project that needs to hand a summary to a writing project, can now do so without the human acting as a copy-paste intermediary. The consent pattern — show the message, ask once, persist the preference or block it per project — is the same friction-preserving design that governs Claude's saved logins and browser-task approvals: a first contact requires explicit authorisation, but habitual trusted pairs can graduate to standing permission.



Claude Code 2.1.354 adds Shift+Up/Down effort controls for the newest cloud models, fixes requests failing when a gateway lists a model only under a provider's ID, fixes Claude Desktop's Code tab asking for permission to read files the user attached while Claude was working, and raises the Artifact tool's publish limit to 32 MiB from 23 MiB.

 The effort-level shortcut is the interaction-efficiency advance: rather than navigating settings menus to switch a task between rapid-response and deep-reasoning modes, the user can now adjust effort inline from the keyboard, keeping the workflow context intact. 

On the developer platform, fast mode for Claude Opus 5.6 launched on Claude Models on Google Cloud, allowing faster output at premium pricing with speed: "fast" set on the Messages API request.



---

### ChatGPT / OpenAI: The Dot Enters the Meeting Room and Financial Services Gets a Dedicated Index

OpenAI's most consequential interaction-design event of this window is **dot meeting follow-along** — the December 22 feature that for the first time makes ChatGPT's always-on agent a participant in a live synchronous meeting without appearing as a participant.



With everyone's permission, a dot can now follow along and transcribe meetings, so it can help with action items; the dot uses the computer's audio, so it doesn't join the meeting as a participant.

 The in-meeting interaction pattern is the most significant new agent-UX surface in the Dots product arc: 

while the meeting is running, the user can message their dot privately to ask questions like "Did we agree to send the whole deck to the client or just the pricing slide?" and the dot can also offer to help with things the user has promised to do — for example, if the user says they'll send the updated pricing audit by Friday, the dot can follow up proactively with a draft for review.

 When the meeting ends: 

the dot gives meeting notes and a list of action items stored in ChatGPT Space, rolling out globally to eligible ChatGPT Business and Enterprise users in the macOS desktop app, with Enterprise workspace admins needing to enable the feature first.



The trust-design architecture of meeting follow-along is notably layered. 

OpenAI says to get everyone's permission before each meeting and not to record if anyone declines.

Dots are on by default in eligible Enterprise workspaces, but an administrator must enable this specific meeting feature.

 This three-tier consent structure — platform admin enable, per-meeting consent from all participants, and private query channel for the note-taker — is the most granular permission model any Dots feature has shipped with. The asymmetry that it resolves is temporal: conventional meeting-transcription tools record and summarise after the fact, but the dot's private in-meeting query channel collapses the gap between the moment a commitment is made and the moment it enters an action-item. The agent moves from post-meeting summariser to real-time accountability partner.

The parallel **ChatGPT for Financial Services** update is the vertical-workspace advance of the OpenAI window. 

OpenAI shipped a major update to ChatGPT for Financial Services, building a financial search index on the same infrastructure that powers ChatGPT's web search and changing the pipeline so models spend more time processing and summarizing financial documents before a user ever searches them; availability starts today for financial institutions, with existing ChatGPT Enterprise customers requesting access through their account teams.

 The pipeline change — pre-processing financial documents at index time rather than at search time — is a latency-UX advance for a domain where document density (earnings footnotes, 10-K exhibits) has historically made AI-assisted retrieval slow and imprecise. Meanwhile, today also marks a planned lifecycle event: 

GPT-5.6 Sol retires from Chat and GPT-5.6 Sol and Terra retire from ChatGPT Work and Codex, with GPT-5.6 Luna remaining available in Work and Codex.

 Any workflow pinned to the retired models must migrate to the current generation.

---

### Google DeepMind: The Security Oversight Agent Ships Between Agents and Their Actions

Google's most consequential interaction-design event of this window is not in the Gemini app itself — it is the **security oversight agent** that DeepMind has begun rolling out as a layer between autonomous agents and the actions they propose to take.



Google DeepMind has developed a security oversight agent that examines actions proposed by autonomous AI agents before they are executed, combining predefined security policies, environmental checks, and AI reasoning to defend against prompt injection attacks and unauthorized operations.

 The architectural design choice that makes this system distinct from prior guardrail approaches is its hybrid decision logic: 

rather than delegating end-to-end security decisions to a single, monolithic AI monitor, the system invokes AI for targeted tasks when needed and makes the majority of decisions in code — making those decisions more reliable and harder to evade.

The system maintains a record of security-related events throughout an agent's session.

 The measured outcomes from adversarial testing are the evidence layer: 

against an adversarial agent using an external open-source attack framework, attacks succeeded 4x less often than with a purely AI-based monitor; in Gray Swan AI evaluations on Gemini 3.8 Flash, adding the oversight agent cut successful prompt injections by nearly 3x; and in tests based on DeepMind's red-teaming research on coordinated group attacks, successful attacks fell by half.

Google DeepMind began rolling out the security oversight agent starting in Antigravity's Auto mode and the Gemini app

, with 

plans to widen coverage gradually across both products.

 The UX implication of a pre-execution tool-call intercept is fundamentally different from a post-hoc audit: a system that presents Allow, Ask, or Deny verdicts before an agent acts changes the user's relationship to agent risk from reactive-and-corrective to proactive-and-preventive. For users who have habituated to agent workflows through Antigravity's Auto mode — where agents browse, modify files, and execute commands across a task — the oversight layer's near-invisible latency (sub-millisecond for deterministic rules) means the safety check adds no perceptible friction to legitimate actions while blocking the attack paths that have so far required explicit user vigilance.

The parallel **Google Home December update** brings Gemini's agent capabilities into the smart-home surface. 

One of the biggest additions is a feature called Saved Info, giving Gemini a memory of sorts that allows it to retain information users share with it — for example, remembering where household items are stored.

The December update also introduces a feature that lets users simply talk to Gemini and create an automation routine.

The first major feature also enables checking Google Calendar from Ask Home — checking schedules, setting reminders, or creating notes and lists.

 These advances collectively close the gap between the Gemini agent's calendar- and task-integrated desktop persona and its smart-home persona, bringing persistent memory and conversational automation setup to an ambient always-listening surface.

---

### Microsoft Copilot: The Defender Deadline Arrives and Agent Blocking Falls to Audit Mode

Microsoft's most consequential interaction-design event of this window is not a new feature — it is an **infrastructure deadline**: the December 23 retirement of Copilot Studio's legacy Defender onboarding experience, which silently degrades real-time agent blocking to audit-only mode for every organisation that did not manually rebuild its rules before today.



Microsoft has retired the legacy onboarding experience for Microsoft Defender real-time protection of Copilot Studio agents on December 23, 2026, without migrating existing blocking rules to the replacement system; after that date, any Copilot Studio agent without a newly created and enabled blocking rule automatically falls back to audit mode, which logs activity and raises alerts but stops nothing.

 The scope of what audit mode allows through is not trivial: 

unmigrated agents will silently fall back to audit mode, logging alerts to BehaviorInfo while letting risky tool calls, secret leaks, and unsafe emails execute.

 The governance implication for security teams is a gap in coverage that arrives exactly at the most under-staffed point of the enterprise calendar: 

the Microsoft Defender change to Copilot Studio protections falls amidst the holidays, when miscreants love to attack and many security professionals are or will be on call.



The trust-design lesson from this retirement is the same one that last week's OpenAI EIM1 chip-agent incident and Anthropic's Constitution v2 expressed from different angles: **agent guardrails require deliberate maintenance, not just initial configuration**. The retirement does not remove the protection's capability — 

Microsoft Defender's real-time protection is designed to track agents throughout their agentic loop and block them from taking unsafe actions

 — but it requires admins to re-authorise that protection through a new onboarding path. 

Even with blocking turned on, the protection checks only the tools an agent calls, and only on agents built using the standard agent harness.

 The dual limitation — tool-invocations only, standard harness only — means the coverage perimeter is narrower than its name suggests, a scope boundary that the platform surfaced in documentation rather than through proactive in-console alerts at scale. For teams building multi-agent Copilot Studio workflows after today, the interaction-design implication is that every agent deployment now needs an explicit security rule configuration step in its launch checklist, not an assumed inheritance from a prior onboarding.

---

### Grok (xAI): Bot 1.14.0 Embeds Deeply in Slack and Point and Chat Goes Persistent

xAI's most consequential interaction-design event of this window is **Grok Bot 1.14.0** — the December 20 release that makes the Bot a first-class Slack participant rather than an external service that Slack users query by switching context.



Bots in Slack know who's online or away and each person's local time, and can send voice memos and read attached files more reliably in Grok Bot Desktop 1.14.0.

 The integration depth goes to the threading model: 

Grok Bot Desktop 1.14.0 ships with deep Slack integration — tag @Bot in any thread and it replies under its own name; multiple people each get their own bot; bots can find and DM teammates to gather answers, follow up when the user goes quiet, listen to voice clips, and hand tasks to the most suitable bot.

 The multi-bot handoff is the multi-agent UX advance: a user who has multiple Bots configured for different specialisations can now have one Bot route a task to another Bot through Slack's native thread model, without leaving the conversation surface. 

Linking a Slack user to a Grok Bot account sends the user's email a notice with an unlink button, a team Bot in Slack can message another team Bot that the user chats with, and owners and managers can change a team Bot's name, title, description, or picture from Slack.



The **Point and Chat** persistence advance is the ambient-computing UX addition of the release: 

after sending from Point and Chat, the user can keep working in other apps while the chat stays on top.

Point and Chat now also works during voice calls.

 The prior version of Point and Chat required the user to stay in the Grok Bot window to see the response — a context-switching tax that partially negated the feature's screen-awareness value. By pinning the Point and Chat overlay as a persistent top layer, 1.14.0 collapses the gap between "the agent is working on what I pointed at" and "I can keep doing my job" — the same always-on, never-fully-foregrounded design that characterises the most successful ambient-agent UX patterns this month. 

Apps like Gmail and Figma also now connect inline from the @ menu, and a new "Erase computer" setting resets the bot's environment.



---

### Perplexity: Engineering Mode Ships Cross-Platform and Computer Files Open in Docs and Word

Perplexity's most consequential interaction-design event of this window is the **Perplexity for Engineering** general availability push alongside the **Google Workspace and Microsoft Office editing** capability — two features that together close the final friction layer between Perplexity Computer's agent-generated files and the editing tools that most knowledge workers actually use.



Perplexity for Engineering lets developers pick the right frontier model for each step — such as one to write the code and another to review the diff — then follow progress and review changes from the web, Slack, iOS, or Android after closing their laptop; it is available to Pro and Max subscribers, including self-serve Enterprise plans.

 The workspace-bridge capability is the second advance: 

editing in Google Workspace and Microsoft Office lets users open a document, spreadsheet, or presentation from Computer in Google Docs, Sheets, or Slides, or in Word, Excel, or PowerPoint, make their own changes, then click Finish editing to bring them back as a new version.

Markdown files and research reports can also open in Google Docs or Notion, and every round of edits stays in the artifact's version history so users can switch between drafts in the same session.



The UX implication is a resolution to the longest-standing friction in AI-assisted knowledge work: the hand-off from agent-generated output to human-edited final document. Prior to this release, a Perplexity Computer file — a memo, a forecast model, a slide deck — arrived as an artifact that the user had to export, open in their productivity suite, edit externally, and then re-import or leave disconnected from the original session. The new editing model keeps the edit inside Perplexity's version history, meaning the human's hand-edits and the agent's subsequent iterations share the same document lineage. 

The feature is available on the web for all Computer users with a connected Google Drive, Microsoft 365, or Notion account.

 The model-agnostic architecture of Perplexity for Engineering — 

supporting pairing models together, using one to write code and another to review it across providers including Anthropic, OpenAI, Google, xAI, and open models

 — makes this week's additions to the Agent API (Claude Opus 5.6, Sonnet 5.6) immediately available as options inside Engineering workflows without any reconfiguration. 

As of December 22, the xhigh effort level adds the browser tool, and the medium effort level reverts to medium@2026-11-11.0 which uses GPT-6 Luna.



---

## The Bigger Picture: Agents Get Eyes Inside Meetings, and a Guard Between Themselves and the World

The 48 hours ending December 23, 2026 consolidate the week's governance-and-capability arc into three structural advances that each address a different dimension of the same underlying challenge: **how do you expand what agents can observe and coordinate without losing the human's ability to oversee what they do?** ChatGPT Dots entering live meetings is the observation-layer advance — the agent now has access to the most consequential real-time context in a knowledge worker's day, the synchronous spoken conversation where commitments are made and tasks are delegated, while the trust architecture (everyone's permission, admin-enable, private query channel) keeps that observation bounded and consensual. Claude's project-to-project messaging is the coordination-layer advance — agents in separate workspaces can now pass decisions, questions, and work items directly across the boundary that previously required the human as intermediary, with the same per-contact consent gate that governs every other Claude agentic action. Google DeepMind's security oversight agent is the execution-layer advance — a hybrid deterministic-and-AI intermediary that sits between agent intentions and agent actions, reducing prompt injection success rates by nearly 3x in third-party testing before the agent touches the host system. Microsoft's Copilot Studio Defender retirement is the cautionary counterpoint: a governance layer that degraded to audit-only today for every organisation that missed a holiday-week manual-migration deadline, demonstrating that even well-designed agent protection requires active maintenance rather than fire-and-forget configuration. Together these four events describe a category that is simultaneously expanding the agent's sensory access into human workflows (meetings, cross-project context, financial documents) and hardening the institutional infrastructure that keeps that access governable — with the December 23 Defender retirement as a live demonstration of what happens when the hardening lags the expansion.

---

## References

[1] thenextweb.com. (2026). *Claude projects can now message each other in a new beta*. [https://thenextweb.com/news/anthropic-claude-projects-message-each-other-beta](https://thenextweb.com/news/anthropic-claude-projects-message-each-other-beta)

[2] claude.com. (2026). *Changelog*. [https://claude.com/changelog](https://claude.com/changelog)

[3] adaptd.ai. (2026). *Claude projects can now message each other (beta)*. [https://adaptd.ai/updates/claude-projects-message-each-other-beta/](https://adaptd.ai/updates/claude-projects-message-each-other-beta/)

[4] superpowerdaily.com. (2026). *Anthropic adds messaging between Claude projects without merging their workspaces*. [https://superpowerdaily.com/posts/anthropic-adds-messaging-between-claude-projects-without-merging-their-workspaces](https://superpowerdaily.com/posts/anthropic-adds-messaging-between-claude-projects-without-merging-their-workspaces)

[5] datastudios.org. (2026). *Claude Projects can now message each other: beta on Pro, Max and Ultra*. [https://www.datastudios.org/post/claude-projects-message-each-other-beta-pro-max-ultra](https://www.datastudios.org/post/claude-projects-message-each-other-beta-pro-max-ultra)

[6] digitbin.com. (2026). *Claude Project Messaging Beta Needs Your Approval First*. [https://www.digitbin.com/claude-project-messaging-beta/](https://www.digitbin.com/claude-project-messaging-beta/)

[7] releases.fru.dev. (2026). *Anthropic: Claude Code 2.1.357 (Dec 23, 2026)*. [https://releases.fru.dev/releases/claude-code-2026-12-23-claude-code-2-1-357](https://releases.fru.dev/releases/claude-code-2026-12-23-claude-code-2-1-357)

[8] releasebot.io. (2026). *Claude Code Updates by Anthropic — December 2026*. [https://releasebot.io/updates/anthropic/claude-code](https://releasebot.io/updates/anthropic/claude-code)

[9] releasebot.io. (2026). *Claude Developer Platform Updates by Anthropic — December 2026*. [https://releasebot.io/updates/anthropic/claude-developer-platform](https://releasebot.io/updates/anthropic/claude-developer-platform)

[10] neowin.net. (2026). *ChatGPT's always-on AI agents can now follow your meetings and act on them*. [https://www.neowin.net/news/chatgpts-always-on-ai-agents-can-now-follow-your-meetings-and-act-on-them/](https://www.neowin.net/news/chatgpts-always-on-ai-agents-can-now-follow-your-meetings-and-act-on-them/)

[11] latest.md. (2026). *Your dot can follow along in meetings · ChatGPT release notes*. [https://latest.md/chatgpt/31573](https://latest.md/chatgpt/31573)

[12] ai-tldr.dev. (2026). *ChatGPT dot in meetings — live notes and action items*. [https://ai-tldr.dev/releases/openai-chatgpt-dot-meetings/](https://ai-tldr.dev/releases/openai-chatgpt-dot-meetings/)

[13] digitalapplied.com. (2026). *ChatGPT's Dot Takes Meeting Notes Without Joining the Call*. [https://www.digitalapplied.com/blog/chatgpt-dot-meeting-notes-plans-setup-permission](https://www.digitalapplied.com/blog/chatgpt-dot-meeting-notes-plans-setup-permission)

[14] alextech.ai. (2026). *ChatGPT Dots follow meetings and prepare the work that follows*. [https://www.alextech.ai/en/news/chatgpt-dots-follow-meetings-and-prepare-the-work-that-follows](https://www.alextech.ai/en/news/chatgpt-dots-follow-meetings-and-prepare-the-work-that-follows)

[15] dev.to. (2026). *AI Daily Digest December 23, 2026: DeepMind guards agents in real time, OpenAI publishes a safety case*. [https://dev.to/hiroki-ii-ai/ai-daily-digest-december-23-2026-deepmind-guards-agents-in-real-time-openai-publishes-a-safety-2ini](https://dev.to/hiroki-ii-ai/ai-daily-digest-december-23-2026-deepmind-guards-agents-in-real-time-openai-publishes-a-safety-2ini)

[16] releasebot.io. (2026). *OpenAI Release Notes — December 2026*. [https://releasebot.io/updates/openai](https://releasebot.io/updates/openai)

[17] releases.sh. (2026). *OpenAI Release Notes & Changelog · December 2026*. [https://releases.sh/openai](https://releases.sh/openai)

[18] deepmind.google. (2026). *Bringing real-time security oversight to AI agents*. [https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/)

[19] helpnetsecurity.com. (2026). *Google DeepMind adds security checks between AI agents and their actions*. [https://www.helpnetsecurity.com/2026/12/23/google-deepmind-oversight-agent/](https://www.helpnetsecurity.com/2026/12/23/google-deepmind-oversight-agent/)

[20] inite.ai. (2026). *DeepMind security oversight agent for AI agents*. [https://inite.ai/en/news/google-deepmind-adds-a-security-overseer-to-antigravity](https://inite.ai/en/news/google-deepmind-adds-a-security-overseer-to-antigravity)

[21] technewsreel.com. (2026). *Google DeepMind deploys real-time security layer to stop AI agent hijacking*. [https://technewsreel.com/software-and-development/google-deepmind-deploys-real-time-security-layer-to-stop-ai-agent-hijacking](https://technewsreel.com/software-and-development/google-deepmind-deploys-real-time-security-layer-to-stop-ai-agent-hijacking)

[22] slashgear.com. (2026). *Google Home Just Got A Massive Update Heading Into Christmas — Here's What's New*. [https://www.slashgear.com/2354997/google-home-decemeber-2026-update-what-new-different/](https://www.slashgear.com/2354997/google-home-decemeber-2026-update-what-new-different/)

[23] tech.yahoo.com. (2026). *2 Cool New Features Added To Your Google Home In December 2026*. [https://tech.yahoo.com/ai/gemini/articles/2-cool-features-added-google-212543418.html](https://tech.yahoo.com/ai/gemini/articles/2-cool-features-added-google-212543418.html)

[24] computerworld.com. (2026). *Microsoft gives Copilot Studio customers until December 23 to preserve real-time AI agent protections*. [https://www.computerworld.com/article/4259987/microsoft-gives-copilot-studio-customers-until-december-23-to-preserve-real-time-ai-agent-protections.html](https://www.computerworld.com/article/4259987/microsoft-gives-copilot-studio-customers-until-december-23-to-preserve-real-time-ai-agent-protections.html)

[25] aicrier.com. (2026). *Microsoft Defender to stop Copilot Studio agent blocking*. [https://aicrier.com/post/wj940ng0qjeh8pujy4d3](https://aicrier.com/post/wj940ng0qjeh8pujy4d3)

[26] world-today-news.com. (2026). *Microsoft to Retire Copilot Studio Defender Onboarding Dec. 23, Agents Fall to Audit-Only Mode Unless Rules Are Rebuilt*. [https://www.world-today-news.com/microsoft-to-retire-copilot-studio-defender-onboarding-dec-23-agents-fall-to-audit-only-mode-unless-rules-are-rebuilt/](https://www.world-today-news.com/microsoft-to-retire-copilot-studio-defender-onboarding-dec-23-agents-fall-to-audit-only-mode-unless-rules-are-rebuilt/)

[27] releasebot.io. (2026). *Microsoft Copilot Updates by Microsoft — December 2026*. [https://releasebot.io/updates/microsoft/microsoft-copilot](https://releasebot.io/updates/microsoft/microsoft-copilot)

[28] releasebot.io. (2026). *xAI Release Notes — December 2026*. [https://releasebot.io/updates/xai](https://releasebot.io/updates/xai)

[29] releasebot.io. (2026). *Grok Bot Updates by xAI — December 2026*. [https://releasebot.io/updates/xai/grok-bot](https://releasebot.io/updates/xai/grok-bot)

[30] grok.com. (2026). *Grok Bot changelog*. [https://grok.com/product/bot/changelog](https://grok.com/product/bot/changelog)

[31] latest.md. (2026). *Point and Chat, app connecting, and bot computer · Grok Bot changelog*. [https://latest.md/grok-bot/31522](https://latest.md/grok-bot/31522)

[32] agihunt.info. (2026). *Grok Bot 1.14.0 brings @Bot into Slack with follow-ups, voice and multi-bot handoffs*. [https://agihunt.info/en/p/1a299d3e3757e37101c2246385e](https://agihunt.info/en/p/1a299d3e3757e37101c2246385e)

[33] perplexity.ai. (2026). *Perplexity for Engineering, Gemini Helium, & File Editing*. [https://www.perplexity.ai/changelog/perplexity-for-engineering-gemini-helium-and-editing-in-google-workspace-and-office](https://www.perplexity.ai/changelog/perplexity-for-engineering-gemini-helium-and-editing-in-google-workspace-and-office)

[34] releasebot.io. (2026). *Perplexity Release Notes — December 2026*. [https://releasebot.io/updates/perplexity-ai](https://releasebot.io/updates/perplexity-ai)

[35] techiexpert.com. (2026). *Perplexity Launches Perplexity for Engineering Coding Agent*. [https://techiexpert.com/perplexity-launches-perplexity-for-engineering-coding-agent/](https://techiexpert.com/perplexity-launches-perplexity-for-engineering-coding-agent/)

[36] docs.perplexity.ai. (2026). *Changelog*. [https://docs.perplexity.ai/changelog/changelog](https://docs.perplexity.ai/changelog/changelog)

[37] theindependentai.com. (2026). *AI news, 23 December 2026*. [https://theindependentai.com/news/2026-12-23](https://theindependentai.com/news/2026-12-23)