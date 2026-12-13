---
title: California's AI Shutdown Plan Is Now Two Bills. Newsom's Last Order Tells the State to Get Ready to Use Them.
date: 2026-12-13
rating: 5
slug: california-ai-shutdown-bills-and-newsom-order
type: Safety Watch
description: California lawmakers introduced bills that would put state evaluators inside the biggest AI labs, cut incident reporting to 24 hours, let the state suspend a model's training or release, and let it slow down AI building AI. Four days later Governor Newsom ordered state agencies to prepare to enforce them and gave the state technology department 72 hours to direct agencies to retire weak encryption. None of it is law yet.
---

*Rating as of December 13, 2026: 5/10 · Eyebrow Raised*

*Last month California had a plan on paper for stepping in when an AI company won't. Now it has bill numbers, an earliest possible hearing date and a governor telling agencies to be ready on day one. That's real progress, and it's still not a law.*

## What changed

In November, a report ordered by Governor Gavin Newsom recommended that California be able to order an emergency shutdown of a dangerous AI system, cap how far labs let AI automate AI research, and get incident reports within 48 hours. [I rated that a 5](/posts/california-plan-to-shut-down-dangerous-ai/) and said the next thing to watch was whether lawmakers actually wrote the bills. They did.

**Two main bills, introduced December 7.** On the opening day of California's 2027-28 legislative session, Assemblymember Rebecca Bauer-Kahan introduced AB 1, the "AI Safety Standards, Uniform Review and Enforcement (ASSURE) Act," and Senator Josh Becker introduced SB 27, the "Keeping Human Control of AI Act" [2][3][4][5]. The state's bill tracker shows AB 1 introduced on December 7 with the note "May be heard in committee January 7" [2]. Attorney General Rob Bonta supports AB 1, and Newsweek reports he and two advocacy groups, Encode AI and the Secure AI Project, sponsor both bills [4][5].

**What AB 1 would do,** according to news reports of the bill:

- **Put state-assigned evaluators inside the biggest labs,** with access to company information and systems, to provide independent oversight of large frontier developers [3][4][5]. ("Frontier" means the most capable AI systems, from companies like OpenAI, Anthropic and Google.)
- **Shorten the incident clock.** Critical safety incidents would have to be reported to the state within 24 hours instead of 15 days, and within one hour when lives are at imminent risk [3][5]. That's faster than the 48 hours the November report recommended.
- **Give the state a stop button with conditions.** The state's Office of Emergency Services could issue emergency orders, "including orders to suspend a model's training, use or release," to deal with a critical safety incident [4]. Bauer-Kahan said the bill "will require that their technology is safe, tested, monitored and able to be contained" [3].
- **Take effect immediately if passed.** The bill tracker says it declares urgency, meaning it would take effect as soon as it's signed rather than the following January [2].

**What SB 27 would do** goes after the question I keep coming back to: AI doing the work of building the next AI.

- Very large frontier developers would publish **monthly reports** on how they split their computing power between safety work, research and serving customers, starting by May 2027. Independent verification of those reports would phase in later, beginning October 2028 [8].
- The bill would cap the share of computing power very large developers can spend on certain research and development from April 2027, with the Office of Emergency Services reviewing that limit every three months starting July 2027 and able to tighten it by regulation [8]. Newsweek reports the office could also **"delay or limit the internal deployment of models used to automate AI research"** and require a minimum share of resources for safety work [4]. StateScoop reports that any intervention would require formal findings and ongoing review [3].
- Becker said: "We will not win the AI race if we create a system we can neither understand nor control" [3].

Newsweek also lists smaller bills, including SB 11, which would pause AI improving itself, and others on independent verification [4].

**Then the governor's order, December 11.** Newsom, who leaves office in January, signed Executive Order N-16-26 [1]. It doesn't create any of the powers above. It tells state agencies to prepare so they can use them "promptly upon enactment" [1]:

- The Government Operations Agency is to draft metrics on "automated AI research and development" that "shall be selected to inform deliberations to cap the development and use of RSI" (recursive self-improvement, meaning AI improving AI) [1].
- The Office of Emergency Services, with help requested from the state Department of Justice, is to prepare guidance on risk containment plans for large frontier developers, "designed to facilitate orderly shutdowns in case of emergency" [1].
- The one item with a deadline: "Within 72 hours of this order," the California Department of Technology must issue a directive telling state entities to "retire known and suspected weak encryption protocols and algorithms" and replace them with methods "robust to AI and quantum computer enabled attacks" [1]. The 72 hours is for issuing the instructions, not for finishing the replacement. The order says "recent major threats to encryption algorithms from frontier AI models have led to significant financial market volatility" [1].

The order says plainly that it doesn't "create any rights or benefits... enforceable at law or in equity" [1]. In other words, it binds state agencies, not AI companies. "AI is moving fast, and so are the dangers that come with it," Newsom said in a statement quoted by the Sacramento Bee [6].

**Who's saying what.** Anthropic's CEO, Dario Amodei, said it's "too early for us to take a position on them," while saying he supports ideas including embedded evaluators, waiting periods and government power to block releases, and raising concerns about "perverse incentives," Newsweek reports [4]. I didn't find responses from OpenAI, Google or Meta. Governor-elect Xavier Becerra, who takes office January 4, wrote in November that his administration would work with lawmakers to put "real shutdown authority into law" [6][7]. Newsweek notes that a federal discussion draft would block state rules on AI development for three years, which could collide with these bills, though it hasn't been formally introduced [4].

**What I couldn't check.** I read the governor's order itself and the SB 27 bill text summary, but his press release wouldn't load and I couldn't open AB 1's full text. The AB 1 details above come from StateScoop, Newsweek and Fox40, and I've only included what at least one of them reports directly [3][4][5]. Penalty amounts aren't in anything I read.

## Why it matters

Right now, if a frontier AI system started doing something dangerous inside a lab, the only people who could stop it are the people who built it, and they have up to 15 days to tell the state. These bills would change both halves of that: an outside authority that can say "stop," and a reporting clock measured in hours.

SB 27 matters for a more specific reason. Anthropic said this week that it [can no longer confidently call the risk from AI automating AI research "low"](/posts/anthropic-raises-its-own-misalignment-and-ai-research-risk-ratings/). SB 27 is the first bill I've seen that would let a government slow that down directly, by limiting compute or delaying internal use of those models. Most of the big labs are in California, so a California law reaches them where they work.

The encryption order is smaller but immediate. It's a state government treating the AI cryptography findings from earlier this month as a reason to change its own systems this week, not someday.

## What you can probably ignore

**"California just gave itself an AI kill switch."** It hasn't. The bills are introduced, not passed, and the executive order explicitly creates no enforceable powers [1][2]. Newsom himself has said a single kill switch is the wrong idea: "No one can find it," he said earlier this month, preferring "an emergency brake that can throttle" [7].

**"The state can now shut down your chatbot."** Even if AB 1 passes as described, emergency orders are tied to critical safety incidents at frontier labs [4]. It isn't a switch for turning off the app on your phone because someone in Sacramento had a bad day.

**"California banned AI from improving itself."** SB 27 would let the state limit and delay, with findings and review [3][4]. The governor's order only asks for metrics to "inform deliberations" [1]. Nobody has banned anything.

## Why it earned this rating

On the side of a higher number:

- These are real bills with numbers, named authors, the attorney general's support and an earliest possible committee hearing of January 7 [2][4][5].
- They go further than the November report on incident reporting and add direct levers on AI automating AI research [3][4][5].
- The governor's order has one concrete, short-deadline action, and the incoming governor says he wants shutdown authority in law [1][7].

On the side of a lower number:

- Nothing has passed. Bills change a lot in committee, and penalties are unknown.
- The executive order binds only state agencies, and the governor who signed it leaves office in weeks [1][6].
- A federal preemption push could block state rules, and the labs haven't said whether they'll fight [4].
- It doesn't change what AI can do or has done. It's about the rules around it.

The [September order](/posts/california-ai-kill-switch-executive-order/) and the [November report](/posts/california-plan-to-shut-down-dangerous-ai/) were both 5s for being concrete but on paper. This is the same paper with a bill number on it, and I said in November that passage, not introduction, would move it. So it's a **5**, with the direction now rising. If you think the momentum here (the attorney general, legislative leaders and the governor-elect all on board) makes passage likely, reading it as a 6 is reasonable. I'd rather wait for a vote.

## What I'm watching next

- **January 7 and after.** January 7 is the earliest AB 1 could be heard, not a scheduled hearing. Whether AB 1 and SB 27 get committee hearings, and whether the 24-hour clock, the embedded evaluators, the suspension power and the compute limits survive amendments.
- **The labs' positions.** Anthropic says it's too early. Whether OpenAI, Google, Meta or industry groups support or oppose the bills.
- **Becerra's first moves** after he takes office January 4.
- **The 72-hour encryption directive.** Whether the Department of Technology issued it on time, and what agencies actually retire under it.
- **Washington.** Whether a federal preemption bill is formally introduced.

> **Bunker Check**
>
> **Current rating:** 5/10 · Eyebrow Raised
>
> **Direction:** Rising
>
> **Could move higher if:** AB 1 or SB 27 passes with the shutdown power, the 24-hour reporting clock and the compute limits intact, or the state uses any of these powers for the first time.
>
> **Could move lower if:** the bills stall or get watered down in committee, the suspension and compute powers are stripped out, or federal action blocks the state from acting.

Bunker status: the shovel stays in the garage. California has gone from drawing the floor plan for a fire alarm to ordering the parts. I'll believe the alarm when it's on the wall.

## Sources

1. Office of the Governor of California, Executive Order N-16-26, signed December 11, 2026 (primary source). https://www.gov.ca.gov/wp-content/uploads/2026/12/N-16-26-AI-Implementation.FINAL-SIGNED.pdf
2. LegiScan, California AB 1, 2027-2028 Regular Session, bill status and history. https://legiscan.com/CA/bill/AB1/2027
3. StateScoop, "California lawmakers propose sweeping new safeguards for advanced AI systems," December 9, 2026. https://statescoop.com/california-lawmakers-propose-sweeping-new-safeguards-for-advanced-ai-systems/
4. Newsweek, on California's new AI safety bills for frontier models, December 2026. https://newsweek.com/california-ai-safety-bills-frontier-models-12805726
5. FOX40, on California's AI bills and AI research pacing, December 7, 2026. https://fox40.com/california/ai-regulations-rsi-pacing-california-bills/amp/
6. Sacramento Bee, "Newsom, in final days, orders fast-track of AI guardrails, emergency shutdown protocols," December 11, 2026 (via Yahoo News). https://www.yahoo.com/news/politics/articles/newsom-final-days-orders-fast-183827176.html
7. IVN, "Could California Pull the Plug on AI? Gavin Newsom Signs New Executive Order," December 11, 2026. https://ivn.us/gavin-newsom-california-ai-shutdown-executive-order/
8. California SB 27 (Becker), bill text summary, Digital Democracy. https://calmatters.digitaldemocracy.org/bills/b-400672
9. Office of the Governor of California, press release on Executive Order N-16-26, December 11, 2026 (could not be opened during this check). https://www.gov.ca.gov/2026/12/11/governor-newsom-issues-executive-order-advancing-an-emergency-shutoff-caps-on-rsi-and-stronger-encryption-to-inform-pending-legislation/
