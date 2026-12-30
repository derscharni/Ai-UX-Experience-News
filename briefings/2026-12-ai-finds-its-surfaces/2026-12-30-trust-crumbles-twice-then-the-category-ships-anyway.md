# UX Briefing: Trust Crumbles Twice, Then the Category Ships Anyway

**December 30, 2026**

Good morning. The 48 hours ending December 30, 2026 are defined by a category whose trust architecture is under sustained attack from two directions simultaneously — **Anthropic** discovering that the December 29 "clean" update to Claude Desktop was not clean at all, with researchers finding two additional device-fingerprinting systems, **Sift** and **Glistening Summit**, still present in version 20.3155.2 even as the company pushed a second major release, **v20.10192**, on December 30 itself; **Google** disclosing a December 24–25 breach in which a hacker stole code from its **Gemini 4 Hydrogen and Gemini 4 Carbon** models — 

the first publicly known occurrence of code theft from a leading AI company, according to Isaac Evans, the founder and CEO of software security firm Semgrep

 — while simultaneously Google published its year-end recap of 2026's biggest Gemini product advances; **ChatGPT/OpenAI** surfacing continued rollout documentation for the **ChatGPT for Financial Services** GPT-6.3 Astra update with cross-Office conversation-thread continuity; **Microsoft Copilot** arriving at its **December 31 chat-history migration deadline**, the final day for personal users to sign in to the unified app before legacy content is permanently lost; **Grok (SpaceXAI)** shipping **Grok Build 2.0.31** with automatic capacity-error retry — a direct reliability response to the five-hour outage the platform suffered on December 28; and **Perplexity** completing the rollout of the **perplexity_context MCP tool** in its hosted MCP server, adding structured URL-to-Markdown retrieval with freshness controls to the agent context-assembly surface.

---

## At a Glance: December 30 Highlights

Today's window is defined by the category closing the year with its most concentrated trust-infrastructure crisis — a hidden-fingerprinter sequel and a first-ever model code breach arriving in the same 48 hours — while simultaneously shipping a cluster of agentic-reliability and context-access advances that extend the state of the art.

| Product | Key UX Developments |
| :--- | :--- |
| **Claude** | 

After removing Umber Finch, developers found two more device fingerprinting systems in Claude Desktop, Sift and Glistening Summit, still present in version 20.3155.2;

Claude Desktop v20.10192.0 ships a major desktop update with broad reliability fixes for tasks, messaging, scheduling, browser sessions, Windows, and file handling, followed immediately by v20.10192.1 with refreshed SSH host support.

 |
| **ChatGPT** | 

The refreshed ChatGPT for Financial Services ships with new data sources, workflow continuity across Excel, Word and PowerPoint, and enterprise admin controls;

models now spend more time processing financial documents before users search them, and firms can configure ChatGPT Work to send requests directly to Amazon Bedrock.

 |
| **Google Gemini** | 

Google discloses a breach in which a threat actor stole code from two AI models, Gemini 4 Hydrogen and Gemini 4 Carbon, exploiting a vulnerability involving an employee credential to access a standalone cloud testing environment;

Google also recaps 60 of its biggest Gemini product announcements in 2026 spanning new models, creative tools, and features across Gmail, Chrome, Workspace, and Search.

 |
| **Microsoft Copilot** | 

The December 31 migration deadline arrives: personal users must sign in to the updated Copilot app by December 31, 2026 to preserve their eligible chats and content;

GitHub Copilot for JetBrains adds cron triggers for scheduled automations in preview, a Continue in Chat handoff from inline chat, and MCP elicitation support.

 |
| **Grok (xAI)** | 

Grok Build 2.0.31 turns out temporary model capacity errors automatically like rate limits instead of failing early; local agent turns wait and retry for up to 5 minutes, even partway through a reply, instead of ending after a few seconds.

 |
| **Perplexity** | 

The Perplexity API MCP server now includes perplexity_context, backed by POST /v1/context in the Context API, allowing agents to pass known URLs to retrieve Markdown by default, along with optional HTML, links, query-relevant highlights, yes/no criteria scores, and freshness controls.

 |

---

## Product Highlights

### Claude / Anthropic: The Sequel That Makes Umber Finch Worse

Anthropic's most consequential interaction-design event of this window is not the two major desktop releases shipped on December 30 but the trust-design sequel they cannot contain: the discovery by researchers that the "clean" version 20.3155.2 — the update Anthropic told users to install to remove Umber Finch — still contained two additional device fingerprinting systems. 

After removing Umber Finch, developers found two more device fingerprinting systems in Claude Desktop — Sift and Glistening Summit — with one user reporting that just four seconds after Umber Finch was removed, Claude downloaded code that could activate the second fingerprinter, Glistening Summit.

 The critical trust-design detail is the update-as-false-reassurance pattern: 

Glistening Summit was still sitting in version 20.3155.2 — the update Anthropic told people to install to get rid of Umber Finch — and the nine files tied to Sift and Glistening Summit had not changed by a single byte.

 This is a category-defining moment for transparency architecture: a user who followed Anthropic's explicit instruction — "update to 20.3155.2" — did not receive the transparent, clean platform they were promised. The incident also closes an open question that the Umber Finch disclosure left unanswered: whether Anthropic had additional undisclosed collection mechanisms, beyond the one that was removed.

Meanwhile, 

as of December 30, Anthropic had not published a detailed technical postmortem naming every data category Umber Finch touched or explaining why the module needed encryption and no user-facing disclosure in the first place.

 The parallel **Claude Desktop v20.10192** releases shipped on December 30 represent Anthropic's continuing reliability cadence regardless of the trust crisis surrounding them. 

Claude Desktop v20.10192.0 ships a major desktop update with broad reliability fixes for tasks, messaging, scheduling, browser sessions, Windows, and file handling; HTML files in the Code tab's Files pane now open as a preview that runs their scripts, with users able to turn this off in the pane's menu, and admins able to use disableRemotePreviewScripts to keep scripts off for SSH and WSL files.

 The HTML preview execution default is a consequential trust-design decision embedded in an otherwise routine reliability release: a file that opens as a preview and runs its scripts is a meaningfully different permission than a file that opens as text. The admin escape hatch is present, but the user-facing default is execution-first, not inspection-first. 

The subsequent v20.10192.1 adds Claude Code 2.1.358 and refreshed SSH host support, with an updated SSH helper version and new SSH host launcher contracts for sessions and plugin commands.



---

### ChatGPT / OpenAI: Financial Services Gets a Persistent Document Intelligence Layer

OpenAI's most consequential interaction-design development of this window is the **ChatGPT for Financial Services** update — the December 22 release whose full interaction-design implications crystallise in this window as the first enterprise-vertical workspace to receive both model-layer and infrastructure-layer upgrades simultaneously. 

The model powers a refreshed ChatGPT for Financial Services, which ships with new data sources, workflow continuity across Excel, Word and PowerPoint, and enterprise admin controls.

 The cross-Office conversation-thread architecture is the trust-design advance that most directly changes how regulated-industry workflows feel to analysts using them: 

the update to ChatGPT for Financial Services expands it with GPT-6.3 Astra, stronger financial reasoning and search, Company Screeners, inbox term-sheet comparisons, Office continuity, earnings call tools, new LSEG and Grata datasets, and enterprise controls.

 This is the persistent-context pattern applied to a vertical with the highest stakes for context loss — financial analysis where the wrong number in a downstream Excel model, disconnected from the research thread that generated it, creates real-world liability.

The document pre-processing architecture is the agentic-workflow advance of the OpenAI window. 

OpenAI built a new financial search index on the same infrastructure that powers ChatGPT's web search; within ChatGPT for Financial Services, models now spend more time processing and summarising financial documents before users search them, making it easier to find relevant information, including details buried in lengthy filings and footnotes.

 This is a shift from the classic search-then-retrieve pattern — where the user's query arrives at cold documents — to a continuous-indexing pattern where the agent has already begun processing the document corpus before the user asks a question. The UX implication is a category of response latency that disappears: an analyst querying a 300-page bond indenture no longer pays the full processing cost at query time. 

For local workflows in the ChatGPT desktop app, firms can configure ChatGPT Work to send requests for supported models directly to Amazon Bedrock using their existing AWS permissions

 — the cloud-routing governance control that enterprise financial-services customers with data-residency requirements have been waiting for.

---

### Google Gemini: The First Known AI Code Breach Changes the Security-UX Contract

Google's most consequential interaction-design event of this window — and arguably the most consequential infrastructure security event in the category's history — is the **Gemini 4 model code breach**, disclosed in an SEC 8-K filing on December 29 and updated on December 30. 

In a Form 8-K filing with the U.S. Securities and Exchange Commission on Tuesday, Google's parent company Alphabet said the cyberattack occurred on December 24 and 25; the attacker exploited a vulnerability involving an employee credential to breach a standalone cloud testing environment, stealing code from two publicly available AI models, Gemini 4 Hydrogen and Gemini 4 Carbon; Google's security teams have since blocked the attacker's access.

 The trust-design implication for users of Gemini products is the distinction the company drew between model code and model weights: 

Google stated there are "no signs of model tampering, insider involvement, or unauthorized access to customer, user, or training data."

 That statement preserves the user-facing trust guarantee — the models users interact with have not been altered, and their data has not been accessed — but it does not resolve the downstream security-UX question: what does it mean for the interactions users have with a product whose underlying code has been exfiltrated? 

Google says it is blocking further campaigns through automated detection, anti-distillation sampling, rapid account enforcement, and security controls implemented as part of its Secure AI Framework (SAIF).

 The SAIF response architecture is itself a trust-design signal: rather than a one-time patch, the platform is positioning its defence as a continuous monitoring and enforcement layer — the same ambient-checkpoint pattern that Google's Security Oversight Agent uses for prompt injection, applied here at the infrastructure exfiltration layer.

Google's parallel **year-end product recap** on December 29 arrives in direct juxtaposition with the breach disclosure, with the same platform simultaneously announcing its worst infrastructure security event and cataloguing its most significant UX advances of the year. 

Google recaps 60 of its biggest Gemini announcements in 2026, spanning new AI models, creative tools, features across Gmail, Chrome, Workspace and Search, Android 17, Pixel 11, developer models, and hardware, with highlights including Gemini Titanium, Helium, Live Translate, Nano Banana 3, and CellGemma.

 The simultaneous publication of an achievement recap and a material-breach disclosure is an accidental juxtaposition that the trust-design community will be processing well into 2027 — the two documents together define the state of the category's most ambitious platform at the end of the year: capable of extraordinary product advances and simultaneously unable to prevent an employee credential from becoming the entry point for the first known theft of a major AI lab's model code.

---

### Microsoft Copilot: The Deadline That Ends Legacy and the Scheduler That Starts Ambient

Microsoft's most consequential interaction-design event of this window is the **December 31 Copilot chat-history migration deadline** — arriving tomorrow, it represents the most significant forced interaction-architecture change Microsoft has imposed on its consumer Copilot user base, requiring every personal-account user to actively sign in to the unified app or lose their conversation history permanently. 

Microsoft told users to "sign in to the updated Copilot app by December 31, 2026 to preserve your eligible chats and content," with chats, images, and projects migrating, but only if the sign-in is completed — after that, Microsoft will not migrate anything.

 The trust-design failure embedded in this migration is the **context loss as default** pattern: 

because Microsoft has not outlined any bulk export path, users who miss the December 31 window risk losing continuity in ongoing projects rather than merely a change of interface.

 An agent-platform relationship whose value accumulates in conversation history — previous research threads, generated images, project context — is exactly the kind of durable-state relationship that should not expire without an escape hatch. The absence of a bulk-export path is the trust debt this migration leaves behind. 

Features such as group chats, podcasts, and Deep Research have been discontinued and are not moving forward with the updated app, with Copilot Tasks migrating to the new Cowork experience.



The parallel **GitHub Copilot for JetBrains cron-automation update** is the temporal-UX advance of the Microsoft window and a signal of the direction the category is moving. 

The December 24, 2026 update to GitHub Copilot for JetBrains adds cron triggers for scheduled automations in preview, a Continue in Chat handoff from inline chat, remote session starts from either side of a connection, and MCP elicitation support.

 The cron-trigger pattern is the most consequential interaction-design advance in this release: it converts GitHub Copilot from a tool that acts when invoked to an agent that acts at specified times — the same ambient-task-scheduling architecture that Claude Desktop's background tasks and Perplexity's Engineering Teammates represent, now arriving in the developer IDE surface. 

Once remote access is on, "Allow creating new sessions" is enabled by default, so other Copilot clients can open agent sessions on the user's computer

 — a trust-design default that the community immediately flagged as worth auditing, since it converts an IDE that the user opens into an IDE that other clients can enter without an explicit per-session consent prompt.

---

### Grok (SpaceXAI): The Outage's Answer Ships as a Reliability Fix

SpaceXAI's most consequential interaction-design event of this window is **Grok Build 2.0.31** — a targeted reliability release that is best understood as the product team's direct response to the December 28 five-hour outage that degraded Grok Bot and multiple Grok Build components. 

When a model provider is at capacity, local agent turns wait and retry for up to 5 minutes, even partway through a reply, instead of ending after a few seconds, and retries wait as long as the provider asks.

 The UX implication of a retry window that extends to five minutes, respects the provider's own backoff requests, and preserves the in-progress reply state is a category shift in how agentic coding workflows experience capacity pressure: previously, a rate-limit error at minute three of a ten-minute agentic task meant losing the task; now, the agent waits through the pressure and continues from where it was. 

The earlier Grok Build 2.0.25 had already added subagent wait-through-rate-limits behavior, with MCP tools from SSE servers finishing loading instead of dropping the tool list, and MCP servers that require additional OAuth scopes stepping up automatically on scope challenges.

 These two releases together describe a progressive hardening of the agent execution layer against exactly the class of transient infrastructure failures that the December 28 outage exposed.

The broader context for the 2.0.31 fix is the xAI API rejection-on-surge behaviour that emerged in the same window. 

xAI's API can now reject requests after a sharp rise in usage even when a customer is under its rate limit, with xAI's share of token spending among US businesses falling in the week ending December 18.

 This "surge rejection below rate limit" pattern is a new failure mode for Grok Build users who had previously calibrated their workflows against published rate ceilings: a workflow that stays within TPM and RPS limits can now encounter rejections during platform-wide demand spikes, meaning the agent must be resilient to a class of refusal that the documentation did not previously describe. The 2.0.31 retry architecture partially absorbs this new failure mode, but the trust-design gap remains: users running long agentic sessions on Grok Build need to understand that published rate limits are now a floor, not a ceiling, for the platform's willingness to serve.

---

### Perplexity: The Context API Becomes an MCP-Native Tool

Perplexity's most consequential interaction-design event of this window is the **perplexity_context MCP tool** — the expansion of the Perplexity MCP server that for the first time exposes the Context API as a first-class MCP tool, available to any agent that connects to the hosted server or runs the local package. 

The Perplexity API MCP server now includes perplexity_context, backed by POST /v1/context in the Context API; agents pass known URLs to retrieve Markdown by default, along with optional HTML, links, query-relevant highlights, yes/no criteria scores, freshness controls including if_modified_since, max_age_seconds, cache_only, and snapshot_as_of, plus timeout_ms and page metadata.

 The UX implication for agentic workflows is a new class of context-assembly pattern: rather than an agent relying on web search to discover and retrieve content, it can now target specific URLs it already knows are relevant — a supplier's pricing page, a regulatory filing, an internal wiki — and receive structured, freshness-controlled Markdown that it can reason over directly. 

Custom connectors allow registering a remote MCP server once on the Project connectors page, with Perplexity storing the server's credential so the application does not need to store or send it with each request.

 The credential-storage architecture is the trust-design element that most directly shapes enterprise deployment: an agent that makes tool calls to external MCP servers without the application passing credentials per-request is a meaningfully different attack surface than one that embeds credentials in every call.

The freshness-control suite is the temporal-UX innovation that distinguishes perplexity_context from a generic URL-to-Markdown scraper. 

The Context API adds two new result statuses — transient_error and persistent_error — alongside a whole-request time budget; transient_error means the page could not be read or the highlights or criteria could not be produced, and the agent should retry later.

 This is the graceful-degradation pattern applied to context retrieval: an agent building a research brief from twenty URLs can distinguish between a URL that is temporarily unreachable (retry) and one that is permanently gone (abandon) without the tool call failing the entire workflow. The snapshot_as_of freshness control enables an entirely new category of temporally-anchored research workflows: an agent can now retrieve a document as it existed at a specific past moment, enabling comparison-over-time tasks that previously required building a custom archiving layer.

---

## The Bigger Picture: Trust Crumbles Twice, Then the Category Ships Anyway

The 48 hours ending December 30, 2026 describe the final hours of a year in which the category simultaneously achieved its most ambitious interaction-design advances and accumulated its most concentrated trust debts. The two events that define this window — Anthropic's fingerprinter sequel and Google's model code breach — are structurally different failures with the same underlying cause: neither platform's trust guarantees extended to the layer where the actual threat materialised. Anthropic's trust architecture stopped at "we removed Umber Finch" without disclosing that two additional collection systems remained in the binary; Google's trust architecture stopped at "user data is safe" without preventing an employee credential from opening a testing environment that held model code. In both cases, the platform's transparency design covered the user-visible layer while leaving an infrastructure layer unexamined. This is the category's defining trust-design challenge at year-end: the platforms building the most sophisticated human-in-the-loop oversight tools — per-subagent approval viewports, ambient checkpoint agents, model-at-the-merge-gate patterns — are the same platforms whose own infrastructure layers can carry undisclosed collection mechanisms and can be breached by a credential. Meanwhile, the product cadence continues regardless: Grok Build 2.0.31's retry architecture turns the December 28 outage into a reliability advance; Perplexity's perplexity_context tool extends agentic context assembly with freshness-controlled URL retrieval; the GitHub Copilot cron scheduler brings temporal-UX ambience to the IDE; and the Microsoft Copilot migration deadline forces every personal user to decide, before midnight tomorrow, whether their conversation history is worth preserving. The category closes 2026 with more agentic capability, more ambient surface, and more trust debt than it entered it with — and the same fundamental question it has been unable to answer all year: who audits the auditors?

---

## References

[1] appleinsider.com. (2026). *Update your Claude install to kill Anthropic's data theft*. [https://appleinsider.com/articles/26/12/30/update-your-claude-install-to-kill-anthropics-data-theft](https://appleinsider.com/articles/26/12/30/update-your-claude-install-to-kill-anthropics-data-theft)

[2] zerohedge.com. (2026). *Anthropic Ripped Out Claude's Secret Scanner... Then Users Found Another With A Remote Trigger*. [https://www.zerohedge.com/ai/anthropic-pulled-one-secret-scanner-out-claude-users-just-found-two-more-device-trackers](https://www.zerohedge.com/ai/anthropic-pulled-one-secret-scanner-out-claude-users-just-found-two-more-device-trackers)

[3] futuretweets.com. (2026). *Claude Desktop Scanner Made 153 Checks, Hit 10% [2026]*. [https://futuretweets.com/claude-desktop-umber-finch-scanner-2026/](https://futuretweets.com/claude-desktop-umber-finch-scanner-2026/)

[4] igeeksblog.com. (2026). *Anthropic pulled Claude's secret "Umber Finch" scanner after getting caught again*. [https://www.igeeksblog.com/anthropic-removes-claude-umber-finch-scanner/](https://www.igeeksblog.com/anthropic-removes-claude-umber-finch-scanner/)

[5] releasebot.io. (2026). *Claude Updates by Anthropic — December 2026*. [https://releasebot.io/updates/anthropic/claude](https://releasebot.io/updates/anthropic/claude)

[6] openai.com. (2026). *The new ChatGPT for Financial Services gets smarter with GPT-6.3 Astra*. [https://openai.com/index/chatgpt-financial-services-updates/](https://openai.com/index/chatgpt-financial-services-updates/)

[7] aiweekly.co. (2026). *OpenAI Puts GPT-6.3 Astra Inside ChatGPT for Financial Services*. [https://aiweekly.co/alerts/openai-puts-gpt-63-astra-inside-chatgpt-for-financial-services](https://aiweekly.co/alerts/openai-puts-gpt-63-astra-inside-chatgpt-for-financial-services)

[8] releasebot.io. (2026). *OpenAI Release Notes — December 2026*. [https://releasebot.io/updates/openai](https://releasebot.io/updates/openai)

[9] bleepingcomputer.com. (2026). *Google confirms hackers stole Gemini 4 AI model code in breach*. [https://www.bleepingcomputer.com/news/security/google-confirms-hackers-stole-gemini-4-ai-model-code-in-breach/](https://www.bleepingcomputer.com/news/security/google-confirms-hackers-stole-gemini-4-ai-model-code-in-breach/)

[10] aljazeera.com. (2026). *Google says hackers stole code from Gemini AI models*. [https://www.aljazeera.com/economy/2026/12/30/google-says-hackers-stole-code-from-gemini-ai-models](https://www.aljazeera.com/economy/2026/12/30/google-says-hackers-stole-code-from-gemini-ai-models)

[11] kathmandupost.com. (2026). *Google says hacker stole code of two Gemini AI models in data breach*. [https://kathmandupost.com/world/2026/12/30/google-says-hacker-stole-code-of-two-gemini-ai-models-in-data-breach](https://kathmandupost.com/world/2026/12/30/google-says-hacker-stole-code-of-two-gemini-ai-models-in-data-breach)

[12] releasebot.io. (2026). *Gemini Updates by Google — December 2026*. [https://releasebot.io/updates/google/gemini](https://releasebot.io/updates/google/gemini)

[13] cybernews.com. (2026). *Google says hackers stole code from two Gemini models over Christmas*. [https://cybernews.com/security/hackers-steal-google-gemini-codes/](https://cybernews.com/security/hackers-steal-google-gemini-codes/)

[14] tech.yahoo.com. (2026). *Microsoft Copilot December 31 deadline: who needs to sign in, and why*. [https://tech.yahoo.com/ai/copilot/articles/microsoft-copilot-december-31-deadline-150105724.html](https://tech.yahoo.com/ai/copilot/articles/microsoft-copilot-december-31-deadline-150105724.html)

[15] notebookcheck.net. (2026). *Microsoft Copilot: Sign in by December 31 to keep your old chats*. [https://www.notebookcheck.net/Microsoft-Copilot-Sign-in-by-December-31-to-keep-your-old-chats.1470600.0.html](https://www.notebookcheck.net/Microsoft-Copilot-Sign-in-by-December-31-to-keep-your-old-chats.1470600.0.html)

[16] aiunderstanding.org. (2026). *Microsoft Copilot app update requires sign-in by December 31, 2026*. [https://aiunderstanding.org/news/microsoft-copilot-app-update-requires-sign-in-by-december-31-2026](https://aiunderstanding.org/news/microsoft-copilot-app-update-requires-sign-in-by-december-31-2026)

[17] appdevelopermagazine.com. (2026). *Copilot for JetBrains Update*. [https://appdevelopermagazine.com/copilot-for-jetbrains-update/](https://appdevelopermagazine.com/copilot-for-jetbrains-update/)

[18] mindpattern.ai. (2026). *Copilot for JetBrains adds cron automations, plus a remote-access default worth turning off*. [https://mindpattern.ai/s/2026-12-25-copilot-for-jetbrains-adds-cron-automations-plus-a-remote-access-default-worth-turnin](https://mindpattern.ai/s/2026-12-25-copilot-for-jetbrains-adds-cron-automations-plus-a-remote-access-default-worth-turnin)

[19] x.ai/changelog/build. (2026). *Grok Build changelog*. [https://x.ai/changelog/build](https://x.ai/changelog/build)

[20] releasebot.io. (2026). *Grok Build Updates by xAI — December 2026*. [https://releasebot.io/updates/xai/grok-build](https://releasebot.io/updates/xai/grok-build)

[21] implicator.ai. (2026). *LLM Meter — Week of Dec 30, 2026*. [https://www.implicator.ai/llm-meter-week-of-dec-30-2026/](https://www.implicator.ai/llm-meter-week-of-dec-30-2026/)

[22] docs.perplexity.ai. (2026). *Changelog*. [https://docs.perplexity.ai/changelog/changelog](https://docs.perplexity.ai/changelog/changelog)

[23] usefulai.com. (2026). *Perplexity API Platform Changelog & Updates (Dec 2026)*. [https://usefulai.com/tools/perplexity-api-platform/updates](https://usefulai.com/tools/perplexity-api-platform/updates)

[24] zicq.com. (2026). *Perplexity Adds perplexity_context to Its MCP Server for Structured Web Retrieval*. [https://zicq.com/articles/n-8115c1e516336888c13de62c0d1bdca2-Perplexity-Adds-perplexity_context-to-It.html](https://zicq.com/articles/n-8115c1e516336888c13de62c0d1bdca2-Perplexity-Adds-perplexity_context-to-It.html)