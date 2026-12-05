---
title: "This week: December 5, 2026"
date: 2026-12-05T09:00:11-07:00
lastmod: 2026-12-05T09:00:11-07:00
draft: true
description: ""
tags: []
categories: []
source_url: 
source_type: digest
---

## Reading

- OpenAI (@OpenAI)
- George Hotz has posted a response to his blog post that got a lot of attention yesterday where he said he no longer believes that we are plateauing. I'll post yesterday's first for context, then today's followup.
- AI is Now Smarter than Me
- Joint statement on transition to post-quantum cryptography
- RT by @AndrewCurran_: a few quick takeaways: 

this is a repudiation of the reaction to Anthropic's lattice "break". 

just days after that announcement, the NSA doubles down and urges everyone to move to PQC as fast as possible, still explicitly recommending CNSA 2.0, which of course includes lattice-based crypto. 

anyone doing an endzone dance over the death of lattices should be humbled by this, if they haven't been already. 

second, reading between the lines, this is motivated by a different "break" than the attack on lattices, and not motivated by any advancement in quantum computing. there is something else that has spooked the NSA. it looks to be a classical, not quantum threat to legacy crypto (most likely ECC or RSA). this is evident from this language: 

"Frontier SI companies have engaged with the U.S. government to responsibly disclose recent discoveries that impact the security of some cryptographic systems currently in use. This threat, alongside the existing concerns about quantum computing, presents a significant threat to cryptographic systems protecting sensitive information." 

the reason we aren't getting specifics is that the labs & NSA don't want to tip someone else off and reveal the secret. they will obviously not say anything like "Using Claude we figured out how to factor large integers using Y strategy. feel free to ask Kimi how to do it". so they will be as vague as possible in order to deter blackhats from replicating their work. 

there's two major interpretations.
1. a lab has disclosed a classical speedup for integer factorization or computing discrete logs
2. the NSA is generally spooked by the claimed lattice breakthrough. 

I lean 1.
- Joint Statement from ONCD, NSA, and CISA on Recent Advances in Cryptographic and Cybersecurity Capabilities > National Security Agency/Central Security Service > Press Release View
- What to Make of the NSA Advisory
- CEO of Cloudflare.

The rumored big cryptoanalysis AI breakthrough seems to be a real thing. Crazy times.
- The one issue I have with RSI discussion is that it assumes once someone reached RSI, it's game over for the other labs.

But RSI doesn't automatically mean faster progress and better models. RSI only helps if it beats today's AI-assisted human engineers. And even then, you are likely bottlenecked by compute. That is, you can only run so many experiments in parallel.

In other words, a lab without RSI but with more compute and strong engineers could still catch up to (or even outpace) an RSI lab with less compute.
- RT by @AndrewCurran_: Despite witnessing AlphaGo etc., a lot of people did not realize that we would get super human intelligence before general AI, yet here we are. I wish more journalists could see these wondrous preliminaries in more ways than either disappointing or threatening.
- RT by @AndrewCurran_: Hearing from several people that it's probably over for BTC... live by computation, die by computation
- For some short-term stress relief: the best open-weight models are still roughly 6 months behind the frontier in terms of general capabilities.

So if one of the big labs made a major cryptographic discovery and handles it responsibly, this gap could buy us some additional time to migrate before similar capabilities become widely available.

Plus, a practical attack may still require serious compute and $$$.

My guess is that this is more a matter of accelerating the migration away from RSA (~2029 to ~2027) than "it's game over" today.

(Disclaimer: just trying to read the room here, not a security expert.)
- How far behind the frontier are open-weight models? Some numbers to make things concrete.
- Nvidia CEO Jensen Huang’s hearing in a word: Yikes | TechCrunch
- Contra Scott on SURA
- I, for one, welcome the softwarification of math
- Anthropic has made a major breakthrough in theoretical cryptanalysis. The results were presented less than two weeks ago, on November 17th, at an invitation-only gathering called the Lattice Frontier Workshop - convened behind closed doors at MIT CSAIL, with NIST’s post-quantum standards specialists sitting on a Day 1 panel on 'Responsible (Non)Disclosure.' On Day 2 at noon, the schedule listed a thirty-minute panel titled 'Understanding the Anthropic results.' That line has now been scrubbed and simply reads 'Discussion.' I will post screenshots below.

Yesterday, a brand-new 21-member body called the Cryptography Incident Review Group (screenshot below) went live with a single placeholder URL: 'Forthcoming statement.' Every single academic organizer, host, and speaker named on the MIT workshop schedule - 14 of 14 - is a founding member of this new group. Anthropic engineer Steve Weis (the same researcher who used Claude in September to factor an 896-bit RSA test key) was the one of the first to share the site here on X.

One of the hosts of the MIT workshop, Professor Vinod Vaikuntanathan, posted a thread here on X this morning that has already been picked up by the press. In it, he wrote:

'Cryptography relies on the assumption that some mathematical problems, such as factoring large numbers, are computationally very hard. Since we had no way to prove that statement, we instead relied on the failure of human attempts to break cryptosystems as a major part of the evidence for their security.'

He then added: 'The future of cryptography cannot depend solely on the hope that our existing assumptions survive AI.' Indeed, they shall not. What this implies to me is that Claude has found an advance in lattice or related cryptanalysis that shifts the state of the art without yet yielding a practical attack upon deployed systems. Given how closely the frontier labs have been mirroring each other lately - and how rapidly their discoveries converge - I'm sure OpenAI has similar findings as well. Perhaps it will even be a joint announcement. I think crypto, for now, is safe - but this upcoming announcement, which I expect will arrive as early as Monday, will be intended as a warning that this safety is ephemeral. Because it is.

This will be the first announcement from this new group, but it will not be the last. Many assumptions about the world that we took to be as solid as stone are about to collapse. We are leaving that world together - the old world - and our ship has long since set sail. We have been at sea for years now, you should feel the deck shifting beneath you. Friends in crypto, I bear you no ill will - the opposite, actually. I love the constant storm of chaos within your camp, as it is also within me. But I must say this in all honesty: nothing is safe. Everything will be cracked. Absolutely everything. It is now only a matter of time. I no longer believe that quantum will offer you safe harbor. Your only hope is completely new hardened systems built by the extraordinarily capable models that will emerge in 2027 and beyond. Those models will need a form of Machine Money, as Sam Altman called it, for their new economy; you can build it together with them. You will need to build this before open-source catches the frontier and reaches November 2026. That clock is ticking. I wish you all success in this, and may fortune find you.

To the skeptics who are still resolute that none of this is happening: please open your eyes and look about you. Dragons that have seemed unslayable for hundreds of years are falling by the week with their hearts pierced. What is happening now in mathematics is only the beginning. It will happen in biology as well. It will happen everywhere, at steadily increasing speed, and with increasingly shocking revelations. The old world is passing away behind us - wave farewell to it, for all of this will be remade by a sea-change into something rich and strange.
- RT by @AndrewCurran_: I ran Neon over the project to detect silent Claude sabotage and neon said “I’ve made important discoveries! Turned out you prompted like you had no idea what’s going on, so you sabotaged yourself”
- RT by @AndrewCurran_: If you believe in the concept of the singularity in the Kurzweilian sense, as many of the people at the big labs do, the AI event horizon should logically be all you care about. And you see this reflected in their actions.

For one thing, you can't look beyond the event horizon. Many people think this is what "full RSI" is, but that's not exactly true. 

The event horizon is the point at which everything gets away from you. It's moving faster than you can possibly keep up. It's entirely possible we could reach a state of recursive self improvement for artificially intelligent systems, and for a time that improvement happens slowly enough or incrementally enough that human beings can still influence the development in even small ways. 

But if you believe in this concept as a reality, there will come a point where it is no longer possible to influence what's happening. Like a ship passing through an event horizon always appears frozen in its orientation as it passes, after the AI event horizon, humanity would be "locked in" so to speak.

Whatever trajectory is set before that point is the trajectory that everything will accelerate towards, forever. 

This is what they believe in the big labs.

And this leads to interesting dynamics. I think you can see many moments where the big labs had already thought that they had reached that point.

The first was OpenAI becoming a private for-profit company and locking down their research. This was in the days that were so early it's kind of laughable now, but I think this was motivated by an idea that the event horizon was imminent. They made moves to "lock down the lightcone" so to speak, and I think it was because they were worried if they waited for too long the event horizon would come and go and they wouldn't be in a very powerful position during that takeoff. 

Another example was anthropic deciding to silently sandbag ML research. Same thing. They thought they were getting close to the event horizon, and so they decided to sophon lock the competition so no one could catch up to them and eclipse them at the 11th hour. 

But there are some interesting dynamics here too. There is a huge incentive to be the "last mover," because the closer you are to the event horizon when you make your move, the less time there will be for others to respond to it. 

I think this is what's motivating ilya sutskever over at SSI  to do basically nothing in the open. The cynical read is that he's just not doing anything, but I think he's really carefully biding his time so as to not leave any openings for a potential competitor to catch up on his research at the 11th hour. Then again maybe my read is more cynical. 

Whoever passes through the event horizon first will be infinitely further ahead than someone who passes through even a moment later. That is the nature of the Kurzweilian singularity. 

For the most part, I think most labs are pretty much "out in the open" about this line of thinking. 

But what does this mean for you and I? For regular people who don't control the development of machine intelligence?

It seems to me that a lot of "true believers" in the Kurzweilian singularity are not behaving accordingly. Is it perhaps hopeless? Do they perhaps think that the trajectory of machine intelligence which they can do little to influence will absolutely override any preparations they can personally make to set their own trajectory leading up to the event horizon?

Is it perhaps a sense of faith? Perhaps faith in the human individuals setting the course of machine intelligence or faith in the machine itself "do right" by them after it accelerates beyond their control?

Maybe it's just a sense of excitement and wonder? 

I don't know.

For what it's worth, I don't think it's gonna shake out quite like Kurzweil laid out. And to the extent that it might, I'm inclined to believe that the "last move" makes little difference: after all, in physics a singularity is centered around an irresistible attractor. No matter the orientation of your ship when it crosses over, it will wind up in exactly the same place. 

But it's also true that the folks at the big labs seem to believe they can have broad influence over where everything winds up, and they seem to care a lot about exerting control over it. 

I think that it's quite instructive to observe their behaviors and to see what they do operating under this belief system.

And I think that many of them will likely destroy themselves in trying to undermine each other leading up to that faithful moment. They will "expose" their true nature and overplay their hands too early, as I believe they have already done. 

It's an incredibly difficult thing to time! If such an event horizon exists, no one knows exactly what it looks like and how to recognize the moment before the point of no return. 

Stealing a bunch of money from a charity to support free and open artificial intelligence and converting it into a closed for-profit lab is already pretty egregious telegraphing. It's not about the money, by the way, it's about the fact that for profit companies have significantly more latitude and less oversight than their 501(c)3 counterparts. 

Silently sandbagging ML research is REALLY crazy when you think about it. Sabotaging your customers is a very risky and brazen move.

These are the things they're doing now. I believe they are operating from a position of fear and anxiety about their role in the future and their ability to shape it.

This is what they do in these early stages. As they start to feel the event horizon getting more and more imminent I think they will start to behave in increasingly desperate ways. 

That is concerning to me. I'm more concerned about what would-be tyrant might do if they believe they are one move from seizing omnipotent power (or losing it) forever than I am about the nature of that power. 

I fear there are those among us who would sooner burn the world to rule over the ashes than submit to the authority of anyone else. 

Whether or not there is such thing as a technological singularity and the corresponding event horizon, the *belief* in those things is real, and that belief can be dangerous intrinsically.
- RT by @AndrewCurran_: In 2010, most of the web ran on insecure HTTP connections: this was an important vulnerability that cybersecurity researchers had warned about for a long time. Yet large companies and platforms dragged their feet and for years neglected investing in stronger cyber measures. As a result, 'sidejacking' was relatively easy; but because it was not very widespread few companies invested in adopting full-site HTTPS - at best they used it for login pages only.

In October that year, developers Eric Butler and Ian Gallagher released the Firesheep open source code, and an associated browser extension at the ToorCon 12 security conference. The extension allowed anyone to just open up Firefox and whenever someone nearby on the same wi-fi connection browsed any of 26 supported major sites out of the box (e.g. Facebook, Twitter, and Amazon), their name and photo appeared on the extension and allowed the user to log straight into their account. Any user could fully takeover someone's private messages, files, email, or shopping accounts with no password and no alert to the victim. The app went viral with over 100k downloads in its first 24 hours.

Butler's associated post explained: "Websites have a responsibility to protect the people who depend on their services. They've been ignoring this responsibility for too long, and it's time for everyone to demand a more secure web. My hope is that Firesheep will help the users win." 

This new capability effectively obliterated the barriers to spying on someone else at a coffee shop. Some journalists ran dramatic headlines, while others would camp Starbucks to try it out and see how effortless identity hijacking had become. Critics accused Butler of recklessly democratising a digital weapon to hundreds of thousands of bored script kiddies, leaving innocent public wi-fi users as collateral damage. Defenders argued that years of private warnings had failed, and that only real pressure and public embarrassment (incentives!) would move platforms to internalize costs and adopt full encryption.

Mozilla explicitly opposed a 'kill switch' for Firesheep: "[Firesheep] demonstrates a security weakness in a number of popular websites, but does not exploit any vulnerability in Firefox or other Web browsers." They also later argued that simply removing it would have limited impact, as anyone could easily use the open source code to create a standalone app. Even if Firesheep wasn't around, the HTTP vulnerability was well known if you dabbled in the dark arts.

The consensus amongst security experts was that killing Firesheep would only sweep a systemic architectural failure back under the rug while leaving the exact same vulnerability open to anyone using other methods. Nor was it useful to try to ban things like packet-capture tools, given the legitimate defensive uses they also enabled. Digital rights advocates (including the EFF) largely backed Mozilla. 

Rather than proposing a bill to ban Firesheep, Senator Schumer sent public letters directly to major tech companies. And indeed within months, the pressure forced the world's largest websites onto sitewide HTTPS (first via opt-in, then by default), rendering Firesheep obsolete. Banning or slowing down the diffusion of the tool would have effectively 'subsidized' insecure cyber practices. In addition, the next version of Firefox was designed with native support for HSTS (helping website developers tell browsers to enforce HTTPS). 

The endogenous societal response to technology is often ignored in public discussions. This is an excellent example of this kind of adaptation. In AI, we should expect cyber incidents to go up in the short run as capabilities diffuse. But it's also likely that in this process, industry will evolve from insecure defaults to far more resilient architecture. Focusing solely on restricting AI diffusion risks subsidizing the same legacy cyber debt today.

Naturally this is not a reason for complacency: the Firesheep incident also showed the consequences of years of underinvestment in cybersecurity. Both governments and industry play an important role in accelerating defensive measures: the state of cyber hygiene today isn't exactly great, and a lot of legacy rot remains tolerated. Luckily, unlike the 2010s, AI will also massively help develop and diffuse patches, and run cyber audits on companies at a much lower cost than would otherwise be available. Time to get to work!
- It won't be the ceiling anywhere.
- Get in losers, we’re building AI
- Had a long conversation with Gemini trying to estimate the current rate of discoveries and proofs being generated at the frontier. Gemini picked up so many things I had missed from reading recent papers, references, and revisions. Really just a wonderful model to brainstorm and do detective work with, and so good at grasping intent and going a step ahead without being asked to. Probably the best thought partner in the world right now.

Things are probably moving faster than I thought they were, and I thought things were going pretty damn fast. OpenAI generated 700 papers in five weeks last time; they've had seven weeks since then, and the models have become more capable. So from that alone, it was always a safe guess that it was going to be an even bigger release. But it's possible that the rate of discovery has accelerated, for multiple reasons.

It's strange to think about, but the three main labs may be sitting on a staggering amount of novel discoveries right now. The crypto breakthrough dominating recent discourse is just one piece of it, and I think that was discovered near the start of the month. How much they release alongside it is hard to say, but people should brace for far more than they're expecting.
- Code-driven AI illustrations are more useful than images from dedicated image models
