# Design Process Overview

*Exported to PDF with the Ethical Considerations page for Week 13.*

**Poster:** [Team 12 poster (PDF)](https://github.com/batinion/DECO_3500/blob/main/design/Team_12_Poster.pdf)

**Promotional material:** [Promotional material (PDF)](https://github.com/batinion/DECO_3500/blob/main/design/Promotional-material.pdf)

**Prototype:** [Space-Cap, final build](https://github.com/batinion/DECO_3500/tree/main/prototype/final/src)

**To run it:** Install Node.js 18 or newer. In `prototype/final/src`, run `./start-all.sh` on Mac or Linux, or `start-all.bat` on Windows. That starts the full experience on port 4000 and the two standalone activities on 4001 and 4002. To run the main experience on its own, go into `server` and run `npm install` then `npm start`. Open the LAN link the terminal prints, not the localhost one, in a browser on every device on the same Wi-Fi. No login: one person taps *Start a crew* and shares the code, link or QR. Selfies and voice notes need the HTTPS link it also prints, and the browser will warn about the certificate.

**Related:** [[Ethical Considerations|Ethical-Considerations]] · [[Prototypes and Evaluation|Prototypes-and-Evaluation]] · [[Requirements]]

---

## Summary

People keep memories, but almost always alone. Our interviews found that people only sort through memories when something forces them to, that keepsakes are kept but rarely opened, and that remembering is tied to who we are: *"To keep identity, man. At least that's what I believe."* Every similar product seals a capsule one person writes and one person opens. The group is an audience, never a participant.

*Space-Cap*, called *Launch Sequence* in our code, makes remembering something a group does together. A crew of up to six writes short prompted memories about each other across a semester and seals them. Years later, in pretend, the crew flies one shared spaceship to rescue the scattered memories, then opens the capsule together. Nobody can fly the ship alone, and nobody can open the capsule alone.

![Crew on the launch pad](https://raw.githubusercontent.com/batinion/DECO_3500/main/design/screenshots/01-crew-pad.png)
*No host. Everyone joins one crew code on their own device, and the side panel shows who is ready and who is still writing.*

## Process

**From domain to opportunity.** We chose nostalgia and reminiscence, then narrowed to the shared case after eleven interviews by three interviewers across 14 areas of enquiry. Six themes came out. Two shaped the design most: *recreative curation*, because nobody decides what matters upfront, and *deliberately unopened memories*, because keeping something and wanting to revisit it are different needs. So memories come from prompts rather than an open upload feed, and the capsule stays sealed on purpose.

**First build, and what testing broke.** We built the whole ritual as a real-time prototype: memory stars, sealing, launch, a time jump, a colouring puzzle to unlock, and a reveal on a shared Mission Control screen. Two groups tested it. The reveal was the best moment by a clear margin, and four things failed. Testers did not realise the prompts were about their teammates, and one began writing about himself. The host screen felt like leader and followers, which one tester said does not fit adult friend groups: *"As you get older, group experiences are rarely leader-follower."* Collecting everything in one sitting felt like a classroom exercise, and it was never clear why colouring a picture should unlock a memory.

**What we changed.** We turned the feedback into eleven owned tasks and rebuilt in parallel. The host screen is gone, so everyone uses their own device. Memories are collected across a semester, with 33 prompts tagged to each course week, and a permanent banner reads *"These are about your crewmates, not you."* Memories can be photos, sketches, selfies or voice notes.

![Collecting capsules across the semester](https://raw.githubusercontent.com/batinion/DECO_3500/main/design/screenshots/02-capsules.png)
*Collecting runs across the semester. Capsules float above the rocket and fill one at a time, each tagged to a course week, so the crew can see the capsule filling without reading what is inside.*

**Finding the right unlock.** This was the hardest part, and we tested our way out of it rather than arguing. We built three candidates: a Guess Who reveal, a rescue flight with one ship each, and a colour game where players recreated a UQ illustration from memory. On 13 and 15 October we ran two sessions with nine participants, comparing them against written pass criteria.

The colour game was clear but not collaborative. Participants knew what to do (4.5 of 5) but disagreed that they had to work together (3.0 of 5), the lowest co-operation score of anything we tested. One player earned no letters while others earned three. We scrapped it.

Individual ships scored worse on comprehension than we expected (3.0 of 5): each player assumed they were flying alone, and it felt like playing alone with others nearby. **One shared ship scored highest on both measures at 4.5 of 5.** Players kept talking (*"left, left, left"*, *"who has the gun?"*), and the one-word answers split between *"Cooperation"* and *"Fun but confusing"*. That pair is the honest result: the mechanic produces the behaviour we wanted, but it does not explain itself. Players did not realise the five controls were split between them, altitude confused them, and one who held only the gun kept looking for the others. Our fix is to name each control on screen, so the crew knows who to talk to.

![The rescue mission brief](https://raw.githubusercontent.com/batinion/DECO_3500/main/design/screenshots/04-rescue-brief.png)
*The brief for the shared ship names all five controls and tells the crew to talk to each other. What it does not do is show who holds which one, which is the gap testers fell into.*

**What the final round told us.** The reveal held up: of those who wrote memories, most agreed they learnt something about how their crewmates see them (4.3 of 5). The weakest claim was our own differentiator. *"If this crew were real, I would add something next week without a reminder"* scored 3.1 of 5, so unprompted contribution across a semester is the part of the concept we have least evidence for. Requiring all three memory categories felt like too much and the intro moved too fast for some, so making categories optional is next. Testers also asked for anonymity as an option, which we record as an ethical tension rather than quietly adopting. With nine participants, these numbers are directional, not conclusive.

![The capsule opens as a wall of memories](https://raw.githubusercontent.com/batinion/DECO_3500/main/design/screenshots/06-reveal-wall.png)
*The reveal opens as a wall of every memory, filtered by who wrote it and who it is about. Tapping one opens it and asks the crew to guess the author, which is the Guess Who mechanic folded into the merged build.*

**The final experience.** Each person picks an astronaut and joins a crew. When everyone taps Ready the crew launches, a time warp jumps ahead to 2050, the hatch blows and the memories scatter. After the rescue the capsule opens.

![Reactions during the reveal](https://raw.githubusercontent.com/batinion/DECO_3500/main/design/screenshots/reveal-reactions.png)
*Reactions float up on every screen at once, so the crew reacts together rather than reading in silence. The reveal was the strongest moment in both rounds of testing.*

**The theory behind it.** Olsson et al. (2020) find that doing something together beats being made aware of each other, which is why the unlock is a shared task rather than a countdown. The course time-space matrix maps the two halves: adding memories is different-time, different-place, which suits digital media (Hollan and Stornetta, 1992), while opening the capsule is same-time, same-place, where a shared activity earns its keep. It also answers Grudin's (1994) point that groupware fails when one person does the work and others only benefit. We have no host, and every player holds a control.

**A tension we kept.** Testers pushed for year-round collection. Constant uploading competes with Instagram and Snapchat, and short prompted reflection is our difference. A semester is our middle path, and the weak score on unprompted contribution is its cost.

**Limits.** The prototype runs on a local network and pretends the years pass, storing everything on the server laptop. Keeping access across years and coordinating a reopening across time zones are designed for but not built. One participant asked what happens if a crew member has died, a memorialisation question rather than a bug. We have only tested with students, in small groups.

![The privacy card](https://raw.githubusercontent.com/batinion/DECO_3500/main/design/screenshots/03-privacy-card.png)
*The privacy card shown after sealing. It is our main consent surface, and correcting its description of where data is stored is an open item on the [[Ethical Considerations|Ethical-Considerations]] page.*

**The tradeshow.** Six teams came through the stall across the Week 12 sessions, around fifteen classmates and teaching staff, most of whom had not heard the concept. The shared ship worked: crews coordinated, enjoyed it, and described the experience as classmates reliving a period they had shared. Two things only a public stall could teach us. The controls worked because we said aloud that they were split, so the briefing fixed what the interface still does not. And visitors wrote sitting beside the people they wrote about, so one asked his partner her favourite song and the reveal held nothing for her. Our design assumes collecting happens apart and opening happens together, and collapsing both into one room removes the separation the reveal depends on. In the intended use it does not arise, but the value is clearly in the gap, not the content.

## Who did what

| Member | Contribution |
| --- | --- |
| Dev | Poster and promotional material; time-jump design: making the passing of years feel significant, and the opening sequence |
| Vim | Built the prototype, from the first version through to the final build and documentation merge; two interviews; setup and flow, instruction rewrites, meeting records |
| Shirish | Five interviews; the no-host semester-long rebuild: course prompts, characters, briefing clip, live feedback, timeline reveal |
| Dattatray | Repository, project board and wiki; documentation throughout; testing plan, feedback instrument and evaluation write-up; making the experience feel like a friends' activity |
| Dong | Four interviews; Guess Who reveal with end-to-end tests; contributions to the final build; prototype screenshots and progress records |

## References

- Grudin, J. (1994). Groupware and social dynamics: Eight challenges for developers. *Communications of the ACM, 37*(1), 92-105. https://doi.org/10.1145/175222.175230
- Hollan, J., & Stornetta, S. (1992). Beyond being there. *Proc. CHI '92*, 119-125. https://doi.org/10.1145/142750.142769
- Olsson, T., et al. (2020). Technologies for enhancing collocated social interaction. *CSCW, 29*, 29-83. https://doi.org/10.1007/s10606-019-09345-0
- Bluck, S., Alea, N., Habermas, T., & Rubin, D. C. (2005). A tale of three functions. *Social Cognition, 23*(1), 91-117.
- Conway, M. A. (2005). Memory and the self. *Journal of Memory and Language, 53*(4), 594-628.
- Petrelli, D., & Whittaker, S. (2010). Family memories in the home. *Personal and Ubiquitous Computing, 14*(2), 153-169.
- Wardell, V., & Palombo, D. J. (2024). Stability and malleability of emotional autobiographical memories. *Nature Reviews Psychology, 3*(6), 393-406.
