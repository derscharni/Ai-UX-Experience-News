# UX Briefing: New Year Brings New Defaults, Deprecated Controls, and Grok 5

**January 01, 2027**

Good morning, and welcome to the first briefing of 2027. The 48 hours opening the new year are defined by a category simultaneously shedding old interaction primitives and hardening its default-delegation footprint: **Anthropic** announcing that the Claude Code **advisor** — the experimental second-model consultation layer — will go dark on January 5, while Claude Enterprise prepares to default-on **Claude Motion and Claude Sheets** on January 6; **OpenAI** closing the **ChatGPT Skydive Plus trial** at 10 a.m. PT on January 2, after which the computer-control surface reverts exclusively to Pro and Business Premium, while the **ChatGPT Classic** desktop app enters its final 29-day countdown to retirement on January 30; **Google Gemini** preparing the most consequential platform-governance change of its January arc — its **Generative AI Prohibited Use Policy** update effective January 5, which drops the intent requirement from AI content provenance misrepresentation and gives Google new access-termination authority — against a backdrop of the **Gemini Agent tab** completing its international expansion; **Microsoft Copilot** crossing into January with a dense cluster of default-change countdowns — **Cowork browser use** going on by default worldwide January 21, **Grok via SpaceXSI** defaulting to all users on the same date, and **Work IQ Human-in-the-Loop** reaching general availability this month; **SpaceXAI (Grok)** opening January 1 with the most consequential agent-surface expansion of its December arc — the formal **Grok 5 beta** launch, available to closed-beta applicants and Ultra subscribers, with a 1M-context version in development; and **Perplexity** opening the year with its **new Terms of Service** in effect, including a new Agentic Actions clause that formally transfers liability for AI-run tasks to the user.

---

## At a Glance: January 1 Highlights

Today's window is defined by the category entering 2027 with a cascade of defaults flipping, trials expiring, and delegations hardening — a structural reconfiguration of which users get access to which agentic capabilities, and under whose responsibility.

| Product | Key UX Developments |
| :--- | :--- |
| **Claude** | 

Starting January 5, 2027, the experimental advisor feature turns off in the Claude Code CLI, Claude Desktop, and VS Code when using Claude Code through Anthropic's own API and apps; the stated reason is that models have become much more capable since the advisor was introduced, so most tasks no longer need a second model's input.

 |
| **ChatGPT** | 

The ChatGPT Skydive free trial for Plus and Business Standard shuts off on January 2, 2027, at 10 a.m. PT, after which the computer-control surface reverts to Pro and Business Premium only.

 |
| **Google Gemini** | 

A new version of the Generative AI Prohibited Use Policy takes effect on January 5, 2027, replacing one last modified in December 2024, with the most significant change being the removal of intent as a requirement for misrepresenting AI content provenance.

 |
| **Microsoft Copilot** | 

Work IQ: Listen and Human in the Loop reach general availability in January 2027, alongside Agent Policy Governance also reaching GA this month.

 |
| **Grok (SpaceXAI)** | 

xAI launches Grok 5 in beta, a frontier AI model for coding, engineering, science, and knowledge work, offering faster Bot responses, new demos and tools, safety safeguards, discounted API pricing, and higher beta usage limits.

 |
| **Perplexity** | 

Perplexity's new Terms of Service, effective January 1, 2027, set a minimum age of 18 and make users responsible for the results of tasks its AI carries out for them.

 |

---

## Product Highlights

### Claude / Anthropic: The Advisor Retires, the Subagent Inherits

Anthropic's most consequential interaction-design event of this window is not a new feature but the deliberate removal of one: the forthcoming deprecation of the **Claude Code advisor**, the experimental second-model consultation layer that has served as the closest thing the Claude Code workflow has to a structured peer-review checkpoint. 

Starting January 5, 2027, the experimental advisor feature turns off in the Claude Code CLI, Claude Desktop, and VS Code; the stated reason is that models have become much more capable since the advisor was introduced, so most tasks no longer need a second model's input.



The trust-design implication of this removal is specific and consequential. The advisor operated as an automatic, Claude-initiated escalation mechanism — a second model that reviewed the full conversation at moments the primary model chose, without requiring the user to explicitly request a second opinion. 

The advisor reads the full conversation, while a subagent starts fresh, with one task message that Claude writes.

 This is not a cosmetic distinction: the advisor's access to the full conversational transcript meant it could catch drift, scope creep, and inconsistency across the entire session; a subagent, by contrast, operates on a bounded brief that Claude constructs at delegation time. The shift from ambient-audit-by-second-model to explicit-delegation-to-subagent changes the human's role in the oversight loop — previously, the advisor's interventions were automatic and invisible; now, a second opinion requires the user or Claude to consciously construct the subagent's task scope. 

The recommended replacement pattern is a single strong model via /model for hard tasks, opusplan for stronger planning, or a subagent with an explicit model, bounded context, and its own acceptance criteria for patch review.



Meanwhile, the broader Claude Enterprise roadmap entering January carries two additional default-change events that will land in the next week. 

On January 6, Claude Motion and Claude Sheets turn on by default for Enterprise where no setting was saved, and on January 15, web search turns on by default for the same population.

 The pattern across all three changes — advisor off, Motion/Sheets on, web search on — is a January reconfiguration of Claude's default capability surface in enterprise deployments: agentic document-editing and live web retrieval switching from opt-in to opt-out, while the automated peer-review layer is retired entirely.

---

### ChatGPT / OpenAI: Skydive's Trial Window Closes, Classic Begins Its Countdown

OpenAI's most consequential interaction-design event of this window is a double discontinuity arriving within 29 days of each other: the **ChatGPT Skydive Plus trial** expiring today, and the **ChatGPT Classic** desktop app entering its final countdown to January 30 retirement. Together, they describe a deliberate consolidation of OpenAI's agentic computer-control surface away from broad trial access and toward a unified, subscription-differentiated platform.

The Skydive trial closure is the more immediately felt interaction-design event. 

The offer shuts off on January 2, 2027, at 10 a.m. PT; Skydive was free for up to an hour a week on Plus and Business Standard seats until that date.

OpenAI says that if you don't upgrade, "you'll stay on your current plan and lose access to Skydive, even if you have minutes left."

 The UX implication of a hard cutoff that does not carry over unused minutes is a trust-design choice: OpenAI is making the transition from trial to paid access a clean break rather than a graceful wind-down, which maximises upgrade pressure but eliminates any ambient continuation of the capability for users who may have been mid-workflow. For Plus users who spent the trial period integrating Skydive into recurring computer-automation tasks, January 2 is the moment the agent stops working in the middle of whatever it was doing.

The **ChatGPT Classic retirement** is the structural workspace-migration event. 

ChatGPT Classic, the old native desktop app, will be shut down on January 30, 2027, but the entire chat history will automatically be transferred to the new ChatGPT desktop app.

 The automatic history migration distinguishes this from the Microsoft Copilot deadline that closed 2026: OpenAI's architecture moves conversation history without requiring user action, while Microsoft's migration required active sign-in to trigger preservation. 

Alongside the Classic retirement, OpenAI will also begin testing a combined Chat and Work interface with a small group of users in the coming weeks.

 The merged Chat-and-Work interface — currently in small-group testing — is the workspace-consolidation signal that defines where OpenAI's desktop interaction architecture is heading: a single surface that handles both conversational interaction and agentic task execution, rather than separate modes for each.

---

### Google Gemini: The Provenance Policy Rewrites the Transparency Contract

Google's most consequential interaction-design event entering January is not a new capability but a new enforcement architecture: the **Generative AI Prohibited Use Policy** update taking effect January 5, which rewrites the trust contract between Gemini and its users in a direction that affects everyone who publishes content created with the platform. 

The updated policy, effective January 5, 2027, removes the intent requirement for misrepresenting AI content's origin, and Google can now suspend access for violations; the updated policy bans "misrepresenting the provenance of generated content," dropping the previous reference to deception.



The trust-design implication of removing the "in order to deceive" qualifier is a categorical expansion of the policy's scope. Previously, a user who shared a Gemini-generated image without attribution had a defence if they had no deceptive intent; from January 5, the act of misrepresentation is itself the violation, regardless of intent. 

This means passing off AI-generated material as human-made could violate the rules even without intent to deceive, though Google may still make exceptions for educational, documentary, scientific, or artistic purposes; Google can now block or modify prompts and answers, and limit, suspend, or stop access to its products and services.

 The new access-termination authority is the enforcement architecture that gives this policy update teeth: the old policy described prohibited behaviours; the new one pairs those descriptions with an explicit Google right to act on them unilaterally, including modifying user outputs or terminating access. This is the first time Google's Gemini use policy has given the platform active intervention capability over in-session content — not just post-hoc account action.

The policy update also adds a new model-protection clause directly responsive to the December Christmas breach. 

The new policy bans reverse engineering, extracting, or replicating any part of the services, including the models.

 The sequencing — a model code breach on December 24–25, followed by a policy update effective January 5 that explicitly prohibits model extraction — is not coincidental. This is trust-design responding to a security event: the breach exposed a gap in the behavioural layer (policy did not explicitly name model extraction), and the January 5 update closes it. Meanwhile, 

for now, the combined Gemini Agent experience lives in a separate Agent tab, but Google said regular Gemini chats will eventually handle questions and tasks without requiring users to switch modes; the free tab is rolling out in the US, Canada, Australia, and South Korea, with more countries planned for early 2027.



---

### Microsoft Copilot: January's Default-Change Cascade Sets the Agentic Footprint

Microsoft's most consequential interaction-design development of this window is not a single feature but a **January default-change cascade** — four distinct default-on events scheduled across the month that will collectively expand Copilot's agentic footprint for every licensed enterprise user without requiring any individual action. The most immediate is the **Cowork browser-use default** and the **Grok via SpaceXSI default**, both scheduled for January 21. 

Cowork browser use is set to on by default worldwide on January 21; admins can control access and block sites.

Grok models run by SpaceXSI turn on for all users on January 21, 2027, in organizations that have not made a choice, except in the EU and EFTA, where they stay off by default.



The trust-design architecture of simultaneous browser-default and Grok-default changes on the same date creates a compounded footprint expansion that administrators must actively govern before January 21 or accept both changes at once. 

Cowork works through Edge on the user's device, keeping credentials and session details there rather than sending them to Cowork servers.

 This local-credential architecture is the trust-design element that most directly shapes enterprise deployment: the agent inherits the user's existing authenticated sessions without explicit credential sharing, which means it can act on every site the employee is already signed into — without a per-site consent gate. The admin control exists, but the default is expansion.

Arriving alongside the browser and Grok defaults is the **Work IQ Human-in-the-Loop** feature reaching general availability in January — a trust-design counterweight to the ambient-expansion pattern. 

Roadmap item 570672, "Work IQ: Human in the loop," describes a capability that will let agents and agent flows pause for human input or approval before continuing, with a general availability target of January 2027.

 The UX implication of a structured pause primitive in the Work IQ agent layer is significant: it converts long-running agentic workflows from a fire-and-forget pattern into a checkpointed-delegation pattern, where the agent can surface a decision point, wait for human input, and then continue — the same pattern that Claude's per-subagent approval viewports represent, now arriving as a first-class enterprise feature in Microsoft's agent execution layer. 

During January, a policy enabled by default also allows authorized agents using Work IQ MCP to read the signed-in user's Copilot memory.

 The memory-read capability arriving in the same month as the Human-in-the-Loop feature is a structural pairing: one expands what agents know about the user, the other provides a governance mechanism for how they act on it.

---

### Grok (SpaceXAI): Grok 5 Opens the Beta and Rewrites the Coding-Agent Contract

SpaceXAI's most consequential interaction-design event of this window — and arguably the most significant agentic product launch of January 1, 2027 — is the formal **Grok 5 beta** opening. 

The test release, which launched Friday, January 1, 2027, gives initial access to Ultra subscribers and invited testers while the wider beta remains gated.

 The UX pattern of a feedback-gated beta — access by application or Ultra subscription, no general availability date announced — is a deliberate trust-calibration exercise: the platform is treating the beta as a refinement round, not a capability announcement, which means the interaction patterns, edge-case behaviours, and failure modes of Grok 5 are actively being shaped right now by a self-selected group of power users.



Grok 5 beta is built for hard problems in engineering, math and science, including chip design, flight software, vehicle simulation and open research questions; during the beta, API pricing is 50% off with substantially higher usage limits, and people willing to share feedback can apply to join.

 The expanded-limits-during-beta architecture is a specific interaction-design signal: by raising usage ceilings during the feedback window, SpaceXAI is structurally encouraging testers to run longer, more complex agentic sessions — the kind that expose the reliability, retry, and context-management behaviours that matter most for production agent deployments, not the short demo tasks that a constrained trial surface would generate. 

In early tests in Grok Bot, a full exchange was about 25% to 40% faster, and the first reply arrived about 60% faster; beta testers can also try Grok 5 in Grok Build.



The Grok Build integration is the agentic-workflow detail that matters most for developers. 

Accounts with access can pick the model in Grok Build, xAI's coding tool.

 This means Grok 5 is not just a chat model in beta — it is immediately available as the execution engine for Grok Build's agentic coding workflows, including the retry and capacity-hardening architecture shipped in the December 2026 Build releases. 

Musk replied to Artificial Analysis: "The 1M context Grok 5 is cooking and will be released in a few days."

 The 1M-context extension — not yet shipped as of January 1 — is the temporal-UX advance that would most directly expand the category of agentic tasks Grok 5 can handle: long-form codebase analysis, multi-file refactoring sessions, and extended engineering conversations that currently fragment across multiple context windows.

---

### Perplexity: Agentic Liability Shifts to the User as the New Terms Land

Perplexity's most consequential interaction-design event of this window is not a product release but a **terms-of-service reconfiguration** that takes effect today: the new consumer terms, effective January 1, 2027, which for the first time formally define agentic actions as a distinct category of user responsibility — and assign the consequences of those actions to the user, not the platform. 

A new section 1.3 covers "Agentic Actions": tasks such as sending messages, submitting forms, making purchases, booking travel, or "creating, changing or deleting files"; users are responsible "for any results or consequences of Agentic Actions" and must "use care appropriate to the task and its risks"; the terms warn that some actions "may be difficult or impossible to reverse."



The UX implication of an Agentic Actions clause is a new class of user relationship with the platform: previously, Perplexity's terms governed what users could ask the AI to do; now they explicitly govern what the AI does on the user's behalf, and assign the downstream consequences of those actions to the user. This is the liability-allocation architecture of agentic delegation made visible in legal language — and it is the design implication that the category has been approaching since the first agent tools began executing real-world actions. 

Under Section 1.3, users are responsible for the instructions they give the software, the permissions they grant it, and the consequences of its actions; they are required to give clear instructions, set appropriate limits using the controls available, review requests for approval, and check the results.

 The "review requests for approval" instruction is the trust-design element most directly shaped by the product: a terms clause that requires users to review approval requests only makes practical sense if the product surfaces those approval requests clearly. The January 1 ToS update is, in effect, a statement that Perplexity's agentic workflows now have enough real-world footprint — purchases, file changes, form submissions — that the platform needs to formalise who is responsible when they go wrong.



Perplexity's new terms, effective January 1, 2027, require users to be 18 and make them responsible for tasks its AI carries out on their behalf.

 The age-floor change has its own interaction-design consequence: it eliminates the supervised-minor-use pattern that the previous terms allowed, meaning families and schools that have been using Perplexity with teenager access under parental consent now face a January 1 access cliff — not a product feature change, but a terms change that changes who is permitted to be in the seat when the agent acts.

---

## The Bigger Picture: New Year Brings New Defaults, Deprecated Controls, and Grok 5

January 1, 2027 is a day the category enters with more agentic surface, more concentrated responsibility allocation, and a sharper distinction between the users who retain access to the category's most capable tools and those who do not. The day's defining structural pattern is not any single product event but the simultaneous occurrence of three distinct types of transition: **capability removal** (the Claude Code advisor going dark, Skydive Plus trial closing), **default expansion** (Cowork browser-on, Grok-on, Motion/Sheets-on all scheduled for January), and **liability formalisation** (Perplexity's Agentic Actions clause, Google's provenance rule, California AB 1609's human-handoff mandate now in force). Taken together, these transitions describe a category that spent 2026 building the most capable agentic surfaces it has ever shipped — computer-control, background task execution, persistent skill files, multi-step browser delegation — and is entering 2027 by deciding who gets to use them, at what tier, under whose responsibility, and with what governance overhead. Grok 5's beta launch is the year's first signal that the capability expansion is not slowing; Microsoft's Work IQ Human-in-the-Loop reaching GA is the year's first signal that structured oversight is arriving as a product primitive, not just a design principle. The question 2027 opens with is whether the governance tooling — the human-in-the-loop pauses, the approval gates, the liability clauses — will keep pace with the agentic defaults that are being switched on across the category's most widely deployed platforms, one January rollout at a time.

---

## References

[1] claude.com. (2026). *The experimental advisor in Claude Code turns off in January*. [https://claude.com/changelog/claude-code-advisor-turns-off-by-default](https://claude.com/changelog/claude-code-advisor-turns-off-by-default)

[2] releasebot.io. (2027). *Claude Updates by Anthropic – January 2027*. [https://releasebot.io/updates/anthropic/claude](https://releasebot.io/updates/anthropic/claude)

[3] abdulqudoos.dev. (2026). *Claude Code Changes in January and February 2027: Dates and What to Check*. [https://www.abdulqudoos.dev/blog/claude-code-changes-january-february-2027](https://www.abdulqudoos.dev/blog/claude-code-changes-january-february-2027)

[4] coworkstrategy.com. (2026). *Claude Roadmap 2027: Six Dates Anthropic Has Announced*. [https://coworkstrategy.com/guides/claude-2027-dates/](https://coworkstrategy.com/guides/claude-2027-dates/)

[5] munderdiffl.in. (2027). *Claude Code Advisor Turns Off: Keep a Second Opinion*. [https://munderdiffl.in/blog/claude-code-advisor/](https://munderdiffl.in/blog/claude-code-advisor/)

[6] dev.to. (2026). *Claude Code Is Turning Off /advisor on January 5 — and MCP Skills Just Went GA*. [https://dev.to/shakeelahmed/claude-code-is-turning-off-advisor-on-january-5-and-mcp-skills-just-went-ga-your-migration-130e](https://dev.to/shakeelahmed/claude-code-is-turning-off-advisor-on-january-5-and-mcp-skills-just-went-ga-your-migration-130e)

[7] contextbolt.com. (2027). *Is ChatGPT Skydive Free? The Free Hour on Plus, Explained*. [https://contextbolt.com/blog/is-chatgpt-skydive-free/](https://contextbolt.com/blog/is-chatgpt-skydive-free/)

[8] limitdigest.com. (2027). *Skydive free hour on ChatGPT Plus: when it resets*. [https://limitdigest.com/guides/skydive-free-hour-chatgpt-plus/](https://limitdigest.com/guides/skydive-free-hour-chatgpt-plus/)

[9] basic-tutorials.com. (2026). *ChatGPT Classic: Shutting Down on January 30, 2027; OpenAI Merges Chat and Work*. [https://basic-tutorials.com/news/chatgpt-classic-shutting-down-on-january-30-2027-openai-merges-chat-and-work/](https://basic-tutorials.com/news/chatgpt-classic-shutting-down-on-january-30-2027-openai-merges-chat-and-work/)

[10] dailyaibrief.com. (2026). *OpenAI will retire ChatGPT Classic and combine Chat with Work*. [https://dailyaibrief.com/news/openai-retire-chatgpt-classic-combine-chat-work-s6GWjzqu](https://dailyaibrief.com/news/openai-retire-chatgpt-classic-combine-chat-work-s6GWjzqu)

[11] notebookcheck.net. (2026). *Google Gemini rules get stricter on January 5: What changes*. [https://www.notebookcheck.net/Google-Gemini-rules-get-stricter-on-January-5-What-changes.1489713.0.html](https://www.notebookcheck.net/Google-Gemini-rules-get-stricter-on-January-5-What-changes.1489713.0.html)

[12] newsminimalist.com. (2026). *Google Gemini policy update: Stricter AI content rules from January 5*. [https://www.newsminimalist.com/articles/google-gemini-policy-update-stricter-ai-content-rules-from-january-5-f70496ca](https://www.newsminimalist.com/articles/google-gemini-policy-update-stricter-ai-content-rules-from-january-5-f70496ca)

[13] finance.yahoo.com. (2026). *Google gives Gemini an agent makeover*. [https://finance.yahoo.com/technology/article/google-gives-gemini-an-agent-makeover-183106846.html](https://finance.yahoo.com/technology/article/google-gives-gemini-an-agent-makeover-183106846.html)

[14] hubsite365.com. (2026). *Microsoft Copilot: four January settings to review*. [https://www.hubsite365.com/en-ww/crm-pages/copilot-turns-on-grok-in-january-and-3-more-settings-to-check.htm](https://www.hubsite365.com/en-ww/crm-pages/copilot-turns-on-grok-in-january-and-3-more-settings-to-check.htm)

[15] cloudcapsule.io. (2026). *M365 Roundup, December 2026: Three Copilot and Email Defaults Flip in January*. [https://www.cloudcapsule.io/blog/m365-roundup-december-2026/](https://www.cloudcapsule.io/blog/m365-roundup-december-2026/)

[16] geeky-gadgets.com. (2026). *Microsoft 365 Copilot Cowork Gets Automated Browser Access*. [https://www.geeky-gadgets.com/microsoft-365-copilot-cowork-browser-access/](https://www.geeky-gadgets.com/microsoft-365-copilot-cowork-browser-access/)

[17] windowsforum.com. (2026). *Work IQ Human-in-the-Loop Agents: Microsoft Plans Approval Pauses for January 2027*. [https://windowsforum.com/news/work-iq-human-in-the-loop-agents-microsoft-plans-approval-pauses-for-january-2027.449170/](https://windowsforum.com/news/work-iq-human-in-the-loop-agents-microsoft-plans-approval-pauses-for-january-2027.449170/)

[18] empowering.cloud. (2026). *Microsoft 365 Copilot & Teams: 2026 in Review, 2027 Ahead*. [https://empowering.cloud/microsoft-365-enterprise-update-december-2026/](https://empowering.cloud/microsoft-365-enterprise-update-december-2026/)

[19] releasebot.io. (2027). *xAI Release Notes – January 2027*. [https://releasebot.io/updates/xai](https://releasebot.io/updates/xai)

[20] geotoolbox.ai. (2027). *Grok 5 Release Date: Beta Is Out, Price, Specs & Access*. [https://geotoolbox.ai/blog/grok-5](https://geotoolbox.ai/blog/grok-5)

[21] particle.news. (2027). *SpaceXSI Launches Grok 5 Beta for Engineers and Developers*. [https://particle.news/story/spacexsi-launches-grok-5-beta-for-engineers-and-developers](https://particle.news/story/spacexsi-launches-grok-5-beta-for-engineers-and-developers)

[22] etherninja.org. (2027). *Grok 5 Launches in Beta, a Frontier Model for Coding, Engineering and Knowledge Work*. [https://etherninja.org/grok-5-launches-in-beta-a-frontier-model-for-coding-engineering-and-knowledge-work/](https://etherninja.org/grok-5-launches-in-beta-a-frontier-model-for-coding-engineering-and-knowledge-work/)

[23] dev.to. (2027). *Grok 5 Beta vs Grok 4.7: what's actually confirmed for API users*. [https://dev.to/kdjayakodylk/grok-5-beta-vs-grok-47-whats-actually-confirmed-for-api-users-and-how-to-prepare-for-a-model-2lji](https://dev.to/kdjayakodylk/grok-5-beta-vs-grok-47-whats-actually-confirmed-for-api-users-and-how-to-prepare-for-a-model-2lji)

[24] venpo.com. (2026). *Perplexity's new terms make it 18+ and put its AI's actions on you*. [https://venpo.com/blog/perplexitys-new-terms-make-it-18-plus-and-put-its-ais-actions-on-you](https://venpo.com/blog/perplexitys-new-terms-make-it-18-plus-and-put-its-ais-actions-on-you)

[25] dailyaibrief.com. (2026). *Perplexity terms from January 2027: users must be 18, and they answer for what its AI agent does*. [https://dailyaibrief.com/news/perplexity-2027-terms-agentic-actions-user-responsibility-bNdZCIGg](https://dailyaibrief.com/news/perplexity-2027-terms-agentic-actions-user-responsibility-bNdZCIGg)

[26] pryv.ai. (2026). *Perplexity Terms (Jan 1, 2027): 18+, Liability & Opt-Out*. [https://www.pryv.ai/guides/perplexity-new-terms-january-1-2027](https://www.pryv.ai/guides/perplexity-new-terms-january-1-2027)

[27] greachainsheekey.substack.com. (2026). *Perplexity AI Inc. Rewrites Its Terms and Conditions*. [https://greachainsheekey.substack.com/p/perplexity-ai-inc-rewrites-its-terms](https://greachainsheekey.substack.com/p/perplexity-ai-inc-rewrites-its-terms)