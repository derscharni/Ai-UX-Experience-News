# UX Briefing: Model Selectors Thin Out, Agents Get Live Pages, and Copilot Lands in Windows Search

**December 08, 2026**

Good morning. The 48 hours ending December 8, 2026 are defined by four simultaneous model-lifecycle and interface-infrastructure events: **Anthropic** executing its most consequential model-selector housekeeping action of the month —

**Claude Sonnet 4.6 leaving the model selector in chat and Claude Cowork on Free, Pro, Max, and Ultra plans today, December 8, with existing chats migrating to Sonnet 5.5 as users continue them, while scheduled tasks may not switch automatically and Claude Code retains Sonnet 4.6 until December 17**

— as **OpenAI** completing its most significant interaction-anticipation advance of the window, with **Composer Predictions exiting beta on December 4** across Pro, Business, and Enterprise plans, suggesting a complete next message after each reply via Tab on desktop or Space on mobile, while also shipping **periodic sign-in controls for Enterprise admins**; **Google**'s Gemini Enterprise platform shipping its **Developer Tools Metrics dashboard to GA on December 7**, introducing a three-tab per-user and per-token observability surface for enterprise AI developer tool adoption; **Grok Bot (SpaceXAI)** shipping version **1.7.0 on December 3** — spotlighted again by the company on December 7 — making Pages editable from inline comments, pulling live connector data into dashboards on open, and adding D3 and three.js visualisation support, alongside routine-triggered saved-login access for personal bots; **Microsoft** completing its most consequential enterprise AI-access governance event of the week, with **Claude models set to become enabled by default in Microsoft Copilot for EU and EFTA tenants on December 9** — processing moving into the EU Data Boundary — while **Copilot in Windows 11 Search begins rolling out to more PCs with today's December 8 Patch Tuesday update** as an opt-in feature; and **Perplexity** shipping the **`perplexity_context` tool for its MCP server**, enabling agents to fetch and extract full Markdown content from known URLs without running a web search, backed by POST /v1/context in the Context API and live on the hosted MCP server and in `@perplexity-ai/mcp-server` 1.5.0.

---

## At a Glance: December 8 Highlights

Today's window is defined by the category simultaneously thinning its model-selector surfaces (Anthropic retiring Sonnet 4.6 from consumer plans), extending agent interaction deeper into composition (OpenAI's Composer Predictions GA), adding per-user observability dashboards to enterprise agent platforms (Gemini Enterprise), making live-data Pages editable by comment (Grok Bot 1.7.0), and routing Claude into the EU data boundary as a Copilot default (Microsoft).

| Product | Key UX Developments |
| :--- | :--- |
| **Claude** | **Claude Sonnet 4.6 leaves the model selector in chat and Claude Cowork on Free, Pro, Max, and Ultra plans on December 8, with existing chats moving to Sonnet 5.5 as users continue them, while scheduled tasks may not switch automatically and Claude Code keeps Sonnet 4.6 until December 17** — the selector retirement is the model-lifecycle UX event of the Anthropic window: users whose scheduled tasks reference Sonnet 4.6 by name must manually re-select a model before those tasks silently continue on a different one. |
| **ChatGPT** | **Composer Predictions exit beta on December 4 for Pro, Business, and Enterprise plans, suggesting a complete follow-up message after each reply in eligible Codex and ChatGPT Work threads via Tab on desktop or Space on mobile; ChatGPT Enterprise/EDU adds periodic sign-in controls on December 3, letting global admins set login frequency across ChatGPT, the API Platform, Ads, and Admin Console** — Composer Predictions GA is the interaction-anticipation advance of the OpenAI window: a system that drafts the user's next question turns the conversation from a user-led sequence into a jointly authored flow. |
| **Google Gemini** | **Gemini Enterprise's Developer Tools Metrics dashboard reaches GA on December 7 with a three-tab layout covering engagement and adoption, cost and token attribution, and per-user activity in preview — including context cache hit rates, daily token usage by type, and per-user token breakdowns with filters for user_id and location; the Gemini Enterprise Agent Platform ships a Token Misuse detector in private preview of Agent Anomaly Detection** — the developer metrics dashboard GA is the agentic-observability advance of the Google window: a per-user, per-token breakdown with cache-hit visibility is the audit surface that enterprise AI governance requires to govern cost and usage at the individual-contributor level. |
| **Microsoft Copilot** | **Claude models in Microsoft Copilot become enabled by default for EU and EFTA tenants on December 9 as processing moves into the EU Data Boundary, with the apps-only option retired; Copilot in Windows 11 Search begins rolling out to more PCs with the December 8 Patch Tuesday update as an opt-in feature with quick inline answers and a jump to the full Copilot app** — the Claude-by-default change is the enterprise-trust governance event of the Microsoft window: EU tenants whose admins have not made an explicit Anthropic selection will discover Claude enabled across all users on December 9, requiring active opt-out. |
| **Grok Bot (SpaceXAI)** | **Grok Bot 1.7.0 ships December 3 — highlighted December 7 — with Pages now editable from inline comments, live connector data loading on Page open without asking a Bot to update it, D3 and three.js support for richer charts and 3D views, Pages reaching Enterprise teams, and routines on personal unshared bots gaining access to saved logins; Grok Build tags in Slack, GitHub, Linear, and Jira switch from @Cursor to @Build on December 7** — the comment-to-edit Pages capability is the agentic-document-interaction advance of the SpaceXAI window: a user who can annotate a section of a live dashboard and have the bot revise only that spot has a human-in-the-loop editing pattern that keeps layout intact while enabling targeted steering. |
| **Perplexity** | **The Perplexity API MCP server gains a `perplexity_context` tool backed by POST /v1/context, retrieving Markdown by default from known URLs with optional HTML, links, highlights, yes/no criteria scores, and freshness controls, live on the hosted MCP server and in `@perplexity-ai/mcp-server` 1.5.0; the Perplexity Blog publishes a guide to AI watermarking on December 8** — the `perplexity_context` tool is the deterministic-retrieval advance of the Perplexity window: agents with access to a known URL no longer need to run a search to read its contents, closing the last gap between discovery and full-document retrieval within a single MCP session. |

---

## Product Highlights

### Claude / Anthropic: The Model Selector Contracts and Scheduled Tasks Become a Migration Risk

Anthropic's most consequential interaction-design event of this window is the **Claude Sonnet 4.6 model selector retirement** — the December 8 change that for the first time removes a generation-4 Sonnet model from the consumer-facing picker, compressing the available model surface toward the Sonnet 5.5 tier.



On December 8, 2026, Claude Sonnet 4.6 leaves the model selector in chat and Claude Cowork on Free, Pro, Max, and Ultra plans, including in Claude Desktop and Claude Mobile.

Nothing is deleted. From that day, Sonnet 4.6 chats start moving to Claude Sonnet 5.5 or the user's default model as they continue them.



The UX implication of a model-selector retirement is not the removal of a capability but the disruption of a contract: a user who has spent months calibrating a Sonnet 4.6-based workflow — tuning instructions, interpreting its response style, building scheduled tasks that reference it by name — has established a de facto interaction contract with that specific model. 

Anthropic itself warns: "Not every chat, task, or scheduled task will switch automatically." If users use scheduled tasks in Claude, such as a daily inbox summary, they should open each one and check which model it uses. Anthropic does not say what happens to a task that is still set to Sonnet 4.6.

 This gap — the silent continuation of a scheduled task on a different model than the one it was built for — is the trust-design failure mode that model retirements introduce: the agent keeps running, but the contract it was running under has changed without the user's explicit acknowledgment.



Until December 17, 2026, users can still select Sonnet 4.6 in the model list in Claude Code. Starting December 17, Sonnet 4.6 no longer appears in the model list.

In Claude Code, users can type `/model` in the current session and choose from the menu.

 The two-stage retirement — consumer selector on December 8, Claude Code model list on December 17 — is the interaction-design decision that most carefully separates the user populations at risk: consumer and Cowork users, whose workflows are session-based, face the change first; developers running Claude Code agents, whose workflows may be automated and harder to audit, get nine additional days to migrate. This is the same progressive-disclosure philosophy that good deprecation design requires — the most disruptive class of user gets the longest runway.

---

### ChatGPT / OpenAI: Composer Predictions Graduate and Enterprise Gets Login Cadence Controls

OpenAI's most consequential interaction-design event of this window is **Composer Predictions GA** — the December 4 release that for the first time makes next-message suggestion a stable, non-beta feature of the ChatGPT interface across Pro, Business, and Enterprise plans.



Composer Predictions are now out of beta. After a reply in a chat, users may see a suggested next message based on the current conversation. To add a suggestion to the message box, press Tab on desktop or web, or Space on mobile — users can edit it before sending or write their own message instead.

For personal ChatGPT Pro users aged 18 and older in supported regions, predictions remain available in local and SSH threads in the Codex desktop app; OpenAI is gradually expanding access to Codex cloud threads and to ChatGPT Work on desktop, web, and mobile.



The UX significance of Composer Predictions is the shift it represents in who is driving the conversation: previously, the user's input was the sole origin of each turn's prompt, making the agent a responder. 

After responding to a request, the AI can anticipate and compose the user's next message. Users can accept, modify, or ignore the suggestion.

 When an agent drafts the user's next question and the user presses Tab to accept it, the interaction pattern moves from user-initiates/agent-responds toward a jointly co-authored dialogue — a subtle but structurally significant shift in who controls the conversation's direction. The opt-out toggle ("Show predictions" in Settings → General → Composer) is the trust-design detail that makes the feature acceptable for contexts where user-directed inquiry is a requirement: a user in a legal or clinical context who cannot afford to be steered by a predicted prompt can disable the feature entirely.



ChatGPT Enterprise/EDU adds periodic sign-in controls on December 3, letting admins set login frequency across ChatGPT, the API Platform, Ads, and Admin Console. Global admins can set how often members sign in to ChatGPT, the API Platform, Ads, and Admin Console. The setting covers members whose email address is on a domain the tenant has verified.

 The UX implication of periodic sign-in controls is the session-boundary governance pattern they establish for enterprise agentic deployments: a Codex or ChatGPT Work agent that acts on behalf of an authenticated user is only as secure as the credential that authenticated that user. An admin who can set login frequency can ensure that long-running agentic sessions cannot persist indefinitely on a stale credential — the same session-hygiene principle that financial services applied to trading-system authentication, now applied to AI agents operating on company data.

---

### Google Gemini: Enterprise Developer Metrics Reach GA and a Token Misuse Detector Enters Preview

Google's most consequential interaction-design event of this window is the **Gemini Enterprise Developer Tools Metrics dashboard reaching GA on December 7** — the release that for the first time gives enterprise AI platform administrators a stable, three-tab observability surface for how their developers are using AI tools, broken down per user, per token type, and per cache interaction.



The Developer tools metrics dashboard in Gemini Enterprise is generally available with a three-tab layout to monitor AI developer tools adoption, token attribution, and per-user activity, covering cost and token attribution with total token consumption, context cache hit rates, daily token usage by token type, and quota type breakdowns.

The User details tab (in Preview) lets admins inspect per-user token usage, context cache hit rates, activity, and billable overage token breakdowns powered by Cloud Logging and Observability Analytics, with filters for user_id and location.



The UX significance of the per-user, per-token breakdown is the governance surface it creates for enterprise AI accountability: previously, an enterprise AI platform administrator could observe aggregate consumption — total tokens, total API calls — but could not easily answer the question "which user or which agent is consuming disproportionate resources, and why?" 

The dashboard also tracks project-wide active user adoption at hourly, daily, weekly, and monthly granularity, alongside daily API calls with error breakdowns and tool call metrics.

 This is the same observability pattern that cloud cost management platforms applied to compute resources — the transition from "we spent X on AI this month" to "user Y's agent is responsible for Z% of that spend and shows this cache-hit pattern" — and it is the data layer that enterprise AI governance frameworks require to function in practice.

Alongside the dashboard GA, 

Google has added a Token Misuse detector to help businesses spot when AI assistants are generating unnecessary text. The detector is enabled by default in the private preview of Agent Anomaly Detection on the Gemini Enterprise Agent Platform and is available to teams using version 2.1.0 or later of Google's Agent Development Kit.

The detector checks every session for warning signs such as a sharp rise in token use across replies; if a session looks unusual, Gemini reviews the full exchange to assess whether the assistant is doing legitimate work or generating unnecessary text.

 The pairing of the GA observability dashboard with a preview anomaly detector is the trust-design signal that most distinguishes this release: surface-level dashboards tell administrators what happened; anomaly detection tells them what should not have happened — together they form the two-layer governance architecture that agentic enterprise platforms require.

---

### Microsoft Copilot: Claude Goes Default in EU and Copilot Lands Optionally in Windows Search

Microsoft's most consequential interaction-design event of this window is not a new feature but a default-state change: **Claude models in Microsoft Copilot becoming enabled by default for EU and EFTA tenants on December 9** — the first time a non-Microsoft AI model has been default-on for a major geographic cohort of enterprise Copilot users, following the processing move into the EU Data Boundary.



Starting December 9, 2026, Claude models in Microsoft Copilot will be enabled by default for eligible EU and EFTA tenants, with data processing moved into the EU Data Boundary.

Early December 2026: Processing for Claude models in Copilot moves into the EU Data Boundary. December 9, 2026: Microsoft enables Claude models for tenants that haven't made a selection, and the option to allow them only in Copilot in Microsoft 365 apps will be retired.



The UX implication of a default-on model change is the governance-surface design challenge it creates for enterprise administrators: a Copilot tenant that previously used only Microsoft-native models will, on December 9, have Claude available to all users across Copilot experiences and Copilot Studio unless an AI Administrator has explicitly opted out. 

Administrators must review their current settings in the Microsoft 365 admin center before December 9, 2026, if they wish to opt out or restrict access, as existing configurations allowing Claude only in Microsoft 365 apps will be retired.

 The opt-out-before-the-date design — rather than opt-in-after-the-date — is the trust-design decision that most shapes this change's enterprise reception: it places the burden of model governance on administrators who do not act, rather than on those who do, inverting the usual principle that new capabilities require active enablement.

The parallel **Windows 11 Search Copilot integration** is the consumer-surface-entry advance of the Microsoft window, arriving with today's December 8 Patch Tuesday update. 

At Ignite 2026, Microsoft confirmed that Copilot is coming back after all, this time inside the new Windows Search instead of in a separate experience. The redesigned Search box is expected to reach more Windows 11 PCs with the December 8 Patch Tuesday update.

If users opt in to the Copilot experience, they can ask AI a question and get a quick answer right there in Search, then jump to the full Copilot app if they want to keep talking.

 The opt-in architecture — where Copilot answers in Search must be explicitly enabled in Settings — is the trust-design correction that the August pause of "Ask Copilot" was meant to produce: rather than replacing the Search box with an AI-first interface, the redesign embeds AI as an optional layer within a surface that users already rely on for local file and app lookup, keeping the established utility intact while adding AI access as an elective upgrade.

---

### Grok Bot (SpaceXAI): 1.7.0 Makes Pages Editable by Comment and Routines Use Saved Logins

SpaceXAI's most consequential interaction-design event of this window is **Grok Bot 1.7.0** — the December 3 release that the company highlighted again on December 7, whose changes collectively make Pages the platform's most capable persistent-document surface to date: editable from comments, fed by live connector data, and renderable with D3 and three.js visualisations.



The company's @bot account announced both on December 7, but the Grok Bot changelog shows they shipped four days earlier in version 1.7.0, together with action buttons, Enterprise availability and one rule that changes how teams should think about a shared Page: every person who opens it sees their own data from their own connected apps.

Pages can pull live data from connected apps — open a Page and the numbers are current, without asking a Bot to update it first. Add buttons to a Page that run a Bot's routines, like following up on every overdue invoice, enabling whole workflows to start from the Page already being viewed.



The comment-to-edit interaction pattern is the agentic-document-steering advance that most changes what Pages are for: previously, editing a Page's content required composing a new message in chat and describing what should change. 

Grok Bot can revise Pages from inline comments and pull current information from connected apps when a report or dashboard opens. The feature comes from the December 3 release of Grok Bot 1.7.0, which Grok highlighted again on December 7.

 Making the Page itself the editing surface — where the user annotates the section they want changed and sends all comments at once — is the same design shift that document collaboration tools made when they added inline comments to replace email-based change requests: the feedback is attached to the artifact, not described separately, eliminating the disambiguation step of "which part of the report did you mean?"



The December 3 update, version 1.7.0, gives automated tasks on a user's own unshared bot access to those saved logins.

There is an important limit in Grok's release notes: the routine can fill a saved login only on the site it belongs to, and it does not create or change the saved entry. The release describes this capability for personal bots users haven't shared, not for shared team bots.

 The scope-limiting of saved-login access to personal, unshared bots is the trust-design decision that most carefully bounds the credential-delegation surface: a team bot with access to saved logins for all members would create a shared-credential attack surface; a personal bot that fills only its owner's saved logins on only the site they belong to keeps the delegation boundary coincident with the ownership boundary.

Separately, 

Slack, GitHub, Linear, and Jira tags switched from @Cursor to @Build on December 7. The company says a rewritten Agents Window is in open beta and is three times as responsive.

 This mention-namespace migration is the agentic-integration UX event that most affects teams already using Grok Build in existing collaboration tools: a CI/CD notification or GitHub Actions bot that previously routed to @Cursor must now route to @Build, and any team documentation or webhook configuration that referenced the old handle requires updating on that date.

---

### Perplexity: The MCP Server Gets Deterministic URL Retrieval and the Blog Explains AI Watermarking

Perplexity's most consequential interaction-design event of this window is the **`perplexity_context` tool for the MCP server** — the addition that for the first time gives MCP-connected agents access to the full structured content of a known URL without routing through a search query.



The Perplexity API MCP server now includes `perplexity_context`, backed by POST /v1/context in the Context API. Pass known URLs to retrieve Markdown by default, along with optional HTML, links, query-relevant highlights, yes/no criteria scores, freshness controls (`if_modified_since`, `max_age_seconds`, `cache_only`, `snapshot_as_of`), `timeout_ms`, and page metadata.

The tool is live on the hosted MCP server and in `@perplexity-ai/mcp-server` 1.5.0.



The UX significance of `perplexity_context` is what it closes in the agentic-retrieval workflow: the existing `perplexity_search` tool discovers relevant pages; `perplexity_context` reads them. 

The tool is best for reading and extracting structured content from known URLs without running a web search.

 An agent that previously had to search to identify a document, parse the search snippet to confirm it was the right one, and then route through a separate browser-automation or fetch mechanism to read the full text can now do all three steps — identify, confirm, read — within the MCP protocol layer itself. The addition of freshness controls (`if_modified_since`, `max_age_seconds`) is the temporal-UX design detail that matters most for agentic monitoring workflows: an agent checking a regulatory filing page, a competitor pricing page, or a live documentation URL can instruct the tool to return cached content only if it has not been modified since a specific date, avoiding redundant reads while ensuring freshness when it matters.



On December 8, 2026, Perplexity published "AI watermarking: how it works and what it proves," a guide to how text, image, and video watermarks work, which AI providers use them, and how to check for them.

 This educational publication — arriving the same week that EU AI Act Article 50 obligations are universally active — is the trust-transparency design move that positions Perplexity's Legal Hub as a practitioner resource: a developer or compliance officer who needs to explain to a client why AI-generated content can or cannot be detected now has a Perplexity-authored reference that covers the full provider landscape, not just Perplexity's own implementation.

---

## The Bigger Picture: Model Selectors Thin Out, Agents Get Live Pages, and Copilot Lands in Windows Search

The 48 hours ending December 8, 2026 reveal the category operating in a register that feels less like a product sprint and more like an institutional settling-in: **the platforms are trimming their own model surfaces, hardening their governance architectures, and extending agent interaction into artifacts and operating system surfaces that were previously agent-free — all in the same window.** Claude Sonnet 4.6 leaving the selector is not a capability reduction; it is a platform choosing to manage the proliferation of model choices by reducing the selection surface for consumer users, simplifying the picker at the cost of breaking workflows pinned to deprecated model names — the exact tradeoff that every maturing software platform eventually makes. OpenAI's Composer Predictions GA and periodic sign-in controls are two expressions of the same platform-maturation thesis from opposite directions: predictions extend agent agency into the conversation's composition layer, while periodic logins extend admin governance into the agent's credential boundary — together they define the emerging dual mandate of enterprise agentic design, expanding what the agent can do while tightening who can be in that session and for how long. Google's Developer Tools Metrics dashboard GA and Token Misuse detector preview address the same underlying question that every enterprise AI governance team is asking: not "what can the agent do" but "what has it been doing, with whose tokens, and was any of it wasteful?" Grok Bot 1.7.0's comment-to-edit Pages, live-data loading, and D3/three.js visualisations are the agentic document surface finally catching up to what project-management and BI tools established years ago: a live artifact that updates on open, can be annotated for revision, and renders data as interaction rather than as static text. And the two Microsoft events — Claude going default-on for EU tenants and Copilot landing optionally in Windows Search — represent the same theme at different scales: in the enterprise, an AI model becoming a default changes the governance work that administrators must do; in the consumer OS, an AI assistant becoming an opt-in feature changes the discovery work that users must do. What connects all five threads is a single design conclusion: the ambient-agent category's current phase is not about reaching new surfaces but about making every surface it already occupies — model selectors, conversation composers, enterprise dashboards, persistent documents, and operating system search boxes — governed, legible, and trustworthy enough to run without constant human supervision.

---

## References

[1] claude.com. (2026). *Claude Sonnet 4.6 leaves the model selector December 8*. [https://claude.com/changelog/claude-sonnet-4-6-leaves-the-model-selector](https://claude.com/changelog/claude-sonnet-4-6-leaves-the-model-selector)

[2] support.claude.com. (2026). *Claude Sonnet 4.6 is leaving the model selector and model list*. [https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector)

[3] notebookcheck.net. (2026). *Claude drops Sonnet 4.6 today: What happens to your chats and tasks*. [https://www.notebookcheck.net/Claude-drops-Sonnet-4-6-today-What-happens-to-your-chats-and-tasks.1471613.0.html](https://www.notebookcheck.net/Claude-drops-Sonnet-4-6-today-What-happens-to-your-chats-and-tasks.1471613.0.html)

[4] digitalapplied.com. (2026). *Claude Deadlines This December: What Closes and When*. [https://www.digitalapplied.com/blog/claude-december-deadlines-sonnet-4-6-design-fast-mode](https://www.digitalapplied.com/blog/claude-december-deadlines-sonnet-4-6-design-fast-mode)

[5] mezha.net. (2026). *Anthropic removes Sonnet 4.6 from Claude's model selector*. [https://mezha.net/eng/news/mezha-3237ceab4c87a2446714ed4d_anthropic_removes_sonnet](https://mezha.net/eng/news/mezha-3237ceab4c87a2446714ed4d_anthropic_removes_sonnet)

[6] releasebot.io. (2026). *Claude Updates by Anthropic — December 2026*. [https://releasebot.io/updates/anthropic/claude](https://releasebot.io/updates/anthropic/claude)

[7] help.openai.com. (2026). *ChatGPT release notes*. [https://help.openai.com/en/articles/6825453-chatgpt-release-notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)

[8] help.openai.com. (2026). *ChatGPT Enterprise and Edu release notes*. [https://help.openai.com/en/articles/10128477-chatgpt-enterprise-and-edu-release-notes](https://help.openai.com/en/articles/10128477-chatgpt-enterprise-and-edu-release-notes)

[9] releasebot.io. (2026). *ChatGPT Updates by OpenAI — December 2026*. [https://releasebot.io/updates/openai/chatgpt](https://releasebot.io/updates/openai/chatgpt)

[10] themyersreport.substack.com. (2026). *ChatGPT Predicts Your Next Prompt. Who Directs the Conversation?* [https://themyersreport.substack.com/p/chatgpt-predicts-your-next-prompt](https://themyersreport.substack.com/p/chatgpt-predicts-your-next-prompt)

[11] neoteo.com. (2026). *Codex and ChatGPT Work Composer predictions: what they suggest and who gets them*. [https://www.neoteo.com/en/codex-and-chatgpt-work-composer-predictions-what-they-suggest-and-who-gets-them](https://www.neoteo.com/en/codex-and-chatgpt-work-composer-predictions-what-they-suggest-and-who-gets-them)

[12] help.openai.com. (2026). *Managing your tenant in Admin Console*. [https://help.openai.com/en/articles/12289294-managing-your-tenant-in-admin-console](https://help.openai.com/en/articles/12289294-managing-your-tenant-in-admin-console)

[13] docs.cloud.google.com. (2026). *Gemini Enterprise release notes*. [https://docs.cloud.google.com/gemini/enterprise/docs/release-notes](https://docs.cloud.google.com/gemini/enterprise/docs/release-notes)

[14] helpnetsecurity.com. (2026). *Google previews a tool to catch AI assistants running up your bills*. [https://www.helpnetsecurity.com/2026/12/07/google-token-misuse-detector-tool/](https://www.helpnetsecurity.com/2026/12/07/google-token-misuse-detector-tool/)

[15] releasebot.io. (2026). *Gemini API Updates by Google — December 2026*. [https://releasebot.io/updates/google/gemini-api](https://releasebot.io/updates/google/gemini-api)

[16] m365admin.handsontek.net. (2026). *Action may be required: Claude models in Copilot are coming into the EU Data Boundary and will be enabled by default*. [https://m365admin.handsontek.net/action-may-required-claude-models-copilot-coming-eu-data-boundary-will-enabled-default/](https://m365admin.handsontek.net/action-may-required-claude-models-copilot-coming-eu-data-boundary-will-enabled-default/)

[17] changepilot.cloud. (2026). *Microsoft 365 December 2026 Updates: Claude by default, UBB & Credits*. [https://changepilot.cloud/blog/december-2026-microsoft-365-updates-claude-copilot-teams](https://changepilot.cloud/blog/december-2026-microsoft-365-updates-claude-copilot-teams)

[18] msmessagecenter.com. (2026). *MC1546438: Action may be required: Claude models in Copilot are coming into the EU Data Boundary and will be enabled by default*. [https://msmessagecenter.com/MC1546438/](https://msmessagecenter.com/MC1546438/)

[19] windowslatest.com. (2026). *"Nobody loves Copilot", but Microsoft is still putting it inside Windows 11's taskbar Search before the year ends*. [https://www.windowslatest.com/2026/12/03/nobody-loves-copilot-but-microsoft-is-still-putting-it-inside-windows-11s-taskbar-search-before-the-year-ends-only-for-those-who-opt-in/](https://www.windowslatest.com/2026/12/03/nobody-loves-copilot-but-microsoft-is-still-putting-it-inside-windows-11s-taskbar-search-before-the-year-ends-only-for-those-who-opt-in/)

[20] windowsforum.com. (2026). *Windows 11 Search Adds Opt-In Copilot Answers, With IT Policy Controls*. [https://windowsforum.com/news/windows-11-search-adds-opt-in-copilot-answers-with-it-policy-controls.455094/](https://windowsforum.com/news/windows-11-search-adds-opt-in-copilot-answers-with-it-policy-controls.455094/)

[21] grok.com. (2026). *Grok Bot changelog*. [https://grok.com/product/bot/changelog](https://grok.com/product/bot/changelog)

[22] i10x.ai. (2026). *Grok Bot Pages Now Edit From Comments and Show Each Viewer Their Own Live Data*. [https://i10x.ai/news/grok-bot-pages-comment-edits-live-connector-data-per-viewer](https://i10x.ai/news/grok-bot-pages-comment-edits-live-connector-data-per-viewer)

[23] teslanorth.com. (2026). *Grok Bot Can Now Edit Pages Right From Your Comments*. [https://teslanorth.com/2026/12/08/grok-bot-can-now-edit-pages-right-from-your-comments/](https://teslanorth.com/2026/12/08/grok-bot-can-now-edit-pages-right-from-your-comments/)

[24] teslanorth.com. (2026). *Grok Bot 1.7.0 Lets Routines Use Saved Logins*. [https://teslanorth.com/2026/12/03/grok-bot-routines-saved-logins/](https://teslanorth.com/2026/12/03/grok-bot-routines-saved-logins/)

[25] ventureatlas.org. (2026). *xAI — Company Profile, Milestones & Funding*. [https://www.ventureatlas.org/company/xai](https://www.ventureatlas.org/company/xai)

[26] docs.perplexity.ai. (2026). *Changelog — Perplexity*. [https://docs.perplexity.ai/docs/resources/changelog](https://docs.perplexity.ai/docs/resources/changelog)

[27] docs.perplexity.ai. (2026). *Perplexity API MCP Server*. [https://docs.perplexity.ai/docs/getting-started/integrations/mcp-server](https://docs.perplexity.ai/docs/getting-started/integrations/mcp-server)

[28] releases.sh. (2026). *Perplexity Release Notes & Changelog — December 2026*. [https://releases.sh/perplexity](https://releases.sh/perplexity)

[29] perplexity.ai. (2026). *AI watermarking: how it works and what it proves*. [https://www.perplexity.ai/hub/blog](https://www.perplexity.ai/hub/blog)