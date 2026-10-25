# Design Process Overview

**Poster:** [Team 12 poster (PDF)](https://github.com/batinion/DECO_3500/blob/main/design/Team_12_Poster.pdf) · **Promotional material:** [PDF](https://github.com/batinion/DECO_3500/blob/main/design/Promotional-material.pdf)

**Prototype:** [Space-Cap, final build](https://github.com/batinion/DECO_3500/tree/main/prototype/final). No login: one person starts a crew and shares the code. Setup instructions: [prototype README](https://github.com/batinion/DECO_3500/blob/main/prototype/README.md).

**Supporting material:** [[Ethical Considerations|Ethical-Considerations]] · [[Prototypes and Evaluation|Prototypes-and-Evaluation]] · [User testing](https://github.com/batinion/DECO_3500/tree/main/user-testing) · [Design artifacts](https://github.com/batinion/DECO_3500/blob/main/design/design_artifacts/README.md) · [Miro board](https://miro.com/app/board/uXjVJnJSoGU=/)

---

## Summary

People keep memories, but almost always alone, and every similar product seals a capsule that one person writes and one person opens. *Space-Cap* makes remembering something a group does. A crew of up to six writes prompted memories about each other across a semester and seals them in a rocket. Years later, in pretend, they summon it home, fly one shared ship to rescue the scattered memories, and open the capsule together. Nobody can do either alone.

![Crew on the launch pad](https://raw.githubusercontent.com/batinion/DECO_3500/main/design/screenshots/01-crew-pad.png)
*No host: everyone joins one crew code.*

## Process

**Research.** The idea began with the time capsule in *MacGyver*. Literature showed that remembering serves social needs and identity (Bluck et al., 2005; Conway, 2005) and that digital mementos feel less significant than physical ones (Petrelli & Whittaker, 2010). Eleven interviews by three of us gave six themes; two shaped the design. People curate only when forced, and keeping a memory is not revisiting it. So memories come from prompts, not an open feed, and the capsule stays sealed on purpose.

**The lo-fi chit activity.** Our first test was on paper. Classmates wrote notes about each other on trait chits, then coloured a drawing together before the notes were handed over. They wrote freely and wanted to know who wrote what, which gave us memories about each other and guessing the author. The colouring confused them, and it failed again in our first build.

![Lo-fi chit activity](https://raw.githubusercontent.com/batinion/DECO_3500/main/user-testing/multi-iteration-evidence/04-lofi-testing.png)
*Trait chits and the colour-in drawing.*

**First build.** Prototype v1 ran on a shared Mission Control screen. Testers missed that the prompts were about each other, felt the host screen made them followers (*"group experiences are rarely leader-follower"*), and found one-sitting collection felt like a classroom exercise. We removed the host, so everyone uses their own device, and spread collection across a semester with 33 course-week prompts. A full run then showed that years passing in space made no sense, so time now passes on Earth.

![Collecting capsules](https://raw.githubusercontent.com/batinion/DECO_3500/main/design/screenshots/02-capsules.png)
*Capsules fill across the semester without showing what is inside.*

**Finding the unlock.** Rather than argue, nine participants in three crews compared a colour game, one ship each, and one shared ship. The colour game was clear (mean 4.5 of 5) but least collaborative (3.0), so we dropped it. The shared ship matched it on clarity and led on working together (4.5), though three of its four ratings came from one crew. Players kept talking (*"who has the gun?"*), but one-word answers split between *"Cooperation"* and *"Fun but confusing"*: nobody realised the five controls were split.

![The rescue brief](https://raw.githubusercontent.com/batinion/DECO_3500/main/design/screenshots/04-rescue-brief.png)
*The brief names the controls but not who holds each.*

**The full run.** The reveal held up: *"I learnt something about how my crewmates see me"* averaged 4.3. Our weakest result sits under our main claim: *"I would add something next week without a reminder"* had a median of 3. We kept the bounded design and accept that cost.

![The reveal](https://raw.githubusercontent.com/batinion/DECO_3500/main/design/screenshots/reveal-reactions.png)
*Memories open one at a time; reactions appear on every screen.*

**The tradeshow.** The shared ship worked because we said aloud that the controls were split, so the briefing did what the interface cannot. Visitors also wrote beside the people they wrote about, so the reveal held no surprise. The design's value is in collecting apart and opening together.

| Stage | How | What we learnt |
| --- | --- | --- |
| Lo-fi chit activity | Paper chits, then group colouring | People write openly and want to know the author; colouring confuses |
| Prototype test 1 | Two groups, Mission Control build | Prompts and theme worked; host screen, one sitting and colouring did not |
| Narrative run | Full rebuilt flow | Time should pass on Earth, not in space |
| Prompt activity | Prompts in text, voice and images | Prompts aid recall; let one memory name several people |
| Test 2: unlocks | Nine participants, three crews | Shared ship most collaborative; controls not self-explaining |
| Test 2: full flow | Six participants, start to finish | Reveal strong; unprompted contribution weak; glitches with five players |
| Tradeshow | About fifteen visitors | Works when the split is explained aloud |

**Theory.** On the time-space matrix, collecting is different-time, different-place, which suits digital media (Hollan & Stornetta, 1992); opening is same-time. Shared activity does more for people together than awareness alone (Olsson et al., 2020), so the unlock is a task, not a countdown. Groupware fails when one person works and others benefit (Grudin, 1994), so there is no host and every player holds a control.

![Time-space matrix](https://raw.githubusercontent.com/batinion/DECO_3500/main/design/screenshots/space-time-matrix.png)
*Opening sits in the same-time column.*

![Groupware elements](https://raw.githubusercontent.com/batinion/DECO_3500/main/design/screenshots/groupware-lenses.png)
*Groupware elements in the final build.*

**Ethics.** The capsule holds memories about people who did not choose what was written. Our [[Ethical Considerations|Ethical-Considerations]] page maps fourteen risks; the privacy card is our main consent surface.

![The privacy card](https://raw.githubusercontent.com/batinion/DECO_3500/main/design/screenshots/03-privacy-card.png)
*The privacy card after each memory.*

**Limits.** The years pass only in pretend. Reopening across time zones is designed but not built, and a crewmate who has died raises a question we have not answered. The largest limit is the future itself: a capsule sealed today must open in 2050 on technology the solution cannot anticipate. We tested only with students.

## Who did what

| Member | Contribution |
| --- | --- |
| Dev | Poster and promotional material; time-jump design and opening sequence |
| Vim | Built the prototype, first version to final build; documentation merge; two interviews; meeting records |
| Shirish | Research lead: five interviews; the no-host, semester-long rebuild |
| Dattatray | Repository and wiki; documentation; testing plan and evaluation |
| Dong | Four interviews; Guess Who reveal; final build contributions |

## References

- Bluck, S., Alea, N., Habermas, T., & Rubin, D. C. (2005). A tale of three functions: The self-reported uses of autobiographical memory. *Social Cognition, 23*(1), 91-117. https://doi.org/10.1521/soco.23.1.91.59198
- Conway, M. A. (2005). Memory and the self. *Journal of Memory and Language, 53*(4), 594-628. https://doi.org/10.1016/j.jml.2005.08.005
- Grudin, J. (1994). Groupware and social dynamics: Eight challenges for developers. *Communications of the ACM, 37*(1), 92-105. https://doi.org/10.1145/175222.175230
- Hollan, J., & Stornetta, S. (1992). Beyond being there. *Proceedings of CHI '92*, 119-125. https://doi.org/10.1145/142750.142769
- Olsson, T., Jarusriboonchai, P., Woźniak, P., Paasovaara, S., Väänänen, K., & Lucero, A. (2020). Technologies for enhancing collocated social interaction: Review of design solutions and approaches. *Computer Supported Cooperative Work, 29*, 29-83. https://doi.org/10.1007/s10606-019-09345-0
- Petrelli, D., & Whittaker, S. (2010). Family memories in the home: Contrasting physical and digital mementos. *Personal and Ubiquitous Computing, 14*(2), 153-169. https://doi.org/10.1007/s00779-009-0279-7
