# Design Process Overview
 
*Finalised and exported to PDF with the Ethical Considerations page for the Week 13 submission.*
 
**Poster and promotional material:** [add link when ready]
 
**Prototype:** [Launch Sequence source and run instructions](https://github.com/batinion/DECO_3500/tree/main/prototype/src)
 
**To run it:** install Node.js 18 or newer, then in the `server` folder run `npm install` and `npm start`. Open the "Phones on same Wi-Fi" link it prints on every phone or laptop. There is no login: one person taps *Start a crew* and shares the code, link or QR, and everyone joins on their own device. To try it alone, tap "Add 2 simulated crewmates". Selfies and voice notes need the HTTPS link it also prints (accept the one-time browser warning).
 
**Related:** [Ethical Considerations](Ethical-Considerations)
 
---
 
## Summary
 
People preserve memories constantly, but almost always alone. Our interviews found that curation only happens when something forces it, that physical keepsakes are kept but rarely opened, and that remembering is tied to identity: *"To keep identity, man. At least that's what I believe."* Every comparable product on the market seals a capsule that one person writes and one person opens.
 
*Launch Sequence* makes remembering something a group does together. A crew of up to six writes short prompted memories about each other across a semester and seals them. Years later (simulated) the crew has to bring the memories back together: they fly one shared spaceship to rescue the scattered memories, then open the capsule together.
 
![The final flow: dropping a memory capsule onto the rocket](screenshots/full-game-flow/09-memory-capsules-board.jpg)
 
## Process
 
**Domain to opportunity.** We chose nostalgia and reminiscence, then narrowed to the shared case after ten interviews across four interviewers and 14 defined areas of enquiry. Six themes came out, of which *recreative curation* and *deliberately unopened memories* shaped the design most directly: contribution is prompt-led and bounded rather than an upload feed, and the capsule stays sealed on purpose.
 
**First build.** A real-time multi-device prototype of the whole ritual (memory stars, sealing, launch, time jump, a colouring puzzle to unlock, reveal) with a shared Mission Control screen.
 
**What testing broke.** Two tester groups walked through it on their own phones. The reveal was the strongest moment of the session. Four things failed: testers didn't realise the prompts were about their teammates; the host and Mission Control model read as leader-and-followers, which one tester said doesn't match adult friend groups; one-day capture felt like a classroom exercise rather than how group memories actually accumulate; and it wasn't clear why colouring a picture should unlock a memory. Our tutor separately found the reveal too passive.
 
**What we changed.** We turned the feedback into eleven owned tasks and rebuilt in parallel. The host screen was removed so everyone runs the same interface. Memory collection was stretched across a semester with week-tagged, course-specific prompts. Instructions became permanent on screen, a privacy card now shows what you sent and where it goes, and live notifications tell the crew when a memory lands. Capsules grew beyond text to photos, sketches, selfies and voice notes.
 
**Finding the right unlock.** The unlock was the hardest part to get right, so we tried several activities. One was a Guess Who reveal, with memories read out, the name blanked and the crew guessing together. Another was a rescue flight where each phone flew its own ship. A third was a colour-restore game, inspired by dialed.gg, where players saw a UQ illustration briefly and recreated its colours from memory, earning letters for a word puzzle. In a recorded test of the colour game, players enjoyed it and learned it by playing (*"Oh, I see. I understand it now"*). But letters were handed out unevenly (one player got none), the word puzzle needed explaining, and some players found memorising colours hard. We scrapped it.
 
The final unlock is a **shared spaceship**. The whole crew flies one ship, and its five controls (steering, throttle, altitude, memory pick-up and gun) are dealt out among the players. Nobody can fly it alone, so the crew has to talk and coordinate to dodge black holes and asteroids and save every scattered memory. Mistakes only add seconds, and anyone can skip. [Add the result of your latest test of the shared ship here.]
 
![The shared ship: five controls split across the crew](screenshots/full-game-flow/38-rescue-how-to-fly-and-controls.jpg)
 
**The final experience.** After a short briefing clip, each person picks an astronaut and joins a crew. Over the semester they drop in memories. When everyone taps Ready, the crew boards and launches, and a time warp counts from day 1 to day 1,095. Each crewmate then presses "Summon the rocket", the cargo hatch blows and the memories scatter. After the rescue flight the capsule opens as a swipeable set of memory cards, with emoji reactions that float up on every crewmate's screen.
 
![The opened capsule](screenshots/full-game-flow/44-capsule-open-first-memory.jpg)
 
**The theory behind it.** Olsson et al.'s (2020) review of collocated social interaction technologies finds that engaging people in a collective activity is more effective than simply increasing their awareness of one another. The static reveal was awareness; the shared ship is activity. We also used the course's time-space (groupware) matrix as our framework. Collecting is asynchronous and distributed, which suits digital media: anyone can add a memory at any time (Hollan & Stornetta, 1992). Opening is synchronous, with the whole crew at once, and that is where the activity does its work. It also fits Grudin's (1994) point that group tools fail when one person does the work and others only benefit. There is no host, and every member has the same controls.
 
**A tension we kept rather than resolved.** Testers wanted continuous collection across a year. We hold that continuous uploading competes with Instagram and Snapchat, and that bounded, prompt-based reflection is what makes this different. Semester-long *prompted* collection is our middle path.
 
**Ethics.** Because the capsule holds real memories, faces and voices about real people, we assessed the risks with the Ethical Disclaimer canvas. [Ethical Considerations](Ethical-Considerations) sets out what we have done, what we plan to do before the tradeshow and what we are not doing.
 
**Limitations.** The prototype runs on a local network and simulates the years of waiting. Everything is stored on the laptop running the server. Two problems testers raised, keeping access over several years and coordinating a reopening across time zones, are designed for but not built. Our testing has been with small groups of classmates.
 
We wrote a [tone and positioning note](https://github.com/batinion/DECO_3500/blob/main/design/tone_and_positioning.md) to keep the experience reading as a friends' activity rather than a classroom exercise.
 
## Who did what
 
| Member | Contribution |
| --- | --- |
| Dev | Time-jump design: making the passing of years feel significant, and the opening sequence |
| Vim | First prototype build in the repository, setup and flow, instruction rewrites, meeting records |
| Shirish | Five interviews; the no-host semester-long rebuild: course prompts, crew characters, briefing clip, live feedback, timeline reveal |
| Dattatray | Repository, project board and wiki; documentation throughout; repositioning the experience as a friends' activity |
| Dong | Four interviews; Guess Who reveal with end-to-end tests; prototype screenshots and progress records | Refining WIKI for final submission, Finalise documentation for end report |
 
## References
 
- Bluck, S., Alea, N., Habermas, T., & Rubin, D. C. (2005). A tale of three functions. *Social Cognition, 23*(1), 91-117.
- Conway, M. A. (2005). Memory and the self. *Journal of Memory and Language, 53*(4), 594-628.
- Grudin, J. (1994). Groupware and social dynamics: Eight challenges for developers. *Communications of the ACM, 37*(1), 92-105. https://doi.org/10.1145/175222.175230
- Hollan, J., & Stornetta, S. (1992). Beyond being there. *Proc. CHI '92*, 119-125. https://doi.org/10.1145/142750.142769
- Olsson, T., et al. (2020). Technologies for enhancing collocated social interaction. *CSCW, 29*, 29-83. https://doi.org/10.1007/s10606-019-09345-0
- Petrelli, D., & Whittaker, S. (2010). Family memories in the home. *Personal and Ubiquitous Computing, 14*(2), 153-169.
- Wardell, V., & Palombo, D. J. (2024). Stability and malleability of emotional autobiographical memories. *Nature Reviews Psychology, 3*(6), 393-406.
- dialed.gg. *Colour toon game.* Inspiration for the colour-restore activity we later scrapped.
