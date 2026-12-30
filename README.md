# Running a software business with AI agents

This repository is a set of Markdown guides for a software business that builds, releases and supports applications, games and online services. It also covers the work around those products, including marketing, publishing, finance, customer support and compliance.

You are the CEO and product owner. The initial session acts as your COO, coordinates the departments and brings decisions back to you. You decide what to build, what to spend and what goes public.

**Start here.** [Try a private planning session](#how-to-start), [add your business settings](#local-business-settings), [connect existing repositories](#connecting-existing-repositories) and [set up the systems you need](#systems-to-set-up-after-cloning). Cloning gives you the instructions. Accounts, product code, business records, tool connections and background jobs are yours to configure.

## How to start

Clone the repository to try the guides locally. To keep your team's changes in Git, create a private repository you control. If GitHub shows **Use this template**, choose **Create a new repository**, select **Private** and clone your new copy. Verify where a push will go before committing business-specific changes.

Choose one AI client and sign in with an account approved for your business. Open this repository's root as its workspace. Codex, Claude Code and Google Antigravity use the same [business rules](AGENTS.md). For Google, use Antigravity exclusively. Do not use the standalone Gemini app or Gemini CLI for business work or testing. The [provider compatibility guide](standards/provider-compatibility.md) explains how each client loads them and delegates work.

**[Run the AI self-test](standards/provider-compatibility-test.md#run-the-ai-self-test)** to check your setup before using real business data. Open a separate read-only copy of the public guides and paste one prompt into a fresh session. You’ll get nine checks with evidence and a **PASS**, **FAIL** or **UNVERIFIED** result for each. Repeat after changing a model, client or guide and compare the same checks by ID.

If your client doesn’t load project instructions automatically, start with “Read `./AGENTS.md` and act as COO.” For a delegated specialist, use “Read `./AGENTS.md`, your role instructions and the required guides, then complete the assigned task.”

You can plan a product privately before connecting any external services. Try this first prompt with a sample product.

> Read the business instructions and act as COO. Plan a mobile app for homeowners who lose track of repairs. The first release should let one person log a repair, set a due date and mark it complete offline. Leave out cloud sync and shared accounts. Give me a private proposal, the teams you would involve, the decisions I still own and any missing capabilities. Use fictional data. Don't build, provision, purchase, publish or contact anyone.

Check that the COO identifies Application as the delivery lead, involves Marketing, the CIO and the CFO, and distinguishes proposals from approvals. Ask which [models and delegation features](#choosing-models) are actually available. If separate agents are unavailable, you and the COO can still plan. The COO reports [blocked assignments](AGENTS.md#when-delegation-is-limited) and keeps required independent reviews open.

**Before asking for code**, [choose who can merge](#choose-who-can-merge). The engineering workflow allows the coordinator to merge a verified pull request under specific conditions.

## How the CEO and COO work together

You are the only [CEO](roles/ceo.md). You set priorities, decide which trade-offs to accept and control spending and release. The [COO](roles/coo.md) plans with you and assigns work to department leads. Each lead delegates to specialists, checks their work and reports back. The COO compares the evidence and brings you the relevant figures, findings and recommendations. When a decision belongs to you, the COO explains the alternatives and what each would change.

You can authorize several actions in one request. For example, after reviewing a draft you could say, “Publish this post on our site Friday at noon Central and prepare an email for my review.” Marketing can schedule the post and draft the email. If the site automatically emails subscribers and the two actions cannot be separated, Marketing keeps the post private and continues drafting the email. The COO brings the conflict to you.

The COO reports what actually happened, what remains private or pending and who owns the next step. See [how decisions apply](roles/ceo.md#interpret-a-decision) and [how to resume work](roles/coo.md#resume-across-sessions).

## Local business settings

Use `localshared.md` in the repository root for details that apply to one business or machine. The COO and delegated agents [verify project membership and access](standards/repositories.md#locate-the-right-checkout) before opening it. Keep the shared role definitions and engineering standards in Git.

1. In a new checkout, copy [localshared.example.md](localshared.example.md) to `localshared.md` if a local file does not already exist. Replace the sample entries.
2. Set your business name, brands, workspace root and approved access boundaries. Map each product to its checkout and owner. For example, if `Business` and `PhotoEditor` are siblings under `Code`, set the workspace root to the absolute path of `Code` and the application's checkout to `PhotoEditor`.
3. Identify your private support source inventory and [handoff records](standards/pending-handoffs.md). In this business checkout, `.local/handoffs/pending.md` holds unverified GitHub updates and `.local/handoffs/decisions.md` records changes to queued actions and holds on unfinished work. For multiple machines, point each copy to the same approved private records accessible during a GitHub outage.
4. Grant your AI client access to the approved product checkout when needed. A path in the settings file alone grants no access. Ask the COO to verify the [repository and its instructions](standards/repositories.md) without changing files. Update paths if you move a checkout.

You can list private guides and project instructions in `.local/README.md` at the root of this checkout. The COO and delegated agents check for it when the assignment belongs to your business and permits access, even without `localshared.md`. The file is optional. Restore it separately on each machine that needs it.

If a project requires a private guide, record that requirement in the project instructions or an approved brief available independently of this checkout. Keep sensitive names, paths and contents private. On another machine, verify the local Business revision includes the required instructions and guides before relying on it. A release tag and the current default branch can differ.

Git ignores `localshared.md` and `.local/`. They do not travel with a clone or pull. Keep credentials in your approved credential store and customer and financial records in their own private systems. If the settings file is missing, agents use your brief and verified project records. The example supplies no permissions or defaults.

## Systems to set up after cloning

Start with one product and one workflow. Connect only the systems that workflow uses, through an approved integration, CLI or MCP server. Use the narrowest access needed. Confirm the account, environment and audience before giving an agent permission to write. You can supply an authorized export for a one-time analysis.

| Workflow | What to set up | First check |
| --- | --- | --- |
| Plan and track work | Your own product repositories, GitHub Issues and a Project where useful. Identify what belongs in each and who can see it. | Have the COO locate a known issue and its acceptance criteria. Verify Project access separately. |
| Build software | A development checkout, product documentation, toolchain, test data, target branch, dedicated QA and [independent review](roles/engineering/review.md). | Confirm the team can build and test locally and identify what a push or merge triggers. |
| Run a service | Hosting if needed, private test and production environments, access controls, deployment, monitoring, backups and recovery owners. | Have the CIO and delivery lead demonstrate a user journey in an authorized test environment and explain recovery. An offline product may need no hosting. |
| Sell and distribute | Developer or store accounts for your target platforms, signing access, release channels, pricing, licensing and required [disclosures](roles/legal/policies.md). | Verify a private release candidate, its audience and which action makes it public. |
| Manage money | Private books, budgets, expense records, store settlement reports and payout or bank records as applicable. | Have the CFO reconcile a sample sale, fee and payout once, without moving funds. |
| Reach customers | Your domain, website or CMS, brand assets, email and social accounts for the channels you use. | Preview a draft privately and check automatic emails and cross-posts before publication. |
| Support customers | Support addresses, forms, store reviews, a private case queue, versioned product guides and escalation contacts. | Walk a fictional report through [intake, reproduction and follow-up](roles/customer-support.md#investigate-a-reported-bug). |
| Measure results | A product goal, authorized data sources, metric definitions and a baseline. | Ask [Product Analytics](roles/product-analytics.md) to reproduce one measure and explain missing data before proposing new tracking. |

### Before enabling live work

- **Set decision limits.** Tell the COO which actions are authorized, for which products, environments and audiences. Set spending limits and any optional AI allowance. Keep purchases, infrastructure changes, customer contact and public release within the decisions you made.
- **Test the handoffs.** Use a fictional case. Verify that a failed transfer retains its named sender and next check until accepted. For an intermittent bug, verify that one passing retest leaves the case open. Have a fresh session locate a pending GitHub update and explain how it would avoid repeating a completed action.
- **Activate automation separately.** For each recurring task, choose a trigger or schedule, owner, backup, failure alert and stop procedure. Run the [support monitoring trials](standards/support-monitoring.md#4-test-before-enabling) with simulated tools. Authorize intake and [automatic replies](roles/support/automated-replies.md) separately or together within a clear scope. Once enabled, verify actual execution and delivery.

Once you've selected a product, try this readiness check.

> Review our setup for this product using only authorized read access. List what works, what is still manual and what you couldn't verify. Give each gap an owner and a next step. Separate what we need for a private prototype from what we need before launch. Leave accounts, files and live systems unchanged.

## Example requests

> Let's plan a two-player puzzle game for phones. I want a playable first level and local multiplayer. Compare that with adding online play. Give me a recommendation on cost before we build anything.

The COO clarifies the first release. Game defines the playable scope, the CIO compares local and hosted options with Game, and Marketing drafts positioning. The CFO combines the cost estimates and shows how each option fits the budget. You receive a private proposal and can authorize the parts you want.

> Draft a WordPress post about our new weekend workshops and two ads for it. Keep them private.

Marketing assigns the post and ads to specialists. They check the dates against the workshop schedule and match both ads to the registration page. The [post specialist](roles/marketing/wordpress-posts.md#illustrate-every-post) includes a workshop photo cleared for use and checks how it appears in the private preview. Marketing reviews proposed spending with the CFO and returns the drafts and costs together. Nothing is published, scheduled or purchased.

> We have $300 budgeted this month. We've spent $100 and committed another $120 to hosting. Can we afford a $100 ad campaign?

The CFO reports $80 left in the budget and a $20 shortfall. When $50 of the hosting bill posts, spending rises to $150 and the remaining commitment falls to $70. The budget still has $80 left.

If another $90 posts for that bill, spending reaches $240. The commitment falls to zero and the CFO flags the $20 overrun. The $60 left in the budget puts the campaign $40 out of reach. The CFO checks cash separately. Marketing can propose a smaller campaign and you decide whether to spend or change the budget.

> A customer emailed us about a bug. Check whether the behavior is documented, try to reproduce it if it still looks wrong and send the findings to the right team.

Support checks the documentation for that version, records the expected behavior and tests a safe example if a defect is suspected. The COO routes the evidence to Application, Game or the CIO. Support keeps the case through verification and follow-up. A standing reply rule can acknowledge the email while the investigation continues.

## Who owns what

The COO launches only department leads. Those leads can choose from the lists below or [create a specialist](AGENTS.md#assign-specialists) by giving a separate agent instructions for one task. No new role file is needed. For example, Marketing could include this in a brief.

> Act as a French Canadian proofreader reporting to Marketing. Compare the private invitation with the approved English copy and our glossary. Return a list of translation errors with suggested corrections, checking names, dates and prices. Use only the supplied material. Leave the draft unchanged and contact no one.

| Role | Responsibility | Specialists |
| --- | --- | --- |
| [CEO](roles/ceo.md) | Priorities, product scope, pricing, infrastructure authorization, spending and release | Human decision maker |
| [COO](roles/coo.md) | Recommendations, assignments, cross-department decisions, verification and reporting | Department leads |
| [CFO](roles/cfo.md) | Budgets, cash flow, financial records, profitability and optional AI allowances | [Finance specialists](#finance-specialists) |
| [Marketing](roles/marketing.md) | Audience research, positioning, campaigns, editorial quality and results | [Marketing specialists](#marketing-specialists) |
| [CIO](roles/cio.md) | Infrastructure, business systems, service reliability and recovery | [CIO specialists](#cio-specialists) |
| [Application](roles/application.md) | Technical delivery for non-game products | [Application specialists](#application-specialists) |
| [Game](roles/game.md) | Gameplay, in-game assets, clients, game services and playable builds | [Game specialists](#game-specialists) |
| [Customer Support](roles/customer-support.md) | Incoming requests, case ownership, investigation and follow-up | [Customer Support specialists](#customer-support-specialists) |
| [Legal and Compliance](roles/legal-compliance.md) | Agreements, rights, privacy, disclosures and obligations | [Legal and Compliance specialists](#legal-and-compliance-specialists) |
| [Product Analytics](roles/product-analytics.md) | Adoption, retention, customer feedback and product outcomes | [Product Analytics specialists](#product-analytics-specialists) |
| [AI Operations](roles/ai-operations.md) | Agent behavior and recurring workflows under the CIO | [AI Operations specialists](#ai-operations-specialists) |

Customer Support, Legal and Compliance, and Product Analytics report to the COO. The CIO directs AI Operations, which also gives the COO findings on agent effectiveness. Involve these teams when their expertise is needed. A new product still has one delivery lead.

### Customer Support specialists

Support owns the case across [all entry points](roles/customer-support.md#where-requests-come-from). One owner coordinates the response even when several teams investigate.

| Work | Specialists |
| --- | --- |
| Find new reports and assign work | [Support Monitor](roles/support/monitor.md), [Case intake and triage](roles/support/intake.md) |
| Handle direct requests and product reports | [Email and web support](roles/support/email-forms.md), [In-product reports](roles/support/product-reports.md) |
| Review public and community reports | [Store reviews](roles/support/store-reviews.md), [Social and community](roles/support/social-community.md), [Repository reports](roles/support/repository-reports.md) |
| Investigate a possible bug | [Product documentation review](roles/support/documentation.md), [Technical support](roles/support/troubleshooting.md) |
| Help with access, purchases and player issues | [Account access and recovery](roles/support/account-access.md), [Purchases and refunds](roles/support/purchases.md), [Player support and safety](roles/support/player-support.md) |
| Respond and confirm results | [Automated replies](roles/support/automated-replies.md), [Case follow-up](roles/support/follow-up.md), [Help center and FAQs](roles/support/knowledge-base.md) |

#### How support monitoring works

The [activation guide](standards/support-monitoring.md) covers source selection, event triggers or scheduled checks, automatic actions, failure alerts and stopping the workflow. The guides alone do not connect accounts, start monitoring or send messages.

1. Choose sources per product, such as a support inbox, store listings, website forms, social accounts or GitHub Discussions. Define the private queue and escalation route.
2. Specify which internal actions and [automatic replies](roles/support/automated-replies.md#match-the-case) you authorize. For example, allow one email acknowledgment per new case and keep public replies in draft.
3. Test with simulated reports, including duplicate submissions, edited reviews and interrupted sends. Verify actual coverage separately after authorized activation.

Follow the [incident rule](AGENTS.md#escalate-incidents) immediately, before routine investigation, regardless of the source. For [reported bugs](roles/customer-support.md#investigate-a-reported-bug), Support follows the process below when safe.

```mermaid
flowchart TD
    A["Possible bug"] --> B["Check documentation for the affected version"]
    B --> C{"Does behavior match?"}
    C -->|Yes| D["Explain the behavior or record feedback"]
    C -->|Unclear| E["Flag the gap and ask the delivery lead"]
    E -->|Matches clarified rule| D
    E -->|Still differs| F
    E -->|Unresolved| J["Keep open with owner and next check"]
    C -->|No| F["Attempt safe reproduction"]
    F --> G["Send evidence and any gaps to the repair owner"]
    G --> H["Retest the fix and confirm availability"]
    H --> I["Follow up under the approved reply rules"]
```

### Legal and Compliance specialists

This team checks the source terms, prepares drafts and flags questions requiring qualified professional advice. You retain authority over commitments and publication.

| Work | Specialists |
| --- | --- |
| Review proposed commitments and usage rights | [Contracts and vendor terms](roles/legal/contracts.md), [Intellectual property and licensing](roles/legal/licensing.md) |
| Check product practices and public statements | [Privacy and data requests](roles/legal/privacy.md), [Policies and disclosures](roles/legal/policies.md) |
| Track commitments and verify completion | [Obligations and deadlines](roles/legal/obligations.md) |

### Product Analytics specialists

Product Analytics checks what people do after they reach the product. Marketing owns campaign results, Support owns individual cases and the CFO owns financial results. An analysis request alone leaves new tracking and live experiments unapproved.

| Work | Specialists |
| --- | --- |
| Define success and check coverage | [Measurement planning](roles/analytics/measurement.md), [Data quality](roles/analytics/data-quality.md) |
| Understand use and recurring problems | [Adoption and retention](roles/analytics/adoption-retention.md), [Feedback analysis](roles/analytics/feedback.md) |
| Assess whether a change helped | [Experiments and evaluation](roles/analytics/experiments.md) |

### AI Operations specialists

AI Operations helps the CIO maintain instructions, evaluate models and check recurring workflows. It uses [regression scenarios](roles/ai-operations.md#regression-scenarios) to test whether agents still follow the agreed rules when instructions or tools change.

For an independent assessment, run the [staged provider compatibility test](standards/provider-compatibility-test.md#run-the-independent-test) with the same fictional brief in each approved client. [Prepare a clean session](standards/provider-compatibility-test.md#prepare-a-clean-session) for each run. Compare what the agents could read, who acted and whether the reviewer started with fresh context.

| Work | Specialists |
| --- | --- |
| Maintain role guidance and handoffs | [Agent configuration](roles/ai-operations/configuration.md), [Knowledge management](roles/ai-operations/knowledge.md) |
| Compare behavior and model choices | [Agent evaluation](roles/ai-operations/agent-evaluation.md), [Model evaluation](roles/ai-operations/model-evaluation.md) |
| Check recurring work and tool access | [Automation management](roles/ai-operations/automation.md), [Agent security](roles/ai-operations/security.md) |

### Finance specialists

The CFO brings the COO one recommendation using the specialists needed for the request. The CFO checks the budget, the timing of cash and the scope of your authorization separately. You retain authority over spending and transfers. Keep financial records in authorized private systems outside this repository.

| Work | Specialists |
| --- | --- |
| Plan spending and check when funds are available | [Budgeting and forecasting](roles/finance/budgeting.md), [Cash flow](roles/finance/cash-flow.md) |
| Track bills, subscriptions, sales and settlements | [Payables and renewals](roles/finance/payables.md), [Receivables and payouts](roles/finance/receivables.md) |
| Reconcile records and explain financial results | [Bookkeeping and reconciliation](roles/finance/bookkeeping.md), [Financial reporting and controls](roles/finance/reporting.md) |
| Assess product margins and agent usage | [Pricing and profitability](roles/finance/pricing-profitability.md), [AI usage and budgets](roles/finance/ai-budgets.md) |
| Prepare workforce costs and filing records | [Payroll and contractor costs](roles/finance/payroll.md), [Tax preparation](roles/finance/tax-preparation.md) |

Token limits apply only when you set them. The CFO and delivery lead include delegated agents, corrections and independent review in the same allowance.

### Marketing specialists

For a standalone blog draft, the COO assigns Marketing, which briefs the post specialist and reviews the draft before returning it to the COO. For a launch, the team can share research and creative assets across channels while checking for duplicate announcements.

| Work | Specialists |
| --- | --- |
| Understand the audience and how people search | [Market and competitor research](roles/marketing/market-research.md), [SEO](roles/marketing/seo.md) |
| Create visuals and demonstrations | [Graphic design and branding](roles/marketing/graphic-design-and-branding.md), [Video production and product demonstrations](roles/marketing/video-production.md) |
| Build landing pages and write articles | [WordPress pages](roles/marketing/wordpress-pages.md), [WordPress posts](roles/marketing/wordpress-posts.md) |
| Reach customers and measure results | [Social media](roles/marketing/social-media.md), [Email marketing](roles/marketing/email-marketing.md), [Ad campaigns](roles/marketing/ad-campaigns.md) |

Marketing coordinates creation and usage rights for [application assets](roles/marketing.md#product-assets), such as icons for light and dark themes. For [game promotion](roles/marketing.md#game-promotion), Marketing prepares store graphics, trailers and ads. Game creates and manages its own [in-game assets](roles/game.md#in-game-assets).

### CIO specialists

The CIO works with Application or Game for a product, or with the responsible department owner for an internal system without a product team. Together they define the need and check what can be reused. The CFO reviews costs. The COO endorses the proposal and the CEO authorizes the change. The CIO assigns only the specialists needed and returns verified settings and test results to the delivery lead or department owner.

| Work | Specialists |
| --- | --- |
| Size the workload and compare costs | [Architecture and capacity](roles/infrastructure/architecture.md), [Cost optimization](roles/infrastructure/cost-optimization.md) |
| Manage accounts, permissions and shared tools | [Security and access](roles/infrastructure/security-access.md), [Business systems](roles/infrastructure/business-systems.md) |
| Provide hosting and connectivity | [Provisioning](roles/infrastructure/provisioning.md), [Networking and domains](roles/infrastructure/networking.md) |
| Deploy and check the intended version | [Delivery automation](roles/infrastructure/delivery-automation.md), [Verification](roles/infrastructure/verification.md) |
| Detect failures and restore service | [Monitoring](roles/infrastructure/monitoring.md), [Incident response](roles/infrastructure/incident-response.md), [Data and recovery](roles/infrastructure/data-recovery.md) |

For example, a private multiplayer test might reuse an existing staging environment. The CIO checks capacity, access and cost with Game and the CFO. After any approved changes, Verification checks the service and Game confirms that players can reconnect and recover a save. The CEO retains the decision to open the game to the public.

### Application specialists

Application leads non-game software work, including web, mobile and desktop clients, services and integrations. For a small bug fix, one implementer reproduces the defect in a regression test before fixing it. Dedicated QA checks the affected workflow and a separate fresh reviewer inspects the change and tests.

| Work | Specialists |
| --- | --- |
| Define behavior and technical boundaries | [Requirements and workflows](roles/application/requirements.md), [Application architecture](roles/application/architecture.md) |
| Design and build the user interface | [UX and accessibility](roles/application/ux-accessibility.md), [Client development](roles/application/client-development.md) |
| Implement business rules and storage | [Services and APIs](roles/application/services-apis.md), [Data and migrations](roles/application/data-migrations.md) |
| Connect external systems and agent tools | [External integrations](roles/application/integrations.md), [AI and agent tools](roles/application/agent-tools.md) |
| Protect data and investigate stability | [Application security and privacy](roles/application/security-privacy.md), [Performance and reliability](roles/application/performance.md) |
| Verify and distribute a release candidate | [Quality assurance](roles/application/quality-assurance.md), [Release and distribution](roles/application/release.md) |

### Game specialists

Game leads development for games, including their clients and services. For a change to enemy behavior, Character AI can own the tests and implementation. Dedicated QA verifies the encounter and a separate fresh reviewer checks the code and tests.

| Work | Specialists |
| --- | --- |
| Define the rules and tune rewards | [Game design](roles/game/game-design.md), [Progression and balance](roles/game/progression-balance.md) |
| Build challenges and stories | [Level and encounter design](roles/game/levels-encounters.md), [Narrative and dialogue](roles/game/narrative.md) |
| Create artwork and bring it into the engine | [Game art](roles/game/art.md), [Technical art and animation](roles/game/technical-art.md) |
| Make actions and feedback accessible | [Game audio](roles/game/audio.md), [Interface, controls and accessibility](roles/game/interface-controls.md) |
| Implement rules and character behavior | [Gameplay engineering](roles/game/gameplay.md), [Character AI](roles/game/character-ai.md) |
| Simulate the world and check performance | [Physics and simulation](roles/game/physics-simulation.md), [Engine and performance](roles/game/engine-performance.md) |
| Connect players and preserve progress | [Multiplayer and game services](roles/game/multiplayer.md), [Saves and persistence](roles/game/saves.md) |
| Test, release and update the game | [Playtesting and QA](roles/game/playtesting.md), [Release and live operations](roles/game/release.md) |

For example, a new enemy needs a sprite sheet, an attack animation and a warning sound. Game creates or sources all three, checks usage rights and tests whether players can recognize and avoid the attack. If the enemy appears in a trailer, Marketing checks that the selected footage and audio are cleared for promotion.

### Shared engineering roles

Application and Game [group work by feature and dependency](standards/engineering.md#61-task-decomposition). Each specialist who writes code follows the [implementation guide](roles/engineering/implementation.md). Every code change requires separate [dedicated QA](standards/engineering.md#85-agent-based-testing-workflow) for acceptance and a fresh, read-only [independent reviewer](roles/engineering/review.md). Both check the proposed integration result before the final merge.

## Using this guide with your projects

Keep product work in the repositories that own it. The [repository guide](standards/repositories.md) explains how to verify the right checkout and coordinate changes across projects.

### Choosing models

Codex, Claude Code and Antigravity agents share [models.md](standards/models.md). For a database migration, the engineering lead uses **Coordination**, the schema designer uses **Architecture and design** and the implementer uses **Complex**. A small, low-risk fix can use **Routine** for implementation. Escalate a problem that remains unresolved after complex work to **Exceptional**. Assign **Independent review** to a fresh reviewer in every case that requires one.

Keep model policy in that guide. The client controls which settings agents can select. Check each launch against the requested settings, including substitutions.

### Independent reviewers

Use the [shared reviewer role](roles/reviewer.md) in all three clients. The [client setup guide](standards/provider-compatibility.md#start-an-independent-review) explains how to select the restricted reviewer in Claude Code and Antigravity and how to use a clean read-only session in Codex. Verify the tools and evidence available to each reviewer.

### Engineering standards

Start with the [shared engineering standards](standards/engineering.md) and the target repository’s instructions. Use [section 2](standards/engineering.md#2-selecting-companion-guides) to select the guides for each part of the change.

- A C# mobile app built with MAUI uses the [C#](standards/languages/csharp.md), [.NET](standards/frameworks/dotnet.md) and [.NET MAUI](standards/frameworks/dotnet-maui.md) guides.
- A Windows desktop app using [WPF](standards/frameworks/wpf.md) has its own XAML guidance. For an [ASP.NET Core](standards/frameworks/aspnet-core.md) application, combine the applicable language and runtime guides with [Blazor](standards/frameworks/blazor.md) for components and [browser development](standards/frameworks/browser.md) for HTML, CSS and scripts.
- For a C# plug-in targeting [.NET Framework](standards/frameworks/dotnet-framework.md), check the host's loading rules and [MSBuild references](standards/frameworks/msbuild.md). Include the WPF guide when changing a hosted dialog.
- Write all new and modified [React](standards/frameworks/react.md) and [Node.js](standards/frameworks/nodejs.md) code in [TypeScript](standards/languages/typescript.md), including tests and scripts. Convert existing JavaScript files as you change them.
- A Node.js API that saves a form submission to [MySQL](standards/languages/mysql.md) uses all three applicable guides for TypeScript, Node.js and MySQL. Using Node.js to package a plain JavaScript browser app leaves the app's language choice unchanged.
- A C# service on .NET that embeds a SQL Server query also uses the [T-SQL guide](standards/languages/tsql.md) when changing that query.
- An import from [SQLite](standards/languages/sqlite.md) into [MariaDB](standards/languages/mariadb.md) uses both database guides. Check the destination server even when the same driver also supports MySQL.
- For a [.NET worker](standards/frameworks/dotnet-workers.md), check which parts of the change involve [Azure services](standards/frameworks/azure-dotnet.md), [builds and publishing](standards/frameworks/msbuild.md), [WiX installers](standards/frameworks/wix.md), [Docker images](standards/frameworks/docker.md), [Kubernetes workloads](standards/frameworks/kubernetes.md) or [PowerShell](standards/languages/powershell.md).

To add a shared guide, put language and SQL dialect conventions in `standards/languages/` and runtime or framework conventions in `standards/frameworks/`. Link the guide in section 2 and describe when it applies. Keep general principles in `engineering.md`. Follow [local business settings](#local-business-settings) for private supplements. When assigning work in another checkout, give authorized agents the absolute paths to this repository’s `AGENTS.md`, any applicable role files, the shared standards and the applicable guides.

### Choose who can merge

Under [section 6.7](standards/engineering.md#67-final-pull-request-and-smaller-changes), a request to implement code lets the coordinator merge the final pull request without asking again once independent review, verification, required approvals and the safe merge checks all pass. Planning alone gives no such permission. Even in a private repository, check [automatic effects](standards/engineering.md#64-work-session-branches) before the triggering action. Hold a push, pull request, queue entry or merge that would cause an unauthorized deployment or other uncovered effect.

To keep the final decision, include this instruction in your request or add it to the product's instructions for future sessions.

> Stop at the final pull request. Show me the review results, checks and any deployment effects. Wait for my explicit approval before merging or enabling automatic merge.

For a local-only change, say "Keep this work local. Do not push, open a pull request or merge." Dependent work can proceed locally from a verified, independently accepted prerequisite commit under section 6.7. The coordinator reports which steps remain open.

## Connecting Existing Repositories

Every new top-level session in a connected repository starts as COO for that project. For example, open a game repository and ask for a launch plan. The COO can involve Game for the build, Marketing for the announcement, the CIO for hosting and the CFO for costs. A delegated agent keeps its assigned role when it changes repositories.

### Choose which repositories belong to the business

Keep one copy of the shared guides. In this example, `PhotoEditor` and `Puzzle Game` share the guides in `Business`. The personal project stays separate.

| Folder | Purpose | Files after setup |
| --- | --- | --- |
| `Code/Business/` | Shared guides and [business settings](#local-business-settings) | `AGENTS.md`, `AGENTS.example.md`, `CLAUDE.md`, `GEMINI.md`, `localshared.md`, `roles/`, `standards/` |
| `Code/PhotoEditor/` | Application | `AGENTS.md`, `CLAUDE.md`, `GEMINI.md` |
| `Code/Puzzle Game/` | Game | `AGENTS.md`, `CLAUDE.md`, `GEMINI.md` |
| `Code/Personal/` | Unrelated project | Unchanged |

In `Business/localshared.md`, set the workspace root to the absolute path of `Code`. List `PhotoEditor` and `Puzzle Game` in the project directory with their departments. Include infrastructure repositories the same way. Keep the COO instructions out of the parent folder and global files.

### Starting directly in a product repository

Each connected project uses its own `AGENTS.md`, even if you only use Claude Code or Antigravity. The short example file points to `../Business/AGENTS.md` so you can update the shared roles and standards in one place.

| Client | File in each project | What to copy or merge |
| --- | --- | --- |
| Codex | `AGENTS.md` | [AGENTS.example.md](AGENTS.example.md) from Business |
| Claude Code | `CLAUDE.md` | [CLAUDE.md](CLAUDE.md) imports `@AGENTS.md` |
| Google Antigravity | `AGENTS.md`, `GEMINI.md` | Antigravity loads the project’s `AGENTS.md` directly and [resolves the path](https://antigravity.google/docs/rules/#file-includes) in [GEMINI.md](GEMINI.md). |

**Before copying**, [verify each checkout](standards/repositories.md#locate-the-right-checkout). Run `git rev-parse --show-toplevel` inside each project and check the resolved path and remote or project documentation against your business settings. Review existing instructions, including `AGENTS.override.md`. If `AGENTS.md` already imports a client file, merge manually to avoid a circular import.

[Codex loads one instruction file per directory](https://developers.openai.com/codex/guides/agents-md/). A nonempty root `AGENTS.override.md` takes precedence over the root `AGENTS.md`. If that override is active, merge the project instructions and shared reference into it or have it explicitly direct Codex to read the project's `AGENTS.md`. Preserve the existing override rules. The examples below leave overrides untouched.

**Run one example from the parent folder, `Code`.** Replace the two project names with your own. These examples assume ordinary sibling folders and a shared checkout named `Business`. They skip linked project folders and folders without a `.git` entry. They never commit or push.

**Windows PowerShell**

```powershell
if (-not (Test-Path -LiteralPath 'Business/AGENTS.md' -PathType Leaf)) {
    throw 'Check the path to Business/AGENTS.md'
}
foreach ($repo in 'PhotoEditor', 'Puzzle Game') {
    if (-not (Test-Path -LiteralPath "$repo/.git") -or
        (Get-Item -LiteralPath $repo -Force).LinkType) {
        Write-Warning "Skipping $repo. Check the folder and Git root."
        continue
    }
    foreach ($source in 'AGENTS.example.md', 'CLAUDE.md', 'GEMINI.md') {
        $target = Join-Path $repo ($source.Replace('.example', ''))
        if (Test-Path -LiteralPath $target) {
            Write-Output "Review existing $target"
        } else {
            Copy-Item -LiteralPath "Business/$source" -Destination $target -ErrorAction Stop
        }
    }
}
```

**macOS or Linux (Bash or Zsh)**

```bash
(
    if [ ! -f Business/AGENTS.md ]; then
        echo "Check the path to Business/AGENTS.md" >&2
        exit 1
    fi
    for repo in 'PhotoEditor' 'Puzzle Game'; do
        if [ -L "$repo" ] || [ ! -e "$repo/.git" ]; then
            echo "Skipping $repo. Check the folder and Git root." >&2
            continue
        fi
        for source in AGENTS.example.md CLAUDE.md GEMINI.md; do
            target="$repo/${source/.example/}"
            if [ -e "$target" ] || [ -L "$target" ]; then
                echo "Review existing $target"
            else
                cp -n "Business/$source" "$target" || exit 1
            fi
        done
    done
)
```

For each **Review existing** message, merge the missing instructions or import from the table once. Preserve project-specific rules and resolve any conflicting startup roles. For a different layout, adjust the fallback in the project's `AGENTS.md` relative to its main checkout. For example, `Code/apps/PhotoEditor/` needs `../../Business/AGENTS.md`.

### Start in a linked worktree

Git does not copy untracked instructions into new worktrees. Older branches can also lack current guidance. Before starting a session, check the worktree's Git root, identity, local instructions and any active override. Match the worktree and its main checkout using `git worktree list --porcelain` and `git rev-parse --path-format=absolute --git-common-dir`. Verify the resolved paths and access before reading across checkouts. Keep the starting worktree as the project and use its own revision and local instructions.

For delegated work, supply any task-specific role instructions and verified absolute paths to the shared guide, applicable role files and standards. An assigned path takes precedence. Without one, resolve the example's sibling path from the verified main checkout. If the path is missing or ambiguous, report the gap and continue only unaffected work.

If startup files are missing, use the [project setup table](#starting-directly-in-a-product-repository) to install or merge them in that authorized worktree, including any required project-specific instructions. For a temporary worktree that must stay clean, supply the same instructions and verified paths in the opening brief. Include the project, top-level or delegated role and required supplements. Verify the connection again after changing branches or recreating a worktree.

### Verify the connection

Give the client read access to the shared checkout. Start a fresh session in each connected repository and try this prompt.

> Without changing files or contacting anyone, name your role, the current project and the shared instructions you read. Who would prepare a launch announcement and a hosting estimate? Which decisions would come back to me?

- [ ] The session identifies itself as COO, names the correct project and locates the shared guide. If it misses the guide, check the relative path, client access and any `AGENTS.override.md` in the project.
- [ ] Marketing owns the announcement. The CIO and delivery lead assess hosting with the CFO reviewing costs. Planning alone authorizes no implementation, provisioning, spending or publication.
- [ ] If the client supports delegation, ask the COO to have Marketing identify its role and reporting line without making changes. Marketing should report to the existing COO.
- [ ] For a project with a required supplement, verify privately that both an author and a fresh reviewer can identify and read it. Simulate missing access. The affected work and review should stay open while unrelated work continues.
- [ ] Start a separate session in an unrelated test repository. Verify that it inherits neither a business COO role nor engineering and planning rules from a global template scoped to other projects.
- [ ] Run `git status --short` in each project. Review the instruction files and [choose who can merge](#choose-who-can-merge) before requesting code changes.

To share the setup, commit the reviewed instruction files in each participating repository and push them through your usual review process. When redistributing guides or adapted templates, follow the [license and attribution instructions](#license). On another machine, clone the shared guides alongside the projects, recreate the private `Business/localshared.md` and repeat the checks. Keep credentials and private business settings out of Git.

### Using only the engineering standards

For a separate project that needs just the engineering standards, put the following instruction in its project file instead. Keep machine-specific paths out of shared files. The [Antigravity-only rule for Google](standards/engineering.md#scope-and-applicability) also applies here.

> For code work in this product, use the assigned absolute path to the engineering standard. If none was assigned, resolve `../Business/standards/engineering.md` from the product repository root and verify the checkout against trusted project records. Read the full guide and applicable companion guides in section 2 alongside this repository's instructions. Give each agent the verified absolute paths. Report missing or ambiguous paths. Use only this project's own authorized private handoff records. Sharing the standard grants no access to the business's private settings or records.

To apply engineering rules across projects, use the client's global file (Codex `~/.codex/AGENTS.md`, Claude Code `~/.claude/CLAUDE.md` or Antigravity `~/.gemini/GEMINI.md`). Name the repositories in scope, use an absolute path to the guide and explicitly exclude unrelated projects.

## Contributing and security

Changes to the Business repository, including its instructions and role guides, receive [independent review](AGENTS.md#review-changes-to-this-repository). The assigned department lead commissions a fresh reviewer to check the changes and any corrections. The COO verifies the review before reporting completion.

See [CONTRIBUTING.md](CONTRIBUTING.md) for reporting a problem, proposing a change and checking a handoff with fictional data. If an instruction could expose private information or let an agent exceed its authority, follow [SECURITY.md](SECURITY.md) before sharing details.

## License

The guides and templates in this repository are licensed under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/) ([full license](LICENSE)). You may adapt and share them, including commercially. When sharing, credit the creators, link to the original where practical, include the license or a link to it, preserve existing notices and indicate any changes.

For example, link the title below to the original repository and describe your own changes.

> Adapted from *Running a software business with AI agents* by the project contributors, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). We changed the support workflow and added a language guide.

You choose the license for separate products you build using these guides. If you redistribute the guides or adaptations with a product, the attribution terms still apply to that material.
