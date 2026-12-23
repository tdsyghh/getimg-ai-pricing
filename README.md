# Getimg AI Review: Every Plan, Every Model, Every Credit — What It Actually Costs Before You Subscribe

getimg.ai is not an image model. It's a subscription workspace that resells access to other companies' models — GPT Image, Nano Banana, FLUX.2, Seedream, Qwen, Grok Imagine on the image side, plus Kling, Veo, Seedance and Wan for video — behind one credit balance, starting at $15 a month. That single fact decides whether it's a good buy for you. The models themselves are not getimg's; two of the best ones (Nano Banana 2 and GPT Image 2, which tied at 9.4/10 in a 90-image benchmark run by an independent review site this year) are available free inside Gemini and ChatGPT within daily limits. What you're paying getimg for is the workspace around them: every model in one tab, one bill instead of six, editing and upscaling attached, team seats, batch generation and explicit commercial rights on every paid plan.

So the honest verdict up front: getimg.ai is worth the money if you're a team or a regular creator who genuinely uses several models plus video and audio and wants them under one roof. It's not worth it if you mainly want the two best image models (use them free in Gemini and ChatGPT), if you need a free tier (there isn't one), or if you only ever use one polished model (subscribe to that model directly). If that first description fits you, here's 👉 [getimg.ai's current pricing and plans](https://getimg.ai/pricing?via=frvps-nuai) — everything below you can check against that page line by line.

## The plans, all of them

| Plan | Monthly price | Billed yearly | Credits / month | What changes |
| --- | --- | --- | --- | --- |
| Entry | $15 | $180/yr ($15/mo, no discount) | 8,000 | Selected models only, 4K upscaling, 2 runs at a time |
| Core | $35 | $312/yr ($26/mo) | 19,000 | All models, 8K upscaling, 4 at a time, 2 team seats |
| Plus | $79 | $708/yr ($59/mo) | 42,500 | 16K upscaling, 8 at a time, credit top-ups, 5 team seats |
| Ultra | $199 | $1,788/yr ($149/mo) | 107,500 | 10 at a time, top-ups, 10 team seats |

Three things the table doesn't show. Yearly billing discounts Core, Plus and Ultra by up to 26% (Core drops from $35 to $26 a month); Entry gets no yearly discount at all — it's $15 either way. Entry is limited to a subset of models, which quietly undercuts the platform's main selling point; all-models access starts at Core. And every plan includes commercial rights to what you generate.

getimg's own pricing page does the math on the credits: Entry's 8,000 credits cover roughly 114 Nano Banana 2 images or about 26 short UGC-style videos. Since Auto mode bills a flat 50 credits per 1K image, the same balance is 160 Auto images. Both numbers come from the same page, and both are worth knowing before you pick a tier. If you're ready to commit, 👉 [the plan picker is here](https://getimg.ai/pricing?via=frvps-nuai) — just read the refund rule in the fine-print section below before your first big batch.

There is also an API, and it is a completely separate product: pay-as-you-go in dollars (images from $0.015 each, video from $0.022 per second), not covered by subscription credits, with a somewhat different model list. Developers should price against the API page directly; this review is about the subscription workspace.

## What each model actually costs

The most useful hands-on test I found — run in late September 2026 against the account's own credit ledger — found that the price displayed next to the prompt box matched every actual charge, across models, resolutions, prompts and reference images. That matters, because the spread is enormous: 20 credits for the cheapest serious model, 140 for the most expensive. A 7x range inside one subscription means tier choice matters less than model choice.

Per 1K image, at Entry-plan rates (roughly $0.0019 per credit):

| Model | Credits | Real cost | Delivered size | Speed |
| --- | --- | --- | --- | --- |
| Qwen Image 3.0 Pro | 20 | ~$0.04 | 1440×1440 | 100–140 s |
| FLUX.2 [pro] | 30 | ~$0.06 | 1024×1024 | 15–20 s |
| Seedream 5.0 Pro | 50 | ~$0.09 | 1024×1024 | 70–80 s |
| GPT Image 2.5 Sunburst | 60 | ~$0.11 | 1024×1024 | 15–30 s |
| Nano Banana Pro | 140 | ~$0.26 | 1024×1024 | ~30 s |
| Auto | 50 flat | ~$0.09 | varies | varies |

Resolution is where the rate moves. GPT Image 2 jumps from 110 credits at 1K to 250 at 2K. Seedream 5.0 Pro doubles from 50 to 100. Nano Banana Pro stays flat between 1K and 2K, then jumps to 250 at 4K. A few older models — Seedream 4, 4.5 and 5.0 Lite — charge one price at every resolution they offer, which makes them the obvious pick when you need a big file and don't care which generation drew it. One more quirk in Qwen's favor: its "1K" came back at 1440 pixels square while everything else delivered 1024, so per pixel it's cheaper than the table suggests.

On quality, the same test put the same prompts through five top models and found all of them passed on text rendering and hands — the differences were taste, not accuracy. That matches the independent benchmark numbers: Nano Banana 2 and GPT Image 2 tied at 9.4/10, with Ideogram at 9.0 as the only other tool that reliably spells.

## Auto mode is the pricing story

Auto is the default in the composer and the centerpiece of getimg's pitch: describe the job, the platform picks the model, and it bills a flat 50 credits at 1K no matter what it chose. In the September test, Auto routed to GPT Image 2 (110 credits when chosen by hand) and Nano Banana Pro (140). A single-image check in late November saw it pick GPT Image 2.6 Flare at the same flat 50. You only find out which model you got by opening the result's detail view, which lists the model, delivered size and prompt.

The math cuts both ways. On hard prompts, Auto is the cheapest door into the expensive models on the platform — 50 credits for something that costs 110 or 140 by hand. On easy prompts, it's a markup: if Auto sends a simple job to a model that costs 20 or 30 credits manually, you paid a 60–150% premium for the convenience. Two test runs can't tell you how often it routes up versus down. My suggestion, and the one thing I'd insist on for your first dozen runs: keep the detail view open next to the composer and check what Auto actually picked. If it's burning 50 credits on jobs a 20-credit model handles fine, switch to manual mode and pocket the difference.

## Editing, upscaling and video

Editing with a chosen model costs the same as generating with it. Upscaling is a different beast, because the two headline upscalers are not one product at two prices. SeedVR2, at 10 credits to 4K, sharpens what's already there — in the test it sharpened real edges, added faint grain to a sky and introduced one thin stray line beside a lantern. Topaz Bloom 2, at 100 credits for 4K (50 at 1K, roughly 400 at 16K), repaints the image — it added a starburst to a lamp, brushy texture to a wall, turned spray into beaded foam and pushed the frame toward blue. When the output has to match the original, the 10-credit option is the right tool. When you want the picture improved and accept that it changes, pay for Bloom 2. The upscale menu also lists Topaz Wonder 3.5, Topaz Standard 2 and Crystal Upscaler, which the test didn't run.

Plan tier gates the upscale ceiling: 4K on Entry, 8K on Core, 16K on Plus and Ultra. Video, music and speech run off the same credit pool, and video is where balances die. Kling 4.0 stretches to 30-second clips with first- and last-frame control, but one reviewer found a single 6-second video burned nearly a third of an entry-level monthly allowance. Treat video as an occasional tool unless you're on Plus or Ultra.

## The fine print that actually bites

This is where getimg earns its mixed reputation, so read it before you buy.

**No free tier, no trial.** The pricing page lists no free plan. New accounts have been getting a one-time starter balance — a hands-on check on November 30 found about 150 credits, enough for three Auto-mode images — but don't count on more than that. You commit money on day one.

**Credits don't roll over.** Unused credits vanish at month's end, and the balance renews on your original signup day. Estimate your month before choosing a tier; a premium video model can eat a light user's allowance in a handful of runs.

**The refund window is narrow.** You can get a refund only if you've used fewer than 100 credits and you're within 3 days of your subscription start or renewal. Discounted or promotional purchases aren't refundable. Practically, that means you should burn a few cheap test images — not a video batch — in your first days, and check the credit cost shown above the action button before every run, since it shifts with model, resolution and batch size.

**Top-ups are gated.** Only Plus and Ultra can buy extra credits, and only when less than 10% of the monthly balance remains. Entry and Core users who miscalculate just wait for the reset.

**Failed generations have been reported to still cost credits.** A July review's testing found black-frame and filter-blocked generations deducting credits anyway, and an aggressive content filter catching fully-clothed, non-explicit prompts. Budget a few percent of waste into any per-image math you do.

**Custom model training is gone.** The "2.0" overhaul retired DreamBooth-style training and the 65+ community model library on March 1, 2026. The Elements feature (saved people, products, styles you summon with @name) covers style reference, but it is not the same as training a model on your own subject. Power users who built custom models lost them.

**Trust scores split cleanly along that overhaul.** getimg sits around 4.7/5 on G2 but 2.7/5 on Trustpilot — and the Trustpilot figure comes from just 11 reviews, so treat it as a thin sample, not a verdict. The complaints cluster on credit costs, the redesign and refund handling.

**Batch work in the web app has friction.** In the September test, the create button locked during generation and sometimes stayed locked until a page reload, finishing a job reset the prompt box to the previous prompt, and results downloaded one by one with AI-invented filenames — painful for catalog work that needs matching back to product codes. A later session with hand-picked models accepted five parallel jobs, so behavior varies. Batch size by plan is 2, 4, 8 and 10 simultaneous generations. For serious volume, the API exists for exactly this, but it's a separate purchase as noted above.

One genuinely nice extra: getimg runs an MCP server that works with Claude, ChatGPT, Claude Code and Cursor, so you can drive generation from inside tools you already use, with no API key.

## Who should buy it, and who shouldn't

Buy it if you run a small studio, social team or client practice that spans image, video and audio, needs commercial rights in one consistent set of terms, and wants to A/B the same prompt across FLUX, Seedream and GPT Image without juggling accounts. For that buyer, $26–59 a month (billed yearly) for all of it in one place can undercut the sum of separate subscriptions, and Core is the sensible starting tier since it unlocks every model.

Skip it, or rather spend $0, if you're an individual who mostly wants the best image quality: Nano Banana 2 in Gemini and GPT Image 2 in ChatGPT scored identically to what getimg resells, free, within daily limits. Skip it too if you want the most art-directed output in the business — Midjourney (Basic at $10/month, also no free tier) still leads there, though it bundles no real editor. If you specifically want a credit-based multi-model workspace with a generous free tier, Leonardo (8.3/10 in the same benchmark, daily free tokens, mature game/concept-art editor) and SeaArt (7.9/10, large community model library) are fairer fits, and PicLumen even includes a commercial licence on its free tier. getimg's edge over all of them is the frontier-model roster and the video/audio stack, not the price floor.

Quick answers to the questions people actually search: Is it free? No — no plan is listed, and starter credits are a one-time grant, not a monthly allowance. Do credits roll over? No. Refunds? Only under 100 credits used and within 3 days. Commercial use? Yes, on every paid plan, subject to the terms and third-party rights. Worth it? For multi-model teams, yes; for everyone else, the free tiers at Gemini and ChatGPT are the better deal.
