# UX Briefing: Interfaces Collapse, Agents Go Ambient, and Computer Use Goes Live

**December 15, 2026**

Good morning. The 48 hours ending December 15, 2026 are defined by four simultaneous interface-unification, ambient-agent, and computer-use events: **Anthropic** shipping its most consequential generative-UI expansion of the month — 

the beta launch of **Claude Home Screen Widgets**, letting users ask Claude to build custom widgets for their iPhone, iPad, or Android Home Screen, available on Pro, Max, and Ultra plans from December 14

 — alongside the **Claude Enterprise Auto model router**, 

a beta feature that automatically chooses a Claude model and effort level for each new chat

, and 

the **Plugins API reaching general availability**

; **OpenAI** completing its most consequential interaction-paradigm shift of the window with two simultaneous events — 

**ChatGPT Chat and Work merging into one place**, removing the separate Chat and Work tabs entirely on December 14

, and 

**Skydive**, a new mode in the ChatGPT Mac app that uses your computer as quickly as you can

, replacing screenshot-loop computer use with a live video feed and voice control running 17× faster; **Google Gemini** shipping its most consequential proactive-agent surface of the year — 

a free **Agent tab** rolling out in the Gemini app beginning December 14 that keeps chats, errands, and alerts in a single continuous thread

; and **Microsoft Copilot** entering a new application-building phase with 

**Copilot Code reaching general availability**, expanding access beyond Frontier to eligible Microsoft 365 Copilot users starting mid-December 2026

, while 

Microsoft 365 / Copilot was also reportedly down for some users on December 15, 2026

.

---

## At a Glance: December 15 Highlights

Today's window is defined by the category simultaneously collapsing its own tab-and-mode navigation structures (ChatGPT's merged Chat/Work, Gemini's unified Agent thread), extending agents off the screen and onto the home screen (Claude Widgets) and into the desktop itself (Skydive), and replacing per-session model selection with automated per-task routing (Claude Auto router) — all in 48 hours.

| Product | Key UX Developments |
| :--- | :--- |
| **Claude** | 

Claude can now build custom Home Screen widgets for iPhone, iPad, and Android from a plain conversational request, in beta on Pro, Max, and Ultra plans from December 14

, alongside 

the launch of **Auto**, a model router that chooses a Claude model and effort level for each new Enterprise chat, also in beta from December 14

, 

the Plugins API reaching GA for Enterprise admins, and the ability to move chats into private projects in beta

. |
| **ChatGPT** | 

**Chat and Work are now in one place** on December 14, removing the separate tabs so ChatGPT can automatically switch from Instant to higher reasoning within the same conversation

, alongside 

**Skydive** launching for Mac — a new computer-use mode that is 17× faster than existing computer use on its Default speed and up to 26× faster on Fastest

. |
| **Google Gemini** | 

Google rolled out a free **Agent tab** in Gemini on December 14, letting users keep chatting while the AI works on errands in the same continuous thread

, with 

the update rolling out in the US, Canada, Australia, and South Korea on mobile, web, and desktop

. |
| **Microsoft Copilot** | 

**Copilot Code reaches general availability**, expanding access beyond Frontier to eligible Microsoft 365 Copilot users starting mid-December 2026

, while 

Microsoft 365 / Copilot was reportedly down for some users on December 15, with users reporting inability to perform image generation

. |
| **Grok (SpaceXAI)** | 

Grok Bot's most recent official changelog remains at version 1.11.1 (December 11)

, with 

an unofficial third-party analysis indicating version 1.11.2 is being prepared for release, with under-the-hood fixes targeting window capture retake, shortcut and permission recording, and renderer memory stops

; no new officially shipped version in this 48-hour window. |
| **Perplexity** | 

Perplexity CEO Aravind Srinivas announced on December 14 that the company has "evolved from an answer engine to a work agent," with enterprise now accounting for 48% of revenue and agent tasks consuming 74% of over 1 quadrillion tokens processed year to date

 — a strategic posture shift that directly frames its UX roadmap; no new interface feature launches in this window. |

---

## Product Highlights

### Claude / Anthropic: Widgets Push Claude Off the App and Auto Routes Complexity Invisibly

Anthropic's most consequential interaction-design event of this window is the **Claude Home Screen Widget** launch — the December 14 beta that for the first time allows Claude to live as a persistent, refreshing artefact on the user's home screen, rather than as a destination they open.



The user tells Claude what they want to see and how it should look; Claude can pull in details from a connected app, and when the user wants to change something, they simply ask — when they're happy, they add the widget to their Home Screen alongside existing apps.

Widgets can pull information from an app connected to Claude or websites the user approves, and can also be changed in appearance on request; Anthropic says widgets typically refresh every 15 to 60 minutes, even when the app is closed.



The UX significance of **home-screen widget generation** is the ambient-presence shift it creates: Claude stops being a tool you summon and starts being a surface that exists whether or not you open it. Prior Claude artefacts — code, documents, designs — required a user to return to the chat to consume them. A widget built by Claude that shows the next meeting's details with a Join button, or a countdown to a product launch with remaining checklist items, exists at the same glance-distance as the weather widget — it delivers Claude's output at passive-attention cost, not active-query cost. 

Instead of asking users to open a chat window, Claude now builds small tools that live on the Home Screen and update in the background; still, it is a clear sign that Anthropic wants Claude to live on the Home Screen, not just inside an app.



The parallel **Claude Enterprise Auto model router** is the interaction-design advance that most directly changes how Enterprise users experience the model selection problem. 

Auto evaluates the opening message rather than the full conversation and selects Haiku 5.5, Sonnet 5.5 or Opus 5.5; Haiku is intended for simpler requests such as summaries and grammar corrections, while Sonnet handles routine professional work including document drafting and finance tasks, and Opus is aimed at complex or high-stakes work such as coding and strategic planning.

An analytics view shows administrators which models receive queries; Auto also lets users bypass earlier model or effort limits, opening access to all three models while keeping usage at standard billing rates.



The trust-design implication of Auto is that the model-picker — currently a decision the user makes before every chat — becomes invisible for routine work and consequential only when the automatic selection is wrong. 

Administrators can activate Auto through the Organization settings and Models menus, after which it becomes the default for users; employees can switch models manually during a conversation if the initial routing decision is unsuitable.

 This manual override is the trust safety valve that makes invisible routing acceptable in enterprise settings: a user who disagrees with what Auto chose can course-correct without resetting the conversation, preserving the efficiency gain while restoring user agency at the moment it matters.

The window also sees 

Claude Code shipping fixes on December 14 — including correcting errors in `/voice` and the prompt notice wrongly suggesting `/login` for organizations managed in Anthropic's Enterprise Admin Console, and fixing background sessions moving between profiles when an update restarted them.

 Separately, 

the biggest Claude Design news of the month: on December 14, 2026, Anthropic closes the standalone site claude.ai/design, and design work now lives directly inside regular Claude conversations.

 The Design consolidation follows the same logic as Anthropic's earlier Cowork merge — specialized surfaces that once required their own URL are folded into the main chat canvas, reducing the number of contexts a user needs to hold in memory.

---

### ChatGPT / OpenAI: Chat and Work Collapse into One Conversation and Skydive Streams the Desktop Live

OpenAI's most consequential interaction-design event of this window is a double-shot: the **Chat and Work unification** that removes the tab-switching decision from every session, delivered on the same day as **Skydive**, a live-video computer-use mode that makes the agent's physical interaction with the Mac 17× faster than what it replaced.



On December 14, OpenAI simplified the ChatGPT experience so users no longer have to switch between Chat and Work tabs; as part of this update, the separate tabs are removed, and for more complex tasks, ChatGPT can automatically switch from Instant to higher reasoning; with medium reasoning or higher, any model can also create or edit files in the cloud and use ChatGPT's built-in browser to take action on the web.

Users can turn off automatic switching under Settings, but OpenAI said that does not bring back the Work tab.



The UX significance of the **unified conversation surface** is the elimination of the user's pre-query task classification. When Chat and Work were separate tabs, every new session required the user to answer an implicit question: "Am I doing a quick chat or doing work?" — a question that is often impossible to answer before starting, since complex tasks frequently begin as simple questions. 

For users, it means one less decision before typing, since they no longer pick a tab first.

 The automatic reasoning escalation pattern — Instant mode upgrading itself when complexity warrants — is the same design move that mobile keyboards make when they auto-switch to numeric input as the user approaches a phone number field: the interface reads intent from content rather than requiring a mode declaration before the content exists.

**Skydive** is simultaneously the most technically distinct and most trust-sensitive interaction advance of this window. 

In past iterations of computer use, models would operate in a loop of asking to take a screenshot, sending that screenshot to the model, then asking to take a new screenshot to see what happened; Skydive instead sends a live video feed of the entire desktop so the model can see the screen continuously, including while actions are running; when talking out loud to Skydive, the user's voice goes straight into the model as a stream of audio tokens.

Measured against ChatGPT's existing computer use on the Fast tier, Skydive's response time came in 17 times faster on its Default tier; where the average task took about 11 minutes before, Skydive needed about two minutes.



The trust-design architecture of Skydive is as consequential as the speed architecture. 

Skydive works on the user's behalf, the user can watch what it's doing and give feedback as it goes, moving the mouse overrides it, and the user can stop it with an on-screen button or by pressing Escape twice; Skydive will also pause and ask for review before completing actions like sending a message or permanently deleting files.

Because Skydive can operate so quickly, OpenAI redesigned its safety systems to keep up; the safeguards are able to check what Skydive is about to say or do in real time.

 On privacy: 

the images, videos, and audio from the Skydive app are never stored or retained.

OpenAI may retain a transcript of what was prompted or said to Skydive, a text-based summary of what was on screen, and a record of Skydive's actions if its safety checks flag a concern.



The **live-video-feed architecture** is the interaction-design shift that enables the speed claim — but it also makes the trust surface larger than any prior computer-use implementation. A model that sees the screen continuously, including while actions run, has a wider real-time awareness of the user's desktop than a model that sees only the frames it requests. The safety pauses on irreversible actions (sending messages, permanent file deletion) are the gatekeeping design that most directly acknowledges this expanded visibility: the model that can act faster must correspondingly ask permission more precisely at the moments that matter most.

---

### Google Gemini: One Continuous Agent Thread Absorbs Errands, Alerts, and Personal Intelligence

Google's most consequential interaction-design event of this window is the **Gemini Agent tab** — the December 14 launch that for the first time gives every free Gemini user a persistent, proactive conversation thread where quick questions, background errands, and time-sensitive inbox alerts coexist without switching modes.



Google began rolling out a free Agent tab in its Gemini AI assistant on December 14; it is a free agent tab that lets people keep chatting while the AI assistant works on errands; adults need a personal Google account and must connect Gmail, Calendar, and Drive to use the new conversation.

There's now an "Agent" tab that helps with stuff like emails and shopping in one continuous conversation; the Gemini sparkle icon even changes to match whichever Google app Gemini is using, and any task that happens in the background and on the web runs "inside dedicated, hardware-isolated virtual machines," Google says.



The trust-design detail that most carefully scopes the Agent tab's actions is the approval requirement that Google baked in from launch. 

Google said users must approve actions like sending messages or purchases.

The new Agent tab brings tasks into an ongoing conversation where Gemini can also send users a morning briefing and flag time-sensitive updates throughout the day; for now, the combined experience lives in a separate Agent tab, but Google said regular Gemini chats will eventually handle questions and tasks without requiring users to switch modes.



The UX significance of the **continuous conversation architecture** is that it dissolves the boundary between the user asking a question and the agent completing a task — both happen in the same scrollable thread, and the user does not need to know in advance which kind of interaction they are initiating. 

Quick questions, plans the user is still working on, and errands Gemini does in the background all sit in the same thread, in the new "Agent" tab; it is free, and it started rolling out on December 14 in the US, Canada, Australia and South Korea on Android, iOS, the web, macOS and Windows.

 The app-identity signal — the Gemini icon changing to match whichever Google app the agent is currently operating in — is the ambient-transparency design decision that keeps the user oriented across multi-app workflows without a separate status panel: the icon tells you which surface the agent is touching at a glance.

Personal Intelligence is the data-access layer underpinning the Agent tab's utility. 

Because Gmail, Calendar, Drive, and Photos already sit under one Google account, Google says there is no complicated setup; Personal Intelligence, Google's feature that links information across the Google apps users choose, is how Gemini knows a user's schedule and plans.

 However, 

Ars Technica notes that the prompts to turn on Personal Intelligence "can be pervasive and not always terribly clear"

 — the trust-design friction point that most directly limits the Agent tab's onboarding experience: an agent whose value is proportional to the breadth of data it can access requires a consent flow whose clarity is proportional to that breadth.

---

### Microsoft Copilot: Code Reaches GA and Copilot Key Gets a Remap

Microsoft's most consequential interaction-design event of this window is **Copilot Code reaching general availability** — the mid-December 2026 rollout that for the first time makes conversational application-building available to every eligible Microsoft 365 Copilot user, not just Frontier early-access participants.



Copilot Code lets people create dashboards, trackers, and apps with natural language using the agentic technology behind GitHub Copilot.

As part of general availability, Microsoft is also bringing Code-specific execution location and Sandbox settings into Microsoft Copilot administrator controls, providing a more consistent way to manage how Code is used across an organization.

The user describes the tool they need — such as a dashboard, a tracker, or a simple app — and Copilot Code writes the code, runs it, and refines it with them, with a live preview as it goes.



The UX significance of **Copilot Code GA** is the democratization-of-agentic-build it represents at scale. When every Microsoft 365 Copilot user can describe a tracking dashboard and have it built, executed, and hosted within the Copilot Managed Runtime environment, the boundary between "using Copilot to do work" and "using Copilot to build tools that do work" collapses. 

Anthropic and OpenAI both moved to a single app, bringing their coding agent and chat into one experience — they saw the power in the agentic coding model and wanted to bring it to knowledge workers; Microsoft is doing the same: Chat, Cowork, Code, and Autopilot in a single application.



The parallel governance advance that arrives with Code GA is the new admin control surface. 

Code-specific execution location and Sandbox settings move into Microsoft Copilot administrator controls, providing a more consistent way to manage how Code is used across the organization.

 This is the same trust-design principle that SharePoint's clarification gate expressed in the December 10 window: the agentic action that creates or executes code requires a governance layer that is explicitly scoped to that action's risk profile, separate from the general Copilot admin surface.

Also shipping this window: 

the Windows 11 December Patch Tuesday update (KB5135566), which brings the long-requested option to remap the Copilot key.

In September, Microsoft said the Copilot key could be remapped to the Right Ctrl key or a Context Menu key; this update also fixes a bug that sent new users to Settings instead of the Microsoft 365 Copilot app.

 The Copilot key remap is a small but symbolically resonant UX signal: when the hardware shortcut to an AI agent can be reassigned by the user, the agent's position in the user's workflow becomes a matter of personal preference rather than OEM prescription — the same design philosophy that Claude's widget launch expresses for the home screen.



Microsoft 365 / Copilot was reportedly down for some users on December 15, 2026, with users reporting issues beginning around 11:16 AM Japan Standard Time (8:16 PM Eastern Standard Time, December 14).

Users online also reported problems with accessing Microsoft Copilot, such as being unable to perform image generation.



---

### Grok Bot (SpaceXAI): 1.11.1 Continues Rollout as 1.11.2 Prepares in the Wings

SpaceXAI's Grok Bot changelog remains at version 1.11.1 — the December 11 release covered in the previous briefing — with 

the official changelog last updated December 11, 2026.

 However, the platform is not standing still in this window: 

Grok Bot version 1.11.2 is being prepared for release, with unofficial third-party analysis of the app indicating under-the-hood work targeting library read checks, window capture retake, shortcut and permission record fixes, renderer memory stop, and element and screen pick failures.



The composition of these pre-release fixes is the trust-design signal that most characterises 1.11.2's intent: every listed item is an infrastructure fix for the **Point and Chat** capability that 1.11.1 introduced. Window capture retake and element and screen pick failures are precisely the failure modes that surface when a persistent desktop agent tries to maintain a live reference to a screen region across app-switching and window-layering events. These are not regressions in an older feature — they are the second-iteration stabilisation work that always follows the launch of a spatially-indexed agent capability on a platform with complex window management. 

Also rolling out in this window from 1.11.1: a Bot's Knowledge tab now shows how many additional skills it can use, Private skills load from the server library when the Bot's computer is unavailable, and the unread dock badge clears using server read state.

The Grok Bot app also sees reliability improvements: the unread dock badge clears using server read state, Open Grok Bot brings the app forward after sign-in on Windows and Linux, the Back shortcut closes an open Bot exchange first, and a Bot shows as working as soon as a message is accepted; calls to a shared Bot keep its saved voice, description, and playback speed.



---

### Perplexity: Agents Are Now the Business

Perplexity has no major new UX feature launch in this 48-hour window, but its CEO's December 14 strategic announcement is editorially significant for the interaction-design roadmap it signals. 

In a December 14 post, Srinivas said "Perplexity has evolved from an answer engine to a work agent," with enterprise now accounting for 48% of revenue and agent tasks consuming 74% of over 1 quadrillion tokens processed year to date.

In another reply, Srinivas said "Now, we're post-training work agents for the enterprise with multi-agent and persistence capabilities, and our research will contribute to improving Nemotron open weights."



The UX implication of a platform explicitly pivoting from "answer engine" to "work agent" is a coming redesign of every surface the user touches: an answer engine optimises for query → result → done; a work agent optimises for delegation → background execution → result-on-return. 

Perplexity also published research on December 14 arguing that collaboration beats routing: on agentic tasks, a strong model that hands simpler subtasks to an efficient model can score higher at lower cost than a router picking between the same two models.

 This research directly contradicts the design premise of Anthropic's Auto router launched the same day — and positions Perplexity's forthcoming multi-agent architecture as a collaborating hierarchy rather than a classifying switch.

---

## The Bigger Picture: Interfaces Collapse, Agents Go Ambient, and Computer Use Goes Live

The 48 hours ending December 15, 2026 mark the week when the leading AI platforms simultaneously resolved the same underlying question from four different directions: *how should an agent relate to the surfaces the user already lives in?* **OpenAI collapsed the tab structure that made users choose their mode before their content; Google collapsed the errand-and-chat distinction into a single persistent thread; Anthropic pushed Claude off the app and onto the home screen; Microsoft pushed Copilot off the chat canvas and into the application-build layer.** These are not coincidentally timed — they are parallel resolutions of the same design failure: a product that requires users to understand its internal architecture (Chat vs. Work, App vs. Widget, Assistant vs. Agent tab) is a product that hasn't yet decided what it is. This window's announcements are the platforms deciding. The architectural convergence is striking: OpenAI's automatic reasoning escalation, Anthropic's Auto model router, and Google's Personal Intelligence-backed Agent tab are all expressions of the same interaction principle — the agent should read context and select its own capability level rather than waiting for the user to declare theirs. The most consequential trust-design detail of the window is Skydive's live-video-feed architecture: a computer-use agent that sees the screen continuously rather than in discrete screenshot frames operates at a qualitatively different intimacy level with the user's desktop. OpenAI's response — real-time safety checks running ahead of actions, mandatory review pauses before irreversible operations, no stored screen video, and mouse-override as an instant interrupt — is the trust stack that sets the bar for every computer-use agent that ships after it. Claude's home-screen widgets and Microsoft's Copilot Code GA are the two ends of the same agent-permanence spectrum: one plants a living artefact in the user's most personal digital space, the other plants a built application in the user's enterprise workflow layer. Both answer the question that the category has been circling all year — not "can the agent do the task?" but "where should the agent's output live when the conversation is over?"

---

## References

[1] code.claude.com. (2026). *Claude Code changelog — December 14, 2026*. [https://code.claude.com/docs/en/changelog](https://code.claude.com/docs/en/changelog)

[2] claude.com. (2026). *Changelog — December 14, 2026*. [https://claude.com/changelog](https://claude.com/changelog)

[3] claude.com. (2026). *Make your own phone widgets with Claude*. [https://claude.com/resources/articles/make-widgets](https://claude.com/resources/articles/make-widgets)

[4] 9to5mac.com. (2026). *Claude can now make custom iPhone Home Screen widgets*. [https://9to5mac.com/2026/12/14/claude-custom-iphone-home-screen-widgets/](https://9to5mac.com/2026/12/14/claude-custom-iphone-home-screen-widgets/)

[5] testingcatalog.com. (2026). *Claude builds custom Home Screen widgets on iOS and Android*. [https://www.testingcatalog.com/claude-builds-custom-home-screen-widgets-on-ios-and-android/](https://www.testingcatalog.com/claude-builds-custom-home-screen-widgets-on-ios-and-android/)

[6] unite.ai. (2026). *Anthropic Launches Auto Model Router in Beta for Claude Enterprise*. [https://www.unite.ai/anthropic-launches-auto-model-router-in-beta-for-claude-enterprise/](https://www.unite.ai/anthropic-launches-auto-model-router-in-beta-for-claude-enterprise/)

[7] tokenpost.com. (2026). *Anthropic Adds Auto Model Router to Claude Enterprise in Beta*. [https://www.tokenpost.com/news/technology/74700](https://www.tokenpost.com/news/technology/74700)

[8] datastudios.org. (2026). *Claude Enterprise Auto router picks Haiku, Sonnet or Opus 5.5 per chat*. [https://www.datastudios.org/post/claude-enterprise-auto-model-router-haiku-sonnet-opus-5-5](https://www.datastudios.org/post/claude-enterprise-auto-model-router-haiku-sonnet-opus-5-5)

[9] beri.net. (2026). *Your Claude Enterprise Auto Router Can Override Effort Limits*. [https://www.beri.net/article/claude-enterprise-auto-model-router-beta-haiku-sonnet-opus-5-5-overrides-model-limits-28-day-retention-no-zdr-hipaa-cmek-no-claude-code-admin-pilot-checklist](https://www.beri.net/article/claude-enterprise-auto-model-router-beta-haiku-sonnet-opus-5-5-overrides-model-limits-28-day-retention-no-zdr-hipaa-cmek-no-claude-code-admin-pilot-checklist)

[10] blog.mean.ceo. (2026). *Claude Design News — December 2026*. [https://blog.mean.ceo/claude-design-news-december-2026/](https://blog.mean.ceo/claude-design-news-december-2026/)

[11] help.openai.com. (2026). *ChatGPT release notes — December 14, 2026*. [https://help.openai.com/en/articles/6825453-chatgpt-release-notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)

[12] cryptobriefing.com. (2026). *OpenAI merges Chat and Work into one ChatGPT experience for Pro users*. [https://cryptobriefing.com/openai-merges-chat-work-chatgpt-pro/](https://cryptobriefing.com/openai-merges-chat-work-chatgpt-pro/)

[13] digitaltrends.com. (2026). *ChatGPT is combining Chat and Work so you won't need to switch tabs anymore*. [https://www.digitaltrends.com/computing/chatgpt-is-combining-chat-and-work-so-you-wont-need-to-switch-tabs-anymore/](https://www.digitaltrends.com/computing/chatgpt-is-combining-chat-and-work-so-you-wont-need-to-switch-tabs-anymore/)

[14] openai.com. (2026). *Meet Skydive*. [https://openai.com/index/meet-skydive/](https://openai.com/index/meet-skydive/)

[15] macrumors.com. (2026). *OpenAI Launches Skydive for Real-Time Mac Control in ChatGPT*. [https://www.macrumors.com/2026/12/14/openai-skydive-real-time-mac-control/](https://www.macrumors.com/2026/12/14/openai-skydive-real-time-mac-control/)

[16] siliconangle.com. (2026). *OpenAI launches Skydive, a faster real-time way for ChatGPT to operate a Mac*. [https://siliconangle.com/2026/12/14/openai-launches-skydive-a-faster-real-time-way-for-chatgpt-to-operate-a-mac/](https://siliconangle.com/2026/12/14/openai-launches-skydive-a-faster-real-time-way-for-chatgpt-to-operate-a-mac/)

[17] 9to5mac.com. (2026). *OpenAI launches Skydive, a new way to control your Mac by voice with ChatGPT*. [https://9to5mac.com/2026/12/14/openai-launches-skydive-a-new-way-to-control-your-mac-by-voice-with-chatgpt/](https://9to5mac.com/2026/12/14/openai-launches-skydive-a-new-way-to-control-your-mac-by-voice-with-chatgpt/)

[18] community.openai.com. (2026). *Meet Skydive: Use your computer at the speed of thought*. [https://community.openai.com/t/meet-skydive-use-your-computer-at-the-speed-of-thought/1431315](https://community.openai.com/t/meet-skydive-use-your-computer-at-the-speed-of-thought/1431315)

[19] thedeepview.com. (2026). *OpenAI's Skydive shifts how we interact with AI*. [https://www.thedeepview.com/articles/openai-s-skydive-shifts-how-we-interact-with-ai](https://www.thedeepview.com/articles/openai-s-skydive-shifts-how-we-interact-with-ai)

[20] winbuzzer.com. (2026). *Google's New Gemini Agent Keeps Chats, Errands and Alerts in One Thread*. [https://winbuzzer.com/2026/12/14/googles-new-gemini-agent-keeps-chats-errands-and-alerts-in-one-thread-xcxwbn/](https://winbuzzer.com/2026/12/14/googles-new-gemini-agent-keeps-chats-errands-and-alerts-in-one-thread-xcxwbn/)

[21] androidcentral.com. (2026). *Google's new Gemini Agent handles your errands for free*. [https://www.androidcentral.com/apps-software/ai/googles-new-gemini-agent-handles-your-errands-for-free-and-its-coming-for-chatgpt-and-claude](https://www.androidcentral.com/apps-software/ai/googles-new-gemini-agent-handles-your-errands-for-free-and-its-coming-for-chatgpt-and-claude)

[22] tech-ish.com. (2026). *Google's new Gemini agent runs your errands from one long chat, and it's free*. [https://tech-ish.com/2026/12/14/google-gemini-agent-launch-free/](https://tech-ish.com/2026/12/14/google-gemini-agent-launch-free/)

[23] explainx.ai. (2026). *Gemini Agent Tab: What Changed, Who Gets It (Dec 2026)*. [https://explainx.ai/blog/gemini-agent-tab-continuous-conversation-us-canada-australia-south-korea-december-2026](https://explainx.ai/blog/gemini-agent-tab-continuous-conversation-us-canada-australia-south-korea-december-2026)

[24] opentools.ai. (2026). *Google's free Gemini agent is here: what it can do, where it works and how to turn it on*. [https://opentools.ai/news/google-gemini-agent-free-agent-tab-countries-what-it-can-do-how-to-use-guide](https://opentools.ai/news/google-gemini-agent-free-agent-tab-countries-what-it-can-do-how-to-use-guide)

[25] m365admin.handsontek.net. (2026). *Microsoft Copilot Code is now rolling out*. [https://m365admin.handsontek.net/microsoft-copilot-code-now-rolling/](https://m365admin.handsontek.net/microsoft-copilot-code-now-rolling/)

[26] news.microsoft.com. (2026). *Microsoft Ignite 2026 Book of News*. [https://news.microsoft.com/events/ignite/2026/book-of-news/](https://news.microsoft.com/events/ignite/2026/book-of-news/)

[27] mwpro.co.uk. (2026). *MC1587361: Microsoft Copilot Code Reaches GA*. [https://mwpro.co.uk/blog/2026/12/11/mc1587361-microsoft-copilot-code-reaches-general-availability-and-adds-code-specific-admin-controls/](https://mwpro.co.uk/blog/2026/12/11/mc1587361-microsoft-copilot-code-reaches-general-availability-and-adds-code-specific-admin-controls/)

[28] empowering.cloud. (2026). *Microsoft 365 Copilot & Teams: 2026 in Review, 2027 Ahead*. [https://empowering.cloud/microsoft-365-enterprise-update-december-2026/](https://empowering.cloud/microsoft-365-enterprise-update-december-2026/)

[29] makeuseof.com. (2026). *Windows 11's December Patch Tuesday update finally lets you remap the Copilot key*. [https://www.makeuseof.com/windows-11s-december-patch-tuesday-update-remap-copilot-key/](https://www.makeuseof.com/windows-11s-december-patch-tuesday-update-remap-copilot-key/)

[30] designtaxi.com. (2026). *Is Microsoft 365 / Copilot down? December 15, 2026*. [https://community.designtaxi.com/topic/53036-is-microsoft-365-copilot-down-december-15-2026/](https://community.designtaxi.com/topic/53036-is-microsoft-365-copilot-down-december-15-2026/)

[31] x.ai. (2026). *Grok Bot changelog*. [https://x.ai/changelog/bot](https://x.ai/changelog/bot)

[32] gradually.ai. (2026). *Grok Bot Changelog — December 2026*. [https://www.gradually.ai/en/changelogs/grok-bot/](https://www.gradually.ai/en/changelogs/grok-bot/)

[33] x.com. (2026). *SpaceXSI: Grok Bot version 1.11.2 is being prepared for release*. [https://x.com/blankspeaker/status/2131607395931718127](https://x.com/blankspeaker/status/2131607395931718127)

[34] perplexity.ai. (2026). *The Perplexity Blog — Collaboration beats routing, December 14, 2026*. [https://www.perplexity.ai/hub/blog](https://www.perplexity.ai/hub/blog)

[35] pymnts.com. (2026). *Perplexity Secures $35 Billion Valuation as It Pivots to Enterprise Work Agents*. [https://www.pymnts.com/news/artificial-intelligence/2026/perplexity-secures-35-billion-dollar-valuation-pivots-enterprise-work-agents/](https://www.pymnts.com/news/artificial-intelligence/2026/perplexity-secures-35-billion-dollar-valuation-pivots-enterprise-work-agents/)