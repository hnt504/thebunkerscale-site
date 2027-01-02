---
title: New York's AI Safety Law Is Now in Force. The Biggest AI Companies Have 72 Hours to Report a Serious Incident.
date: 2027-01-02
rating: 3
significance: 6
risk_direction: Easing
evidence_confidence: High on what the law requires, Medium on how it will be enforced
personal_action: None. If you live in New York and think you've seen a serious AI safety incident, the state now takes reports from the public.
means_for_you: For the first time, the companies building the most powerful AI have a legal deadline to tell a U.S. state when something goes seriously wrong, though the bar for what counts is high and most reports won't be public.
slug: new-york-raise-act-in-force-72-hour-ai-incident-reports
type: Safety Watch
description: New York's RAISE Act took effect on January 1, 2027. The largest frontier AI developers must publish safety frameworks, file quarterly risk assessments, and report critical safety incidents to a new state office within 72 hours, or within 24 hours to police if lives are at risk. Six companies, including Anthropic, Google, Meta, Microsoft, OpenAI and SpaceX, have registered.
---

*Rating as of January 2, 2027: Bunker 3/10 · Worth Watching | Significance 6/10 · Substantial*

*A lot of what I write about is companies promising to behave. This one is a law that says what happens if they don't.*

## What changed

New York's Responsible AI Safety and Education Act, the RAISE Act, took effect on January 1, 2027 [1][2]. Governor Kathy Hochul first signed it in December 2025, and a revised final version was signed in March 2026 [4]. On January 1, Hochul announced that it was officially being put into practice: "If you build the most powerful technology on the planet, you have the responsibility to keep people safe" [2].

**Who it covers.** The law applies to "frontier models," meaning AI trained with more than 10^26 computing operations (a threshold only the very largest systems reach), and puts its heaviest duties on "large frontier developers," companies with more than $500 million in annual revenue [4]. According to the governor's office, six companies have already registered: Anthropic, Google, Meta, Microsoft, OpenAI and SpaceX [1][2]. (One report lists the last as "SpaceX Superintelligence" [2].)

**What they have to do.** Large developers must publish their safety frameworks on their websites, file quarterly catastrophic-risk assessments with the state, register, and file a disclosure statement at least every other year [3]. The main new duty is reporting. A developer has 72 hours to tell the state after it determines a "critical safety incident" happened, or learns enough to reasonably believe one did [4]. If an incident poses an imminent risk of death or serious injury, it has 24 hours to alert police or another public safety agency, and still has to report to the state within 72 hours [4].

**What counts as a critical safety incident.** The bar is deliberately high. It covers theft or tampering with a model's weights (the trained "brain" of the AI) that results in death or injury; loss of control of a model that results in death or injury; harm from a "catastrophic risk"; and a model using deception against its own developer in a way that shows a materially higher catastrophic risk [4]. A catastrophic risk means a model contributing to more than 50 deaths or serious injuries, or more than $1 billion in damage, in a single incident, through things like expert help with chemical, biological, radiological or nuclear weapons, a cyberattack without meaningful human oversight, or the model evading its developer's control [4].

**Who's in charge.** Reports go to a new Office of Digital Innovation, Governance, Integrity and Trust (DIGIT), set up inside the state's Department of Financial Services [3]. Members of the public can also report suspected incidents to it [3]. The state attorney general enforces the law, with civil penalties of up to $1 million for a first violation and up to $3 million after that; DIGIT can separately fine companies $1,000 a day for failing to file a required disclosure [4]. There's no right for individuals to sue under it [4]. Attorney General Letitia James says her office "stands ready to enforce the RAISE Act" [2].

**What we don't know yet.** No source I read reports that any incident has been filed. Individual reports don't appear to be public: starting in 2028, DIGIT is required to publish an anonymized, combined report [4]. How the state will define some edge cases, such as what "operating" a model in New York means for companies based elsewhere, is still open [5].

## Why it matters

Until now, if an AI company had a serious safety incident, telling anyone was mostly a matter of choice or contract. New York now has a legal clock on it, and the companies most often in this newsletter have signed up. California's similar law gives companies 15 days to report; New York's gives three [4]. That's the difference between finding out about a problem while it's still happening and finding out after.

It also arrives during a stretch when [someone copied Gemini code from a Google testing environment](/posts/google-gemini-code-stolen-testing-environment/) and [outside evaluators warned that AI agents could slip a lab's oversight](/posts/metr-anthropic-agents-could-slip-oversight/). A law that requires quarterly risk assessments means someone outside the company is reading them on a schedule.

## What you can probably ignore

**"New York just made AI safe."** The law requires reporting and published plans. It doesn't approve or block any model, and most of what it covers only counts once someone is hurt or the risk is catastrophic [4].

**"The state will shut down AI companies that break the rules."** The penalties are fines of up to $1 million for a first violation and $3 million after that [4]. For companies this size, the bigger effect is probably the paper trail, not the money.

**"This will tell the public about every AI scare."** Individual reports don't appear to be published. The public gets an anonymized annual summary starting in 2028 [4].

## Why it earned this rating

**Bunker 3/10, Worth Watching.** This is a protective development, so it pulls worry down rather than up. Reasons it could be higher: the definition of a reportable incident is narrow enough that a lot of worrying events wouldn't need a report (as I read it, a theft of model weights only qualifies if it results in death or injury [4]), penalties are small for companies this large, and enforcement is untested. Reasons it could be lower: the biggest developers have already registered [1], the reporting clock is a fifth as long as California's [4], and the state has an office, a portal for the public, and an attorney general saying she'll enforce it [2][3]. I put it at 3 rather than 2 because a law on paper only helps if the first reports actually get filed and acted on.

**Significance 6/10, Substantial.** A binding 72-hour reporting rule for the companies building frontier AI, in a state this big, changes how those companies have to operate. I stopped at 6 rather than 7 because the duties are mostly transparency and reporting, the incident definition is narrow, and we haven't yet seen the state use its powers. For comparison, I gave [the Senate's chip export package](/posts/senate-ai-export-control-package/) Significance 7 because of its national reach, even though it isn't law yet.

## What I'm watching next

- **The first report.** Whether any developer files a critical safety incident, and what the state says publicly when one does.
- **The first enforcement.** Whether the attorney general brings a case, or DIGIT fines anyone for missing a filing.
- **The quarterly assessments.** Whether any company publishes its own, and whether the state says anything about them.
- **Challenges.** Whether the federal government or an industry group goes to court over the law, or Congress tries to override state AI laws.

> **Bunker Check**
>
> **Current rating:** Bunker 3/10 · Worth Watching | Significance 6/10 · Substantial
>
> **Direction:** Easing. A binding reporting rule is now in force for the largest labs.
>
> **Could move higher if:** the law is blocked or weakened, or a serious incident turns out not to have been reported.
>
> **Could move lower if:** reports get filed and acted on quickly, or other states and Congress adopt similar rules.

Bunker status: the shovel stays in the garage. New York just asked the AI companies to leave a number where they can be reached.

## Sources

1. Jasper Ward, Reuters, "New York's AI safety law takes effect, requiring developers to report critical incidents within 72 hours," via Investing.com, January 1, 2027. https://www.investing.com/news/stock-market-news/new-yorks-ai-safety-law-takes-effect-requiring-developers-to-report-critical-incidents-within-72-hours-5109675
2. WBNG Staff, "New York's RAISE Act takes effect, imposing strict rules on frontier AI developers," via WCAX, January 1, 2027. https://www.wcax.com/2027/01/01/new-yorks-raise-act-takes-effect-imposing-strict-rules-frontier-ai-developers/
3. Office of Governor Kathy Hochul, "AI Safety: Governor Hochul Announces Next Steps to Regulate Major AI Developers and Protect New Yorkers," September 21, 2026 (primary source). https://governor.ny.gov/news/ai-safety-governor-hochul-announces-next-steps-regulate-major-ai-developers-and-protect-new
4. Duane C. Pozza, Kathleen E. Scott and Sydney M. White, Wiley, "New York Finalizes RAISE Act for Frontier AI Models; Law Takes Effect January 1, 2027," April 3, 2026. https://www.wiley.law/alert-New-York-Finalizes-RAISE-Act-for-Frontier-AI-Models-Law-Takes-Effect-January-1-2027
5. Tech Jacks Solutions, "New York RAISE Act Takes Effect January 1 as Frontier AI Developers Face Registration Deadline," December 27, 2026. https://techjacksolutions.com/ai-brief/new-york-raise-act-effective-january-2027-frontier-ai/
