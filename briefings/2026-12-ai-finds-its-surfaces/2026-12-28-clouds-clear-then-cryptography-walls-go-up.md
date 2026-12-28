# UX Briefing: Clouds Clear, Then Cryptography Walls Go Up

**December 28, 2026**

Good morning. The 48 hours ending December 28, 2026 are defined by a category simultaneously dealing with the trust debts of the week — a cloud outage leaving files missing or damaged in Claude Code and Cowork sessions, and an industry-wide week of post-holiday consolidation — while simultaneously closing the window with a cluster of trust-safety and ambient-surface advances that push the state of the art forward: **Anthropic** absorbing a **December 27 upstream cloud provider incident** that left 

some Claude Code on the web and Claude Cowork sessions unresponsive, with some files in cloud sessions potentially missing or damaged as a result, affecting sessions active between 02:40 PT and 03:30 PT on December 27

; **Google DeepMind** shipping its most consequential **trust-safety architecture** of the holiday week — the **Security Oversight Agent** rolling out in Antigravity Auto mode and Gemini app code execution, cutting successful prompt injection attacks by nearly 3x in third-party testing — alongside the first-ever **dedicated cryptanalysis safeguards** applied to Gemini's Carbon and Neon models; **ChatGPT** completing its **sound generation rollout** to all paid plans and revealing its **dot-as-meeting-scribe** capability now active on Business and Enterprise desktops; **Grok Bot** arriving in **iMessage group chats** — the most significant ambient-surface expansion in the product's history, allowing a bot to be added directly to conversations between friends; and **Perplexity** arriving at the **Decisions API sunset deadline** for pplx-decider-flash-v1.2 today, while simultaneously shipping a December 28 Orchestrator fix and expanding the DeepSeek V4.1 Flash 1214 output ceiling to 393,216 tokens.

---

## At a Glance: December 28 Highlights

Today's window is defined by the category converging on two parallel design problems that Christmas week exposed: how to keep agentic workflows trustworthy when agents operate in contexts the platform cannot directly monitor (cloud sessions, ambient messaging, long-horizon tasks), and how to prevent the growing power of those agents from being redirected by adversaries hiding instructions in the environments agents read.

| Product | Key UX Developments |
| :--- | :--- |
| **Claude** | 

some Claude Code on the web and Claude Cowork sessions were unresponsive on December 27, with some files in cloud sessions potentially missing or damaged, affecting sessions active between 02:40 and 03:30 PT

; 

Claude Code 2.1.354 ships Windows fixes for Grep and Glob searches failing with "Refusing to search" on relative Read deny rules, and fixes Claude's reply briefly disappearing when a background task starts the next turn

. |
| **ChatGPT** | 

sound generation is rolling out globally to all paid ChatGPT plans on web and desktop, requires higher reasoning in ChatGPT, and is not currently available through the API

; 

the dot can now follow along and transcribe meetings using computer audio, ask private in-meeting questions, and produce notes and action items stored in ChatGPT Space — following up proactively with drafts of commitments made during the call

. |
| **Google Gemini** | 

Gemini's Security Oversight Agent, rolling out in Google Antigravity's Auto mode and the Gemini app, combines AI reasoning, security rules, and Google tools to block prompt injection threats while minimizing workflow interruptions

; 

Google is rolling out dedicated cryptanalysis safeguards to its Carbon and Neon models after a recent advisory from security agencies stressing the need for post-quantum cryptography

. |
| **Microsoft Copilot** | 

Claude models in Copilot switched on for EU and EFTA tenants on December 9, licensed Copilot users can run past their model limits on Copilot Credits from mid-December

; 

IT admins can now make Study and Learn the only Copilot Chat experience students have, preventing use of standard Copilot Chat, other agents, or other Copilot capabilities in EDU deployments

. |
| **Grok (xAI)** | 

Grok Bot now works with iMessage — users can text their bot directly in Apple's Messages app or add it to a group chat with friends

; 

a redesigned call screen on SuperGrok Heavy features a voice picker that can be previewed, with language and speed settings, and finished calls appear in the Bot chat as a Voice Chat pill that opens the full transcript

. |
| **Perplexity** | 

pplx-decider-flash-v1.2 on the Decisions API reaches its sunset today, December 28, 2026, requiring migration to pplx-decider-flash-v1.3

; 

DeepSeek V4.1 Flash 1214's maximum output on the Orchestrator API expands from 65,536 to 393,216 tokens, with input and output still sharing a 1,048,576-token context window

. |

---

## Product Highlights

### Claude / Anthropic: A Cloud Outage Stress-Tests Temporal Session Guarantees

Anthropic's most consequential interaction-design event of this window is not a new feature but an **infrastructure failure** — the December 27 upstream cloud provider incident that exposed the fragility of the persistent-session contract that agentic coding workflows depend on. 

Some Claude Code on the web and Claude Cowork sessions became unresponsive, with some files in cloud sessions potentially missing or damaged as a result; sessions active between 02:40 PT / 10:40 UTC and 03:30 PT / 11:30 UTC on December 27 were affected, and Anthropic advised users to check files and continue in a new session rather than delete or archive the old one.

Services were restored at 1:20pm UK time (8:20am ET) on Sunday December 27, after 1 hour and 55 minutes.

 The trust-design implication is significant: Claude Code's auto-mode and Cowork's collaborative session model both depend on the implicit guarantee that a session's file state is durable across time — a user who delegated a long-running task to Claude Code overnight, or a team editing a shared Cowork document, experienced that guarantee fail without warning.

The incident arrives in the same window as **Claude Code 2.1.354** — the release that continues the December cycle of Windows-specific reliability work. 

Version 2.1.354 fixes some Grep and Glob searches, mostly in subagents, failing with "Refusing to search" when a relative Read deny rule is set, and fixes Claude's reply briefly disappearing or showing late when a background task or queued prompt starts the next turn.

 The "reply briefly disappearing" fix is the one that most directly maps to the temporal-UX contract: in a multi-step agentic workflow where background tasks and queued prompts are interleaved, a response that momentarily vanishes from the UI creates exactly the kind of ambiguity — did the agent act? did the action succeed? — that breaks user confidence in the continuous-execution model. The fix is narrow but its design intent is clear: the agent's output surface must be stable across the asynchronous task-switching that makes agentic workflows valuable. Meanwhile, 

Claude Opus 5.6 and Sonnet 5.6, launched December 21, are continuing their rollout in Claude Duet, with Sonnet 5.6 becoming the default on the Free plan and both models supporting Claude 3D Builds as an artifact type.

 The 3D Builds integration is the creative-workspace advance: 

Claude 3D Builds is a new artifact type for creating and refining 3D models, though Opus produces visual content by writing software rather than through native image- or video-generation.



---

### ChatGPT / OpenAI: The Dot Becomes a Meeting Scribe and Sound Reaches Every Paid Plan

OpenAI's most consequential interaction-design event of this window is the **dot-as-meeting-scribe** capability now active on Business and Enterprise desktop — the deployment of an always-present ambient agent capability that converts the dot from a between-session assistant to an in-session participant that witnesses and acts on what happens in real time. 

With everyone's permission, the dot can now follow along and transcribe meetings using computer audio — without joining the meeting as a participant — following up proactively with a draft of commitments made during the call, producing meeting notes and a list of action items stored in ChatGPT Space when recording stops.

 The trust-design architecture for this capability is explicit: 

it is rolling out to eligible ChatGPT Business and Enterprise users globally in the macOS desktop app, with workspace admins required to enable the feature on Enterprise tenants first.

 This admin-first gate is the deliberate confirmation-before-exposure pattern: unlike the holiday goal-coaching capability shipped on December 25, which is opt-in at the individual level, the meeting-scribe capability requires a consent decision at the organisational level before any user can activate it.

The parallel **sound generation global rollout** completes the arc that began with the December 23 launch. 

Users can now use text prompts to generate and layer realistic sound effects, ambience, instrumental music, and speech in Codex and Work in ChatGPT, with sound generation rolling out globally to all paid plans on web and desktop, requiring higher reasoning in ChatGPT, and not currently available through the API.

 The API exclusion remains the most consequential trust-design constraint in the rollout: 

the feature is available to paid subscribers in Work mode on web and desktop platforms, is not available in Instant mode or via the developer API, and does not support standalone songs, lyrics, singing, imitating specific singers, voice cloning, or editing existing audio files.

 This constraint profile — high-capability surface, human-session-only, no pipeline access, explicit content exclusions — is the same trust architecture that governed the initial sound generation release, now extended to its full paid-plan audience. The scope boundary confirms that OpenAI is treating sound generation as a workspace-completion feature rather than a programmatic capability: human presence in a ChatGPT or Codex session is the designed checkpoint between the generative capability and any downstream deployment of its output. Meanwhile, a December 27 APK discovery signals that 

OpenAI is reportedly developing an in-chat Spotify music player for ChatGPT that would allow users to link their account and stream full songs by prompting the chatbot, managing Liked Songs without leaving the app

 — an early signal of ambient-media integration that would position the ChatGPT workspace as a persistent listening environment, not just a task-execution surface.

---

### Google Gemini: A Security Agent Guards Every Action and Cryptography Gets Its Own Guardrails

Google's most consequential interaction-design event of this window — and arguably of the entire holiday week — is the **Security Oversight Agent** rollout in Antigravity Auto mode and the Gemini app. This is the first production deployment of an agent-of-agents trust pattern in Google's ecosystem: a dedicated security agent that inspects what another AI agent is about to do before allowing execution. 

Google DeepMind has developed a security oversight agent that examines actions proposed by autonomous AI agents before they are executed, combining predefined security policies, environmental checks, and AI reasoning to defend against prompt injection attacks and unauthorized operations, with an initial rollout underway in Antigravity's Auto mode and for code execution in the Gemini app.

 The specific attack surface the system is designed to close is the multi-step credential exfiltration pattern: 

an agent could encounter a prompt injection in a bug report, copy credentials into a local file, and attempt to upload that file several steps later.

 The performance architecture resolves the core tension between security and workflow continuity: 

instead of relying on one AI monitor, the system makes most decisions in fixed code, calls AI only for targeted checks, and uses Google tools such as Open Source Insights to block known malicious code, with routine actions passing silently and high-stakes ones — such as sending data to an unfamiliar site — pausing for approval.



The empirical trust case for the system is the strongest of any agentic safety release this month. 

The system lets nearly 99% of actions across Google's live internal workflows pass without interruption, and cut successful prompt injection attacks by nearly 3x in Gray Swan AI testing on Gemini 3.8 Flash.

In tests based on coordinated groups of AI agents collaborating to craft indirect prompt injection attacks, it cut successful attacks against an agent in half.

 The UX implication of a security layer that approves 99% of actions silently while pausing only the high-stakes ones is a new kind of trust signal: rather than the user bearing the cognitive load of reviewing each agentic action (the strict-mode pattern), the oversight agent performs continuous triage, surfacing only the decisions that require human attention. This is the **ambient checkpoint** pattern — governance that operates at the same frequency as the agent rather than at the frequency of human review.

The parallel **dedicated cryptanalysis safeguards** are the trust-policy advance of the Google window. 

Google is rolling out new protective measures to its Carbon and Neon models to stop them from being used to break cryptography, following a recent advisory from security agencies stressing the need for post-quantum cryptography.

As part of the move, Google is updating its Generative AI Prohibited Use Policy to make explicit that using its models to weaken widely used encryption systems is not allowed, with the safeguards applied to its latest Carbon and Neon models while restrictions are not intended to prevent legitimate cybersecurity work or academic research.

 The carve-out for legitimate work is the trust-design detail that most directly shapes the interaction model: 

cybersecurity workers can still use Gemini to port their code to post-quantum cryptography and to secure their software with cryptographic libraries.

 This is the same pattern the METR report identified as structurally necessary — a distinction between capability restriction and monitoring restriction, applied here at the policy level rather than the infrastructure level.

---

### Microsoft Copilot: Agent Governance Defaults Flip and EDU Gets a Locked Agent Mode

Microsoft's most consequential interaction-design event of this window is not a new shipped feature but the cumulative effect of three **December governance defaults** now active across the tenant fleet. 

Three settings changed in December unless an admin acted first: Claude models in Copilot switched on for EU and EFTA tenants on December 9, licensed Copilot users can run past their model limits on Copilot Credits from mid-December, and MCA-E customers are losing access to the Copilot Credit and Agent pre-purchase plans on January 1.

 The model-picker governance change is the one with the most direct UX consequence: 

when users hit a usage limit, they can keep working with Auto at no credit cost, or, if usage-based billing is enabled, keep using their selected model, which consumes Copilot Credits — with a credit icon showing whether work is metered (filled) or not (unfilled), and typing /cost showing usage for the current session, while models a user cannot access are greyed out in the model picker.

 The `/cost` command and the greyed-out model picker are trust-transparency interventions at the workspace level: users operating in a metered context now have an in-session cost signal without leaving the chat interface.

The parallel **EDU agent lock** is the trust-design advance of the Microsoft window. 

IT admins can now make Study and Learn the only Copilot Chat experience students have by using the "Pre-select and lock Copilot to only use Study and Learn" setting in the Microsoft 365 admin center; students cannot use standard Copilot Chat, other agents, or other Copilot capabilities, and cannot dismiss Study and Learn, while teachers, staff, and admins keep the Copilot they use today.

The lock covers the Copilot app, Microsoft Edge, and Copilot Chat in Teams and Outlook, but does not cover premium Copilot in Word, Excel and PowerPoint.

 This is the **agent-scope containment** pattern applied to a population with the highest duty-of-care requirement in Microsoft's tenant base: a student in a locked EDU tenant interacts with exactly one agent persona, cannot discover alternative capabilities, and cannot navigate around the content boundary. The boundary between in-scope (Copilot, Edge, Teams, Outlook) and out-of-scope (premium Word, Excel, PowerPoint) surfaces is a trust-design trade-off — administrative simplicity over perfect coverage — but the lock pattern itself is the clearest example this month of a platform making agent capability an organisational governance choice rather than an individual user setting.

---

### Grok (xAI): The Bot Enters iMessage and Its Voice Calls Get a New Identity

SpaceXAI's most consequential interaction-design event of this window is **Grok Bot in iMessage** — the December 22 launch that for the first time places a Grok Bot not in a dedicated app, Slack workspace, or Grok.com session, but inside Apple's native messaging surface, as a contact that any iPhone user can text and any group chat can include. 

Grok Bot now works with iMessage; users can text their bot directly in Apple's Messages app or add it to a group chat with friends.

 The setup architecture is a deliberate two-step onboarding gate: 

users still need to use the Grok Bot app to set up the iMessage integration.

 This means the trust relationship — the bot's access to the user's Bot capabilities, saved logins, and task context — is established in the dedicated app before the bot appears in the ambient messaging surface. The UX implication is a category shift in what "ambient" means for agentic products: 

the iMessage update follows the Apple Watch app and CarPlay support earlier this month, so users can now reach their bot from their wrist, their car, and their texts.

 Grok Bot is completing the transition from a tool you open to a presence you can reach from wherever you already are.

The group chat dynamic is the most structurally interesting aspect of the iMessage integration. 

Group chats are not new to the Grok Bot app, but the ones inside it put two to six bots to work together; in iMessage, the bot joins a conversation with the people the user already texts.

 This distinction matters for trust design: in the in-app group chat, all participants are bots operating under a shared permission model; in an iMessage group chat, the bot is inserted into a conversation between humans who may not all have opted in to its presence or capabilities. 

In the example shown, Grok Bot returns venue options in the form of an iMessage poll

 — a consent-compatible interaction pattern that seeks the group's input before taking action, rather than acting unilaterally. The parallel **redesigned call screen** for SuperGrok Heavy completes the voice-interaction overhaul: 

the redesigned call screen features a voice picker that users can preview before connecting, with language and speed settings, and finished calls appear in the Bot chat as a Voice Chat pill that opens the full transcript.

 The Voice Chat pill is the audit-trail element: a persistent, openable record of what the bot said and heard in a voice session, surfaced directly in the same chat thread where text interactions live.

---

### Perplexity: The Decisions API Forces a Migration and DeepSeek Gets a 6x Output Ceiling

Perplexity's most consequential interaction-design event of this window is the **pplx-decider-flash-v1.2 sunset** — a forced migration that arrives today, December 28, 2026, and represents the first major Decisions API version transition since the API launched. 

pplx-decider-flash-v1.2 is deprecated and sunsets today, December 28, 2026; applications calling this model must have switched to pplx-decider-flash-v1.3 before this date.

 The trust-design signal in a Decisions API sunset is distinct from other model deprecations: the Decisions API is the routing and triage surface that many agentic workflows use to classify inputs before dispatching them to more expensive frontier models. A calibration warning accompanies the migration: 

probabilities can change with the model version, so thresholds need to be recalibrated.

 This is the **decision-boundary shift** problem in production agentic systems — when the classifier that gates downstream agent actions changes, every threshold that was tuned against the prior model is potentially miscalibrated, meaning agents may route more or fewer tasks to human review without any explicit configuration change. The pplx-decider-flash-latest alias absorbs the update automatically for applications not pinned to a specific version, which is the same rolling-default pattern that effort-level versioning (xhigh@2026-12-10.0, medium@2026-11-11.0) introduced earlier this month — though for routing-critical workflows, the automatic update carries more risk than it resolves.

The parallel **DeepSeek V4.1 Flash 1214 output expansion** is the agentic-workflow capacity advance of the Perplexity window. 

DeepSeek V4.1 Flash 1214's maximum output on the Orchestrator API increases from 65,536 to 393,216 tokens, with input and output still sharing the 1,048,576-token context window.

 A 6x output ceiling expansion for a fast, cost-efficient model on the Orchestrator API means that agentic workflows that previously had to chain multiple DeepSeek calls to produce long-form output — reports, analysis, code — can now complete them in a single Orchestrator call. The earlier December 27 Orchestrator fix completes the reliability picture: 

amazon/ergo-1.0 now accepts earlier function calls whose arguments are not a JSON object, sending {} as the arguments of that call rather than failing the request, so the model sees the call and its output but not the original malformed arguments.

 This is a graceful-degradation fix for the multi-turn function-calling workflows that the Orchestrator API is designed to support — an earlier malformed tool call no longer cascades into a full request failure, preserving the workflow's ability to continue even when upstream agent outputs are imperfectly structured.

---

## The Bigger Picture: Clouds Clear, Then Cryptography Walls Go Up

The 48 hours ending December 28, 2026 describe a category exiting the holiday window with its trust debts visible and its trust investments accelerating in direct response. The Claude cloud outage on December 27 is the most legible of those debts: an infrastructure failure that exposed the gap between the persistent-session promise that agentic coding products make — your work is there when you return — and the cloud-provider dependencies that govern whether that promise holds. It arrives the same day that Google ships the most architecturally sophisticated trust-safety advance of the month, a security oversight agent that approves 99% of agentic actions silently and pauses only the high-stakes ones, reducing successful prompt injection attacks by nearly 3x in third-party testing. The juxtaposition is the story of the category's maturation: Anthropic's outage is a failure of the infrastructure layer; Google's security agent is an advance of the monitoring layer; and both are responses to the same underlying problem — that agents operating with broad permissions in persistent sessions require trust guarantees that the category is still building at exactly the moment users are relying on them most. The Grok Bot iMessage launch and the ChatGPT meeting-scribe rollout push further into ambience — an agent in your group chat, an agent that listens to your meetings — while Google simultaneously adds a cryptanalysis prohibition to Gemini and Microsoft locks EDU tenants to a single agent persona. These are not contradictory signals. They are the same signal from different angles: the more ambient and persistent agents become, the more precisely the platforms governing them must define what agents are allowed to do in the environments where human oversight is lowest and the consequences of failure are most direct.

---

## References

[1] status.claude.com. (2026). *Claude Status — Dec 27, 2026 Incident: Some Claude Code on the web and Claude Cowork sessions unresponsive*. [https://status.claude.com/](https://status.claude.com/)

[2] pcguide.com. (2026). *Claude is back up: Anthropic confirms outage over after 1 hour and 55 minutes*. [https://www.pcguide.com/news/is-claude-down-anthropic-confirms-problems-with-claude-code/](https://www.pcguide.com/news/is-claude-down-anthropic-confirms-problems-with-claude-code/)

[3] gradually.ai. (2026). *Claude Code Changelog (December 2026)*. [https://www.gradually.ai/en/changelogs/claude-code/](https://www.gradually.ai/en/changelogs/claude-code/)

[4] aialvin.substack.com. (2026). *AI NEWS THIS WEEK (DEC27 2026)*. [https://aialvin.substack.com/p/ai-news-this-week-dec27-2026](https://aialvin.substack.com/p/ai-news-this-week-dec27-2026)

[5] github.com/PAR-SAR/sabeel. (2026). *New AI updates: 2026-12-28 · Issue #7*. [https://github.com/PAR-SAR/sabeel/issues/7](https://github.com/PAR-SAR/sabeel/issues/7)

[6] releasebot.io. (2026). *OpenAI Release Notes — December 2026*. [https://releasebot.io/updates/openai](https://releasebot.io/updates/openai)

[7] dev.to. (2026). *Daily AI News: Ling-3.3-flash, ChatGPT Sound Generation, and Hacker News Debate*. [https://dev.to/jaevisbuildlog/daily-ai-news-ling-33-flash-chatgpt-sound-generation-and-hacker-news-debate-2c9h](https://dev.to/jaevisbuildlog/daily-ai-news-ling-33-flash-chatgpt-sound-generation-and-hacker-news-debate-2c9h)

[8] androidcentral.com. (2026). *OpenAI could be working on a new Spotify integration*. [https://www.androidcentral.com/apps-software/spotify/openai-could-be-working-on-a-new-spotify-integration-that-apple-music-is-eons-away-from-you-could-soon-stream-music-right-from-chatgpt](https://www.androidcentral.com/apps-software/spotify/openai-could-be-working-on-a-new-spotify-integration-that-apple-music-is-eons-away-from-you-could-soon-stream-music-right-from-chatgpt)

[9] releasebot.io. (2026). *Gemini Updates by Google — December 2026*. [https://releasebot.io/updates/google/gemini](https://releasebot.io/updates/google/gemini)

[10] betanews.com. (2026). *Google is adding dedicated cryptanalysis safeguards to Gemini*. [https://betanews.com/article/google-gemini-cryptanalysis-safeguards/](https://betanews.com/article/google-gemini-cryptanalysis-safeguards/)

[11] thedailystar.net. (2026). *Google adds Gemini safeguards against AI-assisted cryptanalysis*. [https://www.thedailystar.net/news/technology/news/google-adds-gemini-safeguards-against-ai-assisted-cryptanalysis-4371906](https://www.thedailystar.net/news/technology/news/google-adds-gemini-safeguards-against-ai-assisted-cryptanalysis-4371906)

[12] helpnetsecurity.com. (2026). *Google DeepMind adds security checks between AI agents and their actions*. [https://www.helpnetsecurity.com/2026/12/23/google-deepmind-oversight-agent/](https://www.helpnetsecurity.com/2026/12/23/google-deepmind-oversight-agent/)

[13] adaptd.ai. (2026). *Google adds a security oversight agent to Gemini agents*. [https://adaptd.ai/updates/google-security-oversight-agent-gemini/](https://adaptd.ai/updates/google-security-oversight-agent-gemini/)

[14] dailyaibrief.com. (2026). *Google DeepMind Adds a Security Agent That Checks AI Agent Actions Before They Run*. [https://dailyaibrief.com/news/google-deepmind-security-oversight-agent-prompt-injection-4H0FG3xX](https://dailyaibrief.com/news/google-deepmind-security-oversight-agent-prompt-injection-4H0FG3xX)

[15] mediarelease.co. (2026). *Bringing real-time security oversight to AI agents*. [https://mediarelease.co/us/mr04072-bringing-real-time-security-oversight-to-ai-agents-21122026.html](https://mediarelease.co/us/mr04072-bringing-real-time-security-oversight-to-ai-agents-21122026.html)

[16] licenseq.com. (2026). *Microsoft Licensing Update December 2026: Education Pricing Flattens, OneDrive Hits a Hard Cap*. [https://licenseq.com/microsoft-licensing-update-december-2026/](https://licenseq.com/microsoft-licensing-update-december-2026/)

[17] changepilot.cloud. (2026). *Microsoft 365 December 2026 Updates: Claude by default, UBB & Credits*. [https://changepilot.cloud/blog/december-2026-microsoft-365-updates-claude-copilot-teams](https://changepilot.cloud/blog/december-2026-microsoft-365-updates-claude-copilot-teams)

[18] techcommunity.microsoft.com. (2026). *What's New in Microsoft EDU - December 2026*. [https://techcommunity.microsoft.com/blog/educationblog/whats-new-in-microsoft-edu---december-2026/4576019](https://techcommunity.microsoft.com/blog/educationblog/whats-new-in-microsoft-edu---december-2026/4576019)

[19] 9to5mac.com. (2026). *Grok Bot comes to iMessage with support for group chats*. [https://9to5mac.com/2026/12/22/grok-bot-imessage-group-chats/](https://9to5mac.com/2026/12/22/grok-bot-imessage-group-chats/)

[20] cultofmac.com. (2026). *Grok Bot can now join your iMessage group chats*. [https://www.cultofmac.com/news/grok-bot-can-now-join-your-imessage-group-chats](https://www.cultofmac.com/news/grok-bot-can-now-join-your-imessage-group-chats)

[21] cellcog.ai. (2026). *Grok Bot in iMessage: Setup, Group Chats and Privacy*. [https://cellcog.ai/blog/grok-bot-imessage/](https://cellcog.ai/blog/grok-bot-imessage/)

[22] releasebot.io. (2026). *Grok Updates by xAI — December 2026*. [https://releasebot.io/updates/xai/grok](https://releasebot.io/updates/xai/grok)

[23] docs.perplexity.ai. (2026). *Changelog*. [https://docs.perplexity.ai/docs/resources/changelog](https://docs.perplexity.ai/docs/resources/changelog)

[24] releases.fru.dev. (2026). *Perplexity: December 2026 (Dec 27, 2026)*. [https://releases.fru.dev/releases/perplexity-api-2026-12-27-december-2026](https://releases.fru.dev/releases/perplexity-api-2026-12-27-december-2026)

[25] releases.fru.dev. (2026). *Perplexity: December 2026 (Dec 28, 2026)*. [https://releases.fru.dev/releases/perplexity-api-2026-12-28-december-2026](https://releases.fru.dev/releases/perplexity-api-2026-12-28-december-2026)

[26] latest.md. (2026). *Perplexity API changelog: December 2026 — Orchestrator API ergo-1.0 fix*. [https://latest.md/perplexity/32897](https://latest.md/perplexity/32897)

[27] latest.md. (2026). *Perplexity API changelog: December 2026 — DeepSeek V4.1 Flash 1214 output expansion*. [https://latest.md/perplexity/32898](https://latest.md/perplexity/32898)