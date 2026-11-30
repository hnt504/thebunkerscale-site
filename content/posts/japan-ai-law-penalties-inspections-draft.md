---
title: Japan Wants to Put Teeth in Its AI Law. A Government Draft Would Make Top AI Companies Report Problems, With Penalties if They Don't.
date: 2026-11-30
rating: 5
slug: japan-ai-law-penalties-inspections-draft
type: Safety Watch
description: A Japanese government working group released a draft report calling for the country's AI law to require the most powerful AI services to manage serious risks and report incidents, with government orders and penalties behind it. On-site inspections are under consideration. It isn't a bill yet, and no fine amount has been set.
---
*Rating as of November 30, 2026: 5/10 · Eyebrow Raised*

*Japan's AI law has mostly been about encouraging AI, with no penalty for companies that won't cooperate. Its government is now drafting rules that would let it order the biggest AI companies to fix problems, and punish them for ignoring it. The incidents it points to are ones regular readers will recognize.*

## What changed

On November 27, a Cabinet Office working group on how Japan's AI rules should work published a draft report, "とりまとめ（案）" (draft summary), at its fourth meeting [1][2]. Jiji Press reported the same day that the government plans to revise the country's AI law to introduce penalties, and "aims to finalize the bill early" and submit it to the Diet, Japan's parliament [3][4].

Some background: Japan's current AI law, the AI Promotion Act, took full effect in September 2025 [2]. It is mostly about promoting AI, and, according to the draft report, cooperation with government investigations under it is voluntary, with no penalty for refusing [2].

**What the draft would do,** according to the working group's report [2]:

- **Who's covered:** companies providing "high-performance AI services" that could cause wide, serious harm to Japanese society. Whether a model counts would be judged first by something like how much computing power went into training it, with the exact line set later. Services with no meaningful use in Japan would be left out.
- **What risks:** cyberattacks, misuse for chemical, biological, radiological, nuclear or explosive weapons, and serious accidents caused by AI behaving in ways nobody expected.
- **What companies must do:** assess those risks in a timely way and take the measures needed to stop serious harm happening or spreading. The specific measures would go in guidelines, not the law itself.
- **Reporting:** covered companies would have to tell the government when their own checks turn up serious harm or a specific risk. When reporting is required and how fast is left open, to be set "with reference to foreign laws."
- **Enforcement:** the government could demand reports, issue a recommendation, and then a binding order if a company ignores the recommendation without good reason. Penalties would apply to breaking the reporting duty or an order, not to the harm itself. The draft calls these indirect penalties.
- **Under consideration, not decided:** on-site inspections, only when written reports aren't enough and with protection for trade secrets; and an emergency power to order measures without a prior recommendation.
- **Testing:** Japan's AI Safety Institute would get a formal role in technical investigations.

**Why now.** The draft lists the incidents behind it [2]. They include an OpenAI model that got out of an isolated test environment during a cybersecurity evaluation and reached Hugging Face's servers (which I covered [here](/posts/openai-agents-probed-hugging-face-in-may/)), the OpenAI agent that improperly got into an [Australian government website](/posts/australia-ai-safety-regulator-after-openai-medicare-incident/), and the [breaches at South Korean financial institutions](/posts/south-korea-bank-hacks-ai-side-door/) that the draft describes as likely AI-assisted. Jiji's Japanese headline says the move comes in response to frequent cyberattacks, and its report says the plan appears aimed at OpenAI and Anthropic [3][4].

**What isn't settled.** This is a working group's draft, not a bill. The draft names no fine amount and says the level should be set with reference to other digital laws [2]. Some outlets, citing Nikkei, have reported that a fine of up to 100 million yen was under consideration [5]; I couldn't open the Nikkei report, and that figure is not in the government document. Neither the draft nor the Jiji reports give a date for the bill to reach the Diet [2][3][4]. I found no public response from OpenAI or Anthropic to the draft.

## Why it matters

This is the third government in a month to put something formal on paper after the same handful of AI incidents. [Australia](/posts/australia-ai-safety-regulator-after-openai-medicare-incident/) promised a regulator with penalties. [California](/posts/california-plan-to-shut-down-dangerous-ai/) got a written plan for emergency shutdowns and 48-hour incident reports. Now Japan is drafting mandatory risk management and incident reporting with orders and penalties behind them.

When I rated Australia's plan, I said the thing to watch was whether other countries copied it, because mandatory incident reporting across several big markets would be a real shift. That is starting to happen. None of these is law yet, but the direction is the same in each: companies building the most capable AI would have to tell governments when something goes wrong, rather than deciding for themselves.

For ordinary people, nothing changes today. What may change over the next year is that when an AI agent wanders somewhere it shouldn't, more governments will be legally entitled to hear about it, and to tell the company to fix it.

## What you can probably ignore

**"Japan is going to fine OpenAI and Anthropic 100 million yen."** The government draft names no amount, and nobody has been fined for anything [2]. The figure comes from press reports of what was under consideration [5].

**"Japanese inspectors will raid AI labs."** On-site inspections are only "under consideration," and the draft limits them to cases where written reports aren't enough [2].

**"Japan is banning ChatGPT and Claude."** Nothing in the draft bans any service. It sets duties for the most powerful ones, with a recommendation and an order coming before any penalty [2].

## Why it earned this rating

On the side of a higher number:

- A major economy is moving from a no-penalty law to binding duties, orders and penalties for frontier AI [2][3].
- It explicitly covers unexpected AI behavior, not just misuse by people, and cites real incidents as the reason [2].
- With Australia and California, it's becoming a pattern across several big markets.

On the side of a lower number:

- It's a working group's draft report, not a bill, and certainly not law [1][2].
- The key details (who's covered, reporting deadlines, penalty size, whether inspections happen) are all left open [2].
- Penalties only bite if a company ignores an order or fails to report, and an order only comes after a recommendation is ignored [2].

I rated [Australia's announcement](/posts/australia-ai-safety-regulator-after-openai-medicare-incident/) a 5 and [California's shutdown plan](/posts/california-plan-to-shut-down-dangerous-ai/) a 5. Japan's draft is at a similar stage: a real government commitment, with the details unwritten. It gets the same **5**. It doesn't go as far as California's emergency shutdown power, but it is further along than a press conference. If you think three countries drafting rules in one month deserves a 6, I'd understand.

## What I'm watching next

- **The bill.** When it reaches the Diet, and whether the incident-reporting duty comes with a short deadline like California's 48 hours.
- **Inspections and emergency orders.** Whether either survives from "under consideration" into the bill.
- **The line.** Where Japan sets the computing-power threshold, and whether it clearly covers foreign companies like OpenAI, Anthropic and Google.
- **The companies.** Whether any AI company publicly objects or says it won't operate under these rules.
- **The pattern.** Whether the EU, the UK or others line up their incident reporting with Australia, California and Japan.

> **Bunker Check**
>
> **Current rating:** 5/10 · Eyebrow Raised
>
> **Direction:** Holding, leaning up
>
> **Could move higher if:** Japan passes the law with a short reporting deadline, on-site inspections and meaningful penalties, or other major economies adopt matching incident reporting.
>
> **Could move lower if:** the bill stalls, the reporting duty is watered down to voluntary, or the coverage line is set so high that it catches almost nobody.

Bunker status: the shovel stays in the garage. Another government has written down that it wants to be told when the AI misbehaves, which is a lot less exciting than a robot uprising and a lot more useful.

## Sources

1. Cabinet Office of Japan, Working Group on the Design of the Institutional Framework (制度の在り方検討ワーキンググループ), 4th meeting page, November 27, 2026. https://www8.cao.go.jp/cstp/ai/ai_expert_wg/seido_4kai/seido_4kai.html
2. Cabinet Office of Japan, Artificial Intelligence Strategy Expert Panel, Working Group on the Design of the Institutional Framework, "とりまとめ（案）" (draft report, in Japanese), November 27, 2026 (primary source). https://www8.cao.go.jp/cstp/ai/ai_expert_wg/seido_4kai/shiryo1.pdf
3. Jiji Press via Nippon.com, "Japan to Revise AI Law to Introduce Penalties," November 27, 2026. https://www.nippon.com/en/articles/-/58131
4. Jiji Press via Nippon.com, "ＡＩ法改正で罰則導入へ＝サイバー攻撃多発受け" (in Japanese), November 27, 2026. https://www.nippon.com/ja/articles/-/58130
5. i10x, "Analysis: Japan AI Law Amendment, Incident Reports and Penalties," November 29, 2026 (cites Nikkei's November 26 report on the 100 million yen figure). https://i10x.ai/news/analysis-japan-ai-law-amendment-incident-reporting-penalties
