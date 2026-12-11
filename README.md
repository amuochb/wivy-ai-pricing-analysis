# Is wivy.ai legit? Who runs it, what "$0.04/s" actually buys, and why two different products are called Wivy (plans, limits and refund rules compared)

Yes, wivy.ai is run by a traceable company: Cinnamon Technology Limited, registered in England and Wales under company number 15351712, which also operates the AI UGC ad tool MakeUGC. The brand is young, independent coverage is thin, there is no free trial, the cheapest way in is a $15 credit pack, and every payment is final. This article checks the company record, all four plans, the billing details Wivy's own pages disagree on, and the one thing that will mislead you most if you only search the brand name: a separate company called wiv.ai also sells a product named Wivy, and it has nothing to do with video or image generation.

> **Short answer on which plan:** buy the $15 pay-as-you-go pack first and burn it on the clips you'd actually publish. Move to Create at $39/month, or $21/month billed yearly, only once you know you'll generate every month.
> 👉 [Open a Wivy account and pick up the $15 credit pack](https://wivy.ai/sign-up?ref=likk)

## Wivy plans and prices at a glance

Wivy bills in credits. Each model has a fixed credit cost per second of video or per image, and the dollar value of a credit depends on how you bought it.

| Plan | Credits | Price and billing | Who it fits | Get it |
| --- | --- | --- | --- | --- |
| Pay as you go | 2,000 credits, one-off | $15, no subscription | Testing one model or one campaign | [Buy the $15 pack](https://wivy.ai/sign-up?ref=likk) |
| Create | 3,000 credits per month | $39/month, or $21/month billed yearly | Solo creators publishing every month | [Start Create](https://wivy.ai/sign-up?ref=likk) |
| Pro | 20,000 credits per month, plus 133 bonus credits | $149/month, or $82/month billed yearly | Small teams needing more seats and parallel generations | [Start Pro](https://wivy.ai/sign-up?ref=likk) |
| Enterprise | Custom | Custom pricing | Buyers who need contracts, invoicing and seats | [Request Enterprise pricing](https://wivy.ai/sign-up?ref=likk) |

Two caveats on that table, both from Wivy's own materials as published in December 2026:

- **The pay-as-you-go price is stated two ways.** The plan card says 2,000 credits for $15. The pricing FAQ describes top-ups at $19 per 1,000 credits. That changes the effective cost per 1,000 credits from $7.50 to $19, which is a big enough gap to check on the checkout screen before you pay.
- **Cost per 1,000 credits varies by plan**, calculated from the listed prices: $7.50 on the $15 pack, $13 on monthly Create and $7 on yearly Create, about $7.45 on monthly Pro and $4.10 on yearly Pro. All plans, including pay-as-you-go, are listed as including every model, HD to 4K export, watermark removal and commercial use.

Wivy also says credits bought through plans and top-ups never expire. Its terms say credits last for the period shown when you buy. Those two statements don't match, so read what the checkout page tells you.

## Who is behind wivy.ai?

The operating company is Cinnamon Technology Limited, company number 15351712, registered at Silverstream House, 45 Fitzroy Street, London W1T 6EB. The public register shows it as active, incorporated on 14 December 2023, with two active directors and accounts made up to 31 December. Its filings carry two SIC codes: mail-order retail and software development.

A few specifics matter more than the registration itself if you're deciding whether to send money:

- **Payments go through Stripe.** Wivy states it does not store full card numbers or card security codes.
- **Google sign-in asks for OpenID, email and profile only.** No Gmail, Drive, Calendar or contacts access, and Google's access, refresh and ID tokens are not kept in Wivy's account database.
- **Infrastructure and processors are named:** Vercel, Neon, Amazon Web Services, Cloudflare, Stripe, Google and Resend. The privacy policy took effect on 20 November 2026.
- **The "Trusted by 10,000+ companies" line on the homepage is the company's own claim.** There's no third-party audit behind it, so treat it as marketing rather than evidence.

Same owner, different product: MakeUGC is the sister tool built specifically around UGC-style ads with AI actors, starting at $1 with plans from $59/month. Wivy is the broader platform, covering multiple models, an agent, an API and an MCP connector, and its homepage also claims the agent can cast AI actors and assemble full ads. If UGC product ads are your only use case, compare the two before choosing.

## There are two different companies selling something called Wivy

This is the part most write-ups miss. Search the brand name and you'll hit two unrelated businesses:

- **wivy.ai** is the generative media platform in this article: video, image, audio and 3D through one API, a web app and an MCP server.
- **wiv.ai** is a FinOps automation platform that connects to AWS, Azure and Google Cloud, surfaces cloud cost savings, and runs human-approved workflows to fix them. It was founded by Roni and Gil, the team that previously led Pileus to its acquisition by Anodot, is listed on AWS Marketplace and reviewed on G2. It also offers **a product called Wivy**, described as an AI FinOps agent that acts on plain-English requests.

So if you found a G2 review page, an AWS Marketplace listing or a Slack-integration screenshot for "Wivy", you were probably looking at the cloud-cost tool. That product has no video generation, no credit packs and no $0.04 per second pricing. Keeping the two apart matters because a bad or good impression of one shouldn't be carried over to the other.

## What "$0.04 per second" actually buys

The headline rate is real, with a condition attached. Seedance 2.5 at **$0.04 per second corresponds to 480p output at the $15-for-2,000-credits rate**. Resolution drives the cost up steeply from there. Using Wivy's own credit rates:

| Model and setting | Credits for one clip | Cost at $15 / 2,000 credits | Cost at $19 / 1,000 credits |
| --- | --- | --- | --- |
| Seedance 2.5, 480p, 10s | 54 | $0.41 | $1.03 |
| Seedance 2.5, 720p, 10s | 255 | $1.91 | $4.85 |
| Seedance 2.5, 1080p, 10s | 644 | $4.83 | $12.24 |
| Kling 4.0, 720p, 10s | 121 | $0.91 | $2.30 |
| Kling 4.0, 1080p, 10s | 268 | $2.01 | $5.09 |
| Veo 3.1, 1080p, 8s | 159.2 | $1.19 | $3.02 |

Dollar figures are conversions at Wivy's published credit rates, not quotes from the site. Veo 3.1 clips run 4 to 8 seconds, so that row uses the 8-second maximum.

The jump from 480p to 1080p on the same Seedance clip is roughly twelve times the cost. If you budget from the "$0.04/s" line and then render at 1080p, your credits will disappear about twelve times faster than expected.

Plan for real output, not for one clip. Create's 3,000 monthly credits buy, on Wivy's own table, about 117 seconds of Seedance 2.5 at 720p (11 complete 10-second clips), 247 seconds of Kling 4.0 at 720p (24 clips), or 150 seconds of Veo 3.1 at 1080p (18 complete 8-second clips). Subtract the drafts you'll discard.

The model list is broad: Seedance 2.5, Kling 4.0, Kling Avatar 2.0, Veo 3.1, WAN 3.0, Grok Imagine 1.5 and OmniHuman 2 for video; GPT Image 2, Nano Banana and Seedream for images; ElevenLabs for voice. Wivy says new models are added often, so confirm the current lineup before planning around one.

👉 [Check the pay-as-you-go pack and test a 720p clip before committing](https://wivy.ai/sign-up?ref=likk)

## What the terms say that the pricing page doesn't

Before any top-up, these are the constraints worth knowing:

- **No refunds.** Every payment is final and non-refundable, apart from rights the law gives you. There is no money-back window.
- **No free plan, trial or free credits.** The $15 pack is the entry point.
- **The balance model is described two ways.** The pricing FAQ says API, SDK and MCP calls draw on a separate Developer USD balance at API rates. The homepage says you pay from one credit balance with the same prices in the app, through MCP and through the API. Check Billing in your dashboard before you fund API work.
- **API keys carry full account permissions.** The terms say keys and MCP connections act with the account's full rights, so issue a restricted key per tool rather than reusing one.
- **Output rights are narrower than the marketing line.** The FAQ says flatly that you own everything you generate, including for commercial projects. The terms say Wivy assigns whatever rights it holds, doesn't promise outputs are unique or copyrightable, and that each model maker's usage rules also apply. For paid client work, work from the terms version and check the upstream model's policy.
- **Inputs leave Wivy's systems.** Prompts and files are sent to the model providers needed to fulfil the request, and their handling varies by provider. Don't submit confidential or sensitive personal data without checking.
- **Real people need documented consent.** Cloning a face or voice without permission, fake endorsements and deceptive deepfakes are prohibited, and AI content has to be labelled where a platform or the law requires it.

👉 [Create a Wivy account and read the checkout terms before your first top-up](https://wivy.ai/sign-up?ref=likk)

## Can you trust the "lowest price in the world" claim?

Not as stated. Wivy's official account calls it the lowest-cost API for AI video, images and audio, with "save 70%+" and models "up to 5× cheaper". The homepage backs this with a comparison table against fal, Higgsfield and kie.ai, using competitor prices Wivy says it checked on 17 November 2026.

Two problems. The table doesn't state resolution, clip length or mode, while Wivy's own prices start from its lowest setting, so it isn't a like-for-like comparison. And in Wivy's own table it loses on OmniHuman 2: $0.0893 per second against kie.ai at $0.07.

The fair conclusion is that Wivy's rates on some models look competitive and the claim isn't proven across the board. A public reply under the launch post said the platform's bitrate and pricing impressed the commenter against other tools, but that's one reply under a brand post, not an auditable test. Check the per-second credit cost for the model and resolution you'll actually use.

## How the MCP and API keep an AI agent from overspending

If you're wiring Wivy into Claude, ChatGPT or Cursor, the spending controls are the part that makes it usable rather than risky.

Wivy publishes a remote MCP endpoint you paste into the connector settings. In Claude: Customize, Connectors, add a custom connector, paste the address, sign in with your Wivy account, then enable Wivy in a new conversation. In ChatGPT you add a custom MCP server with the same address. In Codex, Cursor or any other client, you create a scoped API key in the Wivy dashboard and use it as a Bearer token.

Every generation runs three steps: a quote, your approval, then the submit. The quote shows a maximum price in US dollars, so you see the ceiling before anything is charged. Workspace owners can set daily and monthly spending limits, which is the setting to configure before connecting any agent.

Uploads are capped at 100 MiB per file and retained for 90 days. The API side uses one Bearer key with scopes, a quote, a submit and then polling for the result, since video jobs run in the background. TypeScript and Python SDKs, auto top-up and low-balance alerts are listed as available.

## Which plan to buy, and what to check at checkout

Match the plan to how often you'll generate, not to how big the credit number looks:

- **Want to verify quality with your own prompts:** the $15 pay-as-you-go pack. No subscription, no renewal, and 2,000 credits is enough for several 720p test clips or a lot of 480p ones.
- **Generating every month:** Create billed yearly at $21/month works out to $252 for the year against $468 paying monthly. At 3,000 credits a month that's around 11 Seedance 720p clips of 10 seconds per month.
- **Multiple seats or parallel jobs:** Pro at $82/month billed yearly is $984 a year against $1,788 monthly. Unless you need the seats and 20,000 monthly credits, the gap rarely pays for itself.
- **Enterprise:** only worth pursuing if you need a contract, invoicing or procurement sign-off.

Two things to confirm on the purchase screen: whether the pay-as-you-go pack charges $15 for 2,000 credits or $19 per 1,000, and which balance the dashboard's Billing section says MCP and API usage draws from. Both are described inconsistently across Wivy's pages, and both change what your first $15 actually returns.

👉 [Start with the $15 Wivy pack and measure cost per usable clip](https://wivy.ai/sign-up?ref=likk)
