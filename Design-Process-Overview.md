# Design Process Overview

*Draft. Finalised and exported to PDF with the Ethical Considerations page for the Week 13 submission.*

## Prototype

[Launch Sequence source and run instructions](https://github.com/batinion/DECO_3500/tree/main/prototype/src). No login — one person starts a crew and shares the code, link or QR; everyone joins on their own phone, on the same Wi-Fi.

## Summary

People preserve memories constantly, but almost always alone. Our interviews found that curation only happens when something forces it, that physical keepsakes are kept but rarely opened, and that remembering is tied to identity — *"To keep identity, man. At least that's what I believe."* Every comparable product on the market seals a capsule that one person writes and one person opens.

*Launch Sequence* makes remembering something a group does together. A crew writes short prompted memories about each other across a semester, seals them, and has to reopen them together.

## Process

**Domain to opportunity.** We chose nostalgia and reminiscence, then narrowed to the shared case after ten interviews across four interviewers and 14 defined areas of enquiry. Six themes came out, of which *recreative curation* and *deliberately unopened memories* shaped the design most directly: contribution is prompt-led and bounded rather than an upload feed, and the capsule stays sealed on purpose.

**First build.** A real-time multi-device prototype of the whole ritual — memory stars, sealing, launch, time jump, puzzle, reveal — with a shared Mission Control screen.

**What testing broke.** Two tester groups walked through it on their own phones. The reveal was the strongest moment of the session. Three things failed: testers didn't realise the prompts were about their teammates; the host/Mission Control model read as leader-and-followers, which one tester said doesn't match adult friend groups; and one-day capture felt like a classroom exercise rather than how group memories actually accumulate. Our tutor separately found the reveal too passive.

**What we changed.** We turned the feedback into eleven owned tasks and rebuilt in parallel. The host screen was removed entirely so everyone runs the same interface; memory collection was stretched across a semester with week-tagged, course-specific prompts; instructions were made permanent on screen; live notifications now tell the crew when a memory lands; and the passive reveal became a Guess Who game where memories are read out with the name blanked and the crew guesses together.

**The theory behind that last change.** Olsson et al.'s (2020) review of collocated social interaction technologies finds that engaging people in a collective activity is more effective than simply increasing their awareness of one another. The static reveal was awareness; the guessing game is activity.

**A tension we kept rather than resolved.** Testers wanted continuous collection across a year. We hold that continuous uploading competes with Instagram and Snapchat, and that bounded, prompt-based reflection is what makes this different. Semester-long *prompted* collection is our middle path.

**Limitations.** The prototype runs on a local network and simulates the years of waiting. Two problems testers raised — keeping access over several years, and coordinating a reopening across time zones — are designed for but not built.

We wrote a [tone and positioning note](https://github.com/batinion/DECO_3500/blob/main/design/tone_and_positioning.md) to keep the experience reading as a friends' activity rather than a classroom exercise.

## Who did what

| Member | Contribution |
| --- | --- |
| Dev | Time-jump design: making the passing of years feel significant, and the opening sequence |
| Vim | First prototype build in the repository, setup and flow, instruction rewrites, meeting records |
| Shirish | Five interviews; the no-host semester-long rebuild — course prompts, crew characters, briefing clip, live feedback, timeline reveal |
| Dattatray | Repository, project board and wiki; documentation throughout; repositioning the experience as a friends' activity |
| Dong | Two interviews; Guess Who reveal with end-to-end tests; prototype screenshots and progress records |

## References

- Bluck, S., Alea, N., Habermas, T., & Rubin, D. C. (2005). A tale of three functions. *Social Cognition, 23*(1), 91–117.
- Conway, M. A. (2005). Memory and the self. *Journal of Memory and Language, 53*(4), 594–628.
- Olsson, T., et al. (2020). Technologies for enhancing collocated social interaction. *CSCW, 29*, 29–83. https://doi.org/10.1007/s10606-019-09345-0
- Petrelli, D., & Whittaker, S. (2010). Family memories in the home. *Personal and Ubiquitous Computing, 14*(2), 153–169.
- Wardell, V., & Palombo, D. J. (2024). Stability and malleability of emotional autobiographical memories. *Nature Reviews Psychology, 3*(6), 393–406.