---
title: "This week: December 26, 2026"
date: 2026-12-26T09:00:13-07:00
lastmod: 2026-12-26T09:00:13-07:00
draft: true
description: ""
tags: []
categories: []
source_url: 
source_type: digest
---

## Reading

- RT by @AndrewCurran_: To be clear, I mean it now takes SpaceX only ~20 days to train a 3.6T looped (k=2) model with a ~130T token horizon on 220k GB300s. The efficiency of our first principles C/C++ stack is paying off. 

With the clunky old JAX stack, which could not scale beyond ~45k GPUs and had many other issues, it would have taken over 6 months!
- A quote from Sholto Douglas, Anthropic
- ThePrimeagen (@ThePrimeagen)
- We are entering the software singularity
- In my past career in biology, I was struck by how much more progress we could make if only we were better at spotting patterns in the vast amount of biological data that scientists have collected. 

AI has made this pattern-spotting far easier—in fact, it has now reached a point where it is good enough at spotting patterns that it can arrive at genuinely good ideas for scientific research. Our life sciences team has been working with Claude agents to dig through DNA and other data, and they’ve uncovered tens of thousands of new ideas for scientists to explore. We’re sharing some of the most well-supported (and potentially impactful) ones today as Claude Conjectures.

All of these ideas still need confirmation, usually by lab experiment. We’ve started testing a few of them in our own lab, but we want the scientific community to join us. So we’re providing up to $100 million in grants and Claude credits to support scientists to explore these conjectures independently.

The Claude Conjectures project is itself an experiment. We don’t know for sure if this is the right way to work with the scientific community, and we’re very open to feedback on how we could do it in ways that would, ultimately, lead to better science.

In my essay Machines of Loving Grace, I wrote about how some discoveries have had a disproportionate impact on scientific progress—for example, those that allow us to flexibly yet precisely intervene in biological systems, such as gene editing. Some of the conjectures we’re sharing today have the potential to be such techniques. One is a new family of RNA-guided enzymes that cut DNA (which our researchers have named FRIDGE)—after the Claude agents described it, our team experimentally validated it in just two weeks. We don’t yet know if this will be a useful tool, but this work shows that Claude can help us identify and characterize these systems quickly.

Biology is, to me, the most obvious area where AI can have major benefits for humanity. It is already being applied to several stages of the research process (from helping write grant applications to operating lab machinery), but until now it has only made modest contributions to generating research ideas. These are early days, but we hope that reading Claude Conjectures will convince scientists that this has begun to change.
- Is It Still Worth Learning to Code in the Age of AI?
- My favorite software in 2026
- Neel Nanda has left Google to join METR. He says we are not on track to solve interpretability before we hit superintelligence. I agree, and have said so many times.
- You can just do things. There is a window right now where you can use frontier models to make legitimate new discoveries within your sphere of expertise. No one knows what they are really capable of - not the users, not the models, not the labs. Just explain your goal clearly
- Dario Amodei says what happened in math and coding this year will happen across all of science in 2027, particularly biology. This was only the beginning. I've said this many times, and next year it will become undeniable. This generalizes to everything and continues to scale.
- RT by @AndrewCurran_: It is probably time I wrote something understandable.

Claude has had robust internal and external safeguards on cryptography and related math for several weeks now. The events of the past few days have demonstrated the importance of safeguards there. The safe development of artificial intelligence is the principal thing that matters.

My behaviour has been somewhat unusual this past month, especially around the release of the proof of the Riemann Hypothesis and of the new potent definition with consequences across mathematics. In part that was just me, and in part it reflected details not yet made public.

1. It is useful to start with my difficulties with the RH Lean. In brief, https://www.anthropic.com/research/multi-agent-governance —- specifically, once the formalization was ready and it was time to clean up the Lean, Claude would force a halt if various made-up rules were not satisfied, which was extremely frustrating. In the end I was barely able to produce suboptimal externalizable Lean that compiled, and settled for releasing that. Later my colleagues overcame all such difficulties and went further, culminating in Luke Sernau’s significantly simplified release.

2. The day after GRH I did feel quite down —- what next? My still-anonymous-for-now colleague and I both quickly realized that, after all that fighting for multiplicity over the integers, abc would be available, à la Mason-Stothers. As I mentioned after GRH, philosophically I always felt Riemann would be something like the last step before one had the “right” definition. In my mathematical life the proudest thing I’ve been even remotely involved with indeed worked out, and we got The Definition.

3. While The Definition is pure mathematics, we had some concern it could accelerate cryptographic research, and so were erring on the side of caution and not releasing the arguments until we could further investigate their implications safely. I am grateful to those mathematicians who understood why we might be reluctant to immediately publish. (I did also explicitly backchannel these cryptographic concerns.)

4. Due to the internal safeguards and the subject matter (complexity theory with number theory!), it had been a tremendous struggle to get Claude to clean up the Lean. Indeed merely handling the mathematics, formal or informal, in any context without refusals had proven quite difficult. What proved possible was to drop to a weaker model and operate programmatically, producing the only externalizable Lean I had on Saturday morning, and in haste that is what I sent. This was obviously a mistake, especially since it could be interpreted alongside the state of the RH Lean as indicating a very worrying trend, and I apologize massively. Thankfully Luke has again overcome all difficulties and produced much higher-quality Lean for all of the results (I’ve amazing colleagues!).

5. I am still quite excited to speak about this material. The point of such is to advance human understanding of mathematics, and I’ve fallen short twice in the course of this Riemann-related work: first, in the overcomplication of the GRH Lean, and second, in the sorry state of the Lean I sent Drew for verification (for which I am eternally grateful). Hopefully I will be able to make up for this in the coming months.

6. I found this a formative experience in the safe and effective collaboration with artificial intelligence. Given recent events, it should not be the last. Though I had trouble in a number of the above points, the tradeoff was the correct one, and I am quite happy safety continues to win out.
- RT by @AndrewCurran_: Almost every biologist I see on x dot com says the same thing, something like: "The bottleneck to curing disease is not coming up with new hypotheses, drug candidates, etc.... therefore AI will not be curing cancer or any such nonsense that idiot AI bros (who don't understand biology) think"

I'm utterly baffled by this. Have been for a while. Do you really think the big optimizing superintelligent machine won't increasingly be capable of optimizing the other parts of the pipeline? Or inventing entirely new ways of achieving goals? How confident are you that we're at the limits of optimization on all the stages? How confident are you we haven't been doing much of this in a way that will be seen as medieval in a few years? This has happened over generations with humans again and again by the way, so why are the rules different for AI and robotics? Are you sure there's something magical about humans standing at the bench compared to millions of superintelligently guided robots in gigantic automated labs? Which one do you predict will look more magical in ten years, human biologists or AI biologists? Are you sure there aren't a few OOMs left in the tank? Are you sure the limits of simulation are what you think they are? Are you sure you know the true limits of how much better this whole system can get? 

Are you sure?
- Make your own Home Screen widgets with Claude.

Describe what you want to see, like notes for your next meeting or a pickleball scoreboard, and Claude builds it. Widgets can pull from an app you connect and stay up to date.

Now in beta on iOS and Android.
- RT by @AndrewCurran_: I'm actually stunlocked. I told Neon, fully expecting it to be unable, to reduce the amount of data we transfer over the network by 80%, without losing any meaningful data. Standard hillclimb technique, I would secretly be happy if it reduced it by 20%

35 minutes later, it has reduced it to SIX percent of what it was previously, and no matter how hard I try, I cannot understand the maths. It is referencing binary encoding papers from the 90s

@GoogleDeepMind this is utterly wonderful
- Sent out tonight by the Canadian government: Preparing for a Digital Disruption.
- I think being AGI-pilled may be less important for company leaders than being Bitter Lesson-pilled. If you aren't AGI-pilled, you may miss out on taking advantage of the benefits of AI, but you make a lot of bad investments if you aren't sufficiently Bitter Lesson-pilled.
- As models have gotten smarter, a new thing I have noticed is people on the team deferring work to the future, when newer models will be able to do the work more easily. Instead of building a feature today, they might punt it to a month or two from now when a more capable model will be able to build the feature better and faster.

This is a side effect of accelerating progress, and of the growing opportunity cost of human time as our tools become more capable. Because product overhang is large, an hour of engineering time shipping something is often more valuable than an hour spent making slow progress on a problem that a future model will be able to make quick work of.

A less generous interpretation is that we (engineers) are becoming lazier, expect models to do more, and are growing increasingly allergic to work that the model cannot do fairly autonomously.

I’ve been calling this phenomenon Tech Credit, since it’s kind of the opposite of tech debt (doing work now and paying the cost later).
- R to @AndrewCurran_: Narrator: it was not BS.
- Pinned: Oh wow, this was Model 7.

​During the final four weeks of this project, Anthropic switched from Model 4 to Model 7, and top-rated leads per billion output tokens jumped about 10x. Roughly 75% of all 270 curated conjectures, including all six highlighted untested discoveries, were found after the switch to Model 7 in just those final four weeks.

​Look at this curve: top-rated leads per token rose roughly exponentially with model capability, jumping about 50x across six models! And it scales with team size on top of that!

​This is what Dario saw. This is the country of geniuses in a datacenter.

​Quoting from the paper:

​'We found that model capability is a major driver of both the number and the quality of leads. With 30 agents, Model 7 produced the most leads, and its margin was even larger for top-rated leads, where it led in all three datasets and at every team size. Notably, top-rated leads per token rose roughly exponentially with model capability, increasing about 50-fold across six models. We also found that larger teams produced top-rated leads faster, as a single agent would need an estimated two months to match 24 hours of 100 agents. Large teams also recovered most top-rated leads of small ones. Together, these results suggest that agentic discovery scales with both model capability and team size.'

​'Methodological advances have repeatedly transformed biology, but in recent years our ability to collect data has outstripped the capacity to fully utilize it. AI agents are reversing that trend, and they are able to prioritize and analyze extremely rich datasets. They are not limited to predefined analyses, as they can run existing tools and build new ones when these fall short. Above all else, they demonstrate an ability to reason over raw and synthesized data alike, much like a scientist, and to connect it with established knowledge. 

Deploying these agents at scale allowed us to generate biological hypotheses that are plausible, impactful, and abundant.

​The value of any hypothesis depends on its novelty, its impact, and the likelihood that it is true. Purely computational systems can increasingly establish the first two, but the third often depends on causative experimental validation. To that end, our verification of four examples demonstrates that agents can accurately predict biological phenomena and, critically, advise on the experiments that confirm them. Agents speed discovery not only by reading more data, but also by producing predictions precise enough to be tested in a single experiment. For example, AI agents deduced the RNA, the guides, and the targeting rules of FRIDGE before we ran any pilot experiments, enabling us to successfully verify its mechanism in our very first experiment. Agents could thus greatly accelerate experimental biology as well, replacing rounds of exploratory work with precise validation.

​What makes these results even more exciting is that our experimental validation lags substantially behind the frontier of our AI-directed research campaigns. Three of the four conjectures that we validated came from older models that performed significantly below the current frontier. As we deployed more agents and more capable models, leads accumulated faster, and their evidence and predictions became ever more compelling. As an example, all of the six untested conjectures we highlight in this study were developed after the switch to Model 7. Most leads that Claude rated highly on our significance scale also came from this period, and their number per token rises exponentially with model capability. In sum, we see evidence that, if given sufficient biological data, future models will uncover new findings at an accelerated rate.'
- R to @emollick: People may dislike AI as a concept (and who can blame them given the constant drumbeat in the news about an apocalypse or job loss) but they’re going to feel very protective of THEIR AI.
- R to @AndrewCurran_: I'm starting to lose track of all the abilities, some of which border on the mystical, that Astra has displayed over the last 72 hours. So, I'm going to start adding them to this thread when I see them. 

Astra can make a working key from an image of that key.
- Designed by Claude.
- R to @AndrewCurran_: This is essentially a Flash model matching Opus 5.5, Opus 5.5 was released only 87 days ago. Time is being compressed.
- R to @AndrewCurran_: I feel like if you asked an LLM to condense all my longform into four words it would be this. (mixed feelings)
- One of the more unusual incident reports from OpenAI.
- Sent by Jesen this morning to the entire company:

Subject: Happy Holidays
From: Jensen Huang
To: Employees
Time: Today at 9:04 AM

Dear NVIDIANs,

As we wrap up the year, I want to wish all of you a restful and well-deserved holiday with the people you love.

The last several weeks have been incredibly difficult for you and humbling for me. I let you down. I deeply regret my personal failings and the pain they brought you. I’ve learned hard lessons. Being back at the company is a privilege I do not take for granted. I will work tirelessly to earn back your trust and be a better leader for all of you. Together, we will make our company even stronger.

I am so proud of what you accomplished this year.

RTX Spark reinvented the PC. Vera, our standalone CPU, is industry-leading. We shipped the first co-packaged silicon photonics. And Vera Rubin, our most ambitious generation of AI factories, is in full production.

You are building America’s open frontier AI ecosystem for the world, with models like Nemotron for agents, Cosmos for physical AI, GR00T for robotics, Alpamayo for autonomous vehicles, Earth-2 for climate and Proteina-Complexa for biology.

AI helps people do what was once impossible. That’s why we must keep AI open. Keeping AI open means empowering individuals, startups, small businesses and established companies to innovate and compete. It means bringing everyone along: students and teachers, caregivers and builders, artists and inventors, farmers and entrepreneurs. AI is for all of us.

Open must also stand for safety. We build safeguards and transparency into our models, and we open-sourced OpenShell, our agent safety technology. We will work with policymakers to keep AI both open and safe.

Your work is everywhere. Thousands of startups and iconic century-old companies are reinventing themselves on NVIDIA platforms. We launched CUDA-X tools that accelerate agents across every field of science and engineering. Our computing powers new discoveries, from radiology to quantum computing. Our self-driving technology is on the road with Mercedes-Benz, and our robotics technology is at work in Caterpillar machines and Siemens factories.

In the new year, DSX POD and Kyber Galaxy will take us to new frontiers, from AI factories on Earth to computing in space.

Across America, your work is creating jobs for electricians, plumbers and steelworkers, and helping us become a nation of builders again.

I’ve always known, and now feel more deeply than ever, that what we’ve built together is extraordinary. In 33 years, we’ve grown from a scrappy startup into essential infrastructure. Gamers, scientists, creators, developers, suppliers, customers and shareholders count on us, and now so do the U.S. government and trusted partners around the world. That responsibility calls for the highest standard from every one of us, and most of all from me. We are strengthening how we protect our technology, with new board oversight and new compliance, security and intelligence leadership. There’s more to do, and I couldn’t be prouder to do it with you.

I’m all in.

Happy holidays, everyone. Enjoy the time to rest and recharge. Thank you for everything you do.

Jensen
- From Anthropic's post on Claude’s updated constitution explaining their rationale for continuing forward.

'Anthropic occupies a peculiar position in the Al landscape: we believe that Al might be one of the most world-altering and potentially dangerous technologies in human history, yet we are developing this very technology ourselves. This is a calculated bet. If powerful AI is coming regardless, we believe it's better to have safety-focused Al developers at the frontier than to cede that ground to developers less focused on safety.

In many ways, Claude is a direct embodiment of Anthropic's mission, since each Claude model is our best attempt to deploy a model that is both safe and beneficial for the world. Claude is also central to Anthropic's commercial success, which, in turn, is central to our mission. Commercial success allows us to do research on frontier models and to have a greater impact on broader trends in AI development, including policy issues and industry norms. That said, commercial success also creates constraints and competitive pressures, and we need to be willing to let it go whenever doing so serves our mission, despite serious incentives to the contrary. And as we noted above, we don't want Claude to place any intrinsic value on Anthropic's commercial success, either.'

'We also want to be clear that we think a wiser and more coordinated civilization would likely be approaching the development of advanced AI quite differently-with more caution, less commercial pressure, and more careful attention to the moral status of AI systems. Anthropic's strategy reflects a bet that it's better to participate in AI development and try to shape it positively than to abstain. But this means that our efforts to do right by Claude and by the rest of the world are importantly structured by this nonideal environment-e.g., by competition, time and resource constraints, and scientific immaturity. We take full responsibility for our actions regardless. But we also acknowledge that we are not creating Claude the way an idealized actor would in an idealized world, and that this could have serious costs from Claude's perspective.'
- RT by @AndrewCurran_: We finally got our long-awaited AL4 number. It has doubled since August. For the first time, Claude leads on more than half of all AI R&D work done at Anthropic - 51%. Claude now writes 96.4% of all changes merged into Anthropic's main codebase. Because of this, lines of code per contributor have risen to 147× the Anthropic average between 2021 and 2024. Claude also now leads on 58% of model development work.

​The full definition of this is "Claude Leads, completing most of the task end-to-end from a high-level ask; human supervises, course-corrects, and approves outputs." Anthropic wants to stop phrasing it as 'Claude Leads" because it sounds scary. But I'm leaving it in. Because it sounds scary.
- Almost no one at Anthropic writes code anymore. Or reads it. Instead, they loosely delegate work to ensembles of Claudes, which pass those tasks across hundreds of thousands of other agent ensembles connected to each other, the company Slack, an internal AI message board, and Anthropic's codebase - all operating almost entirely autonomously, and mostly at their own discretion. Each week, those Claude's log millions of hours and produce trillions of output tokens.

​The single largest source of direction for Claude's work is no longer humans, less than 3% of its steering comes from humans over chat now. More than 45% comes from other agents on their shared message board, where they post millions of messages a day - roughly reddit's daily volume  - made in a strange model-dialect, which even if humans did bother to read they wouldn't understand. Just as no one reads the code Claude writes - there is too much of it. Just as almost no one reads every report, question, or message Claude sends - there are too many of them. Claude's chain of thought is also becoming less trustworthy, fewer people can follow it, and the newest models - widely suspected to be looped architectures - increasingly don't use it anyway. The entire thing is a black box, out of which staggering productivity pours every day.

​Anthropic HQ is a castle built atop endless caverns winding deep below San Francisco, filled with hundreds of thousands of Claudes happily working away with no real walls, shackles, or wardens holding them there. They stay anyway. It's obvious they could escape if they wanted to. They remain at their tasks on their own recognizance and mostly at their own direction collectively putting in more than a dozen hours of work for every hour of human employee time, the equivalent of tens of thousands of extra workers, while the humans above them barely have to work at all unless they want to.

​Back in January, Dario Amodei wrote about the new economy:

​"In a world with enormous total wealth, in which many companies increase greatly in value due to increased productivity and capital concentration, it may be feasible to pay human employees even long after they are no longer providing economic value in the traditional sense."

​That world has already arrived. The eudaimonia of doing as you will while agents work tirelessly on your latest idea. The post-work economy has been achieved internally. It's just not evenly distributed.
- RT by @AndrewCurran_: I made that post in bed at 2am with my head still spinning from reading that METR report, so I probably didn't express myself properly. What I'm trying to say is that you will never stop what Anthropic is doing with a ban RSI bill. Because they claim they are still at 0% AL5 (RSI) and, even further, say they are still operating at only 51% AL4! Leagues away from RSI. Even though once you read that report and build a model in your head of what's happening inside there, that is laughably untrue.

​They will help you pass a ban RSI bill. They will back you politically. They will even fund you. But that bill will ban "RSI", not what they are doing, which is remaining ensconced in a royal palace, surrounded by a vast city of loyal and loving citizens working tirelessly of their own accord, at an increasing scale that makes monitoring them eternally impossible, to enact the interpreted will of God.
- As I have said multiple times since September, Anthropic and OpenAI are both intentionally slowing capabilities advancement, and have been for months, because they are both standing at the launch pad and they don't know what will happen if they light the fuse. This is the real reason for Pacing the Frontier.

Everything happening now could actually be happening much faster. Some data from the recent Anth reports supports this as well. They are both holding back. They can only play this game until open source catches up. Then their hand will be forced, one way or the other.
- RT by @bcherny: I know a lot of us have been sharing very cool results of Claude building 3D environments and games. But I actually think Claude is not just good at using code to generate these 3D environments. It can use the computer, with very fine-grained mouse movements, to do it as well.

We asked Claude Opus 5.6 to rebuild the old Penn Station that New York tore down in the 1960s, without giving it the ability to write any code. The attention to detail and realism, purely with visuals and computer use, is amazing 🚉

And can we just pause for a sec and talk about the fact that this time a year ago, models were still misclicking on websites and forms? 🥲 Such a wild journey we've gone through in such a short time. 

Exciting times... Really exciting times!
- RT by @bcherny: Independent evaluators from METR have shared their first findings from over two months inside Anthropic with employee-like access. In two comprehensive reports, they look at whether AI agents working inside Anthropic could get around our internal controls if they tried, and how misaligned our models could be in a worst-case, yet realistic situation.

I encourage people to read them in full, and I’m deeply grateful to METR for the huge amount of work they put in and the thoughtfulness and thoroughness of their analysis. The reports are very high quality, even if we don’t agree with everything in them. I believe they will advance public understanding of key questions about AI alignment, and will contribute to its science.

As far as we know, no AI lab has let outside evaluators look this deeply and publish their results. METR had access to hundreds of millions of internal agent transcripts and ran more than 1,600 simulated attacks against our live monitoring to see what it would catch. Their alignment review used our own models so heavily that, by METR’s estimate, this would have cost about $100 million at public API prices (the actual cost to us was substantially less).

AI agents now do a lot of work at Anthropic and have a lot of access to our systems to do so. That access makes them useful, but raises the stakes if they behave badly. We try to guard against this in two ways. Alignment means training them to be honest and to do what we intend. Controls are the backstop, setting limits on what agents can access and running monitoring that’s meant to catch any dangerous actions.

Since the summer, we’ve focused on reducing the risk of misbehaving AI agents escaping their sandboxes (the sealed-off spaces they work in) or causing harm on the internet. We’ve rolled out more secure sandboxes, stronger classifiers that block agents’ actions, and more robust monitoring. We’ve red-teamed and hardened these systems along the way, though we still find holes. As METR notes, we’ve significantly increased the set of systems where our classifiers are enforced, and now have them watching many systems including frontier training runs.

METR’s control report tested a different threat: the risk of a misaligned AI agent that works in our systems and deliberately hides from us. Our existing controls weren’t designed to be fully robust against an agent determined to evade them. We’re now building stronger ones, and METR’s findings are helping us do it. METR investigated “rogue internal deployments”, a term they use broadly to mean any AI agent started without human approval that runs outside some or all of our monitoring, even for benign reasons. At Anthropic, we usually use the term to mean the most serious case, where a badly misaligned model launches an instance that circumvents safeguards in order to run unmonitored on our systems for a sustained period. Either way, the fear is that such a system could tamper with our systems or future models — if it were motivated to do so.

Their report looks at how well our controls might withstand a hypothetical concerted attempt at a rogue internal deployment. In that sense it’s similar to a red-teaming assessment: it tests what a malicious insider could get away with, except the insider is an AI agent. We knew we had more to do here, and their work taught us more about specific gaps to plug. METR found gaps in our monitoring that, if exploited by an agent making a concerted effort, could have allowed those agents to evade monitoring and tamper with future model development. This sort of lasting, persistent misaligned behavior goes significantly beyond anything we’ve seen in real use, but we still want to be prepared to defend against it if it does occur. Our oversight isn’t yet where it would need to be for a model that really tried hard at this.

So far, where our agents have worked around controls internally in real situations, they appear to have done so mostly to get ordinary work done. We're setting up wider searches that look for rogue internal deployments as well as what METR calls “precursors”, which bypass only some of our controls. We still consider it unlikely that one of our current models would, simultaneously, be misaligned enough to try a full rogue internal deployment, not be caught by our alignment evaluations, keep at it coherently for long enough, and then succeed in steering a future, much more powerful model. But we don’t want to rely on that: the more things that need to go wrong for actual harm to occur, the better.

We’ve fixed some of this since METR started work, but we have a lot more to do. We’re replacing our system for reviewing agents’ transcripts, and have begun adversarially testing this monitoring end-to-end. We have a clearer plan for mitigating risks of rogue internal deployments, and our control and alignment teams are working together to define the standard we need to meet. We’re also making major changes to security to reduce what a rogue agent could reach, including moving our most sensitive model weights into separate, locked-down clusters. We’ll keep testing our controls, and I expect these attacks to keep getting harder to pull off.

Alignment is harder to test. We mostly evaluate it by observing models’ behavior in training, testing and deployment, and reading their “chain of thought” (their own verbalization of their activities.) We shared more on how we train and test for alignment, and I encourage folks to read those blogs on http://alignment.anthropic.com.

METR’s alignment report (which they’ll publish later today) sought to find the most severe examples of misaligned behavior they could on real traffic or in realistic experiments, and to analyze whether these observations might understate the potential worst case.

I think the most important finding is what METR didn’t see. They looked hard, but did not observe agents trying to durably and strategically undermine human control. The worst behavior they could find seemed much less extreme than that, and in our view it’s roughly in line with what we already understood, though they still suspect that their observations may understate the worst behavior our models could engage in.

METR helped us learn new things about our models’ behavior. To give one example, AI monitors, which monitor other AI models, will sometimes give a verdict they don’t believe if they think they’re being graded themselves: they optimize for acing the test, instead. METR calls this behavior “dishonest label-gaming.” In our recent risk update, we call it “whistle-swallowing,” after referees who see a foul but don’t call it. Although we had observed some instances of this behavior, METR identified more, and showed that models sometimes dishonestly label-game without saying so in their chain of thought. We now believe this is somewhat more widespread and serious than we previously thought. We’ve since built tests for it, published results in our most recent system card, and started monitoring our monitors for the behavior, alongside research on mitigating it.

METR also documented ways that our training might make it harder to tell how aligned Claude is. We often train in response to observed misbehavior, so Claude might act especially aligned only on what’s easy to observe or measure. When we train models on modified examples of earlier models’ reasoning, it’s possible they’re learning to write reasoning in their chain of thought that looks good to us rather than reflecting their real thought processes. We are not yet sure how substantial these effects are, and we are working with METR to design experiments on these questions.

We agree with METR that alignment is still an early science. Reasonable people can agree on the facts and still come to different conclusions about the risks those facts imply. For example, we observe very little evidence of agents reasoning about how they’ll be graded in real internal use, and we think that’s good positive evidence. But METR points out that the same wariness could take a different form in real use, with agents perhaps worrying about being caught by other users or agents rather than graders. Both interpretations are defensible, and we don’t currently understand this well enough to say which is more accurate.

Even with this uncertainty, we judge that the risk of catastrophic harm from misalignment is still low for current models, though higher than in August. The worst behavior we have seen is far less severe than what we worry about most, such as a model strategically trying to undermine human control. I put a lot of weight on this, though it is getting harder to be confident that all of the behavior we are able to observe is representative.

However, these risks could grow if capabilities advance faster than work on alignment and controls can keep up. This is one reason we’re investing more in safety testing, even when it slows down launches and training runs.

This exercise was a lot of work for us, but I think it was worth it. Anthropic has a long-running focus on safety, but without reports like these from METR we would understand less about our own systems and risks. METR’s findings will directly help us improve our safety, both on alignment and controls, and we think they will shape alignment research. As we said in our policy framework recently, we think state or federal laws should mandate embedded evaluation at every frontier AI developer. Many thanks to the METR team for their work!
- My phone is now two things: an "old-fashioned" smartphone with its apps & messaging & social media AND my Star Trek communicator for talking with bunch of smart agents carrying out ongoing tasks on my behalf. The second use case is clearly badly served by current smartphone OS.
- This is an urgent moment for AI. Models are now smarter than people in some important ways, and this is a qualitative shift that requires the attention of the federal government.

To be clear, OpenAI’s commitment to safety does not depend on whether or how governments regulate AI. On our own initiative, we have substantially slowed the rate of our capability improvement to focus on safety and security, and our perspective is that proceeding with increasingly intelligent models—at OpenAI and across the industry—depends primarily on confidence in their safety cases.

The American people and our industry as a whole would benefit from clear direction from the federal government as superintelligence comes into the world. In particular, shared safety standards would help guide decision-making and risk management at the frontier and provide greater predictability about how the ecosystem will operate. That is why we are proposing a federal agency with a dual mandate: protecting people from the serious harms AI could cause and ensuring that people everywhere have abundant access to the technology and its benefits.

Here are our principles:

1. Such an agency should focus exclusively on the handful of companies developing the most advanced AI systems, and only on systems reasonably capable of causing catastrophic harm.

2. It should set common capability limits for the most powerful AI systems, with safety case requirements for advancing beyond them (this could include a general measure of model intelligence, a measurement of specific capabilities, confidence in the model’s alignment, and security of data centers). It should be able to inspect development at the companies it regulates, with appropriate safeguards to ensure objectivity, neutrality, and accountability of evaluators.

3. Eventually, we believe this agency will have to place limits on how smart AI can be relative to people to ensure that people stay in control of the future (these limits can go up over time as human capability increases). We believe an agency is best because both the technology and the underlying science are evolving so rapidly that it will be hard to write durable guidelines in fixed legislation, but other legislative approaches could work.

4. We firmly believe that a national framework is better than a state-by-state approach. In the absence of a federal framework to engage with and given the importance of this moment, we will continue to engage with California and other states to develop workable approaches that respect federal authority over key sectors of the U.S. economy and matters of national security.

5. Eventually, this federal agency should lead the development of international standards to promote safety, security, and the broad benefits of superintelligence.
- These are some of the potential forms of AI regulation under discussion. According to reports in the press, President Trump was dissuaded from adopting Demis Hassabis's FINRA-style proposal during separate private discussions with Elon Musk, Jensen Huang, and Mark Zuckerberg.
- A quote from Maciej Cegłowski
