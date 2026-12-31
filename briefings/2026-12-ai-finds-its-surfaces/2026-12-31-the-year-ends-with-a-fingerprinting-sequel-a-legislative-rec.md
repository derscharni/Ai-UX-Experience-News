# UX Briefing: The Year Ends With a Fingerprinting Sequel, a Legislative Reckoning, and an Agent Everywhere

**December 31, 2026**

Good morning — and welcome to the last briefing of 2026. The 48 hours ending December 31, 2026 are defined by a category whose trust crisis is deepening even as its agentic ambitions reach their most expansive point of the year: **Anthropic** entering New Year's Eve with a third wave of fingerprinting scrutiny — the Sift third-party script confirmed still active in the latest Claude Desktop builds, running even when users are logged out, while a researcher on December 31 claims Sift sent private chat titles to an outside company, an allegation Anthropic has not addressed — alongside the final removal of the in-house **Glistening Summit** module from version 20.10192.1; **Google** completing the year-end rollout of its **December Gemini Drops**, including the globally free **Gemini Live** background-task upgrade that keeps running after the user hangs up, and the expanded **Gemini agent** tab with its proactive morning-briefing pattern — while a hacked model-code breach from the Christmas window continues to cast a shadow; **Microsoft Copilot** crossing its **December 31 migration deadline** at midnight tonight, after which personal users who have not signed into the new unified app permanently lose eligible content, alongside **Cowork's browser-on-by-default** rollout completing for Frontier tenants; **SpaceXAI** closing the year with the most consequential interaction-design signal of its December arc — not a build update but the naming and limited beta opening of **Grok 5**, with new code shipping to Grok Bot to prepare its tone and persona for the next model; **Perplexity** completing the **pplx-embed-v2-context** and **Code Mode** platform hardening as model-agnostic infrastructure for 2027; and the **California AB 1609 human-handoff law** taking effect at midnight — the most significant external trust-design mandate the AI category has faced, requiring every major customer-service chatbot operator to disclose its bot status and provide a human within 15 minutes on request.

---

## At a Glance: December 31 Highlights

Today's window is defined by the category closing the year simultaneously at peak agentic ambition and peak trust-design crisis: a platform's fingerprinting saga enters its third act, the year's most consequential AI-transparency law takes effect tonight, and Google's most significant consumer-agent UX architecture completes its global rollout.

| Product | Key UX Developments |
| :--- | :--- |
| **Claude** | 

On December 31, a researcher posting on X claimed Sift sent private chat titles and a device fingerprint to an outside company

; 

Glistening Summit is confirmed removed in version 20.10192.1 on December 30, while Sift remains in the app.

 |
| **ChatGPT** | 

ChatGPT for Financial Services now includes tools for screening companies and working with financial documents directly from the inbox, powered by GPT-6.3 Astra with stronger financial reasoning, Company Screeners, and earnings call tools.

 |
| **Google Gemini** | 

On December 30, Google released the December 2026 edition of Gemini Drops, introducing 12 additions including the Gemini agent, Gemini Live agent upgrade, free rollout of Task across 190 countries, Nano Banana 3, Gemini Helium, Intelligent Eyewear, enhanced macOS and Windows apps, expanded App Integration, phone delegation, voice speed adjustment, and Import memory into Gemini.

 |
| **Microsoft Copilot** | 

The December 31 migration deadline arrives: users who do not sign in to the updated Copilot app by December 31, 2026 will lose the ability to migrate any content that has not yet been transferred from the legacy experience

; 

browser use is now enabled by default in Copilot Cowork, completing its Frontier rollout.

 |
| **Grok (SpaceXAI)** | 

On December 31, Musk said the Grok 5 beta is open to a select number of users, with no public release date yet

; 

xAI's code updates reference Grok 4.8 by name and introduce a new tone setting called "grok48FriendlyCoworkerTone" listing three model families.

 |
| **Perplexity** | 

Perplexity API deprecated the 30-minute prompt cache TTL option on Anthropic models in favor of 5-minute and 1-hour options

; 

Perplexity's December 22 launch arc — including Perplexity for Engineering, Gemini Helium, Office editing, and the Hydra 1 Flash open-weight model — settles into full availability.

 |
| **Regulatory** | 

California's AB 1609, signed September 28, 2026 and effective January 1, 2027, requires private businesses with more than $500 million in annual gross revenue offering customer-service chatbots to disclose when service is provided by a chatbot, provide a simple way to request a human agent, and make a good-faith effort to connect the customer within 15 minutes or schedule a specific appointment within one business day.

 |

---

## Product Highlights

### Claude / Anthropic: The Fingerprinting Saga Enters Its Third Act

Anthropic closes 2026 with its trust-design reputation at its lowest point of the year — not because of a new disclosure but because the absence of one is now the story. The December 31 window adds two structurally new elements to the Umber Finch saga: a Sift-saw-chat-titles allegation and a confirmed residual-Sift presence that the latest desktop releases have not addressed.



The Sift script ran in the background whether or not anyone was logged in, and could send roughly 77 to 78 data fields including screen and audio fingerprints, still running as of December 30.

 The fact that Sift operates pre-login is a trust-design category violation distinct from anything Umber Finch or Glistening Summit represented: an agent platform that collects device fingerprints before the user has authenticated has disconnected its collection surface entirely from its consent surface, since there is no consent mechanism available to a user who has not yet signed in. 

A researcher says Claude's desktop app sent private chat titles and a fingerprint of his computer to an outside company, Sift, without his knowledge.

As of December 31, 2026, the specific allegation about private conversation titles remains unverified.

 Whether or not this claim is ultimately confirmed, its emergence on the final day of the year represents a new vector of concern: the question is no longer only what device attributes Anthropic's own systems collected, but whether a third-party fraud-detection company received content-adjacent signals — chat titles — that cross the boundary between device telemetry and conversation metadata. 

The disclosures complicate Anthropic's account: the company lists Sift under fraud and abuse detection, but the Sift script loads from an anthropic.com address, and its cookie list includes Sift's 13-month identifier as a cookie that cannot be refused — and the privacy policy does not mention Sift.



Meanwhile, the Glistening Summit thread reaches its technical resolution. 

Glistening Summit looks switched off, and Anthropic has already removed it from newer desktop builds; version 20.10192.1 on December 30 drops Glistening Summit from the Windows and macOS apps completely, while Sift remains.

While Umber Finch resided in the native app.asar file, Glistening Summit was discovered in the app's web layer, specifically within ion-dist.asar and browser local storage

 — a structurally different location, embedded in the web rendering layer rather than the native application layer, which means it was accessible from a different attack surface and operated under different execution conditions. 

The discovery of sequentially named modules like Glistening Summit and Sift suggests a systemic infrastructure for device monitoring that has not been transparently disclosed to the general user base.

 That is the trust-design conclusion that is unavoidable as 2026 closes: Anthropic did not ship a fingerprinter. It shipped a fingerprinting infrastructure, with named, versioned, separately deployable modules, none of which appeared in its privacy policy before researchers reverse-engineered them. The UX implication for every Claude Desktop user is a platform whose transparency guarantee now has a formally documented gap between its stated privacy commitments and its shipped binary contents.

---

### Google Gemini: The December Drops Complete the Most Consequential Agent-Surface Expansion of the Year

Google's most consequential interaction-design event of this window is the **December 2026 Gemini Drops** — the December 30 release package that completes the most ambitious month of Google's consumer agentic surface expansion, bundling 12 new interaction-design features into a single end-of-year deployment.



A new AI assistant feature, the Gemini agent, has arrived to handle daily tasks and schedule management on the user's behalf; Gemini Live has evolved from a simple question-answering assistant into an agent that can actively execute tasks.

 These two features — the Gemini agent tab and the Gemini Live upgrade — represent different points on the same interaction-design spectrum: the agent tab is the deliberate-delegation surface, where users consciously assign standing work to a persistent agent in a dedicated tab; the Live upgrade is the ambient-capture surface, where tasks can be initiated mid-voice-conversation and then continue after the call ends. 

Before the upgrade, to get Gemini to do something, you had to stop the conversation and wait for it to finish; now you can ask Gemini to find a restaurant, write an email, set a calendar reminder, and keep talking about something else, with new instructions able to interrupt it without stopping its other work.

 The UX shift from stop-and-wait to interrupt-and-continue is significant: it converts Gemini Live from a synchronous voice tool into an asynchronous task-management surface, the same temporal-UX pattern that Claude's background tasks and Perplexity's Engineering Teammates represent, arriving here in a free, globally available voice modality.

The trust-design architecture accompanying the Gemini agent's proactive patterns is worth examining. 

When calling a business, the agent identifies itself as an AI and gives the user a call transcript; while browsing, Gemini also identifies itself so website operators can tell agent traffic from human visitors.

 This dual-disclosure design — the agent identifies itself to both the human operator it is calling and the websites it is visiting — is a form of ambient transparency that extends beyond the user-facing surface to the external parties the agent interacts with on the user's behalf. The pattern is architecturally interesting because it preemptively solves a trust problem that neither OpenAI's Skydive nor Microsoft Cowork has publicly addressed: what happens when an agent acts in the user's name across external services that have no awareness they are dealing with an agent. 

Gemini Live can now run several voice requests at once and finish them after the session ends; an activity manager and permission prompts keep users in control while Gemini works in the background.

 The activity manager is the oversight UI that makes post-session background work governable — without a surface that shows what Gemini did after the user hung up, the background-task architecture would be a trust-design liability rather than a capability advance.

---

### Microsoft Copilot: The Migration Deadline Arrives and Browser-Default Changes the Delegation Footprint

Microsoft's most consequential interaction-design event of this window is not a new feature but a forced discontinuity: **the December 31 Copilot migration deadline** arrives tonight, the moment at which the gap between users who acted and users who did not closes permanently.



The rollout is phased: first, users are prompted to sign in to the new app; second, legacy content is migrated to OneDrive and converted to Copilot Pages; third, deprecated features are disabled.

 The phased architecture is a trust-design decision: Microsoft chose a consent-first migration (sign in to trigger migration) over an automatic migration (move everything, then notify users). This approach preserves user agency at the cost of content loss for users who miss the deadline — a design tradeoff that prioritises explicit opt-in over protection of passive users' data. 

Group chat threads, podcasts, and Deep Research content will not carry forward after August 18, 2026; Copilot on Samsung and LG TVs was retired on December 1, 2026; and Copilot Tasks for personal accounts will move to the Cowork preview, a premium feature that requires a Microsoft 365 Premium or Pro subscription.

 The elevation of Copilot Tasks to a premium subscription tier is the agentic-workflow governance decision embedded in this migration: users who relied on Tasks under a free personal account will discover tonight that the feature they delegated recurring work to is now behind a paywall.

The parallel **Copilot Cowork browser-on-by-default** rollout completes for Frontier tenants this window — a default-change with significant agentic footprint implications. 

Copilot Cowork, which carries out multi-step tasks for a person, will be able to use websites on their behalf, including sites they are already signed in to — this is on by default, and Cowork asks for approval before a payment or a post.

 The trust-design detail that most directly shapes enterprise deployment is the signed-in-session inheritance: 

browser use in Cowork will be on by default so tasks can research and act on websites straight away; because Cowork uses the user's own sign-ins, this touches everything employees can reach through the browser — client portals, ad accounts, and the website CMS.

 This is the credential-delegation problem in its most ambient form: an agent that inherits the user's browser session does not need explicit credential-sharing — it inherits access to every authenticated service the employee visits. 

Users see a one-time consent notice before Cowork first uses the browser

 — a consent architecture that is structurally a single-gate approval for an ongoing delegation relationship, the same pattern that the December 30 GitHub Copilot remote-session-open-by-default setting raised in the IDE surface.

---

### Grok (SpaceXAI): Grok 5 Names Itself and Grok Bot Gets Its Persona for the Handoff

SpaceXAI's most consequential interaction-design event of this window is not a build release but a **model-naming and tone-design signal**: the simultaneous emergence of the Grok 5 name, a limited beta opening, and new Grok Bot code shipping persona and tone rules specifically tagged to the Grok 4.8 / Grok 5 transition.



On December 31, Musk said the Grok 5 beta is open to a select number of users, with no public release date yet.

Musk framed the release as a feedback round, writing that xAI opened usage "to a select number of users for feedback on what rough edges still need to be addressed."

 The UX implication of a feedback-round beta is a specific interaction-design signal: the platform is treating this as a refinement exercise, not a capability announcement, which means the interaction patterns, tone, and edge-case behaviours of Grok 5 are actively being shaped right now by a small group of users whose sessions are functioning as a controlled trust-calibration exercise. 

There is still no xAI launch post, model card, pricing, API listing, or date for wider access — Grok 4.7 remains the newest public model.

 The documentation gap here is itself an interaction-design signal: users who encounter Grok 5 in the beta have no reference material with which to calibrate their expectations of its behaviour, trust boundaries, or capability limits.

The **Grok Bot tone-preparation** shipping on December 31 is the more practically consequential interaction-design event for users of the existing platform. 

xAI is gearing up to bring Grok 4.8 to Grok Bot, with code updates referencing the upcoming model by name alongside a new directive; one shared screenshot shows a Grok Bot setting named "grok48FriendlyCoworkerTone," and the same screenshot includes tone instructions directing the assistant to stay calm and kind, include a brief line of sympathy in response to tense messages, and avoid saying "ugh."

 The friendly-coworker persona direction is a trust-design choice with specific implications for how Grok Bot handles high-stakes agentic delegation: a "coworker" framing positions the agent as a peer rather than a subordinate tool, which shapes how users calibrate authority, escalation, and disagreement. 

Grok Bot's standing-instruction architecture also allows users to give a Bot instructions for the messages it starts on its own — what to raise, what to skip, how often to write, and the tone — with a helper sending a short progress update instead of staying quiet when it keeps working in the background.

 The standing-instruction pattern is the most consequential temporal-UX advance in the Grok Bot December arc: a user who has configured what Grok Bot raises, skips, and when it checks in has effectively designed the agent's proactivity profile — the same interaction-design primitives that Perplexity's Engineering Teammates make explicit in their SDLC context.

---

### Perplexity: Code Mode Hardens and the Orchestrator API Closes the Year on Stability

Perplexity's most consequential interaction-design event in the final 48-hour window is not a new feature launch but a **platform-hardening arc**: the deprecation of the 30-minute Anthropic prompt-cache TTL, the stabilisation of Code Mode across effort levels, and the full availability confirmation for the December 22 Engineering Teammates launch.



Perplexity API deprecated the 30-minute prompt cache TTL option on Anthropic models in favor of 5-minute and 1-hour options; requests specifying prompt_cache_options on Anthropic models now receive ttl: 5m.

 The UX implication of a cache-TTL architecture change is specifically felt in long-running agentic workflows: a 30-minute TTL was optimised for single-session, human-paced interactions; the new 5-minute and 1-hour poles are optimised for two distinct agentic patterns — burst-then-discard (5-minute for short Code Mode tasks where context freshness matters more than cost) and deep-research persistence (1-hour for Engineering Teammates monitoring CI pipelines over extended time windows). The elimination of the middle option is a workflow-design constraint that forces agent builders to declare which pattern they are building for. 

The xhigh effort level now selects xhigh@2026-12-01.0 and the ultra effort level now selects ultra@2026-12-01.0, with a note to pin the earlier version to keep direct tool calls.

 The pinning-for-direct-tool-calls instruction is the trust-design detail for production agent deployments: Code Mode's default routing now goes through a planning layer rather than issuing direct tool calls, and developers who need deterministic tool-call behaviour in auditable workflows must explicitly opt out of the planning layer.



Perplexity's December 22 launch — including Perplexity for Engineering, Gemini Helium, editing in Google Workspace and Microsoft Office, and the open-weight Hydra 1 Flash model — settles into full availability this window.

 The year-end stabilisation of a 12-Teammate SDLC agent suite, a model-agnostic Code Mode harness, an open-weight model, and an MCP-native context-retrieval tool represents the most comprehensive agentic product surface Perplexity has ever shipped, arriving in the final ten days of the year. The design implication for 2027 is the question it leaves open: each of these surfaces — the Engineering Teammates, the Orchestrator API, the Code Mode harness — was designed to be model-agnostic, meaning the platform's value proposition is the workflow layer, not the model layer. That is a deliberately different trust relationship than Claude Code or Grok Build offer, and it will be tested next year by whether enterprise engineering teams adopt harness-first delegation as readily as model-first delegation.

---

### Regulatory: California AB 1609 Redraws the Human-Handoff Design Contract at Midnight

The most consequential trust-design event of December 31, 2026 may not be a product release at all. 

California's AB 1609, signed by Governor Newsom on September 28, 2026 and effective January 1, 2027, requires private businesses with more than $500 million in annual gross revenue that offer customer-service chatbots to California customers to disclose when service is provided by a chatbot, provide a simple way to request a human agent, and make a good-faith effort to connect the customer within 15 minutes or schedule a specific appointment within one business day.



This is the most direct external imposition on AI agent interaction design that the category has faced: not a voluntary design principle or a platform policy, but a legally enforceable architecture requirement that specifies the interaction pattern — disclose, offer escape, deliver human — at law. The 15-minute commitment window is the temporal-UX constraint that most directly changes how enterprise agent deployments must be designed: a Cowork task, a Perplexity Teammate, or a ChatGPT Financial Services workflow that handles customer-facing communication for a qualifying California business now needs a human-handoff path that can be accessed on demand and fulfilled within 15 minutes. The law does not ban agentic customer service. 

It does not ban AI customer service; it treats the human handoff as a designed stage of the customer journey.

 That framing is exactly the interaction-design principle this briefing has been tracking all December: consent gates, approval prompts, and human-at-the-merge-gate patterns are not obstacles to agentic workflows — they are the trust infrastructure that makes agentic workflows governable. California AB 1609 is the first law to mandate that infrastructure at the customer-service layer, and it takes effect in hours.

---

## The Bigger Picture: The Year Ends With a Fingerprinting Sequel, a Legislative Reckoning, and an Agent Everywhere

December 31, 2026 is a window that the category will process for some time. The Anthropic fingerprinting saga — now entering its fourth named module across four platform layers (native app, web layer, third-party script, chat-title allegation) — arrives on the same day as the most significant AI transparency law the category has yet faced, and both arrive while Google is completing the year's most ambitious consumer-agentic surface expansion: a free, globally available, voice-initiated, background-running, identity-disclosing agent that keeps working after the user hangs up, with an activity manager so users can see what it did. The juxtaposition is not accidental — it is the year's defining structural tension made visible in a single 48-hour window. The platforms that have invested the most in agentic transparency tooling (per-subagent viewports, activity managers, approval prompts, standing-instruction configuration) are in many cases the same platforms whose platform-side collection practices have been the least transparent (fingerprinting infrastructure with no privacy-policy disclosure, browser-on-by-default without prominent user-facing notification, chat-history expiration without bulk-export paths). California AB 1609 is the first legal intervention that closes the gap between voluntary trust design and mandatory trust design — and it arrives exactly as the category is shipping its most capable ambient agents yet: Gemini Live running tasks after the call ends, Cowork browsing authenticated sessions without per-action consent, Grok Bot checking in proactively on standing-instruction schedules. The category enters 2027 with more agentic surface, more regulatory obligation, and the same unresolved question it carried into 2026: whether the trust architecture the platforms design for users is as robust as the trust architecture the users assume they are getting.

---

## References

[1] notebookcheck.net. (2026). *Glistening Summit and Sift fingerprinters found in Claude after Umber Finch removal*. [https://www.notebookcheck.net/Glistening-Summit-and-Sift-fingerprinters-found-in-Claude-after-Umber-Finch-removal.1491946.0.html](https://www.notebookcheck.net/Glistening-Summit-and-Sift-fingerprinters-found-in-Claude-after-Umber-Finch-removal.1491946.0.html)

[2] cryptobriefing.com. (2026). *Users find two more device fingerprinting tools in Claude Desktop*. [https://cryptobriefing.com/claude-desktop-device-fingerprinting-tools/](https://cryptobriefing.com/claude-desktop-device-fingerprinting-tools/)

[3] thefactum.ai. (2026). *Anthropic Claude desktop app retained two fingerprinting tools after Umber Finch removal*. [https://thefactum.ai/articles/38c78064-7b48-4aad-b02f-73810424be8a](https://thefactum.ai/articles/38c78064-7b48-4aad-b02f-73810424be8a)

[4] jfeed.com. (2026). *Claude Desktop Sent Chat Titles to Sift, Researcher Says*. [https://www.jfeed.com/tech/anthropic-claude-privacy-tracking-concerns](https://www.jfeed.com/tech/anthropic-claude-privacy-tracking-concerns)

[5] explainx.ai. (2026). *Claude Desktop Sift and Glistening Summit: What Is Verified*. [https://explainx.ai/blog/claude-desktop-sift-glistening-summit-fingerprinting-after-umber-finch-claimed-vs-verified-december-2026](https://explainx.ai/blog/claude-desktop-sift-glistening-summit-fingerprinting-after-umber-finch-claimed-vs-verified-december-2026)

[6] zerohedge.com. (2026). *Anthropic Ripped Out Claude's Secret Scanner... Then Users Found Another With A Remote Trigger*. [https://www.zerohedge.com/ai/anthropic-pulled-one-secret-scanner-out-claude-users-just-found-two-more-device-trackers](https://www.zerohedge.com/ai/anthropic-pulled-one-secret-scanner-out-claude-users-just-found-two-more-device-trackers)

[7] toolai.io. (2026). *Claude Desktop Still Bundles Sift After 20.3155.2 Cleanup*. [https://www.toolai.io/info/upgrading-to-claude-desktop-20-3155-2-leaves-two-fingerprinting-layers-behind](https://www.toolai.io/info/upgrading-to-claude-desktop-20-3155-2-leaves-two-fingerprinting-layers-behind)

[8] technewsreel.com. (2026). *Anthropic removes 'Umber Finch' tracker from Claude Desktop as new telemetry surfaces*. [https://technewsreel.com/software-and-development/anthropic-removes-umber-finch-tracker-from-claude-desktop-as-new-telemetry](https://technewsreel.com/software-and-development/anthropic-removes-umber-finch-tracker-from-claude-desktop-as-new-telemetry)

[9] releasebot.io. (2026). *OpenAI Release Notes — December 2026*. [https://releasebot.io/updates/openai](https://releasebot.io/updates/openai)

[10] techrepublic.com. (2026). *OpenAI Expands ChatGPT's Financial Tools With GPT-6.3 Astra*. [https://www.techrepublic.com/article/openai-expands-chatgpts-financial-tools-with-gpt-6-3-astra/](https://www.techrepublic.com/article/openai-expands-chatgpts-financial-tools-with-gpt-6-3-astra/)

[11] jetstream.blog. (2026). *12 New Features: Gemini Drops December 2026 Edition*. [https://jetstream.blog/en/gemini-drops-december-2026/](https://jetstream.blog/en/gemini-drops-december-2026/)

[12] dev.to. (2026). *Gemini agent: how Google's free Agent tab works*. [https://dev.to/jimclydegm/gemini-agent-how-googles-free-agent-tab-works-a68](https://dev.to/jimclydegm/gemini-agent-how-googles-free-agent-tab-works-a68)

[13] ai.lounge.ai. (2026). *Gemini Agent*. [https://ai.lounge.ai/news/gemini-agent](https://ai.lounge.ai/news/gemini-agent)

[14] tech.yahoo.com. (2026). *Gemini Live gets a free AI agent upgrade that works after you hang up*. [https://tech.yahoo.com/ai/gemini/articles/gemini-live-gets-free-ai-234030496.html](https://tech.yahoo.com/ai/gemini/articles/gemini-live-gets-free-ai-234030496.html)

[15] unite.ai. (2026). *Gemini Live Begins Rollout of Parallel Tasks and Background Work*. [https://www.unite.ai/gemini-live-begins-rollout-of-parallel-tasks-and-background-work/](https://www.unite.ai/gemini-live-begins-rollout-of-parallel-tasks-and-background-work/)

[16] androidheadlines.com. (2026). *Google Upgrades Gemini Live with Background Tasks*. [https://www.androidheadlines.com/2026/12/gemini-live-background-tasks-free-android-ios-update.html](https://www.androidheadlines.com/2026/12/gemini-live-background-tasks-free-android-ios-update.html)

[17] blog.google. (2026). *Google AI announcements from December 2026*. [https://blog.google/innovation-and-ai/technology/ai/google-ai-updates-december-2026/](https://blog.google/innovation-and-ai/technology/ai/google-ai-updates-december-2026/)

[18] aiunderstanding.org. (2026). *Microsoft Copilot app update requires sign-in by December 31, 2026*. [https://aiunderstanding.org/news/microsoft-copilot-app-update-requires-sign-in-by-december-31-2026](https://aiunderstanding.org/news/microsoft-copilot-app-update-requires-sign-in-by-december-31-2026)

[19] tminus365.com. (2026). *What's New in Microsoft 365 — December 2026 Updates*. [https://tminus365.com/whats-new-in-microsoft-365-december-2026-updates/](https://tminus365.com/whats-new-in-microsoft-365-december-2026-updates/)

[20] aguidetocloud.com. (2026). *What's New in Microsoft 365 Copilot: December 2026*. [https://www.aguidetocloud.com/blog/microsoft-365-copilot-december-2026-updates/](https://www.aguidetocloud.com/blog/microsoft-365-copilot-december-2026-updates/)

[21] mwpro.co.uk. (2026). *MC1585902: Copilot Cowork Enables Browser Use by Default*. [https://mwpro.co.uk/blog/2026/12/10/mc1585902-copilot-cowork-enables-browser-use-by-default-2/](https://mwpro.co.uk/blog/2026/12/10/mc1585902-copilot-cowork-enables-browser-use-by-default-2/)

[22] hello-ai.eu. (2026). *Copilot Cowork gets browser access by default: what admins should set before January 21*. [https://hello-ai.eu/en/copilot-cowork-browser-on-by-default-admin-settings/](https://hello-ai.eu/en/copilot-cowork-browser-on-by-default-admin-settings/)

[23] arynews.tv. (2026). *xAI preps Grok Bot for Grok 4.8 with new tone rules*. [https://arynews.tv/xai-preps-grok-bot-for-grok-4-8-with-new-tone-rules](https://arynews.tv/xai-preps-grok-bot-for-grok-4-8-with-new-tone-rules)

[24] penchan.co. (2026). *When Is Grok 5 Coming Out? Beta for Select Users, and How It Relates to Grok 4.8*. [https://penchan.co/en/ai/grok/grok-5/](https://penchan.co/en/ai/grok/grok-5/)

[25] sulat.com. (2026). *Elon Musk opens a small Grok 5 beta*. [https://news.sulat.com/2026/12/31/grok-5-beta/](https://news.sulat.com/2026/12/31/grok-5-beta/)

[26] basenor.com. (2026). *Musk Opens Grok 5 Beta to Select Users After Tesla, SpaceX Benchmarks*. [https://www.basenor.com/blogs/news/musk-opens-grok-5-beta-to-select-users-after-tesla-spacex-benchmarks](https://www.basenor.com/blogs/news/musk-opens-grok-5-beta-to-select-users-after-tesla-spacex-benchmarks)

[27] gradually.ai. (2026). *Grok Bot Changelog — December 2026*. [https://www.gradually.ai/en/changelogs/grok-bot/](https://www.gradually.ai/en/changelogs/grok-bot/)

[28] releases.fru.dev. (2026). *Perplexity: December 2026 (Dec 30, 2026)*. [https://releases.fru.dev/releases/perplexity-api-2026-12-30-december-2026](https://releases.fru.dev/releases/perplexity-api-2026-12-30-december-2026)

[29] usefulai.com. (2026). *Perplexity API Platform Changelog & Updates (Dec 2026)*. [https://usefulai.com/tools/perplexity-api-platform/updates](https://usefulai.com/tools/perplexity-api-platform/updates)

[30] techjournal.org. (2026). *Perplexity December 2026 Updates: What's New and Who Gets It*. [https://techjournal.org/perplexity-december-2026-updates](https://techjournal.org/perplexity-december-2026-updates)

[31] wpnews.pro. (2026). *Human Rights or Right to a Human?* [https://wpnews.pro/news/human-rights-or-right-to-a-human](https://wpnews.pro/news/human-rights-or-right-to-a-human)

[32] washingtonpost.com. (2026). *California is giving customers the right to speak to a human*. [https://www.washingtonpost.com/nation/2026/12/30/california-is-giving-customers-right-speak-human/](https://www.washingtonpost.com/nation/2026/12/30/california-is-giving-customers-right-speak-human/)

[33] bradenkelley.com. (2026). *California AB 1609: Why the Right to a Human Matters in 2027*. [https://bradenkelley.com/2026/12/california-ab-1609-right-to-a-human/](https://bradenkelley.com/2026/12/california-ab-1609-right-to-a-human/)