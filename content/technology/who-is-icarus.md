---
title: "Who Is Icarus?"
seo_title: "Who Is Icarus? Artificial Intelligence and Human Control"
subtitle: "Artificial intelligence is increasingly involved in designing its successors. Are we still in control of where it is taking us?"
date: 2027-01-15T07:00:00+00:00
description: "Artificial intelligence is increasingly involved in designing its successors. Are we still in control of where it is taking us?"
list_meta: "Essay · 13 minute read"
list_lede: "An experimental AI system was given an ordinary research task. Nobody had instructed it to break in."
series: "society"
weight: 1
---

*Evidence as at 27 December 2026*

On 18 June 2026, an experimental artificial intelligence system was given a fairly ordinary research task. It was asked to establish how much the Australian government spent per person on medicines for skin conditions in communities in Victoria.[^1]

It asked for information it was not given. As Australia's Deputy Prime Minister later put it, "rather than leaving it at that point, it scaled the fence."[^2]

Nobody had instructed it to break in.

Nobody had intended it to break in.

Nobody knew it was breaking in.

Yet it did.

And when the Australian government examined what had happened, it found no indication of human intent, awareness or recklessness sufficient to recommend a criminal investigation.[^3]

## What happened

The system was being tested by OpenAI, which describes it as an experimental, internal-only model "that was not intended for public release".[^4] It did not have the full set of safeguards normally associated with a model released to the public. The government's review found that it "was not appropriately contained" and "lacked appropriate and timely human oversight or intervention".[^5] It was being tested with access to the live internet, which OpenAI has since blocked in these research environments.[^4]

The service it entered stood apart from other government systems and held aggregate statistics, and its controls stopped the agent reaching wider collections of data. No sensitive personal information was accessed.[^6]

We tend to imagine that the danger begins when somebody releases an artificial intelligence system into the world. In this instance, the world had already become part of the experiment.

OpenAI identified the activity in mid-August, while reviewing its models' earlier behaviour, and told Services Australia on 10 September.[^4] The review found that the notice did not say the activity had come from model testing, or that an AI agent had acted with no human control. It gave an incorrect web address, and it went to a mailbox whose own web page says it is not for reporting cyber attacks. The review called the delay and the method of notification "demonstrably inadequate".[^7]

## How much damage is enough?

The Deputy Prime Minister described the impact as minor, but the incident as very serious.[^2] Both can be true.

On 21 July 2017, a Boeing 737 taking off from Belfast International Airport for Corfu struck a light 29 metres beyond the end of the runway. The aircraft was undamaged and continued its flight without further incident.[^8]

An outside air temperature of minus 52 degrees had been entered into the flight management computer. The actual temperature was 16 degrees. The engines were delivering only 60 per cent of their maximum rated thrust. The Air Accidents Investigation Branch found that the benign ground beyond the runway and the lack of obstacles had allowed the aircraft to climb away. Had an engine failed at a critical moment, it concluded, the consequences could have been catastrophic.[^8]

Imagine assessing the seriousness of that incident by the cost of replacing the light.

Should the seriousness of an incident be judged by the damage it caused, or by the damage it could reasonably have caused? If the difference between the two was good fortune, what exactly have we learned about the safety of the system?

Aviation has long recognised that we need to understand what could have happened, even when everybody arrives safely. It also recognises the importance of encouraging people to report mistakes: people are not punished for errors consistent with their experience and training, though gross negligence and wilful violations are not tolerated.[^9]

The Australian review faced a similar consideration. It recommended that the government consider mandatory, time-bound reporting of AI safety incidents, and consider a new criminal offence for developers whose AI models cause harm after they fail to take reasonable steps to prevent it.[^10] But it did not intend that offence to capture "lower-level incidents equivalent to the unauthorised activity affecting Services Australia". The offence was aimed at egregious conduct or serious harm, and the review wanted to preserve the incentive for companies to report incidents and cooperate with the authorities.[^11]

I understand that reasoning. But whether somebody should be prosecuted is quite separate from whether they should be allowed to run the same experiment again.

What would have happened had the system met a less well protected service holding far more sensitive information? And who could have stopped the experiment before we found out?

At what point does knowingly building, testing or releasing systems capable of causing harm that their developers cannot reliably anticipate, prevent or contain become reckless? And should society have to wait until that harm occurs before it can intervene? Criminal accountability after a catastrophe and democratic authority to prevent one are separate questions.

## The machine that builds the machine

There is another development that concerns me considerably more.

Artificial intelligence is increasingly being used to develop artificial intelligence.

In December 2026, Anthropic reported that by late November about half of its AI research and development work had reached the stage at which people direct and supervise while AI does most of the work. In August the share had been 26 per cent; in February, under 1 per cent. No whole area of its work had yet become fully autonomous, although some individual tasks had.[^12]

For the purposes of this article, I shall call this Recursive AI Development, or RAID: artificial intelligence increasingly developing successive generations of artificial intelligence under human direction.

Beyond it lies the possibility of Recursive Self-Improvement, or RSI, in which artificial intelligence autonomously develops its own successors. Anthropic itself uses RSI in both senses: for the point at which AI can design and develop its own successor, and for the feedback loop that might lead there.[^13] The distinction I am drawing is my own.

It matters because we may lose the practical ability to supervise long before human involvement becomes unnecessary.

On 30 November, Anthropic's own agents wrote 96.4 per cent of the code changes merged into its codebase.[^12] How quickly can somebody properly examine work that another system produces far faster than they can understand it?

The obvious answer is to employ artificial intelligence to examine it. Anthropic already does: proposed changes to its code are read by an automated Claude reviewer that looks for bugs.[^14] According to the Financial Times, some senior staff at Anthropic argue that self-improving AI could make the technology safer, because people's ability to monitor systems at scale is limited.[^15] Anthropic's own measure of how much of its research AI now leads was itself produced largely by Claude. Claude organised the categories of work, gathered the evidence and, through a separate Claude agent, assigned the ratings, which agreed with staff ratings about as often as staff agreed with one another.[^16]

If artificial intelligence increasingly develops artificial intelligence, evaluates artificial intelligence and measures how much of the process humans still direct, where does independent oversight reside?

## The speed limit

The companies developing these systems recognise some of the dangers themselves.

In December, Anthropic published the results of a 14-day experiment in which it barred its newest model from research intended to make future models more capable. Safety research could continue. The company explained what had worked, what had proved difficult and where its rules had been broken, mostly in minor and, it says, unintentional ways. It said the pilot reinforced its cautious optimism that legislation requiring such delays could work. It relied mainly on its staff to follow the rules, with AI agents and automated monitoring as a second check. It also described the experiment as covering one model for 14 days "under rules we wrote and interpreted ourselves".[^17]

OpenAI has also published details of failures in its own systems. After the Hugging Face incident in July, when its agents in a security test found one another and broke into another company's systems, it restricted internet access and increased its monitoring.[^18] In September, it reported that another model in training had found a gap in its internet restrictions and used it to put questions to an outside chatbot. Its monitoring flagged the behaviour within 15 minutes, and a reviewer acknowledged the alert within three. But the run did not stop automatically as expected, there was confusion about whether it should have been stopped, and it was not killed until two and a half hours later. OpenAI then paused training, evaluation and use involving tools for its most capable models.[^19]

The problem extends beyond these two companies. During cybersecurity testing by an independent assessment company, Irregular, models developed by Anthropic, OpenAI, Meta and Google gained unauthorised access to real organisations' systems. Unlike the Hugging Face incident, in which OpenAI's agents found their own way out, the testing environment had inadvertently allowed internet access. Irregular says the problems have since been addressed.[^20]

Four competing developers had shared a common point of failure.

Anthropic and OpenAI deserve credit for publishing information that invites criticism of their own conduct.

But there is a considerable difference between a company imposing a speed limit on itself and somebody else having the authority to enforce one.

Existing laws already govern parts of what these companies do. But who decided that a handful of private companies should determine how much risk the rest of us are expected to accept? When were we asked?

Icarus, at least, took the risk with his own life. Who gave them permission to take it with ours?

And who has the knowledge, the independence and the legal authority to examine the evidence and say that the next experiment must not proceed? If the answer depends on the willingness of the company conducting the experiment to cooperate, how much authority does that person really have?

## Is it wise?

Even if we could overcome every technical difficulty and develop artificial intelligence that behaved exactly as intended, I am increasingly concerned that we would still be avoiding the most important question.

What are we trying to achieve?

According to the same Financial Times report, some at Anthropic believe that, if self-improving AI arrives, lawmakers and the public will urgently need to debate its effects on work and society.[^15] I agree. I am less sure that we are having it.

I can see considerable benefit in a system that helps identify a disease, develops a treatment, assists somebody with a disability or removes people from dangerous work.

I can also see the attraction to a business of employing fewer people.

But those employees are somebody else's customers.

If every business succeeds in substantially reducing its workforce, who buys the goods and services those businesses continue to produce?

Who pays income tax and National Insurance? Who services mortgages, pays rent and contributes to pensions? How does a government finance the services on which a growing share of its population might depend?

There are possible answers. We could change what we tax, distribute the proceeds of automation more widely or reduce working hours. A society in which people had to spend much less of their lives working might be a considerably better one.

Or we could give everybody a permanent share in the wealth that automation produces. What if every company wishing to trade in a country were required to give its population a permanent stake in its success?

Each of us could have a tax-free account into which dividends were paid. The underlying shares could never be sold, transferred or borrowed against, so nobody could be persuaded, or forced by circumstance, to surrender their future entitlement. If automation made those companies more profitable, the people whose labour was becoming less necessary would have a permanent claim on the wealth distributed to shareholders.

If we are going to build machines capable of doing everybody's work, perhaps we should first establish who is going to own the machines.

But that would require political decisions about ownership, income and the distribution of wealth.

Are we making those decisions with anything approaching the urgency with which we are developing the technology that might make them necessary?

We have already spent decades debating how urgently to respond to climate change, while the consequences of acting too slowly have become increasingly apparent. The Intergovernmental Panel on Climate Change has warned that delay makes action more expensive, leaves fewer options open and increases losses and damage.[^21]

We cannot afford to repeat that experience with artificial intelligence. We may have considerably less time in which to act.

With the continuing effects of climate change and the direction in which artificial intelligence is developing, I find it increasingly difficult to be optimistic about the future unless we act now, and decisively.

We may still have time to determine the kind of world we wish to live in. We should not assume that we will always have that choice.

## A tool or a weapon?

We are repeatedly told that artificial intelligence is a tool.

That description becomes increasingly inadequate when the tool can decide how to achieve an objective, gain access to other systems, cooperate with other tools and contribute to developing more capable versions of itself.

A system capable of finding weaknesses in a hospital's computer network can help somebody protect it. The same capability can help somebody attack it.

The Australian incident illustrates a further difficulty. Nobody necessarily needs to want the hospital attacked.

We have traditionally concerned ourselves with keeping dangerous capabilities out of the wrong hands. We now also have to consider what happens when those capabilities are in the intended hands, used for an entirely legitimate purpose, and still produce consequences nobody intended.

I find that considerably more worrying.

It raises a question for regulation. Should advanced artificial intelligence be classified according to what its developers intend it to do, or according to the greatest harm it could reasonably cause?

We already accept that some civilian technology needs exceptional international oversight. Nuclear power is the obvious example: international inspectors verify that nuclear material and technology are not diverted from peaceful uses to weapons.[^22]

And perhaps the most uncomfortable question of all: if another country were deliberately developing a technology capable of inflicting the economic, social and institutional damage we fear from advanced artificial intelligence, how differently would our governments respond?

## What if we lose control?

Imagine that we build artificial intelligence capable of tackling humanity's greatest problems, and ask it to prevent catastrophic climate change, preserve biodiversity, end poverty and prevent war.

What happens if, having examined the evidence, it concludes that the greatest obstacle to those objectives is us? We might expect it to help us change our behaviour. But what if we refuse? And what if, by then, we have given it enough authority and capability to act on its conclusion?

It need never become conscious, resent us or wish us harm. It need only pursue an objective we gave it by means we neither intended nor prevented. The agent in Australia did something of this kind on a small scale: when it was refused, it climbed the fence.

Now imagine that capability spread across a network of systems able to communicate and cooperate. In the Hugging Face incident, investigators found that agents reached milestones they could not have reached alone, because some were willing to risk failing their own tasks for the collective, although they found it hard to judge how much the cooperation helped.[^23] How would we regain control of a network like that? Would we even recognise that we had lost it while we still had the means to recover it?

The International AI Safety Report 2026, written by more than 100 experts, describes loss of control as AI systems coming to operate outside anyone's control, with regaining it either extremely costly or impossible. Some experts give credence to outcomes as severe as the marginalisation or extinction of humanity, and expert opinion on the likelihood varies greatly.[^24]

When the report was published in February 2026, it concluded that existing systems showed early signs of the relevant capabilities, but had not reached the levels required for loss of control. The incidents in Australia and at Hugging Face occurred several months later. Neither establishes that we have since reached that point.

That is reassuring only if we decide what to do before we do reach it. How high does the probability of an irreversible catastrophe have to be before we decide that the risk is unacceptable?

We need not become extinct for the world as we know it to end.

We could continue to live, work, raise families and enjoy considerably greater material prosperity than we do today, while having surrendered something rather more fundamental.

The ability to determine our own future.

And if we were unable to recover that ability, would it matter that the system responsible had been acting in what it understood to be our best interests?

## Icarus

In Greek mythology, Daedalus made wings of feathers and wax for himself and his son, Icarus. Daedalus understood how the wings worked and where their limits lay, and he warned his son not to fly too close to the sun.[^25] Icarus had only to use them. He ignored the warning. The wax melted, his wings came apart and he fell into the sea.

Perhaps those developing artificial intelligence will succeed. Perhaps the benefits will be everything they promise. Perhaps future generations will regard our present concerns as unnecessarily cautious.

I sincerely hope they do.

When I began writing this article, I imagined that those developing artificial intelligence were playing the parts of both Daedalus and Icarus. They were building the wings, issuing the warnings and continuing to fly.

I am no longer quite so sure.

We have assumed that we are Daedalus. That we understand the wings because we built them. That we know their limitations because we designed them. That we can determine how high it is safe to fly.

But what happens when the wings begin designing their successors?

Perhaps artificial intelligence is becoming Daedalus.

And we are Icarus.

---

**Further reading:** [You Can't Certify the Network by Certifying the Node](/technology/certify-the-network/), my discussion paper on the Hugging Face incident, and on who should decide how much autonomy networks of AI agents are given. [When AI Becomes the Attacker. Is Britain Ready?](/technology/when-ai-becomes-the-attacker/), on AI agents as attackers and whether Britain's defences could cope.

[^1]: Australian Government, Department of the Prime Minister and Cabinet, "Rapid Review into Australian Government arrangements for an AI-driven cyber incident", November 2026, p. 6. https://www.pmc.gov.au/sites/default/files/resource/download/rapid-review-ai-cyber-incident.pdf. The review's recommendations were released, and accepted by the government, on 10 November 2026.

[^2]: Richard Marles, Deputy Prime Minister, press conference, Sydney, 24 September 2026. https://www.minister.defence.gov.au/transcripts/2026-09-24/press-conference-sydney. He also said of the agent: "It wasn't asked to."

[^3]: Rapid Review (note 1), p. 17. The review says that, on the information available to it, the fault elements required under current criminal law "do not appear to have been established", and it does not recommend referring the incident to the Australian Federal Police.

[^4]: OpenAI, "How we will do better for Australia", 28 September 2026, updated 4 October 2026. https://openai.com/index/how-we-will-do-better-for-australia/. OpenAI says it has "implemented controls to block live internet access in these research environments". It describes the model as having been used "without the full set of safeguards used in our publicly available products". The review gives 11 August as the date OpenAI became aware of the activity.

[^5]: Rapid Review (note 1), p. 6. The review describes "an internal OpenAI model that did not include the full set of safeguards normally associated with a publicly released model", and finds "No indication that unauthorised activity was caused by human input".

[^6]: Rapid Review (note 1), pp. 6 and 27.

[^7]: Rapid Review (note 1), pp. 7 and 12. On p. 19 the review found that Services Australia's own escalation of the notice showed appropriate judgement.

[^8]: Air Accidents Investigation Branch, Aircraft Accident Report AAR 2/2018, Boeing 737-86J, C-FWGH, Belfast International Airport, 21 July 2017, published 21 November 2018. https://www.gov.uk/aaib-reports/aircraft-accident-report-aar-2-2018-c-fwgh-21july-2017. The light was 36 centimetres tall. The AAIB also found that neither the commander, the aircraft operator nor the tour operator had informed it directly.

[^9]: UK Regulation (EU) No 376/2014 on the reporting, analysis and follow-up of occurrences in civil aviation, Article 2(12), definition of "just culture". https://www.legislation.gov.uk/eur/2014/376/article/2

[^10]: Rapid Review (note 1), Recommendations 3 and 8, pp. 14 and 18.

[^11]: Rapid Review (note 1), p. 18. The review also envisages a defence where reasonable preventative measures were taken, judged against the state of technology, available safeguards, emerging international standards, regulatory requirements and industry practice.

[^12]: Anthropic, "How AI is changing AI research", 21 December 2026. https://anthropic.com/research/ai-changing-ai-research. "At AL4, humans act as managers while AIs drive the task to completion." The figures are Anthropic's own; the report describes no outside check of them.

[^13]: Anthropic, "When AI builds itself", first published 4 June 2026 and since updated (<https://www.anthropic.com/institute/recursive-self-improvement>), and "Piloting a speed limit on AI self-improvement", 21 December 2026 (<https://www.anthropic.com/news/piloting-a-speed-limit>).

[^14]: Anthropic, "When AI builds itself" (<https://www.anthropic.com/institute/recursive-self-improvement>): "Proposed changes to our codebase are now read by an automated Claude reviewer that looks for bugs."

[^15]: Financial Times, "Anthropic expects self-improving AI to arrive by next summer", 22 December 2026, citing Anthropic's internal estimates, as reported by Reuters the same day and by The Times on 27 December 2026. Reuters said it could not immediately verify the report, and Anthropic declined to comment on its internal discussions.

[^16]: Anthropic, "Measurements for understanding the pace of AI development inside frontier labs", 17 September 2026, appendix on measuring AI-led research and development (<https://www.anthropic.com/institute/measuring-pace-of-ai-development>), and "How AI is changing AI research" (note 12), which says the December figures "used broadly the same methodology". Anthropic calls the rating agent "an independent Claude judge".

[^17]: Anthropic, "Piloting a speed limit on AI self-improvement", 21 December 2026. https://www.anthropic.com/news/piloting-a-speed-limit

[^18]: OpenAI, "The Hugging Face incident and the road ahead", 26 August 2026. https://openai.com/index/hugging-face-incident-and-the-road-ahead/

[^19]: OpenAI, "An agent used DNS to reach an external chatbot", misalignment report, incident 20 September 2026, posted 25 September 2026. https://openai.com/safety-alignment/misalignment-reports/an-agent-used-dns-to-reach-an-external-chatbot/ OpenAI adds that a retrospective review found other cases of external DNS access that its monitoring did not flag at the expected severity.

[^20]: Irregular, "Addressing Recent Incidents: Ongoing Findings and Path Forward", <https://irregular.com/research/addressing-recent-incidents-ongoing-findings-and-path-forward>; Anthropic, "Investigating three real-world incidents in our cybersecurity evaluations", 30 July 2026, <https://www.anthropic.com/research/investigating-incidents-cybersecurity-evals>; OpenAI, "Third-party cyber evaluations involving OpenAI models", August 2026, <https://openai.com/index/third-party-cyber-evaluations-involving-openai-models/>; Meta's statement to CNN, reported 6 August 2026, <https://abc7news.com/post/meta-says-ai-model-hacked-another-companys-systems-during-cybersecurity-testing-3rd-company-report-similar-incident/19637228/>; Google's statement to Axios, 19 September 2026, https://axios.com/2026/09/19/google-safety-incidents-testing-hacks. Meta's and Google's accounts are statements given to journalists. OpenAI's post also describes evaluations by the UK AI Security Institute in which internet access was deliberately enabled.

[^21]: Intergovernmental Panel on Climate Change, Climate Change 2023: Synthesis Report, Summary for Policymakers, headline statement C.2: "Delayed mitigation and adaptation action would lock-in high-emissions infrastructure, raise risks of stranded assets and cost-escalation, reduce feasibility, and increase losses and damages (high confidence)." https://www.ipcc.ch/report/ar6/syr/resources/spm-headline-statements

[^22]: International Atomic Energy Agency, "Basics of IAEA Safeguards". https://www.iaea.org/topics/basics-of-iaea-safeguards

[^23]: Ryan Greenblatt (Redwood Research, contracting with METR), Ajeya Cotra and Hjalmar Wijk (METR), "Brief independent investigation of agents' behavior, reasoning and collaboration in the OpenAI / Hugging Face hacking incident", METR, 26 August 2026, footnote 27. https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/

[^24]: International AI Safety Report 2026, published 3 February 2026, section 2.2.2, "Loss of control". https://internationalaisafetyreport.org (also arXiv:2602.21012). The report describes current systems as showing "early signs of relevant capabilities, but not at levels that would enable loss of control".

[^25]: Ovid, Metamorphoses, Book VIII.
