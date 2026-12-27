---
title: North Korean Hackers Used Gemini, ChatGPT, Claude and Grok at Almost Every Step of a Scheme the FBI Ties to $400 Million in Stolen Crypto
date: 2026-12-27
rating: 5
significance: 5
risk_direction: Steady
evidence_confidence: High that the scheme is real and the FBI's figure stands; Medium on the AI details, which come from the Journal's reading of the hackers' own data and haven't been independently checked
personal_action: If someone you know invites you to a video call and then says you need to install an update or click a fix before they can hear you, hang up and reach them another way first.
means_for_you: Nothing new is aimed at ordinary accounts, but the trick behind this ring is a fake video call from a familiar face, so a call that ends in "install this to fix the audio" is the moment to stop.
slug: north-korea-facestealer-us-chatbots
type: Safety Watch
description: The Wall Street Journal reviewed data from servers run by North Korea's "FaceStealer" hacking ring and found the operators using American AI chatbots to build malware, set up fake meetings, sort stolen files and profile victims. The FBI ties the scheme to more than $400 million stolen. People directed every step, and Anthropic and OpenAI say they shut down linked accounts earlier this year.
---

*Rating as of December 27, 2026: Bunker 5/10 · Eyebrow Raised | Significance 5/10 · Substantial*

*We already knew North Korea's hackers were stealing crypto with fake video calls. What's new is a look inside their browser history, and it's full of the same chatbots the rest of us use.*

## What changed

**The scheme itself isn't new.** On November 12, the Justice Department announced it had seized cloud infrastructure used by a North Korean social engineering campaign known as "FaceStealer" [1]. The department says the scheme stole "more than $400 million" in the last 18 months, mostly from people in cryptocurrency and Web3 [1]. The trick, as the department describes it: the hackers invite a target to a video meeting, play prerecorded or deepfake video of someone the target trusts, then fake a technical problem (the classic "you can't be heard") and offer a link or fix that installs malware [1]. Under a federal warrant, the FBI seized "over 900 webcam videos of FaceStealer victims" [1], which is how the faces get reused on the next person.

**What's new is the AI.** On December 25, The Wall Street Journal published an investigation by Sam Kessler and Emma Scott based on "a trove of data from servers tied to the North Korean operation" [2]. The Journal reviewed more than 30,000 of the hackers' webpage visits between November 2025 and November 2026 [2]. Here's what it reports:

- **Which tools.** The operators used Google's Gemini, Anthropic's Claude, OpenAI's ChatGPT and xAI's Grok, plus Google's AI Mode inside Search [2]. By the Journal's count, they visited Gemini on 121 days in one year, ChatGPT on 107, Claude on 49 and Grok on 39 [3]. (Those day counts appear in The Next Web's write-up of the Journal's story; I couldn't read the Journal's own version of that passage.)
- **What for.** Chat titles point at malware meant to capture passwords and keystrokes [2]. The hackers asked AI Mode whether their malware would get flagged by antivirus programs [2]. In a separate exchange, one pasted in code for attacking a popular password manager and wrote, "I wanna test this exploit!" [2]. Gemini chats dealt with calendar and scheduling tools used to set up the fake meetings [2]. After a theft, an AI-built tool sorted stolen files looking for crypto wallets [2].
- **Who to impersonate.** The security firm Symantec found the hackers had built an AI tool that drew up "psychological profiles" of victims to pick who to impersonate next [2].
- **Scale.** The server the Journal reviewed held files stolen from more than 1,400 victims [2]. It didn't go offline until December 12, a month after the government's seizure, and collected more than 50 new victims in its final week [2].
- **Big targets.** At least five Binance employees, including two executives, had their computers compromised [2]. Binance told the Journal it remediated the intrusions at the time and found no evidence of any loss of funds [2]. The Journal found no evidence that FaceStealer helped enable October's separate, much larger Binance theft [2].

**What the AI companies say.** Anthropic and OpenAI told the Journal they had shut down accounts tied to FaceStealer earlier this year [2]. A Google spokesman said the company prohibits using its AI services to facilitate cyberattacks [2]. xAI didn't respond [2].

**What we don't know:**

- **How much the AI helped.** Nobody, including the Journal, says the chatbots made the difference between this scheme working and failing. Several passages show models refusing to help, and the hackers' browsing history shows them studying ways around those safeguards [2].
- **Independent checks.** The Next Web notes it "has not independently verified the data" [3], and neither have I. The dollar figure is the FBI's [1]; the AI details are the Journal's reading of the hackers' own files [2].
- **Who else was hit.** The Justice Department gave no victim count [1]. The 1,400 figure comes from one server [2].

## Why it matters

North Korean hackers using AI isn't news on its own. Back in August, the South Korean security firm Genians reported that the North Korean group Kimsuky was using AI to mass-produce phishing files [4]. What this story adds is a detailed, day-by-day record of a state hacking ring leaning on mainstream American chatbots at nearly every stage, from writing malware to choosing victims, in a scheme the FBI ties to more than $400 million in stolen money.

That matters for the same reason the [Moscow recruitment scheme](/posts/ai-tools-ran-russian-war-recruitment-scheme/) did: most of the help looks ordinary one request at a time. A calendar integration. A file sorter. A question about antivirus. The companies caught some of it and banned accounts, but the data shows the operators using four providers side by side. Safeguards at one company don't do much if the next tab over says yes.

The part that touches ordinary people is the trick, not the AI. FaceStealer works because a familiar face on a video call feels safe. An FBI official in the Justice Department's announcement put it bluntly: "If you can't imagine a scenario where you might fall prey to it, you are not thinking creatively enough" [1].

## What you can probably ignore

**"North Korea's AI stole $400 million."** People stole it. The FBI's figure is for the whole scheme [1], and the Journal describes people directing the tools throughout [2]. The chatbots were tools, not operators.

**"Claude and ChatGPT are helping North Korea."** Both companies say they found and shut down linked accounts earlier this year [2], and several chats show models refusing [2]. Being misused, catching some of it, and missing some of it is a real problem, but it isn't the same as helping.

**"Binance got hacked through this."** The Journal found no evidence FaceStealer enabled October's Binance theft, and Binance says the employee intrusions caused no loss of funds [2].

## Why it earned this rating

On the side of a higher number:

- Real, large harm: more than $400 million by the FBI's count [1] and more than 1,400 victims on one server [2].
- A state actor used all four big American chatbots, plus AI-built tools of its own, at nearly every stage [2][3].
- The infrastructure kept running and adding victims for a month after the government seized part of it [2].

On the side of a lower number:

- Humans directed everything. There's no claim of an AI acting on its own [2].
- The scheme was already public and partly disrupted in November [1], and two of the companies had already banned accounts [2].
- The AI did work skilled hackers can do without it. Nobody shows it changed what kind of attack this was.
- The AI details haven't been independently confirmed [3].

I put this at **Bunker 5 · Eyebrow Raised**. It sits just below the [Moscow recruitment scheme](/posts/ai-tools-ran-russian-war-recruitment-scheme/) at 6, which was rated before the dual system and involved people being steered toward a war. It's well below cases where AI agents ran intrusions with less human hands-on work, like [Vapor Panda's agents against government ministries](/posts/vapor-panda-ai-agents-government-ministries/) at 7. If you'd go higher because of the dollar figure, that's fair; what held me at 5 is that the money would likely have been stolen with or without the chatbots. **Significance 5 · Substantial** because it's the clearest public record yet of how a state hacking group actually uses consumer AI, and it puts real pressure on safeguards that work one company at a time.

## What I'm watching next

- **Google and xAI.** Whether either says it found and banned FaceStealer accounts, and whether any lab publishes its own report on this ring.
- **Shared defenses.** Whether the labs start sharing information on abusive accounts the way Anthropic, OpenAI and Meta did on the Russian scheme, so a banned operator can't just open the next tab.
- **Charges and recoveries.** Any indictment or forfeiture tied to FaceStealer itself, which the November announcement didn't include [1].
- **Copycats.** Whether the fake-video-call trick spreads beyond crypto workers to ordinary people.

> **Bunker Check**
> **Current rating:** Bunker 5/10 · Eyebrow Raised | Significance 5/10 · Substantial
> **Direction:** Steady
> **Could move higher if:** evidence shows the AI did something the hackers couldn't have done themselves, or the same playbook starts hitting ordinary people at scale.
> **Could move lower if:** the labs show coordinated detection that shuts operators out across providers, or the AI details turn out to be overstated.

Bunker status: shovel in the garage, camera on, and if a friend's video call suddenly needs a software update, I'm calling them on the phone and asking about our canned goods.

## Sources

1. U.S. Attorney's Office, Central District of California, "Justice Department Announces Actions to Disrupt North Korea's Massive Theft of Cryptocurrency," November 12, 2026 (primary source). https://www.justice.gov/usao-cdca/pr/justice-department-announces-actions-disrupt-north-koreas-massive-theft-cryptocurrency
2. Sam Kessler and Emma Scott, The Wall Street Journal, "North Korea's Hackers Used American AI to Steal Faces, Files and Crypto," December 25, 2026, as republished by To Vima. https://www.tovima.com/wsj/north-koreas-hackers-used-american-ai-to-steal-faces-files-and-crypto
3. The Next Web, "North Korean hackers used Gemini, ChatGPT, Claude, and Grok for a year," December 26, 2026. https://thenextweb.com/news/north-korean-hackers-facestealer-us-ai-chatbots-wsj
4. Al Jazeera, "North Korea's hackers using AI for attacks, cybersecurity firm says," August 10, 2026. https://www.aljazeera.com/news/2026/8/10/north-koreas-hackers-using-ai-for-attacks-cybersecurity-firm-says
