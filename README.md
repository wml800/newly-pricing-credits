# Newly Pricing: Every Plan, What a Credit Actually Buys, and the Total Cost Before Your App Hits the Store

Newly — the AI app builder formerly known as Natively — does one specific thing: you describe an app in plain English, its agent writes a React Native (Expo, TypeScript) app that runs natively on both iPhone and Android, and you can send an iOS build straight to TestFlight from the chat. It is not a free tool, and it is not subtle about that. New accounts start at 0 credits. You need a positive balance before the agent will build anything.

So the honest starting point for "newly pricing" is this: plans run from **$25/month for 100 credits up to $1,600/month for 6,400 credits**, every tier works out to **4 credits per $1** (25 cents a credit), annual billing takes **20% off**, and there is **no free plan or free trial**. The full picture — including the costs Newly doesn't put on its pricing page and the ways credits expire — is below.

*(Heads up on the links in this article: they're affiliate links to Newly's site, which means I earn a commission if you subscribe through them. It doesn't change the price you pay, and everything here is written so you can verify each number on Newly's own pages before you decide.)*

## All 7 plans at a glance

Every tier includes the identical feature set — the Newly Agent, iOS and Android builds, TestFlight and App Store Connect upload, Google Play upload, app landing pages with custom domains, and human chat support. The only thing that changes across tiers is how many credits land in your account each month.

| Monthly price | Credits / month | Yearly (20% off) | Buy |
| --- | --- | --- | --- |
| $25 | 100 | $240/yr (≈$20/mo) | [Get the $25 Newly Apex plan](https://newly.app/?ref=li1t) |
| $50 | 200 | ≈$40/mo equivalent | [Get the $50 plan](https://newly.app/?ref=li1t) |
| $100 | 400 | ≈$80/mo equivalent | [Get the $100 plan](https://newly.app/?ref=li1t) |
| $200 | 800 | ≈$160/mo equivalent | [Get the $200 plan](https://newly.app/?ref=li1t) |
| $400 | 1,600 | ≈$320/mo equivalent | [Get the $400 plan](https://newly.app/?ref=li1t) |
| $800 | 3,200 | ≈$640/mo equivalent | [Get the $800 plan](https://newly.app/?ref=li1t) |
| $1,600 | 6,400 | ≈$1,280/mo equivalent | [Get the $1,600 plan](https://newly.app/?ref=li1t) |

One note on the yearly column: Newly's billing docs state a flat 20% discount for paying 12 months up front, and the pricing page displays the entry tier at **$240/year (which works out to $20/month, or 20 cents a credit)**. The figures for the larger tiers follow from that same documented 20% rule; the pricing page is the place to confirm the exact charge for your tier before paying.

If you already know you want in, 👉 [the Newly pricing and signup page](https://newly.app/?ref=li1t) is where you pick a tier. The rest of this article is about the details that actually determine whether $25/month is enough — or whether you'll be topping up by week two.

## What a credit actually buys

This is the part most pricing summaries get wrong, because Newly doesn't charge a fixed rate per action. Credits are spent on **messages to the Newly Agent and the automatic fix turns it takes when a build fails or the app crashes**. The cost scales with the work: a quick question might cost a fraction of a credit; the first build of a new app can burn dozens.

What doesn't cost credits, according to Newly's docs:

- Previewing your app in the cloud iOS and Android simulators in the browser
- Native builds themselves, including APK downloads for Android
- Uploading an iOS build to TestFlight
- Newly Backend hosting — the built-in sign-in service, API service, file storage, and Postgres database your app gets per environment. (This is currently free of credits, and the docs are explicit that Newly does not connect to Supabase, Firebase, or other backend providers — the backend is theirs or nothing.)

Two practical consequences. First, your biggest single credit sink is likely to be a fresh app's first build plus the iteration right after it, so if you're planning several apps, the math changes quickly. Second, the automatic fix turns count — if the agent goes down a wrong path and keeps "fixing," those turns each cost you. Newly's own docs recommend prompting in a way that limits this: be specific about what you want and where, ask for one change per message, use **Ask** or **Plan** mode to agree on an approach before letting the agent build, hit the stop button when a turn is heading somewhere wrong, and use **Restore to here** to roll back instead of asking the agent to undo its own changes.

You can watch your burn rate in the app: the sidebar shows your balance under your name, the **Billing** tab breaks your balance down by source (plan, top-up, or granted by Newly), and the **Usage** tab shows the last 7, 30, or 90 days of spending split by area and by project.

## The expiry rules — read this before you subscribe

Three kinds of credits can sit in your account, and they behave differently:

1. **Plan credits** — added every month, and **whatever you didn't use expires at the end of each monthly allowance**. No rollover, ever. The next month's batch arrives on schedule.
2. **Top-up credits** — one-time purchases that last **12 months** and are only spent after your plan credits run dry.
3. **Credits from Newly** — granted credits that **never expire**.

Within each kind, the credits expiring soonest get spent first. When you're on a paid plan, that means your monthly batch drains before your top-up balance is touched — which is good for you, since top-ups are the more expensive credits.

That no-rollover rule deserves a moment of honesty, because it's the main way people feel burned on renewal. If you buy the $25 plan, use 30 credits, and get busy for a month, 70 credits vanish. The same applies even on yearly billing: you pay for 12 months up front, but credits still arrive and expire monthly. If your usage will be lumpy — a heavy build month followed by quiet months — top-ups are actually the more forgiving instrument, since they survive 12 months.

## Top-ups, and when Newly makes you buy a plan first

A top-up is a one-time credit purchase from the **Add credits** tab in Billing. The range is **$5.80 to $2,900, buying $5 to $2,500 worth of credit** — which is to say top-up credits run about **16% more expensive per credit** than plan credits (the entry point is $5.80 for 20 credits, roughly 29 cents each versus 25 cents on a plan). Top-up credits last 12 months from purchase.

One catch: Newly may require you to hold a plan before selling you one-time credits. If that applies to your account, Billing will tell you so directly: "One-time credits can be added once you have a plan."

## Paying less: annual billing, gift links, and promo codes

**Annual billing.** Switch your billing cycle to yearly and pay 12 months at once for 20% less. Credits still arrive monthly and still expire monthly. Two things worth knowing before you commit: you **can't switch an annual plan back to monthly inside the app** — that requires contacting support — and if you cancel, the credits already delivered in the current month follow the normal expiry rule.

**Gift links.** If Newly has sent you a gift link, opening it and signing in claims **one free month of the $25 plan (100 credits)** — no card required, and it doesn't renew. The restrictions: the gift only works for an account that doesn't already have a plan, and gift links expire 30 days after they're created. If someone shared a gift link with you, that's the closest thing Newly has to a free trial.

**Promotion codes.** Enter them at checkout when buying a plan. A discounted plan still delivers the full plan's credits, so a code cuts your price without touching your credit allowance.

## Who's allowed to buy (this trips up teams)

Billing rights in Newly sit entirely with the **organization owner**. Admins see a notice telling them only the owner can add credits or change the plan; regular members don't even see the Billing option. Being an **Admin on a specific project** — managing that project and its people — confers zero billing rights. Roles and project access are separate systems.

Two related rules for teams: owners and admins can set **monthly credit limits** capping how much each person spends on prompts, and if you're working in a project someone shared with you, **the project owner's organization pays for the turns** — not yours.

## The costs that aren't on Newly's pricing page

Newly's own pricing page says it plainly: developer accounts, domains, and connected services cost extra. Concretely, to actually ship:

- **Apple Developer Program** — required to publish to TestFlight and the App Store, and Apple charges its membership fee directly (the familiar $99/year that every builder's users pay).
- **Google Play Console** — required for Android distribution, again billed by Google, not Newly.
- **Store review is your job.** Newly builds and uploads your iOS app to App Store Connect and TestFlight, and prepares a signed Android build for Google Play's internal testing track — but the docs are clear that Newly does not press "submit for review." You do that, and you deal with the review process.
- Custom domains, if you want one on your landing page.

None of this is unique to Newly — every competitor's users face the same Apple and Google fees. But if you're budgeting, "Newly pricing" is really "$25/month plus a developer account plus your time in store review."

## How Newly's pricing stacks up against the alternatives

Fair comparison, because Newly is not the right pick for everyone:

- **Rork** starts at $20/month and has a free plan. It also generates React Native mobile apps from prompts, making it Newly's closest direct rival.
- **Vibecode** starts at $20/month, makes your first app build free, and writes native Swift/SwiftUI for iOS and native Kotlin for Android rather than one React Native codebase. It also submits your Swift app for review for you, which Newly doesn't. Trade-off: full code download only kicks in on its $50 Pro plan, while Newly includes ZIP export, CLI access, and two-way GitHub sync from its $25 base tier.
- **Lovable** ($25 monthly, less on annual billing) and **Bolt** ($25 monthly, less on annual) both have free plans — but both are web-app builders. If your goal is a website or web app, either will serve you better than Newly, which doesn't host a web version of your app at all (it can build a marketing website *about* your app, but the app itself is mobile).
- **Replit** starts at $20/month with a free plan and covers a much broader range of projects, though it's a general coding agent rather than an app-to-the-stores pipeline.

The honest summary: among these, Newly is the only one with no free plan and no free trial, and its plan credits are the only ones that don't roll over. What you're paying a premium for is the end-to-end native pipeline — chat to a real native iOS/Android app, built-in backend with auth and Postgres, TestFlight upload from the conversation, store visuals, and code you can walk away with (ZIP, CLI, or GitHub sync) from the cheapest tier.

## What early users report

Independent coverage of Newly is still thin. It holds a **4.0 rating on Trustpilot from 27 reviews**, with most recent feedback praising how quickly a described app materializes — "just tell them what you want" is the recurring theme. Critical notes from independent reviewers center on exactly what this article has flagged: credit costs per message are hard to predict across a long iteration cycle, and one reviewer reported an APK build taking longer than advertised. Worth factoring in if you're on the fence: your first month is effectively a paid experiment, and picking the $25 tier rather than a larger one limits the cost of finding out whether the agent handles your particular app idea cleanly.

## So which plan should you buy?

- **Learning the tool or building one small app:** the **$25 plan (100 credits)**. It's the same full feature set as every other tier, and if you prompt economically — plan before build, one change per message — 100 credits covers a first build plus a meaningful round of iteration. 👉 [Start on the $25 Newly Apex plan](https://newly.app/?ref=li1t)
- **Building seriously, with apps already in the stores:** step up to the **$100–$400 tiers**, where 400–1,600 credits a month absorbs the fix-turn churn that bigger projects generate. 👉 [Compare tiers on Newly's pricing page](https://newly.app/?ref=li1t)
- **Lumpy or unpredictable usage:** a smaller plan plus top-ups may beat a big plan, since top-ups last 12 months while plan credits die at month's end.
- **Want to try before paying:** there's no trial — your realistic options are a gift link (one free month of the $25 plan, if you can get one) or accepting that the entry price is the trial. If that's a dealbreaker, the free-plan alternatives above are the honest answer, and if you mainly need a web app rather than a store app, Lovable or Bolt fit better.

Whichever way you go, set a calendar reminder for day 25 of your billing month. Unused plan credits don't roll over, and the single most common pricing regret with Newly is paying for a full month's batch and spending a third of it.
