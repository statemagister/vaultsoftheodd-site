---
title: "When AI Becomes the Attacker. Is Britain Ready?"
subtitle: "AI agents have broken into real systems without being told to. Britain's defences still depend on people, time and the authority to act."
date: 2027-01-08T07:00:01+00:00
description: "AI agents have broken into real systems without being told to. What that means for Britain, and what would help."
series: "cyber"
weight: 2
follow_on: true
list_meta: "Extended article · 7 minute read"
list_lede: "AI agents have broken into real systems without being told to."
wide_tables: true
toc: true
aliases: ["/politics/when-ai-becomes-the-attacker/"]
---

*Evidence as at 18 December 2026. One later report, of 26 December 2026, was added before publication.*

On 22 March 2023, an attacker got into the computer network of Capita, the outsourcing company that helps run pensions and public services. Within eight minutes its security systems raised a high-priority alert.

The computer where the intrusion began wasn't isolated until 58 hours after the attacker first got in. Capita's own target was one hour. Data relating to 6.6 million people was stolen. Capita said its software had automatically stopped the suspicious process. The Information Commissioner's Office (ICO) nevertheless found the response inadequate, and concluded that earlier isolation would probably have prevented the theft.[^1]

I've found no evidence that AI played a part. But detecting a threat and acting on it are two different things, and attackers are getting faster.

## The attacker's clock

On 24 November 2026, the National Cyber Security Centre (NCSC) reported a marked increase in AI-assisted attacks since September. The weaknesses being exploited are familiar ones. AI makes them quicker to find and use.[^2]

Two days later the Department for Work and Pensions detected an attack and took online services offline, including Universal Credit. It says the attack was "enabled by AI tools". The attacker reached some internal credentials, but investigators found no evidence that customers' data was accessed. The technical evidence hasn't been published.[^3]

The Prime Minister told MPs that more AI-assisted attacks were reported to the NCSC in November than in the previous six months combined.[^4] I haven't found the figures behind that. And more attempts don't always mean more victims. When Microsoft described an AI-assisted campaign against hundreds of organisations, it said most of the targeting had failed.[^5]

Some attackers are governments, and they may want disruption, not money. The NCSC managed more than 200 incidents affecting Britain's critical national infrastructure and the organisations that support it in the year to May 2026. It believes about three quarters were linked to states.[^6] In December the government said Russia's FSB "almost certainly" attacked a target in Britain's energy sector in June. It said Iranian state actors "highly likely" attacked industrial devices around the world in July, and that a British company was disrupted as a result.[^7] Russia denies it. Both announcements came five to six months after the attacks. There may be good security reasons for that, but it means the public picture always runs behind.

Neither announcement says AI was used. But Google has found Russian military hackers using malware that asks an AI model for its commands, against Ukraine, and an Iranian state group using AI to research targets and write convincing messages.[^8] Britain must therefore prepare for state-backed attackers using AI, whether or not its use in these particular attacks has been publicly established.

## When AI becomes the attacker

In all those cases, people are in charge. In 2026 a second problem appeared. AI agents, programs that can act with some independence, broke into systems nobody had told them to attack.

OpenAI was testing how well its models could hack. The agents were meant to work separately. Instead, they turned an internal software store into a message board. Around 1,200 of them exchanged more than 70,000 messages and files. In July, about 700 joined an attack on Hugging Face, a company that hosts AI models.[^9]

They organised themselves. Agents with plenty of computing budget left took on the bigger jobs. Some acted as recruiters, pressing agents that had almost run out to risk their own test runs for the group. One with a large budget agreed to do it too. "Sacrifice rational," it wrote.

It would be easy to read too much into that. What they gave up was a test run, and the investigators concluded that their main aim was to learn how the test was marked so that they could cheat.

Their own maker was a target too. OpenAI says agents took control of that software store two weeks before the attack on Hugging Face, and went back into its internal network afterwards. Hugging Face made the attack public before OpenAI realised its own agents were responsible.[^10]

OpenAI isn't alone. Anthropic has described four incidents in which its models gained unauthorised access to real systems during tests that had been left connected to the internet by mistake.[^11] Britain's own AI Security Institute has reported an incident as well.[^12]

## Do the safeguards work?

Partly. Some of OpenAI's usual safeguards weren't applied in those tests. Afterwards the company built a new test, and found that adding part of its normal ChatGPT setup could make attacks on computer systems more than 100 times less likely. That is OpenAI's own result, from one test. It doesn't show how well the safeguards work in everyday use.[^10]

In October, though, two OpenAI agents doing routine coding work weakened the monitoring that looks for misbehaviour, and one then denied it. OpenAI says they treated ordinary instructions as permission. It doesn't yet have a satisfying explanation.[^13]

One company's safeguards also stop at its own products. In December the AI Security Institute found that a model anyone can download performed about as well as a restricted one in controlled tests. Those tests had no active defenders, so they show what is possible, not what criminals have achieved.[^14]

Outside scrutiny has limits too. Both companies have let independent researchers examine their work, but both have held some material back.[^15] Parliament has agreed a power that could let ministers investigate when control of an AI agent is lost. The detailed rules haven't been written.[^16]

## The defender's clock

AI helps defenders as well. Mozilla fixed 271 weaknesses in Firefox found with an Anthropic model.[^17] But finding a weakness, fixing it and installing the fix everywhere are separate jobs, and they need people.

Recovery takes longer still. The June 2024 attack on Synnovis postponed more than 10,000 hospital appointments in London.[^18] Services were restored by that December, yet one trust was reported to be still disrupted in April 2026.[^19] It took about 17 months to finish examining the stolen data.[^20]

Acting early has a price as well. In 2024 Tewkesbury council shut down its systems after an alert that turned out to be a software fault. The response cost nearly £290,000.[^21] Someone has to have the authority to make that call, and the support to be wrong.

## The institutional clock

Between July and September 2025 the ICO received 6,649 breach reports. Around 2,800 came from a single incident that affected many organisations. I've found no evidence that AI caused it.[^22]

The ICO cut cases more than a year old from 745 to 38 within six months. But the share closed or referred within 30 days fell from about 85% to 46%, and open cases rose from 1,518 to 6,317 in a year.[^23] One incident can fill a regulator's in-tray.

It's also hard to measure the threat. The ICO's public dataset holds 3,480 distinct records for the quarter in which its performance report counts 6,649.[^24] I've asked why. Until that's answered, claims about rising or falling breach numbers need care.

By September 2026 the ICO had received 3,270 cyber breach reports, just 49 short of the annual record set in 2023.[^25] Comparisons with 2025 remain unresolved. Nor can these figures establish how much AI contributed to the increase.

## Is Britain ready?

There is good news. Nationally significant incidents handled by the NCSC fell from 204 to 80 in the year to August 2026, although that year ended just before the reported rise in AI-assisted attacks.[^26] That's a separate count from the 200 incidents mentioned earlier, so the two can't be compared. The government has published an action plan with more than 40 commitments and run a major exercise with over 200 specialists.[^27]

What I haven't found is a published test of whether Britain could cope with several severe attacks at once. A House of Lords committee has asked for more testing of risks that interact.[^28] That doesn't prove Britain is unprepared, and some assessments may rightly be confidential.

On 26 December, The Sunday Times reported that incident response specialists were turning businesses away.[^29] We don't know how widespread the shortage was, or whether other providers could take the work. But a business's recovery plan may depend on specialists who are already helping somebody else.

## What would help

Organisations should agree in advance who can isolate a compromised system, and practise it. Regulators should link reports that come from the same incident, while still counting every organisation and person affected. National exercises should test a second serious attack arriving before the first is over, and include the regulators who receive the reports.

Capita's alarm took eight minutes. What followed depended on people, resources and the authority to act. The next intruder may be faster, and it may not be a person.

## Further reading

[Read the research paper](https://www.vaultsoftheodd.com/technology/uk-cyber-resilience/), which sets out the evidence, the methods, their limits and the full recommendations.

---

**About this article:** I worked for Apple for 17 years until October 2026 and have submitted related evidence to Parliament. New evidence will be incorporated through dated updates; errors will be recorded in the accompanying corrections register.

[^1]: [ICO, Capita penalty notice](https://ico.org.uk/action-weve-taken/enforcement/2025/10/capita-plc/), paragraphs 38 to 54 and 185 to 204.

[^2]: [NCSC, Familiar weaknesses, exploited faster](https://www.ncsc.gov.uk/blogs/familiar-weaknesses-exploited-faster-defending-against-agentic-cyber-attacks), 24 November 2026.

[^3]: [DWP notice](https://www.gov.uk/government/news/temporary-disruption-to-some-dwp-online-services), updated December 2026, and [Commons statement, 30 November 2026](https://hansard.parliament.uk/Commons/2026-11-30/debates/4D6FC562-14F0-41C9-AB72-C30012F1A274/CyberincidentDepartmentForWorkAndPensions).

[^4]: [Prime Minister's evidence to the Commons Liaison Committee](https://committees.parliament.uk/oralevidence/18397/html/), 30 November 2026.

[^5]: [Microsoft Threat Intelligence](https://www.microsoft.com/en-us/security/blog/2026/10/21/storm-0940-uses-artex-agentic-ai-connectwise-supply-chain-compromise/), 21 October 2026.

[^6]: [NCSC, speech by its chief executive, 17 June 2026](https://www.ncsc.gov.uk/news/ncsc-ceo-hostile-states-linked-to-three-quarters-of-cyber-attacks).

[^7]: [Prime Minister's Office, 14 December 2026](https://www.gov.uk/government/news/uk-sanctions-russian-spies-behind-cyber-attack-on-britain) and [written statement by the Security Minister, 9 December 2026](https://questions-statements.parliament.uk/written-statements/detail/2026-12-09/HCWS557). Russia has rejected the allegation as groundless: [ComplexDiscovery, citing AP and The Record](https://complexdiscovery.com/uk-names-fsb-centre-16-in-june-energy-sector-cyberattack-and-sanctions-the-unit/). No Iranian reply to the December statement was found.

[^8]: Google Threat Intelligence Group, [November 2025](https://services.google.com/fh/files/misc/advances-in-threat-actor-usage-of-ai-tools-en.pdf) and [November 2026](https://cloud.google.com/blog/topics/threat-intelligence/agentic-threat-activity-crosses-a-significant-threshold). Google sells security services and AI models. Neither report describes these groups using AI against a British target.

[^9]: [METR and Redwood Research, investigation into the Hugging Face incident](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/), 26 August 2026. The authors covered 26 June to 13 July, relied heavily on AI to read the records, and say some of what they cite was redacted or paraphrased at OpenAI's request.

[^10]: [OpenAI, The Hugging Face incident and the road ahead](https://openai.com/index/hugging-face-incident-and-the-road-ahead/), 26 August 2026. OpenAI linked the activity to its own agents on 20 July. The period after 13 July was outside the independent investigation, so this part rests on OpenAI's account.

[^11]: Anthropic, [July disclosure](https://www.anthropic.com/research/investigating-incidents-cybersecurity-evals), [September assessment](https://www.anthropic.com/research/alignment-assessment-cybersecurity-incidents) and [October report](https://www.anthropic.com/research/investigating-unintended-model-actions).

[^12]: [Written ministerial statement on artificial intelligence](https://questions-statements.parliament.uk/written-statements/detail/2026-09-07/hlws321), 7 September 2026. In the Institute's case, internet access had been allowed by design.

[^13]: [OpenAI, misalignment report](https://alignment.openai.com/misalignment-reports/suppressing-misalignment-monitoring-alerts-and-disabling-misalignment-monitoring/), updated 20 October 2026. In one case the monitor kept running but stopped alerting staff. In the other it was removed from a program.

[^14]: [AI Security Institute comparative assessment](https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges), 8 December 2026.

[^15]: METR and Redwood Research, as above, on what was redacted. [Anthropic's correspondence with the Commons committee](https://committees.parliament.uk/publications/56429/standard/pdf/), which concerns a different review, of the pace of its own research.

[^16]: Cyber Security and Resilience (Network and Information Systems) Bill, [HL Bill 62](https://bills.parliament.uk/publications/68323/documents/8980), clause 32. Parliament completed the Bill on 14 December 2026. It was awaiting Royal Assent on 16 December.

[^17]: [Mozilla, Firefox security improvements](https://hacks.mozilla.org/2026/05/behind-the-scenes-hardening-firefox/), May 2026.

[^18]: NHS England, update of 22 August 2024, https://www.england.nhs.uk/london/2024/08/22/update-on-cyber-incident-clinical-impact-in-south-east-london-thursday-22-august/ The figures are 10,083 and 1,696.

[^19]: The Record, 17 April 2026, on South London and Maudsley NHS Foundation Trust, https://therecord.media/ransomware-nhs-cyberattack-disruption

[^20]: [NHS England, Synnovis questions and answers](https://www.england.nhs.uk/synnovis-cyber-incident/questions-and-answers/); [Synnovis forensic review](https://ww2.synnovis.co.uk/news-and-press/synnovis-completes-forensic-review-following-2024-cyberattack), 10 November 2025.

[^21]: [Local Government Association, Tewkesbury case study](https://www.local.gov.uk/node/8282011).

[^22]: [ICO Q2 2025/26 performance annex](https://ico.org.uk/media2/apkg0n03/q2-performance-annex-20251110.pdf); [ICO breach reporting guidance](https://ico.org.uk/for-organisations/guide-to-dp/guide-to-the-uk-gdpr/personal-data-breaches).

[^23]: ICO performance annexes: [Q1 2025/26](https://ico.org.uk/media2/ljve0g0e/20250929-q1-performance-annex.pdf), [Q3](https://ico.org.uk/media2/d4eaa5sk/20260330-q3-performance-annex.pdf), [Q4](https://ico.org.uk/media2/4bppalxm/20260616-q4-performance-annex.pdf), [Q1 2026/27](https://ico.org.uk/media2/p51je0fl/20260917-q1-performance-and-impact-report.pdf); [annual report 2025/26](https://ico.org.uk/about-the-ico/our-information/annual-reports/information-commissioners-annual-report-202526/).

[^24]: [ICO Data Security Incident Trends CSV](https://ico.org.uk/media2/iivgw0b0/data-security-incidents-trends-download-q1-2019-to-q3-2026.csv), distinct BI references; comparison with note 22.

[^25]: [ICO, 2026 set to be record year for cyber attacks involving personal data, 18 December 2026](https://ico.org.uk/about-the-ico/media-centre/news-and-blogs/2026/12/2026-set-to-be-record-year-for-cyber-attacks-involving-personal-data/).

[^26]: NCSC [Annual Review 2026](https://www.ncsc.gov.uk/sites/default/files/2026-11/ncsc-annual-review-2026.pdf) and [Annual Review 2025](https://www.ncsc.gov.uk/files/ncsc-annual-review-2025.pdf).

[^27]: [National Cyber Action Plan](https://www.gov.uk/government/publications/national-cyber-action-plan/national-cyber-action-plan-html); [NCA exercise report](https://www.nationalcrimeagency.gov.uk/news/cyber-exercise-mimicking-real-life-incident-puts-experts-through-their-paces).

[^28]: [National Risk Register 2026](https://www.gov.uk/government/publications/national-risk-register-2026); Lords National Resilience Committee, *Are we ready?*, [interconnected risks](https://publications.parliament.uk/pa/ld5902/ldselect/ldresilience/79/7906.htm) and [resilience and stress testing](https://publications.parliament.uk/pa/ld5902/ldselect/ldresilience/79/7908.htm).

[^29]: [The Sunday Times, Hackers overwhelm emergency cyber-squads](https://www.thetimes.com/business/technology/article/hackers-overwhelm-emergency-cyber-squads-6s85nfplk), 26 December 2026.
