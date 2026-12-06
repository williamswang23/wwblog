+++
title = "Did AI Really Break Internet Cryptography? From RSA Rumors to Market Panic: Five Key Amplifiers and Their Links to Anthropic"
date = "2026-12-06"
data_as_of = ["2026-12-06"]
data_as_of_note = "Public-record investigation as of December 6, 2026."
draft = false
description = "A public-record investigation of AI cryptography rumors, their amplification and the market reaction."
series = ""
categories = ["科技产业"]
tags = ["AI", "Cryptography", "Cybersecurity", "Information dynamics"]
featured = false
private = false
content_preservation = "verbatim"
source_sha256 = "7adca7cf2c417361a8a25617d2f23e66064d544582b9fb771601eb44616776ac"
+++

# Did AI Really Break Internet Cryptography? From RSA Rumors to Market Panic: Five Key Amplifiers and Their Links to Anthropic

*As of December 6, 2026 | Public-record investigation and commentary | v1.0*

Over the past two weeks, claims that artificial intelligence has broken modern cryptography have escalated rapidly. From rumors of a break of RSA-2048 to possible threats to Bitcoin's digital signatures and claims that P = NP or P = BQP had been proved, a series of insufficiently verified technical narratives entered financial markets. Bitcoin suffered a sharp selloff, cybersecurity stocks rallied, and quantum-computing stocks experienced price shocks in opposite directions.

On December 5, OpenAI and Anthropic issued a joint statement confirming that they had separately found mathematical weaknesses in some cryptography protecting the internet. They withheld the specific algorithms, attack costs and discovery dates, while stating that their findings did not constitute an immediate public threat. [S01](https://openai.com/index/joint-statement-recent-advances-cryptography/) [S02](https://www.anthropic.com/news/joint-statement-cryptography)

Two questions deserve separate investigation. What technical advances have actually been made? And how did incomplete research information move through academic experts, AI company employees, independent commentators, mainstream media and corporate executives before becoming a global market repricing event?

I focus on five communication nodes: Anthropic engineer Steve Weis; AI commentator Andrew Curran; Superintelligence co-founder and editor-in-chief Kim Isenberg (@kimmonismus); The Guardian and its principal reporter on the story, Aisha Down; and Cloudflare CEO Matthew Prince.

The public record reveals different types of employment, commercial and indirect philanthropic funding connections. In particular, the funding relationships between early Anthropic investors and an organization supporting AI journalism warrant scrutiny. These relationships do not establish centralized planning, paid manipulation of news coverage or manipulation of financial markets. This article distinguishes documented communication behavior and funding arrangements from possible incentives and evidence that remains unavailable.

## 1. The chronology: two waves of alarm and three categories of technical information

Dates generally follow US Eastern Time (ET, or EST in December). UTC is identified explicitly when used in social-media archives. Event dates, publication dates and subsequent clarification dates are distinguished. The earliest rumor means the earliest public record located by the tracing exercise; it does not identify the ultimate source.

| Date and time | Person or institution | Event and significance |
| --- | --- | --- |
| Nov 15 | X account @stillibr | According to Galaxy Digital research head Alex Thorn's retrospective tracing, a post alleged that a frontier AI lab had cracked ECDSA and linked this to falling cryptocurrency prices. No technical evidence accompanied the claim. |
| Nov 16 | Anthropic | Shared mathematical results on lattice cryptography with a group of experts, a date subsequently confirmed by CIRG. |
| Nov 16–17 | MIT CSAIL Lattice Frontier workshop | An invitation-only workshop took place. Its public schedule initially included a session discussing Anthropic's results. |
| Nov 19 | Anthropic | Listed on Nasdaq as ANT at an IPO price of $83; opened at $111.50 and closed at $97.17. |
| Nov 20 | Anthony Leverrier | Asked on X whether Anthropic had found an attack on Ring-LWE. The question was not confirmation. |
| Around Nov 21 | Anonymous sources and AI commentators | Rumors about advances in integer factorization appeared; earlier tracking also identified accounts including @Xenoimpulse, although the original record is incomplete. |
| Nov 23–25 | OpenAI, Anthropic and academics | The laboratories claimed mathematical advances including proofs of VP ≠ VNP, prompting discussion of P versus NP and related problems. VP ≠ VNP does not settle P versus NP. |
| Nov 24–25 | Scott Aaronson | Discussed reports of major cryptographic discoveries on his blog, while acknowledging that more specific high-risk claims were unverified. |
| Nov 25 | Andrew Curran and @kimmonismus | Elaborated the rumors into polynomial-time integer factorization, potential consequences for RSA and possible reasons for delaying new models. |
| Nov 28 | The Guardian | Aisha Down published an exclusive connecting mathematical rumors to global communications, banking and government security. |
| Nov 28, 00:26 UTC | Franz Bruckhoff and other X accounts | CellCog recorded a rumor that a frontier lab had cracked RSA-2048; this UTC timestamp corresponds to the evening of Nov 27 ET. |
| Nov 29, 03:29 ET | Steve Weis | Posted the name and website of CIRG without explaining the research at issue, prompting widespread speculation. |
| Nov 29, 10:33 ET | MIT workshop schedule | A GitHub commit changed the Anthropic-specific panel title to a generic discussion. The reason has not been established. |
| Nov 29, 11:25 ET | Steve Weis | Clarified that CIRG was independent of Anthropic, that his post was not an announcement and that he had not intended to be deliberately vague. |
| Nov 29, 12:40 ET | Elon Musk | Replied to the RSA rumor that he had heard it from several people. This was hearsay, not independent verification. |
| Nov 29, 14:49 ET | Andrew Curran | Combined the MIT schedule, CIRG membership and expert commentary to infer that Anthropic had achieved a major theoretical cryptanalytic result. |
| Nov 29 | CoinDesk, The Block, CyberScoop and others | Brought the CIRG story and rumors to cryptocurrency and security audiences; some explicitly emphasized the absence of evidence of a practical break. |
| Nov 30, 05:57 ET | Nadim Kobeissi | Said he had obtained Anthropic's paper and subsequently indicated that it was not an RSA result. |
| Nov 30, 13:30 ET | The Guardian | Published a report framing Anthropic's work as a break of advanced data-protection encryption, followed by an explainer at 14:13. |
| Nov 30 | Anthropic and CIRG | Four lattice-cryptography papers and the expert assessment became public. Anthropic's X announcement appeared at 18:01 ET. The published result was not a practical attack at deployed parameter sizes. |
| Around Nov 30 | Dario Amodei | Published *We Must Pace the Frontier, Part 2*, proposing frontier-AI regulation and safety evaluation and disclosing a delay in next-generation pretraining. |
| Dec 1 | Cloudflare | Published a technical explanation affirming that the published lattice work did not undermine the practical security of deployed systems. |
| Dec 2 | NSA, CISA and ONCD | Confirmed discoveries affecting some cryptography in use, judged that they posed no immediate and widespread threat, and called for faster migration to post-quantum cryptography. |
| Dec 2–3 | Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle | The eight companies publicly endorsed the government's migration call. |
| Dec 2, 22:25–22:42 ET | Matthew Prince | Issued strong warnings as a briefed CEO, referred to RSA and elliptic-curve cryptography, and intensified speculation with a subsequently deleted reply. |
| Dec 3 | Cloudflare and financial markets | Cloudflare advanced its full PQC migration target from 2029 to 2027. BTC fell while cybersecurity and quantum-computing shares rallied. |
| Dec 4 | Martin Shkreli | Claimed OpenAI possessed a proof of P = BQP. OpenAI researchers publicly denied it, and quantum stocks experienced a shock in the opposite direction. |
| Dec 5 | OpenAI and Anthropic | Jointly confirmed their respective unpublished findings, unrelated to the Nov 30 papers, and moved their own migration targets to the first half of 2027. |
| Dec 5–6 | Scott Aaronson, Axios, WIRED and others | Experts clarified the P = BQP rumor; media began examining the ambiguous disclosures and amplification of alarm. |

Chronology sources: [S01](https://openai.com/index/joint-statement-recent-advances-cryptography/)–[S13](https://scottaaronson.blog/), [S25](https://www.theguardian.com/technology/2026/dec/03/microsoft-google-apple-anthropic-open-ai-joint-statement-urge-to-switch-to-advanced-encryption), [S27](https://www.theguardian.com/news/audio/2026/dec/03/no-longer-a-drill-has-ai-cracked-encryption-the-latest)–[S30](https://www.axios.com/2026/12/05/openai-anthropic-odni-ai-encryption-fears). Some original X posts could not be accessed directly. Earlier accounts and repost sequences rely on reporting, third-party archives and public quotations; this is not comprehensive social-network forensics. The time-zone distinctions in the table matter.

One important finding is that **market rumors were already circulating before Anthropic formally published its papers, and some early rumors preceded the November 16 disclosure to experts.** Anthropic was central to the first public episode, but the evidence does not show that every rumor originated with the company or that OpenAI only began its cryptographic research after the first episode. The joint statement says both laboratories made discoveries separately in preceding months, without specifying exact dates.

## 2. What can actually be confirmed?

Three categories of information must remain distinct.

### 2.1 The published lattice-cryptography research

The four November 30 papers concern lattice cryptography, including certain structured-lattice problems. The Cryptography Incident Review Group (CIRG) consists of 21 cryptographers participating in their personal capacities, including researchers from MIT, Stanford and Johns Hopkins.

Its assessment identifies a quantum algorithm with improved asymptotic complexity under particular parameter scaling. At deployed ML-KEM and ML-DSA parameters, however, it requires substantially more computation than the best previously known attacks. Even 2^1000 quantum operations would fall far short for the smallest parameter sets, ML-KEM-512 and ML-DSA-44. CIRG recommends continuing PQC migration, choosing higher security levels where appropriate, developing hybrid approaches based on different mathematical assumptions and improving cryptographic agility. [S03](https://cirg.org/statements/1/) [S04](https://cirg.org/) [S10](https://blog.cloudflare.com/pq-is-still-safe/)

This is significant theoretical research. The public papers do not demonstrate a practical method for breaking real RSA-2048, Bitcoin's digital signatures or the deployed NIST standards. Cloudflare explicitly agreed with the practical security assessment on December 1. [S10](https://blog.cloudflare.com/pq-is-still-safe/)

### 2.2 The unpublished mathematical weaknesses

The December 2 government statement confirmed discoveries affecting the security of some existing cryptography. The December 5 company statement confirmed that the work was done using the laboratories' respective unreleased models, reported to the government and unrelated to the lattice papers. It also states that NIST's post-quantum standards are unaffected by these unpublished findings. [S01](https://openai.com/index/joint-statement-recent-advances-cryptography/) [S02](https://www.anthropic.com/news/joint-statement-cryptography) [S05](https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf)

The affected algorithms, whether quantum hardware is required, the reduction in computational complexity, memory and runtime requirements, reproducibility and the feasibility of attacks against particular high-value targets remain unknown.

An official assessment of no immediate threat does not establish that every deployed system retains its previous security margin. The absence of a public attack demonstration also cannot rule out undisclosed capabilities.

### 2.3 The computational-complexity rumors

P is the class of decision problems solvable in polynomial time on a classical computer. NP contains decision problems for which a candidate solution can be verified in polynomial time. BQP is the class of decision problems solvable in polynomial time by quantum computers with bounded error. P is contained in both NP and BQP; the corresponding equality questions remain open.

If P = BQP and the associated classical algorithms were practical, problems such as integer factorization and discrete logarithms that quantum algorithms can solve efficiently could also become efficiently tractable on classical hardware. Even a proof of that equality would not eliminate every quantum advantage, including in sampling and quantum simulation. Breaking RSA would not establish P = NP. Bitcoin relies on ECDSA and Schnorr signatures, so additional evidence is necessary to connect advances in RSA cryptanalysis to a practical threat to Bitcoin.

| Claim | Evidence as of December 6 |
| --- | --- |
| Anthropic's published lattice research exists | Confirmed; independent experts issued an initial assessment |
| OpenAI and Anthropic separately found weaknesses in the mathematics underlying some traditional cryptography | Confirmed by mutually consistent government and company disclosures; technical details withheld |
| AI has practically broken RSA-2048 | No public evidence establishes this |
| Elliptic-curve cryptography has been broken and Bitcoin private keys can be efficiently recovered | No public evidence establishes this |
| P = NP has been proved | No public evidence establishes this |
| OpenAI has proved P = BQP | Denied by OpenAI researchers; Aaronson reiterated the clarification on Dec 5 |
| The published lattice papers invalidate deployed ML-KEM and ML-DSA | Not supported by CIRG's assessment |
| The unpublished discoveries affect the NIST PQC standards | Explicitly denied in the joint company statement |
| The findings have caused a large-scale real-world security incident | No verifiable public evidence located |
| The practical security strength of all existing cryptography is completely unchanged | Cannot be established |
| Government and industry have accelerated existing migration plans | Confirmed |

A hypothetical new algorithm that reduced attack cost from 2^128 to 2^100 would improve efficiency by roughly 268 million times, yet the remaining cost could still be vastly beyond practical capabilities. These are illustrative numbers, not estimates of the unpublished findings. **The evidence establishes neither a practical attack nor a very low probability of future practical consequences.**

US migration policy predates this episode. The December 2 statement refers to Executive Order 14412, issued in June 2026. Because the potential losses from widespread cryptographic failure are enormous, accelerating migration can be rational preventive risk management even at a low probability of failure. The policy response alone cannot establish that deployed cryptography has already been broken. [S05](https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf)

## 3. Five key communication nodes and their interests

### 3.1 Steve Weis: the signaling effect of an Anthropic insider

According to his [professional website](https://saweis.net/), Steve Weis works on Anthropic's Secure Frameworks team. He holds a computer-science PhD from MIT, where he studied under Ron Rivest, one of the inventors of RSA, and has held security-related positions at Google, Facebook and Databricks. His website also reports that he used Claude to assist in factoring RSA-896 in September 2026. That result is far removed from breaking RSA-2048, but it strengthens his credentials in the eyes of an audience following RSA rumors.

At 03:29 ET on November 29, Weis posted only CIRG's name and website. The site listed 21 prominent cryptographers and a statement that was still forthcoming. Against the backdrop of circulating RSA rumors, readers could interpret this signal from an AI-lab employee as suggesting an impending major security disclosure.

About seven hours and 56 minutes later, he explained that CIRG was independent of Anthropic, that his post was not a corporate announcement and that he had not intended to be deliberately vague. He acknowledged that more context would have helped. [S06](https://cellcog.ai/blog/anthropic-cryptography-rumor/) [S07](https://www.theblock.co/news/ecosystems/2026-11-29-leading-cryptography-researchers-launch-group-for-disclosing-cryptographic-breaks-447622)

This did not immediately settle the central question of whether RSA-2048 had been broken. The clarification also received far less exposure in the recorded snapshot.

**X view-count snapshot recorded by CellCog on November 29:**

| Post | Time (UTC) | Views |
| --- | --- | ---: |
| RSA-2048 rumor | Nov 28, 00:26 | 2,359,003 |
| Weis links to CIRG | Nov 29, 08:29 | 4,897,752 |
| Weis clarifies CIRG's independence | Nov 29, 16:25 | 207,281 |
| Musk says he has heard the rumor | Nov 29, 17:40 | 2,427,504 |
| Curran's analysis of Anthropic's findings | Nov 29, 19:49 | 1,718,312 |
| News account repeats Musk's response | Nov 29, 22:44 | 390,918 |

Source: [CellCog's historical record](https://cellcog.ai/blog/anthropic-cryptography-rumor/). The original Weis post received about 23.63 times the views of his clarification; the latter reached 4.23% of the former's recorded views. Another tracker later displayed approximately seven million views for the original post. [S08](https://www.advanceintelligence.ai/2026-11-29) These are dynamic third-party view counts and may include repeat exposure. Publication times and observation windows differ, so the ratio is not an estimate of the causal effect of clarification or of the share of unique readers reached.

**Relationship with Anthropic:** Direct employment and professional cryptographic expertise are documented. Employees ordinarily have salary, career and potentially equity-related incentives. Weis's individual ANT holdings or options, participation in the specific unpublished research, management approval of the post and any additional compensation remain unverified.

The legitimate criticism concerns the manner of communication and its foreseeable signaling effects. Weis's express denial of deliberate ambiguity also belongs in the record. There is no evidence establishing that Anthropic directed him to generate panic. [S14](https://saweis.net/) [S07](https://www.theblock.co/news/ecosystems/2026-11-29-leading-cryptography-researchers-launch-group-for-disclosing-cryptographic-breaks-447622) [S29](https://www.wired.com/story/ai-vagueposting-is-fueling-encryption-panic)

### 3.2 Andrew Curran: assembling scattered clues into a mutually reinforcing narrative

Andrew Curran is an AI and mathematics commentator who posts as [@AndrewCurran_](https://x.com/AndrewCurran_).

On November 24–25, he discussed developments including VP ≠ VNP and said that rumors about integer factorization involving both OpenAI and Anthropic had circulated for roughly ten days. He then reasoned that similar results at the two laboratories might threaten RSA. His account was a report of unverified information; similarity between the laboratories' other research results was not independent evidence of a cryptographic breakthrough. [S11](https://www.coindesk.com/tech/2026/11/29/top-cryptographers-form-review-group-as-rumors-swirl-over-ai-breakthroughs-in-encryption) [S15](https://www.xitter.cf/kimmonismus/status/2125602411540566221) [S16](https://factash.com/blog/fact-check-openai-anthropic-broke-rsa-encryption/)

On November 28–29, Curran tracked the story's movement into mainstream media and connected Weis's post, the MIT workshop, CIRG's membership and public remarks by MIT professor Vinod Vaikuntanathan. His November 29 analysis relied on the following material facts and inferences:

- MIT held the invitation-only Lattice Frontier workshop.
- The November 17 schedule originally contained a panel entitled Understanding the Anthropic results.
- At 15:33 UTC on November 29, GitHub commit fc671dd changed the title to Discussion. The [original diff](https://github.com/zkpstandard/latticefrontier/commit/fc671dd0) establishes the edit, but not its motivation.
- CellCog compared the workshop and CIRG lists and found that 14 named academic organizers, hosts or speakers belonged to CIRG; the remaining named participants included people from Google DeepMind and NIST.
- Curran inferred that Claude had advanced theoretical lattice cryptanalysis and that disclosure was imminent. That part of his inference was subsequently borne out. [S06](https://cellcog.ai/blog/anthropic-cryptography-rumor/) [S12](https://onthewire.ai/article/new-cryptography-incident-review-group-the-confirmed-facts-and-an-unconfirmed-cl)

Curran also acknowledged that the result was not then known to be a practical attack. This is significant counterevidence. Earlier tracking identified emphatic language in his long post predicting that cryptography would ultimately be broken more broadly. Because the full original post could not be directly reread in this review, I do not present its exact wording as independently verified evidence. The [original post URL](https://x.com/AndrewCurran_/status/2127127873802911864) and archives remain available as verification leads.

His communication function was to create a credible narrative from verifiable surrounding details and then infer the substance of an unpublished result. The accuracy of one inference does not establish every further claim about RSA, OpenAI or other cryptosystems. Multiple commentators citing each other can also make one anonymous source appear to be several independent sources.

**Relationship with Anthropic:** I found no verifiable employment, advisory contract, sponsorship payment, equity holding or commissioned-promotion arrangement. Access to unreleased models and the identity of his nonpublic sources remain unknown. Attention and reputation provide general incentives for AI commentators, but these are insufficient to establish that Anthropic paid him or that he deliberately published false claims. The central questions are source independence, commercial disclosures, holdings and whether purportedly separate reports came from the same underlying source.

### 3.3 Kim Isenberg (@kimmonismus): making technical risks accessible within a commercial attention business

Kim Isenberg, also known as Chubby, is the co-founder and editor-in-chief of Superintelligence. The outlet operates a newsletter, podcast, YouTube channel and social-media accounts and sells promotional services. [S18](https://www.kimisenberg.me/) [S19](https://getsuperintel.com/advertise)

An archived November 25 post quotes Curran's report of integer-factorization rumors and suggests that they might explain why OpenAI and Anthropic were withholding their latest models. Isenberg then outlines possible consequences for software signatures, historical encrypted data and internet systems if an algorithm actually worked at real key sizes. The post was conditional; it would be inaccurate to characterize it as a categorical claim that RSA had already been broken. [S15](https://www.xitter.cf/kimmonismus/status/2125602411540566221) [S16](https://factash.com/blog/fact-check-openai-anthropic-broke-rsa-encryption/)

Earlier public tracking identified several further leads: amplification of Musk's RSA rumor and Curran's workshop analysis on November 29; reporting on Kobeissi's possession of the paper and connecting cryptography to Anthropic's delayed training on November 30; and amplification of Prince's warnings on December 3. Not all original posts were directly accessible in this review. The detailed later sequence should therefore be treated as supplementary tracing, while the November 25 post and some November 29 citation relationships are better supported. [S12](https://onthewire.ai/article/new-cryptography-incident-review-group-the-confirmed-facts-and-an-unconfirmed-cl) [S15](https://www.xitter.cf/kimmonismus/status/2125602411540566221) [S16](https://factash.com/blog/fact-check-openai-anthropic-broke-rsa-encryption/)

There are two communication problems here. Combining lattice cryptography, RSA and model-release policy in a single risk narrative can make readers believe that they rest on shared technical evidence. Readers may also remember the catastrophic hypothetical consequences more readily than the conditional language. The counterevidence is important: Isenberg used conditional wording in some posts and circulated expert clarifications.

**Commercial background:** Superintelligence's [official advertising page](https://getsuperintel.com/advertise) currently reports the following self-reported, unaudited audience metrics:

| Metric | Published figure |
| --- | ---: |
| Cross-platform reach | 300,000+ |
| Newsletter subscribers | 160,000+ |
| X followers | 155,000+ |
| Founders' LinkedIn followers | 19,000+ |
| October 2026 email open rate | 41% |
| Unique opens per edition | Approximately 70,000 |

Isenberg's personal site separately claims more than 225,000 newsletter subscribers; those differently dated or defined figures should not be combined. The advertising page lists past sponsors including Stripe, Y Combinator, Miro, Pika Labs, Gamma, Lindy, Tavus and CodeRabbit. It offers primary and supporting newsletter placements, custom features, founder interviews, X threads, quote posts, individual posts and reposts, and says paid content is disclosed. A third-party marketing database also records sponsorships from Nexis, Zeta Global and NVIDIA. [S18](https://www.kimisenberg.me/) [S19](https://getsuperintel.com/advertise) [S20](https://b2binfluencer.marketing/creators/superintelligence/)

Earlier research cited a 39% open rate and a referral commission of up to 33%. The currently accessible official advertising page instead reports a 41% open rate and uses 39% for the share of founders' LinkedIn followers at director level or above. The 33% figure could not be reverified. This article therefore uses the currently verifiable metrics rather than treating the earlier figures as established.

**Relationship with Anthropic:** A commercial media operation and attention-related incentives are documented. No evidence establishes Anthropic payment, sponsorship of the posts at issue, equity or a commissioned promotion. Public sponsor lists are incomplete and a third-party database cannot rule out other arrangements. Isenberg's business model provides an ordinary explanation for pursuing attention, without establishing that he was acting on Anthropic's behalf.

### 3.4 The Guardian and Aisha Down: mainstream amplification and a traceable funding network

The Guardian played an important role in taking specialist cryptographic rumors to the public. Aisha Down participated in several central articles, alongside reporters including Dan Milmo and Ian Sample. Following the December 2 government disclosure, the outlet continued the story across several formats.

| Date | Article or program | Framing and communication function |
| --- | --- | --- |
| Nov 28 | [Exclusive report](https://www.theguardian.com/technology/2026/nov/28/ai-artificial-intelligence-encryption-global-chaos) | Framed possible mathematical findings as major revelations with potentially global consequences. |
| Nov 28 | [Cryptography explainer](https://www.theguardian.com/technology/2026/nov/28/could-ai-break-encryption-what-mathematical-breakthroughs-mean-for-cybersecurity) | Extended the technical discussion to risks for banks, governments and private information. |
| Nov 30, 13:30 ET | [Anthropic research report](https://www.theguardian.com/technology/2026/nov/30/anthropic-to-announce-it-has-cracked-encryption-designed-to-protect-against-quantum-computers) | Used the word cracked in its headline, which could imply a practical break to non-specialists. By Down and Milmo. |
| Nov 30, 14:13 ET | [Research explainer](https://www.theguardian.com/technology/2026/nov/30/anthropic-encryption-algorithm-data-security-post-quantum-cryptography-claude-explainer) | Down and Sample discussed ML-KEM, ML-DSA and security, considering whether existing PQC approaches might need to change. |
| Dec 3, 01:24 ET | [Joint warning report](https://www.theguardian.com/technology/2026/dec/03/microsoft-google-apple-anthropic-open-ai-joint-statement-urge-to-switch-to-advanced-encryption) | Adopted the no-longer-a-drill framing while also reporting the government's qualification about immediate threats. |
| Dec 3 | [Bitcoin selloff report](https://www.theguardian.com/technology/2026/dec/03/bitcoin-market-value-drops-lowest-level-two-years-encryption-warnings) | Connected the cryptographic warnings to the cryptocurrency-market shock. |
| Dec 3, 12:48 ET | [Podcast and accompanying video](https://www.theguardian.com/news/audio/2026/dec/03/no-longer-a-drill-has-ai-cracked-encryption-the-latest) | Michael Safi and Aisha Down explained the event for a broader audience. |
| Around Dec 4 | Discussion of AI regulation and technology risks | Overlapped with the frontier-AI policy agenda; this does not establish common funding-directed editorial planning. |

The November 28 exclusive relied heavily on Scott Aaronson's professional assessment. Aaronson distinguished his knowledge of a major theoretical result from the more extreme rumors for which he lacked direct evidence. He previously worked at OpenAI during 2022–2024; there is no evidence that Anthropic commissioned his commentary. The Guardian's article retained conditional language and more cautious assessments from other experts, but its global-crisis framing could amplify alarm. The November 30 explainer went further in considering replacement of existing standards than CIRG's assessment of practical parameter sizes warranted. [S11](https://www.coindesk.com/tech/2026/11/29/top-cryptographers-form-review-group-as-rumors-swirl-over-ai-breakthroughs-in-encryption) [S21](https://www.theguardian.com/technology/2026/nov/28/ai-artificial-intelligence-encryption-global-chaos)–[S24](https://www.theguardian.com/technology/2026/nov/30/anthropic-encryption-algorithm-data-security-post-quantum-cryptography-claude-explainer)

Another significant detail is timing: the November 30 Guardian article appeared at 13:30 ET, four hours and 31 minutes before Anthropic's 18:01 ET announcement on X. This warrants examining when and how the reporter obtained information. It does not show that the article preceded every public technical artifact or that an alarmist article was arranged in advance. Embargoed materials, expert briefings and routine reporting are all possible explanations. [S06](https://cellcog.ai/blog/anthropic-cryptography-rumor/) [S23](https://www.theguardian.com/technology/2026/nov/30/anthropic-to-announce-it-has-cracked-encryption-designed-to-protect-against-quantum-computers)

#### (1) Aisha Down previously received support from Tarbell

The [official Tarbell Center for AI Journalism biography](https://www.tarbellcenter.org/team/aisha-down) and [past fellows list](https://www.tarbellcenter.org/fellows) identify Aisha Down as a 2025–2026 fellow placed at The Guardian. Tarbell supports AI reporting through funding, training and newsroom placements. Down also has an established independent reporting background, including investigative journalism at OCCRP.

An important limitation is that Tarbell now lists Down as a past fellow. The exact fellowship end date, late-November employment and compensation arrangements, and any separate grants connected to these articles were not obtained. The $75,000–$120,000 program salary range identified in earlier research has not been confirmed by her personal contract and cannot be treated as her actual compensation.

#### (2) Dustin Moskovitz, Good Ventures and Coefficient Giving

Anthropic's [May 28, 2021 Series A announcement](https://www.anthropic.com/news/anthropic-raises-124-million-to-build-more-reliable-general-ai-systems) confirms that Dustin Moskovitz participated in its $124 million financing. Asana's [April 20, 2026 SEC proxy statement](https://www.sec.gov/Archives/edgar/data/1477720/000162828026025998/asan-20260420.htm) describes Moskovitz as having a minority ownership interest in Anthropic, without specifying its size. Moskovitz and Cari Tuna founded Good Ventures and have been principal backers of Open Philanthropy, now called Coefficient Giving. [S37](https://goodventures.org/our-story/) [S38](https://www.insidephilanthropy.com/home/how-might-anthropics-other-ipo-winners-give)

Tarbell's website identifies Coefficient Giving as a supporter in its lifetime-giving category above $1 million. [S33](https://www.tarbellcenter.org/about) The independent philanthropic tracking database Trace records the following funding entries:

| Date | Coefficient Giving funding recorded for Tarbell (USD) |
| --- | ---: |
| September 2023 | 999,000 |
| November 2024 | 816,000 |
| March 2025 | 2,888,000 |
| July 2025 | 1,587,930 |
| February 2026 | 16,810,000 |
| Total | **23,100,930** |

[Trace](https://trace.manifund.org/orgs/tarbell-center-for-ai-journalism) records approximately $26,025,457 in funding for Tarbell, of which Coefficient Giving represents approximately 88.76% (displayed as 89% on the site). These are database records, not a comprehensive audited statement of income. Individual original grant documents, payment dates and actual disbursements require further verification. The amounts cannot be treated as cash already received by Tarbell, much less as payments to Down or The Guardian.

There is significant counterevidence concerning financial incentives. [Inside Philanthropy reported on December 2](https://www.insidephilanthropy.com/home/how-might-anthropics-other-ipo-winners-give) that Moskovitz and Tuna transferred their Anthropic stake to an unnamed nonprofit in early 2025 to avoid personally profiting from the eventual sale of the shares. This report must be read alongside the minority-interest language in Asana's April 2026 SEC proxy. Their personal beneficial interests, control and the charitable vehicle's economic exposure as of December 6 remain unclear. There is no evidence that the grants to Tarbell were funded with proceeds from the recent IPO.

#### (3) Jaan Tallinn and the Survival and Flourishing Fund (SFF)

Anthropic's official financing announcement identifies Jaan Tallinn as the lead investor in its 2021 Series A. [S35](https://www.anthropic.com/news/anthropic-raises-124-million-to-build-more-reliable-general-ai-systems) SFF's [public grant recommendations](https://survivalandflourishing.fund/recommendations) document the following arrangements for Tarbell:

| Year | Recipient | Recorded amount (USD) | Nature of funding |
| --- | --- | ---: | --- |
| 2024 | Tarbell Fellowship | 520,000 | General support through Players Philanthropy Fund |
| 2025 | Tarbell Center | 783,000 | $583,000 recommended funding plus a $200,000 conditional matching pledge |
| 2026 | Tarbell Center | 807,000 | Recommended funding; SFF includes prior speculation grants in the record, which should not be double counted |
| Total | | **2,110,000** | Does not equal verified cash disbursements |

The separate [2026 recommendation announcement](https://survivalandflourishing.fund/2026/recommendations) provides additional verification for the $807,000 item. Tallinn and Coefficient Giving together account for approximately 96.49% of the funding recorded by Trace. That demonstrates concentration within the database's recorded sources. It does not establish their actual share of all cash receipts or coordination of individual stories.

#### (4) Holden Karnofsky and the professional network

The [Harvard Berkman Klein Center biography](https://cyber.harvard.edu/people/holden-karnofsky) identifies Holden Karnofsky as a former co-founder and CEO of Open Philanthropy and a current member of technical staff at Anthropic, working on matters including the Responsible Scaling Policy. This is a documented historical personnel connection between the philanthropic organization and the frontier-AI safety community. It does not establish that Karnofsky participated in the reporting or grant decisions at issue.

The funding and professional relationships can be summarized as follows:

```text
Dustin Moskovitz / Cari Tuna
  ├─ Early Anthropic investment; stake reportedly transferred to nonprofit
  └─ Good Ventures / Coefficient Giving ── Funding ─┐
                                                    ├─ Tarbell ── Fellowship ── Aisha Down ── The Guardian
Jaan Tallinn                                        │
  ├─ Led Anthropic Series A                         │
  └─ SFF grant channel ─────────────────────────────┘

Holden Karnofsky: former Open Philanthropy CEO → Anthropic technical staff
```

The lines identify public investment, philanthropic funding and professional relationships. They do not represent editorial control, payments for specific articles or an organizational chain of command.

#### (5) Why this funding network matters, and where the evidence ends

Tarbell's [fundraising and gift acceptance policy](https://www.tarbellcenter.org/fundraising-and-gift-acceptance-policy) explicitly prohibits corporate donations from frontier AI companies including Anthropic, OpenAI and Google DeepMind. It currently also refuses personal donations from their employees. Its published policy states that funders have no control over reporting and that journalists retain editorial autonomy. Supporting AI journalism and examining AI risks are consistent with Tarbell's stated mission. [S33](https://www.tarbellcenter.org/about) [S34](https://www.tarbellcenter.org/fundraising-and-gift-acceptance-policy)

The established conclusion is that **two early Anthropic investors have traceable funding relationships with an AI journalism organization that previously supported a principal Guardian reporter covering this event.** Whether the funding relationship still created any individual financial interest when the articles were published is unknown. There is no evidence establishing that funders selected the stories, dictated headlines or determined the reporting conclusions.

This is a legitimate question of media transparency and potential conflicts of interest. Further investigation should focus on the fellowship end date, disclosures, original news sources and editorial processes, rather than treating philanthropic support as proof that someone bought news coverage.

### 3.5 Matthew Prince: a second-wave authority with documented commercial links

Cloudflare CEO Matthew Prince issued strong warnings following the December 2 government statement. According to media coverage and preserved third-party records:

| Time (ET) | Public statement or action |
| --- | --- |
| Dec 2, 22:25 | Said the company had received a briefing, emphasized the importance of the development and withheld specifics. |
| 22:41 | Advised treating systems using RSA or elliptic-curve cryptography as potentially within scope. |
| 22:42 | Responded to a question about RSA-2048 by suggesting that more serious possibilities existed; the reply was later deleted. |
| Around 22:43 | Expressed hope that there would be no impact on personal email or phones in response to further questions; the original post still requires verification. |
| Dec 3, morning | Cloudflare launched Project Quantum Leap, accelerating its target for full PQC migration from 2029 to 2027. |

Sources: [S25](https://www.theguardian.com/technology/2026/dec/03/microsoft-google-apple-anthropic-open-ai-joint-statement-urge-to-switch-to-advanced-encryption) [S28](https://www.coindesk.com/markets/2026/12/03/bitcoin-sinks-to-lowest-since-2024-as-nsa-and-cloudflare-warnings-stoke-cryptography-fears) [S43](https://beincrypto.com/cloudflare-ceo-bitcoin-crash-stock-manipulation-investigation/) [S44](https://blog.cloudflare.com/project-quantum-leap). The deleted reply was checked against preserved reporting; direct access to the original was unavailable. Prince also subsequently said there was time to respond and recognized the responsible actions of researchers. [S25](https://www.theguardian.com/technology/2026/dec/03/microsoft-google-apple-anthropic-open-ai-joint-statement-urge-to-switch-to-advanced-encryption)

His warnings had particular market significance because Cloudflare provides important internet-security infrastructure and because he claimed access to a nonpublic briefing. The government's public joint statement did not identify all RSA and ECC systems as affected; his language suggested a more specific scope. ECC is directly related to Bitcoin signature security, making these remarks particularly sensitive for cryptocurrency markets. [S05](https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf) [S28](https://www.coindesk.com/markets/2026/12/03/bitcoin-sinks-to-lowest-since-2024-as-nsa-and-cloudflare-warnings-stoke-cryptography-fears)

**Commercial relationships with Anthropic:**

| Date or project | Publicly documented collaboration |
| --- | --- |
| May 2025 MCP integration | Cloudflare infrastructure supports remote MCP servers connecting Claude to external tools. |
| May 19, 2026 | [Formal Cloudflare announcement](https://www.cloudflare.com/press/press-releases/2026/cloudflare-brings-secure-scalable-sandboxes-to-claude-managed-agents/) of Cloudflare Environments for Claude Managed Agents. |
| Workers, sandboxes and code execution | Execution environments, networking and scalability for Claude agents. |
| Zero Trust and MCP Tunnels | Secure access to enterprise private networks; Anthropic's documentation identifies Cloudflare's role. |
| PQC security infrastructure | Cloudflare's longstanding post-quantum initiatives provide quantum-resistant security for customers and AI services. |

Sources: [S45](https://www.cloudflare.com/press/press-releases/2026/cloudflare-brings-secure-scalable-sandboxes-to-claude-managed-agents/) [S46](https://blog.cloudflare.com/mcp-demo-day/) [S47](https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/overview) [S10](https://blog.cloudflare.com/pq-is-still-safe/) [S44](https://blog.cloudflare.com/project-quantum-leap). Cloudflare also works with other frontier AI companies and is not exclusively tied to Anthropic. The collaboration can create complementary commercial interests, but specific contract values and revenue-sharing terms are unavailable, so their financial alignment cannot be quantified.

Prince's position as a Cloudflare founder, CEO and shareholder creates a direct economic connection to NET's valuation. A [public SEC Form 4](https://www.sec.gov/Archives/edgar/data/1477333/000178692526000043/xslF345X06/wk-form4_1794955234.xml) identifies him as an officer, director and 10% owner for reporting purposes. Complete holdings and event-related transaction records were not obtained; a stock-price increase does not establish that he realized trading profits.

On December 4, BeInCrypto investigated the controversy and published the following BTC minute-level observations: [S43](https://beincrypto.com/cloudflare-ceo-bitcoin-crash-stock-manipulation-investigation/)

| Dec 3 time (UTC) | BTC price (Hyperliquid, USD) | Event |
| --- | ---: | --- |
| 03:25 | 59,382 | Prince's first warning |
| 03:42 | 59,380 | Subsequently deleted reply |
| 04:17 | 59,258 | First sustained selling |
| 05:18 | 58,404 | Musk warning |
| 09:15 | 55,917 | More severe selling begins |
| 12:55 | 50,823 | Low of the observed session |

This third-party investigation found a price decline of only about 0.21% during the first 52 minutes after Prince's initial warning. The more pronounced selloff arrived roughly six hours later, and leveraged liquidations also amplified the move. Cloudflare closed up 13.23% on December 3. The investigation reported no public evidence that Prince profited from event-related trades, and found that certain other insiders' sales under prearranged Rule 10b5-1 plans preceded the rally. I did not independently replicate the minute-level data or review every Form 4; the timing alone cannot establish causation or market manipulation. [S43](https://beincrypto.com/cloudflare-ceo-bitcoin-crash-stock-manipulation-investigation/) [S48](https://www.stocktitan.net/articles/stock-market-today-live-december-3-2026)

Cloudflare has also pursued PQC research since at least 2017. On December 1 it reported that 73% of its human traffic used post-quantum encryption. Stronger encryption is generally part of the underlying service rather than a straightforward separate upgrade charge. Cloudflare might benefit from retention, brand strength, complementary products or market share, but increased industry spending does not necessarily produce additional paid encryption revenue for the company. [S10](https://blog.cloudflare.com/pq-is-still-safe/) [S44](https://blog.cloudflare.com/project-quantum-leap) [S49](https://www.marketwatch.com/story/cybersecurity-stock-rallied-on-encryption-warnings-but-these-analysts-warn-the-revenue-boost-wont-follow-fba39550)

## 4. Other communication nodes: why these five cannot explain everything

Scott Aaronson's academic reputation, Elon Musk's enormous social-media reach, anonymous accounts and cryptocurrency news channels all played roles. Alex Thorn's tracing illustrates how the rumors shifted between ECDSA, Ring-LWE, integer factorization and RSA, starting well before the papers were public. [S11](https://www.coindesk.com/tech/2026/11/29/top-cryptographers-form-review-group-as-rumors-swirl-over-ai-breakthroughs-in-encryption)

Musk said he had heard an RSA rumor without providing proof. His company xAI also competes with Anthropic, so he cannot simply be placed within an Anthropic-aligned group. CIRG experts, in contrast, helped evaluate and limit overinterpretation. Vinod Vaikuntanathan has a public affiliation with Duality Technologies, Justin Thaler with a16z, and Chris Peikert with Algorand. These affiliations merit transparent disclosure, but do not establish that the experts generated panic; CIRG's actual technical conclusion supports continued deployment of the current PQC standards. [S04](https://cirg.org/) [S07](https://www.theblock.co/news/ecosystems/2026-11-29-leading-cryptography-researchers-launch-group-for-disclosing-cryptographic-breaks-447622) [S06](https://cellcog.ai/blog/anthropic-cryptography-rumor/)

Martin Shkreli was an important source of a derivative second-wave rumor on December 4. He claimed OpenAI possessed a proof of P = BQP. On December 5, Aaronson wrote that Shkreli had sent him the claim privately before posting it and noted that Shkreli shorted quantum-computing companies. OpenAI researchers publicly denied possessing such a proof. The potential trading conflict is worth scrutinizing, but complete positions, transactions and profits are unavailable, and a direct Anthropic commercial relationship has not been established. [S13](https://scottaaronson.blog/) [S50](https://www.coindesk.com/markets/2026/12/05/bitcoin-rebounds-to-usd44-600-as-openai-anthropic-downplay-encryption-threat)

Mainstream coverage also contained qualifications and corrections. CoinDesk and The Block covered the rumors while noting the absence of evidence of a practical break. Axios examined the confusing disclosure process on December 5, and WIRED criticized the role of vague social-media posting in generating panic on December 6. The communication process itself has therefore become a subject of public criticism. [S07](https://www.theblock.co/news/ecosystems/2026-11-29-leading-cryptography-researchers-launch-group-for-disclosing-cryptographic-breaks-447622) [S11](https://www.coindesk.com/tech/2026/11/29/top-cryptographers-form-review-group-as-rumors-swirl-over-ai-breakthroughs-in-encryption) [S29](https://www.wired.com/story/ai-vagueposting-is-fueling-encryption-panic) [S30](https://www.axios.com/2026/12/05/openai-anthropic-odni-ai-encryption-fears)

## 5. What happened in financial markets?

### 5.1 Cryptocurrencies, cybersecurity and quantum computing

On December 3, following the government warning and Prince's statements, Bitcoin fell sharply while cybersecurity shares rallied. On December 5, CoinDesk reported a rebound from around $41,400 to $44,600, or approximately 7.73%. These are observed prices at different times rather than standardized closing prices. The same report noted that Standard Chartered had lowered its year-end Bitcoin target from $100,000 to $60,000, with cryptographic vulnerability among its concerns. [S28](https://www.coindesk.com/markets/2026/12/03/bitcoin-sinks-to-lowest-since-2024-as-nsa-and-cloudflare-warnings-stoke-cryptography-fears) [S50](https://www.coindesk.com/markets/2026/12/05/bitcoin-rebounds-to-usd44-600-as-openai-anthropic-downplay-encryption-threat)

| Dec 3 US regular-session closing return | Ticker | Return |
| --- | --- | ---: |
| Zscaler | ZS | +14.27% |
| Palo Alto Networks | PANW | +14.17% |
| CrowdStrike | CRWD | +13.53% |
| Cloudflare | NET | +13.23% |
| Fortinet | FTNT | +11.32% |
| Quantinuum | QNT | +27.64% |
| IonQ | IONQ | +20.32% |
| Rigetti | RGTI | +16.12% |
| D-Wave | QBTS | +13.43% |
| Strategy | MSTR | -15.49% |
| iShares Bitcoin Trust | IBIT | -12.01% |
| Coinbase | COIN | -9.92% |

Sources: [StockTitan](https://www.stocktitan.net/articles/stock-market-today-live-december-3-2026) and [contemporaneous reporting](https://www.nasdaq.com/articles/one-government-warning-sent-cybersecurity-stocks-surging-and-bitcoin-plunging-more-10). Returns are regular-session close to prior regular-session close, avoiding confusion with intraday snapshots cited earlier. The December 4 P = BQP rumor raised concerns about quantum-company valuations in the opposite direction. Aaronson also noted the market shock; I did not obtain a consistent set of December 4 closing returns for all quantum stocks in this review, so earlier intraday figures are not presented as precise daily returns. [S13](https://scottaaronson.blog/)

For Bitcoin, the transmission hypothesis involves weaker digital-signature security, the difficulty of migration in a decentralized governance system and higher tail-risk premia. For cybersecurity firms, the narrative concerns accelerated migration and compliance spending. Strong encryption is often an expected core feature, however, and front-loaded spending does not guarantee higher cumulative revenue. Quantum businesses are exposed both to narratives about cryptographic migration and to the potential substitution of classical algorithms for quantum computing. [S49](https://www.marketwatch.com/story/cybersecurity-stock-rallied-on-encryption-warnings-but-these-analysts-warn-the-revenue-boost-wont-follow-fba39550)

### 5.2 Anthropic's own shares: a notable overlap with the post-IPO period

Anthropic listed on Nasdaq on November 19 at $83 per share and subsequently fell below its offering price. The following regular-session closes in US dollars come from Yahoo Finance and ChartExchange: [S52](https://www.reuters.com/business/finance/anthropics-historic-debut-put-ais-promise-peril-wall-st-test-2026-11-19/) [S53](https://finance.yahoo.com/quote/ANT/history/) [S54](https://chartexchange.com/symbol/nasdaq-ant/historical/)

| Date | ANT closing price | Daily return, calculated from closes |
| --- | ---: | ---: |
| Nov 19 | 97.17 | — |
| Nov 20 | 88.91 | -8.50% |
| Nov 23 | 87.64 | -1.43% |
| Nov 24 | 81.91 | -6.54% |
| Nov 25 | 82.79 | +1.07% |
| Nov 27 | 91.88 | +10.98% |
| Nov 30 | 106.45 | +15.86% |
| Dec 1 | 110.76 | +4.05% |
| Dec 2 | 111.78 | +0.92% |
| Dec 3 | 121.04 | +8.28% |
| Dec 4 | 126.00 | +4.10% |

ANT rose 52.19% between the November 25 and December 4 closes, and 37.14% between the November 27 and December 4 closes. This window spans the rumors reaching mainstream media, publication of the papers and the government statement. The shares rose 15.86% on November 30 alone.

These facts make disclosure timing and post-IPO performance worth investigating. IPO price discovery, broader AI-sector returns, initiation of analyst coverage and other corporate news can also influence ANT. The overlap does not establish that the cryptographic episode caused the entire rally or that the company planned the episode to raise its stock price. This article does not estimate benchmark-adjusted returns, conduct a minute-level news event study or identify insider trading.

### 5.3 Anthropic's contemporaneous advocacy for frontier-AI regulation

In late November 2026, Dario Amodei published *We Must Pace the Frontier, Part 2*. His proposals include risk assessments, external audits, embedded evaluators, limits on full recursive self-improvement and regulation of frontier-model development pace. He also disclosed a delay to next-generation pretraining and additional safety measures; contemporaneous reporting described a delay of at least six weeks. Amodei presented this as part of a broader safety program without attributing the delay to this particular cryptographic finding. [S23](https://www.theguardian.com/technology/2026/nov/30/anthropic-to-announce-it-has-cracked-encryption-designed-to-protect-against-quantum-computers) [S55](https://darioamodei.com/post/we-must-pace-the-frontier-part-2)

From an industrial-organization perspective, higher compliance and safety requirements could confer relative advantages on well-resourced companies with established evaluation systems. They could also impose substantial costs on Anthropic and delay its products. The episode increased public attention to frontier AI capability and safety risks, consistent with the company's stated policy position. No evidence establishes that this was the intended objective of the disclosures.

## 6. Information dynamics: different incentives can produce amplification in the same direction

The five communication functions can be summarized as follows:

| Participant | Function | Documented connection or incentive | Important unestablished facts |
| --- | --- | --- | --- |
| Steve Weis | Insider signal; ambiguous post with high recorded exposure | Direct Anthropic employment | Personal equity exposure, management direction, extra compensation |
| Andrew Curran | Assembles real clues into a technical narrative | General attention and reputation incentives of AI commentary | Anthropic sponsorship, holdings, anonymous sources, commissioned promotion |
| Kim Isenberg | Translates abstract technology into accessible risks and connects episodes | Commercial media and advertising business | Anthropic payment, paid promotion of these posts, personal holdings |
| The Guardian / Aisha Down | Mainstream reporting, explainers, video and podcast coverage | Prior Tarbell fellowship; documented Tarbell funding links to early investors | Ongoing fellowship funding during reporting, targeted grants, editorial intervention, commissioning |
| Matthew Prince | Authority of a briefed executive and strong public warnings | Cloudflare-Anthropic commercial collaboration; financial exposure to NET shares | Briefing contents, directed promotion, trading profits or market manipulation |

These are important investigable nodes. Without a complete repost network or audience data, they cannot be established as the five most influential participants overall. The public record instead suggests the following mechanisms:

**First, authority transfer.** Non-specialists cannot readily evaluate proofs or computational feasibility, so they use the identities of academics, laboratory employees, CEOs and government officials as credibility signals.

**Second, loss of qualifications.** An improvement in theoretical complexity can become a supposed practical attack in subsequent retellings and ultimately a claim that an entire cryptographic system has failed. Rumors about lattices, RSA, ECC, P versus NP and P versus BQP can merge in public discussion, exaggerating the apparent risk.

**Third, asymmetric exposure of claims and corrections.** The two Weis posts provide a documented example. The original post received much greater recorded exposure, although the lack of matched observation windows precludes measuring precisely how much platform algorithms suppressed correction.

**Fourth, circular citation of common sources.** Accounts, expert blogs, journalists and market commentators quoting one another may create an inflated impression of independent corroboration. What matters is the number and quality of the underlying pieces of evidence.

**Fifth, price feedback.** Large asset-price movements can appear to validate rumors to other market participants, reinforcing the narrative; leverage and forced liquidation may amplify the moves. These are hypotheses to test, not causal conclusions established by post and price timing alone.

```text
Research discoveries and early anonymous rumors
       ↓
Academic discussion + signals from company insiders
       ↓
Technical commentators ↔ mainstream media ↔ broader social media
       ↓
First wave: RSA, ECC, P = NP and related rumors
       ↓
Nov 30 papers and independent assessment (partial correction)
       ↓
Dec 2 government warning about separate unpublished discoveries
       ↓
Corporate executive warnings + new P = BQP rumor
       ↓
Second wave of risk repricing ↔ asset-price feedback
       ↓
Dec 5 joint statement and expert clarification
```

The diagram represents a hypothesized mechanism derived from the chronology. It does not depict verified private communications or centralized direction.

## 7. Conclusion: genuine research, amplification and potential conflicts of interest

Three findings deserve particular attention. First, an Anthropic employee was a prominent amplifier in the first wave, and recorded exposure of the original post substantially exceeded that of the clarification. Second, a principal Guardian reporter previously received Tarbell support, and Tarbell's funding network has verifiable links to Anthropic's early investors. Third, the company headed by the executive who issued particularly forceful second-wave warnings has a documented commercial relationship with Anthropic and potential exposure to security-infrastructure demand.

These facts warrant public discussion and transparency. They do not establish a causal relationship between employment, funding or commercial ties and specific communication decisions.

| Hypothesis | Current evidence assessment |
| --- | --- |
| Genuine academic discoveries triggered alarm through decentralized propagation | Relatively strong supporting evidence |
| Ambiguous communications by Anthropic employees and other participants amplified the risk narrative | Relatively strong evidence of amplification, but causal magnitude not identified |
| Some communicators had commercial, attention-related or trading interests | Documented in some cases; event-specific profits unverified |
| Philanthropic funding may shape the media ecosystem or long-run choice of topics | Worth testing; no evidence establishes intervention in the articles at issue |
| Anthropic coordinated all five to engineer panic | No direct supporting evidence located |
| Participants engaged in financial-market manipulation | Insufficient supporting evidence |

It would be premature to dismiss the entire technical episode as fabricated. The government and both laboratories confirmed genuine findings, and migration plans have changed. Nevertheless, as of December 6, the public technical evidence falls far short of showing that RSA-2048, Bitcoin's private-key system or internet cryptography as a whole has been practically broken. Some social-media rumors and alarmist interpretations moved well ahead of the evidence.

The broader information ecosystem around frontier AI deserves further attention. Laboratories have incentives to demonstrate capabilities and describe security risks; investors care about corporate value; philanthropies focus on AI governance; journalists cover societal risks; commercial commentators compete for attention; security companies provide infrastructure. Different objectives may reinforce the same narrative without a single directing organization.

Further verification should prioritize Weis's post and corporate disclosure timing; Curran's and Isenberg's original sources and commercial disclosures; Tarbell's original grant documents and the end date of Down's fellowship; The Guardian's sourcing and editorial independence; Prince's briefing and public transaction records; and a properly designed event study of ANT, NET, BTC and related assets. Establishing specific misconduct would require different and more direct evidence.

**Evidence limitations:** This article draws on public records. Professional affiliations, company statements, the MIT schedule change, some funding records, business partnerships and principal market observations are verifiable. Access to original and deleted X posts was limited, and some circulation metrics come from third-party archives. Individual holdings, complete sponsorship contracts, internal correspondence, editorial decisions, exact reporter compensation and some grant disbursements were not obtained. The complete social-media API dataset and minute-level trades have not been independently replicated. This article makes no finding that any individual or institution engaged in unlawful conduct. Its conclusions are limited to evidence available as of December 6, 2026.

## Sources and verification links

The reference numbers below are identical in the Chinese and English editions. Company, government, expert-group and regulatory documents are primary evidence; press reporting, platform archives and independent databases have different evidentiary roles.

- **S01** — [OpenAI — Joint statement, Dec 5, 2026 (official)](https://openai.com/index/joint-statement-recent-advances-cryptography/)
- **S02** — [Anthropic — Joint statement, Dec 5, 2026 (official)](https://www.anthropic.com/news/joint-statement-cryptography)
- **S03** — [CIRG — Initial Assessment of Anthropic’s Findings on Lattice Cryptography, Nov 30 (primary expert assessment)](https://cirg.org/statements/1/)
- **S04** — [CIRG — Membership and remit (official)](https://cirg.org/)
- **S05** — [ONCD / NSA / CISA — Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities, Dec 2 (official PDF)](https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf)
- **S06** — [CellCog — Anthropic’s Lattice Cryptography Papers: What They Show, Nov 30 (third-party X archive and links to originals)](https://cellcog.ai/blog/anthropic-cryptography-rumor/)
- **S07** — [The Block — Leading cryptography researchers launch group for disclosing cryptographic breaks, Nov 29](https://www.theblock.co/news/ecosystems/2026-11-29-leading-cryptography-researchers-launch-group-for-disclosing-cryptographic-breaks-447622)
- **S08** — [Advance Intelligence — AI on X, Nov 29 (third-party snapshot)](https://www.advanceintelligence.ai/2026-11-29)
- **S09** — [GitHub — MIT Lattice Frontier workshop schedule, commit fc671dd (primary record of edit)](https://github.com/zkpstandard/latticefrontier/commit/fc671dd0)
- **S10** — [Cloudflare — Post-quantum cryptography is still safe, Dec 1 (official technical assessment)](https://blog.cloudflare.com/pq-is-still-safe/)
- **S11** — [CoinDesk — Top cryptographers form review group as rumors swirl over AI breakthroughs in encryption, Nov 29 (includes Alex Thorn’s tracing)](https://www.coindesk.com/tech/2026/11/29/top-cryptographers-form-review-group-as-rumors-swirl-over-ai-breakthroughs-in-encryption)
- **S12** — [On The Wire — New Cryptography Incident Review Group: confirmed facts and unconfirmed claims, Nov 30, updated Dec 1 (AI-generated reporting; linked primary evidence preferred)](https://onthewire.ai/article/new-cryptography-incident-review-group-the-confirmed-facts-and-an-unconfirmed-cl)
- **S13** — [Scott Aaronson — Shtetl-Optimized, Nov 25 and Dec 5 entries (primary personal commentary)](https://scottaaronson.blog/)
- **S14** — [Stephen A. Weis — Professional biography and recent work (self-disclosure)](https://saweis.net/)
- **S15** — [Isenberg, Nov 25 post quoting Curran (third-party mirror; original X accessibility limited)](https://www.xitter.cf/kimmonismus/status/2125602411540566221)
- **S16** — [Factash — Fact check of Nov 25–26 RSA rumors (secondary archive of social-media claims)](https://factash.com/blog/fact-check-openai-anthropic-broke-rsa-encryption/)
- **S17** — [Andrew Curran — Nov 29 original X post URL (linked by archive; direct access unsuccessful)](https://x.com/AndrewCurran_/status/2127127873802911864)
- **S18** — [Kim Isenberg — Professional biography and audience figures (self-disclosure)](https://www.kimisenberg.me/)
- **S19** — [Superintelligence — Advertising and sponsorship offerings (official, self-reported metrics)](https://getsuperintel.com/advertise)
- **S20** — [B2B Influencer Marketing — Superintelligence sponsorship profile (third-party database)](https://b2binfluencer.marketing/creators/superintelligence/)
- **S21** — [The Guardian — Nov 28 exclusive, Aisha Down](https://www.theguardian.com/technology/2026/nov/28/ai-artificial-intelligence-encryption-global-chaos)
- **S22** — [The Guardian — Nov 28 cryptography explainer, Aisha Down](https://www.theguardian.com/technology/2026/nov/28/could-ai-break-encryption-what-mathematical-breakthroughs-mean-for-cybersecurity)
- **S23** — [The Guardian — Nov 30 Anthropic research report, Aisha Down and Dan Milmo](https://www.theguardian.com/technology/2026/nov/30/anthropic-to-announce-it-has-cracked-encryption-designed-to-protect-against-quantum-computers)
- **S24** — [The Guardian — Nov 30 research explainer, Ian Sample and Aisha Down](https://www.theguardian.com/technology/2026/nov/30/anthropic-encryption-algorithm-data-security-post-quantum-cryptography-claude-explainer)
- **S25** — [The Guardian — Dec 3 government and corporate warnings](https://www.theguardian.com/technology/2026/dec/03/microsoft-google-apple-anthropic-open-ai-joint-statement-urge-to-switch-to-advanced-encryption)
- **S26** — [The Guardian — Dec 3 Bitcoin selloff report](https://www.theguardian.com/technology/2026/dec/03/bitcoin-market-value-drops-lowest-level-two-years-encryption-warnings)
- **S27** — [The Guardian — Dec 3 podcast with Aisha Down](https://www.theguardian.com/news/audio/2026/dec/03/no-longer-a-drill-has-ai-cracked-encryption-the-latest)
- **S28** — [CoinDesk — Dec 3 Bitcoin selloff and Prince warnings](https://www.coindesk.com/markets/2026/12/03/bitcoin-sinks-to-lowest-since-2024-as-nsa-and-cloudflare-warnings-stoke-cryptography-fears)
- **S29** — [WIRED — Vagueposting Is Fueling Encryption Panic, Dec 6](https://www.wired.com/story/ai-vagueposting-is-fueling-encryption-panic)
- **S30** — [Axios — AI labs confirm key encryption flaws, Dec 5](https://www.axios.com/2026/12/05/openai-anthropic-odni-ai-encryption-fears)
- **S31** — [Tarbell — Aisha Down biography (official)](https://www.tarbellcenter.org/team/aisha-down)
- **S32** — [Tarbell — Fellows and past fellows (official)](https://www.tarbellcenter.org/fellows)
- **S33** — [Tarbell — About, supporters and editorial independence (official)](https://www.tarbellcenter.org/about)
- **S34** — [Tarbell — Fundraising and gift acceptance policy (official)](https://www.tarbellcenter.org/fundraising-and-gift-acceptance-policy)
- **S35** — [Anthropic — Series A announcement, May 28, 2021 (primary financing evidence)](https://www.anthropic.com/news/anthropic-raises-124-million-to-build-more-reliable-general-ai-systems)
- **S36** — [Asana — SEC proxy statement, Apr 20, 2026, Certain Relationships and Related Person Transactions (primary regulatory filing)](https://www.sec.gov/Archives/edgar/data/1477720/000162828026025998/asan-20260420.htm)
- **S37** — [Good Ventures — Our Story (founders’ account)](https://goodventures.org/our-story/)
- **S38** — [Inside Philanthropy — How might Anthropic’s other IPO winners give?, Dec 2 (reported stake transfer and philanthropic relationships)](https://www.insidephilanthropy.com/home/how-might-anthropics-other-ipo-winners-give)
- **S39** — [Trace — Tarbell Center for AI Journalism funding entries (third-party database, not audited disbursements)](https://trace.manifund.org/orgs/tarbell-center-for-ai-journalism)
- **S40** — [Survival and Flourishing Fund — All grant recommendations (primary recommendation records)](https://survivalandflourishing.fund/recommendations)
- **S41** — [Survival and Flourishing Fund — 2026 main round recommendations (primary recommendation and conditional funding records)](https://survivalandflourishing.fund/2026/recommendations)
- **S42** — [Harvard Berkman Klein Center — Holden Karnofsky biography (professional affiliation)](https://cyber.harvard.edu/people/holden-karnofsky)
- **S43** — [BeInCrypto — Dec 4 investigation of allegations concerning Prince and market movements (third-party market and filing analysis)](https://beincrypto.com/cloudflare-ceo-bitcoin-crash-stock-manipulation-investigation/)
- **S44** — [Cloudflare — Project Quantum Leap, Dec 3 (official migration announcement)](https://blog.cloudflare.com/project-quantum-leap)
- **S45** — [Cloudflare — Claude Managed Agents collaboration, May 19, 2026 (official press release)](https://www.cloudflare.com/press/press-releases/2026/cloudflare-brings-secure-scalable-sandboxes-to-claude-managed-agents/)
- **S46** — [Cloudflare — MCP Demo Day, May 1, 2025 (official integration announcement)](https://blog.cloudflare.com/mcp-demo-day/)
- **S47** — [Anthropic — Claude Platform Docs, MCP tunnels (official technical documentation)](https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/overview)
- **S48** — [StockTitan — Dec 3 US market recap (regular-session returns)](https://www.stocktitan.net/articles/stock-market-today-live-december-3-2026)
- **S49** — [MarketWatch — Cybersecurity rally and analysts’ revenue reservations](https://www.marketwatch.com/story/cybersecurity-stock-rallied-on-encryption-warnings-but-these-analysts-warn-the-revenue-boost-wont-follow-fba39550)
- **S50** — [CoinDesk — Dec 5 Bitcoin rebound and cryptography clarification](https://www.coindesk.com/markets/2026/12/05/bitcoin-rebounds-to-usd44-600-as-openai-anthropic-downplay-encryption-threat)
- **S51** — [Nasdaq / The Motley Fool — Dec 3 market report (closing returns)](https://www.nasdaq.com/articles/one-government-warning-sent-cybersecurity-stocks-surging-and-bitcoin-plunging-more-10)
- **S52** — [Reuters — Anthropic debut, Nov 19 (IPO reporting)](https://www.reuters.com/business/finance/anthropics-historic-debut-put-ais-promise-peril-wall-st-test-2026-11-19/)
- **S53** — [Yahoo Finance — ANT historical prices (market-data provider)](https://finance.yahoo.com/quote/ANT/history/)
- **S54** — [ChartExchange — ANT historical prices (market-data cross-check)](https://chartexchange.com/symbol/nasdaq-ant/historical/)
- **S55** — [Dario Amodei — We Must Pace the Frontier, Part 2, Nov 2026 (primary policy essay)](https://darioamodei.com/post/we-must-pace-the-frontier-part-2)
- **S56** — [SEC — Matthew Prince Form 4, Nov 2026 (primary regulatory filing)](https://www.sec.gov/Archives/edgar/data/1477333/000178692526000043/xslF345X06/wk-form4_1794955234.xml)
