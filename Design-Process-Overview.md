# Design Process Overview

**Poster:** [Team 12 poster (PDF)](https://github.com/batinion/DECO_3500/blob/main/design/Team_12_Poster.pdf)

**Promotional material:** [Promotional material (PDF)](https://github.com/batinion/DECO_3500/blob/main/design/Promotional-material.pdf)

**Prototype:** [Space-Cap, final build](https://github.com/batinion/DECO_3500/tree/main/prototype/final/src). No login: one person starts a crew and shares the code. Run instructions are in the [prototype README](https://github.com/batinion/DECO_3500/blob/main/prototype/README.md).

**Design Artifacts:** [Design Artifact README](https://github.com/batinion/DECO_3500/blob/main/design/design_artifacts/README.md)

**Related:** [[Ethical Considerations|Ethical-Considerations]] · [[Prototypes and Evaluation|Prototypes-and-Evaluation]] · [[Requirements]]

---

## Summary

People keep memories, but almost always alone. Our interviews found that people only sort memories when something forces them to, and that keepsakes are kept but rarely opened. Remembering is tied to who we are: *"To keep identity, man. At least that's what I believe."* Every similar product seals a capsule that one person writes and one person opens.

*Space-Cap*, called *Launch Sequence* in our code, makes remembering something a group does. A crew of up to six writes prompted memories about each other across a semester and seals them. Years later, in pretend, they fly one shared spaceship to rescue the scattered memories, then open the capsule together. Nobody can do either alone.

![Crew on the launch pad](https://raw.githubusercontent.com/batinion/DECO_3500/main/design/screenshots/01-crew-pad.png)
*No host: everyone joins one crew code, and the panel shows who is ready.*

## Process

**From domain to opportunity.** We chose nostalgia and reminiscence, then narrowed to the shared case after eleven interviews by three of us across 14 areas of enquiry. Of six themes, two shaped the design: *recreative curation*, since nobody decides what matters until forced, and *deliberately unopened memories*, since keeping and revisiting are different needs. So memories come from prompts rather than an open feed, and the capsule stays sealed on purpose.

**First build, and what testing broke.** Our first real-time prototype ran the ritual on a shared Mission Control screen, with a colouring puzzle as the unlock. Two test groups found the reveal the best moment, but four things failed. Testers missed that the prompts were about each other. The host screen felt like leader and followers: *"group experiences are rarely leader-follower."* One-sitting collection felt like a classroom exercise. And colouring had nothing to do with the memories.

**What we changed.** We turned the feedback into eleven owned tasks and rebuilt in parallel. The host screen went, so everyone uses their own device. Memories are collected across a semester from 33 course-week prompts, under a permanent banner: *"These are about your crewmates, not you."* They can be text, photos, sketches, selfies or voice notes.

![Collecting capsules across the semester](https://raw.githubusercontent.com/batinion/DECO_3500/main/design/screenshots/02-capsules.png)
*Capsules fill across the semester, each tagged to a course week, without showing what is inside.*

**Finding the right unlock.** This was the hardest part, so we tested rather than argued. On 13 and 15 October, nine participants compared three unlocks against written pass criteria: a colour game, a rescue flight with one ship each, and the same flight with one shared ship.

The colour game was clear but not collaborative. Participants knew what to do (4.5 of 5) but not that they had to work together (3.0), our lowest co-operation score, and one player earned no letters while others earned three. We dropped it.

Individual ships felt like playing alone and scored lowest on comprehension (3.0). **One shared ship scored highest on both measures, 4.5 of 5.** Players kept talking (*"left, left, left"*, *"who has the gun?"*), and one-word answers split between *"Cooperation"* and *"Fun but confusing"*. That pair is the honest result: the mechanic produces the behaviour we wanted but does not explain itself. Nobody realised the five controls were split, so the fix is to show each control's holder on screen.

![The rescue mission brief](https://raw.githubusercontent.com/batinion/DECO_3500/main/design/screenshots/04-rescue-brief.png)
*The brief names all five controls but not who holds each, the gap testers fell into.*

**What the final round told us.** The reveal held up: those who wrote memories rated *"I learnt something about how my crewmates see me"* 4.3 of 5. Our weakest result sits under our main claim. *"If this crew were real, I would add something next week without a reminder"* scored 3.1, so unprompted contribution, which separates us from a feed, has least evidence. We kept the bounded design and accept that cost. Three required memory categories felt like too many, so they become optional. Anonymity was requested, but we record it as a tension because it removes accountability for unkind entries. With nine participants, results are directional.

![The capsule opens as a wall of memories](https://raw.githubusercontent.com/batinion/DECO_3500/main/design/screenshots/06-reveal-wall.png)
*The capsule opens as a wall; tap a memory to guess who wrote it.*

**Ethics.** The capsule holds real memories, faces and voices, about people who did not choose what was written. Using the Ethical Disclaimer canvas we mapped fourteen risks, from hurtful entries to data left on a laptop, and recorded what we did, still plan, and cannot control.

![The privacy card](https://raw.githubusercontent.com/batinion/DECO_3500/main/design/screenshots/03-privacy-card.png)
*The privacy card shown after sealing, our main consent surface.*

**The theory behind it.** Olsson et al. (2020) find shared activity does more for people in one room than mere awareness of each other, so the unlock is a shared task, not a countdown. On the time-space matrix, collecting is different-time, different-place, suiting digital media (Hollan and Stornetta, 1992); opening is same-time, same-place, where shared activity earns its keep. Groupware fails when one person works and others benefit (Grudin, 1994), so there is no host and every player holds a control.

![Reactions during the reveal](https://raw.githubusercontent.com/batinion/DECO_3500/main/design/screenshots/reveal-reactions.png)
*Reactions float up on every screen at once.*

**Limits.** The prototype runs on a local network, pretends the years pass, and stores everything on one laptop. Keeping access across years and reopening across time zones are designed for but not built, and a crewmate who has died raises a memorialisation question we have not answered. We tested only with students, in small groups.

**The tradeshow.** About fifteen classmates and staff from six teams used the stall, and the shared ship worked: visitors described classmates reliving a shared period. Two lessons only a public stall could teach. The controls worked because we said aloud they were split, so the briefing did what the interface cannot. And visitors wrote beside the people they wrote about; one simply asked his partner her favourite song, and the reveal held nothing for her. The design assumes collecting apart and opening together. Its value is in that gap.

## Who did what

| Member | Contribution |
| --- | --- |
| Dev | Poster and promotional material; time-jump design and the opening sequence |
| Vim | Built the prototype, from first version to final build and documentation merge; two interviews; setup, flow, instructions and meeting records |
| Shirish | Research lead: five interviews; the no-host, semester-long rebuild with course prompts, characters, briefing clip and timeline reveal |
| Dattatray | Repository, project board and wiki; documentation; testing plan and evaluation |
| Dong | Four interviews; Guess Who reveal with end-to-end tests; final build contributions; progress records |

## References

- Grudin, J. (1994). Groupware and social dynamics: Eight challenges for developers. *Communications of the ACM, 37*(1), 92-105. https://doi.org/10.1145/175222.175230
- Hollan, J., & Stornetta, S. (1992). Beyond being there. *Proc. CHI '92*, 119-125. https://doi.org/10.1145/142750.142769
- Olsson, T., et al. (2020). Technologies for enhancing collocated social interaction. *CSCW, 29*, 29-83. https://doi.org/10.1007/s10606-019-09345-0
- Bluck, S., Alea, N., Habermas, T., & Rubin, D. C. (2005). A tale of three functions. *Social Cognition, 23*(1), 91-117.
- Conway, M. A. (2005). Memory and the self. *Journal of Memory and Language, 53*(4), 594-628.
- Petrelli, D., & Whittaker, S. (2010). Family memories in the home. *Personal and Ubiquitous Computing, 14*(2), 153-169.
- Wardell, V., & Palombo, D. J. (2024). Stability and malleability of emotional autobiographical memories. *Nature Reviews Psychology, 3*(6), 393-406.
