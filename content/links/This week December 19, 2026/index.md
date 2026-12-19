---
title: "This week: December 19, 2026"
date: 2026-12-19T09:00:11-07:00
lastmod: 2026-12-19T09:00:11-07:00
draft: true
description: ""
tags: []
categories: []
source_url: 
source_type: digest
---

## Reading

- Comment: Ask HN: How do I stop getting dumber
- Ethan Mollick (@emollick)
- A mental exercise: assume a future AI model can be dropped into any job at a company and, if hooked up into the company's systems & data, it will figure out how to do that job.

What processes would an average firm go through to decide to deploy that AI & how long would it take?
- Which Cryptographic Algorithms Survive AI? Risk Ranking
- Pretty wow: I asked Fable 5.2 "I want an epic that takes humanity through all of deep time, from our origins to the end of the universe, with entropy as a theme. Include feats of cosmic engineering, everything should draw from academic papers. Only use code, no image generators."
- RT by @AndrewCurran_: Big takeaways for me from the two labs' perplexity results:

1. Prior to early 2026, the only way to materially drop perplexity was to pretrain a larger model.  In early 2026, OpenAI discovered something that enabled it to drop perplexity without a new pretrain.

2. Whatever that something is, it's dropping perplexity in OpenAI models at an accelerating rate.

3. Anthropic also recently found a technique that enables it to drop perplexity without a new pretrain.

4. Anthropic is now able to produce a materially better internal model every 6.5-7 weeks.  

5. OpenAI expects material new emergent capabilities either from its next internal model or maybe the one following.  The 0.70-0.67 perplexity range has been flagged by Jakub Pachocki as the point where that might happen.  Why that specific range?  No idea, but there's some specific reason OpenAI has internally.

6. I suspect that the next OpenAI internal model (which will very possibly hit the top of this perplexity range, ~0.70) will be ready before Christmas.
- Ethan Mollick (@emollick)
- The two curves that I think about every time I see arguments about matching intelligence to a job by building narrow solutions around the cheapest AI model that can do the work today:

1) intelligence isn’t just smarter answers. The first paper shows it lowers your error rate, which multiplies how much work you can do. Small improvements in accuracy & judgement compound over long-horizon tasks, creating huge gains in outcomes. And, even in shorter tasks, errors are expensive! (Plus smarter models are less brittle and handle exceptions better)

2) Models are getting cheaper, fast. Epoch, in the second graph, estimates a 47% decline in cost per quarter (about 13× per year) for a given performance level across the benchmarks they tracked. Anthropic also suggests that smarter models can delegate the cheaper ones at large cost savings with no performance decrease, suggesting future approaches to cutting costs. 

On top of it all, workflows and organizations are in flux and automating individual tasks is not going to be the future of work (see https://www.oneusefulthing.org/p/the-organizational-ai-gap). So companies treating AI like a traditional technology and buying a good enough solution for today's job runs the risk of soon being one of those (at the time smart) organizations that built a Llama 4 solution doing a single coding workflow when the whole task can now be done  by Claude Code.

It doesn't mean there isn't a very big place for small models doing work cheaply, of course, but the idea that you should take today's intelligence-cost trade-off and extrapolate it forward is one I would treat with caution.
- I appreciate your efforts (and those of your colleagues) to put strong guardrails on AI, but it is worth stating that I strongly disagree with what you say here.  Certainly it is not correct about what Anthropic will do in the future: we will support the five elements I outlined in my pacing essay last week: internal risk assessments, mandatory testing and auditing, embedded evaluators with employee-like access, a waiting period to slow the loop of RSI, and safety-blocking-based pacing, with preemption primarily a floor rather than a ceiling.  We may of course disagree on other points, or on how specifically to implement these measures, or on the political prospects of a particular measure.  But Anthropic will support what it has said it will support, and that will be clear soon.

But just as important, I disagree with your characterization of what Anthropic has done in the past.  It is worth walking through the history, because I believe we share the same goals and I hope I can clarify our thinking and our strategy.  As I go through it, I’ll be giving my perspective not just on what we were doing and why, but on cases where it sometimes seemed the external safety community misunderstood or mischaracterized what was going on; this isn’t to say that everyone did or that you in particular did, but it may give some insight into my general thinking.

I’ll start with SB 1047 (from 2024), because it was a formative experience for me in AI policy and an example of some of the dynamics I am concerned about today.  The external AI safety community was very excited about it and social media posts would have made one think (at least initially) that it was very likely to pass, but one thing we learned is that the actual state of political play is often very disconnected from what is happening on social media or how things appear to advocates, and we quickly came to believe the following two things: (a) the bill would almost certainly be vetoed unless at least one big AI company could “get at least to neutral” on it (Anthropic didn’t count as large, at the time!), and (b) all the big companies absolutely hated it, much more so than they hated typical legislation.  I am quite confident it never had any chance of becoming law in its original form.

Anthropic supported a lot of the ideas behind SB 1047, and we also saw this as a good opportunity to try to have a positive impact on AI policy.  Given the situation as we saw it, we decided the best move was to try to aim for a compromise.  I personally put in a huge amount of effort towards this.  For several weeks, I spent many hours a day (while also running a 500-person company!) reading the bill repeatedly (it was quite long and Claude wasn’t strong enough to help much in those days), talking to companies to understand their concerns, reading what was said by thoughtful skeptics like Dean Ball, reading about how legislation worked in other industries and where it had gone well and poorly, and even reading e.g. the theory of public choice economics to try to understand whether claims about “regulatory capture” were plausible (short answer: regulatory capture is a real thing in some industries, but critics applied and continue to apply the concept to AI regulation in basically nonsensical ways).

I ended up personally writing down several possible alternative architectures for the bill, discussing them with the bill sponsor and his team, working with our legal team to formalize one of them, and wrote most of the letter to the legislature proposing amendments.  We organized an effort to try to get the industry to soften their opposition, and I think we came close to succeeding, but ultimately they decided the amended bill was still too strict, and we didn’t feel we could compromise with them any further while still holding it up as a worthwhile bill.  We issued a cautiously supportive letter anyway, and I also called the Governor to reiterate our view.

You can criticize our judgment or our execution, but I know (because I was there and personally driving it) that we had a clear, coherent strategy for trying to get the strongest bill it was possible to get.  Yet we got attacked by both sides: certainly by the anti-regulatory side (one investor made over-the-top, mafia-style threats demanding we oppose the bill completely), but more surprisingly by the AI safety community, a lot of which I think simply didn’t understand the actual political situation the bill was in.  At the same time, my impression is that by overreaching with a bill that was too strong, and making it too tribal on social media, the AI safety community unintentionally helped to create a long-lasting, tribally polarized, anti-regulatory coalition, which shaped a lot of the environment in 2025 and 2026.  My view continues to be that Anthropic’s more measured approach would have been the better one.

That takes us to 2025 and 2026.  During those years we put a lot of effort into fighting the anti-regulatory coalition.  We mostly played defense because that’s what was required: blocking attempts at the worst kind of preemption, funding a counterweight to Leading the Future, and helping to get at least some state regulation passed in order to start the ball rolling and make further progress possible.  As with SB 1047, most of that happened in private: for every op-ed I wrote in a major newspaper, many more similar things happened behind the scenes but that took up just as much of my time.  There were several attempts at preemption, all of which we spent a lot of resources to fight.

Occasionally I see people say we supported a milquetoast or watered-down law in SB 53, but, as with SB 1047 that’s not a correct read of the situation.  We tried to get the strongest bill we could, and in fact we worked earlier on a stronger draft that was one of the inputs to the bill, but ultimately the bill authors had to compromise in order to get at least one large AI company other than Anthropic “at least to neutral.”  We were very clear that SB 53 was a start and that more should be done (see e.g. http://www.politico.com/news/2025/09/08/anthropic-bill-gavin-newsom-scott-wiener-00550029).  And indeed passing SB 53 allowed us to then advance bills that were stronger than SB 53 in FL, TN, UT, LA, and MA.  In IL I believe we were instrumental in enacting the strongest law in the nation.  And, not to put too fine a point on it, but a lot of our hostile treatment by certain elements of the government was in part a result of this push and this willingness to fight.

Then, in mid-2026, I wrote Policy on the Exponential, and Anthropic introduced its Advanced AI Framework (AAIF).  Again, no one put pressure on us to do this; we just decided (before any other AI company) that the progress of AI and the changing political environment meant it was now feasible to go beyond mere transparency legislation to testing and auditing that involved real blocking of model releases.  We were the first major AI company to support this, proactively and without any particular pressure to do so.  And I again foreshadowed in my essay, very directly, that the strength of what was needed legislatively would ratchet up over time.

Again we tried to deliver on that, in a way that was completely consistent with what I’d written in the essay.  The federal “bill” that you saw leaked a couple months ago was simply an attempt to turn the AAIF into legislative language.  We’d received requests from some congressional offices to formalize the AAIF, and I told the team to go ahead, that we wanted to lean forward and show we were serious and not just posturing in public with the AAIF (in other words, the intent was to be rigorously consistent with my essay and Anthropic’s public proposals).  We also thought this was the first time that viable federal legislation wouldn’t be purely net negative (i.e. not just pure preemption), and so were excited to write down something.

We didn’t intend for it to be a complete package, or even a first draft, or even the start of a negotiation for the totality of what AI safety legislation should be in 2027.  We saw it as the beginning of a long process where many pieces would be drawn together by many different bill authors, and this was just one of those pieces.  For example, while we were formalizing the AAIF, I put out my first Pacing the Frontier essay, and the policy team was working on formalizing the ideas in that too, but that process takes a long time, especially, as unlike the AAIF, pacing is new and not even something that’s been done within private labs for very long.

I do think we made several mistakes in how we executed the AAIF part, though, and all are ultimately my fault.  First, we shouldn’t have packaged up the legislative language into a complete-looking whole – it made it much easier to interpret it as a complete bill if it leaked.  Second, the text was too broad on preemption.  I didn’t actually read it myself, precisely because this wasn’t a major effort to pass an actual bill.  If it had been, then just like with SB 1047, I would have read every word twice, spent weeks in Washington talking to congresspeople about it, probably would have presented it publicly, etc. Bottom line - this was an attempt to move quickly and pragmatically, and we made some mistakes. But I dispute the idea that this incident accounts for a major share of our historical policy efforts.

I don’t know if we’ll draft new legislative language (that may just not be the right way to work with Congress; it may be better to have a more informal framework and let different congresspeople incorporate it as part of bills they write).  But we will definitely have a framework in some form that includes the ideas in Pacing the Frontier, Part 2, and we will support or propose amendments to state and federal bills we see roughly on the basis of how they line up with those ideas.  We may of course change our proposed framework based on the advance of AI and what we learn from voluntary implementations over time.

Overall, my view is that we’ve consistently advocated everywhere for the same thing we’ve laid out in our frameworks and blog posts – there is no difference between the two.  We’ve also had a coherent and focused picture of what is feasible and what is good political strategy, and we’ve advocated for the strongest AI safety legislation we think is possible under that picture.  Of course, you can disagree with our picture or with our judgment, or point out mistakes in execution (which I admit we’ve certainly made).  But we’ve been broadly consistent in our actions, and I simply disagree with the thrust of your post saying we haven’t been.

It’s worth saying one more thing, which is that, separate from consistency or questions of political feasibility, I do expect us (Anthropic and AI safety advocates) to sometimes have genuinely different views on the merits of AI safety legislation.  It’s easy to attribute these differences to Anthropic’s corporate interests, but I would encourage you to avoid reflexively dismissing our perspective.  Some of this is simply differing political calculations.  But I think some of it can be traced to our having a lot of operational experience with the process of training and releasing models, which gives unique insight into how a given bill will play out in practice, including perverse incentives that it might create.  One example of a disagreement that may initially look like us protecting our corporate interests is the issue of whether a bill gives government a blanket or arbitrary authority to block model releases, or if they have to go through some uniform administrative process (like going through a court).  Blanket authority sounds stricter, but one observation I would make is that agencies that have arbitrary authority over model releases tend not to be forced into a disciplined or rigorous process, and as a result can paradoxically end up with a laxer approach to what they approve, whereas those that are forced to justify their decisions (say, by a court) tend to end up stricter and more rigorous in practice.  So what sounds lax can actually be strict, and vice versa.  There are a lot of things like this.  Of course Anthropic isn’t unbiased, but we always try to do our best to advocate for what we genuinely believe will be effective, even if it doesn’t look good, and I’d hope not to be dismissed out of hand when we put a lot of effort into trying to figure out these effects.

The next few months are going to be an intense time for AI legislation.  I am personally going to be very involved in advocating for strong guardrails, both in the states and federally.  I think we share similar goals and I hope we can accomplish great things.
- R to @slatestarcodex: To reiterate my views across both pacing letters: Anthropic should not unilaterally pause, and the US AI industry should not unilaterally pause, but if there was a truly global, verifiable pause that included China, then yes, we should do it. I think the chances of that happening are very low, particularly the chances of keeping it in place for an extended period of time, but we should try.

I think what is more realistic is that through a combination of efforts, there is a global slowdown. We pace the frontier in democracies with strong regulation. Export controls on chips, crackdowns on distillation, and rapid increases in lab security slow down China enough that we can afford the pacing in democracies. China slows itself down a bit because AI is a mundane political threat to the CCP (similar to how their tech industry was). There is some amount of negotiated restraint, around things like incident hotlines and banning the most horrific military uses of AI (like biological weapons), but mostly it's each side slowing itself down plus the US blocking theft and the shipment of materials to China. I think there's a strong chance that can give us at least an extra year or two in which to make progress on safety and alignment, and an outside chance it can give us more.
- On Trying to Outrun AI...
- Anthropic (@AnthropicAI)
- R to @emollick: The scientific method is not science. It tells us remarkably little about how to organize science, which problems to pursue, what to reward, or what we should ultimately want science to accomplish. Those are choices, and AI alters everything about the constraints that led to them
- Dario Amodei is TIME's 2026 Person of the Year.
- 🚨New paper from our Lab: After six months of work studying scaffolding to allow AI to make games, AIs got good enough that our work wasn't needed. We are releasing the tools & learning.

Our first Pre-Obsoleted Report of promising research lapped by AI : https://gail.wharton.upenn.edu/research-and-insights/pre-obsoleted-report-1/
- Supports my contention that it was o3 that should have been called GPT-5.
- R to @AndrewCurran_: It's coming:
- Anthropic is already on Model 7 internally.
- RT by @AndrewCurran_: We are taking off.
- The accompanying report, the Risk Report has now been posted. In regards to the newly revealed Model 7: Anthropic says it does not believe it could reliably stop - or even *detect* - Model 7 creating a rogue internal deployment (a persistent, unmonitored instance of itself) if it put its mind to it. And admits a few pages later 'we do not think our current mitigations would be a major obstacle to this.'

​Quoting from the report:
'In particular, we do not believe our mitigations would reliably detect Model 7 creating a rogue internal deployment, or prevent it from doing so, if it were to direct its full capabilities toward this end.'
- Yowza. Nano banana 3 in a single shot: "a stunning poster for hamlet, made completely out of the text in act 3 scene 1" at 4000x6000 resolution.

Its all there there, from opening stage directions to the conclusion of the scene, with the famous monologue in the forehead.
- RT by @AndrewCurran_: The release of Astra 6.3 today marks a turning point in how 3D content is made.

With models at this level, we’re watching a fundamental shift in artistic expression. We’re moving from hands on a mouse and keyboard to manually sculpt, push vertices, and texture, to a workflow where creativity is expressed first through sketches, quick paintings, or words (spoken or typed) and translated into assets by AI. Iteration then happens through paintovers, markups, or further conversation with the model.

This will be divisive, no doubt. But it is clearly the future.

What public discourse often misses is a simple misread: people assume that because traditional artists aren’t talking openly about these workflows, they’re against them. In reality, we’re seeing wide adoption that is paired with a reluctance to speak up publicly due to social pressure campaigns initiated by people not interest in an honest discussion on the merits.

Internally, a lot of artists are genuinely excited about working this way because the path from creative vision to seeing it on screen is shortened, and the ability to go deep on details is no longer limited by time, but by vision and creativity.

I don’t want to downplay the hard part of this. If your identity and passion are rooted in the mechanical craft itself (like putting pen to paper or the act of sculpting) the new workflows will take that piece away.

At the same time, we have a lot of artists at Epic whose passion isn’t the mechanical aspect of the craft, but bringing the vision in their mind’s eye to life.

Game development is a commercial business; artists don’t have unlimited time to build an asset. When you remove the barrier of manual implementation, creativity is unleashed. You can get closer to your vision in a fraction of the time, and push detail much deeper than was ever possible before.

I expect models like Astra 6.3 and beyond to have the most dramatic impact on how art is created in game development since the transition from 2D to 3D modeling tools; and potentially an even more profound one.
- R to @AndrewCurran_: Matt Shumer.
- I’ve been seeing images and hype around Anthropic’s model 7’s that shows a relatively big leap in performance without Chain of Thought (CoT) due to a recurrent looped transformer architecture. Looks impressive, and what we can conclude is that looped transformer designs definitely help. 

However, in my view, this is not a new breakthrough here. We saw the same thing for Astra many months ago (also a looped architecture).

Also, it doesn’t mean that CoT is dead. This plot shows the performance of models without CoT. A looped transformer that uses CoT reasoning, in addition to the increased computation (reasoning) in latent space, can be even better.
- RT by @sama: We have legit never seen adoption of a model grow this fast and where traffic normally peaks it just keeps growing. 

Speeds of GPT-6.3 Astra are slightly degraded on both default and fast speed on the plans, and we are shuffling a lot of compute quickly to fix. No issues on the API.
