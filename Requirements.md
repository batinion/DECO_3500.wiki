# Experience Requirements

Derived from our interviews, our prototype tests and the team's response plan. Each requirement states what the experience must do and the evidence behind it. Anything we could not source has been cut.

## Social

| # | Requirement | Evidence |
| --- | --- | --- |
| R1 | Works for a group of 2 to 6 friends, each on their own device, with **no host and no leader** | Tester: "the leader-follower setup... suits workshops, hackathons and internships. As you get older, group experiences are rarely leader-follower. They're more mutual." Team agreed to merge into one shared interface |
| R2 | **Every member must contribute** before the capsule can seal | The group, not an individual, owns the capsule; launch now requires everyone to tap "I'm ready" with at least 3 memories each |
| R3 | Memories are written **about each other**, and the interface must say so continuously | Testers didn't realise the prompts were about teammates, and one began writing about himself. Confirmed across two groups |
| R4 | The group gets **live shared feedback** as people contribute, not only at the reveal | Tester: on Kahoot "feedback on what you do is instantly visible to everyone... maybe it could highlight that we all wrote a lot about one person" |

## Memory and time

| # | Requirement | Evidence |
| --- | --- | --- |
| R5 | Contributing is **short and prompt-led**, not an open upload feed | *Recreative curation*, our interview finding that people only sort memories when something forces them to; and our own position that we should not compete with Instagram and Snapchat as another app asking you to upload |
| R6 | Memories can be collected **across a semester or season**, not only in one sitting | Tester: "a lot of group memories build up over a season... As a one-day thing, I'd only use it in a classroom setting." Second tester raised the same for a road trip |
| R7 | Contributions stay **sealed until the group reopens** them | *Deliberately unopened memories*: keeping and opening are different needs, and the wait carries the value |
| R8 | The passing of time must **feel significant**, and the rocket must start on Earth | Tester: "is the rocket in space now or not?" |

## The reveal

| # | Requirement | Evidence |
| --- | --- | --- |
| R9 | The unlock activity must be **genuinely collaborative and connected to the memories** | The colour-in puzzle "felt too simple"; testers suggested a Gartic Phone-style chain and Jackbox Party Pack as models. Tested three candidates in prototype test 2 and chose the shared ship, which scored 4.5 of 5 on "we had to work together" against 3.0 for the colour game |
| R10 | The reveal is something the group **does and discusses**, not watches | Tutor feedback that the reveal was passive; Olsson et al. (2020): collective activity beats awareness alone |
| R11 | The reveal must leave **time and prompts to talk**, not just display entries | Response item 9 from our [[post-test plan|Prototypes-and-Evaluation]]; the reveal drew the strongest positive reaction in testing and deserves room |

## Tone and safety

| # | Requirement | Evidence |
| --- | --- | --- |
| R12 | Reads as a **real friends' activity**, not a classroom exercise | Response item 11 from our [[post-test plan|Prototypes-and-Evaluation]]; tester's "I'd only use it in a classroom setting" |
| R13 | Nobody is embarrassed or left out by what is written about them | Memories are written about people who are present, so the reveal can land badly as easily as well. One tester valued it for showing how others really saw them; the same visibility is what makes an unkind entry hurt |

## Practical

| # | Requirement | Evidence |
| --- | --- | --- |
| R14 | **Joining must be trivial**, with no IP addresses or ports | Testers were confused by the URL format, "/ versus :" |
| R15 | Someone outside the team can use it **unassisted** | Assignment brief; tester suggested testing setup with about five unassisted users |
| R16 | People must be able to **keep access over years** | Tester: "Three years is a long time. People get hacked. How do you protect access, and how do I keep access? I don't want to... miss out" |
| R17 | Runs reliably in a **studio or tradeshow setting** | The build needs a shared local network; the Week 12 demo depends on it |

---

## Open tension, and where it landed

Testers pushed for continuous collection over months. Our counter-position is that continuous uploading competes directly with Instagram and Snapchat, and that simple, prompt-based, bounded reflection is our differentiator. We took the middle path: prompted memories collected across a semester rather than a free upload feed.

Prototype test 2 did not support it. "If this crew were real, I would add something next week without a reminder" had a median of 3 of 5 (mean 3.2), the weakest result in that round, and several participants asked to keep adding memories after launch rather than closing the capsule. We are keeping the bounded design and recording the cost, because one session cannot test a habit that is meant to form over a semester. Settling this needs a longer study with a real cohort.

---

## Where each requirement stands after prototype test 2

Requirements were revisited after each round of evaluation. This is the position after the October testing round and the Week 12 tradeshow, on the merged build.

| Requirement | Status | On what evidence |
| --- | --- | --- |
| R1 no host | **Met** | "Having this on my own phone, rather than the group sharing one screen, made it better" averaged 3.5 of 5 (median 4). Mission Control is gone from the build |
| R2 everyone contributes | **Met, and contested** | The launch gate works, but participants said requiring all three memory categories asked too much. Recorded as risk U11 on the [[Ethical Considerations|Ethical-Considerations]] page |
| R3 memories are about each other | **Met** | 3.8 of 5 in test 2 among those who wrote memories. At the tradeshow visitors wrote about each other without prompting, though some teams wrote about the team's shared experience rather than about individuals |
| R4 live shared feedback | **Met in the build, untested** | Notifications and the sealed activity feed are built. No measure in test 2 isolates them |
| R5 short and prompt-led | **Met** | 33 course-tagged prompts; no open upload feed |
| R6 collected across a semester | **Built, not demonstrated** | The build supports it. See the open tension above |
| R7 sealed until reopened | **Met in the build, defeated in the room** | Sealing and the privacy card are built. At the tradeshow, visitors writing beside the person they wrote about simply asked them the answer, so the content was known before the capsule opened |
| R8 time feels significant | **Met** | The Earth sequence standing in for 24 years drew strong positive reactions |
| R9 collaborative unlock | **Met** | The shared ship scored 4.5 of 5 on working together, the highest of three candidates, and six crews coordinated through it unprompted at the tradeshow |
| R10 reveal is done, not watched | **Met** | Guess Who is folded into the reveal; reactions propagate across devices |
| R11 time and prompts to talk | **Met** | "I learnt something about how my crewmates see me" scored 4.3 of 5, the highest figure in the round |
| R12 reads as a friends' activity | **Partially met** | "Doing this on a phone felt natural rather than awkward" scored 2.7 of 5, the lowest figure in the round. Tradeshow visitors described it as classmates reliving a shared period, which is the right framing, but a rushed stall briefing left some engaging with the game rather than the ritual |
| R13 nobody embarrassed or left out | **Open** | One participant expected anonymity and was uncomfortable that authorship was visible. See U1 to U4 |
| R14 trivial joining | **Partially met** | No IP addresses remain, but reading a crew code aloud was awkward and participants spelled it out letter by letter |
| R15 usable unassisted | **Not met** | The simulated-crewmate fault was gated before the tradeshow and did not recur. The unlock still needs a spoken briefing: when we told crews the five controls were split, the test 2 confusion disappeared, which means the interface does not yet carry that on its own |
| R16 access over years | **Not built, by design** | Treated as a design problem for the concept. Test 2 extended it to a crewmate who cannot be there at all |
| R17 runs in a studio or tradeshow | **Met** | Ran across two Week 12 studio sessions for six teams without failing. Still needs a shared local network, since university networks with client isolation do not work |
