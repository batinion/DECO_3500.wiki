# Design Process Overview
 
*Exported to PDF with the Ethical Considerations page for Week 13.*
 

**Poster:** [link](https://github.com/batinion/DECO_3500/blob/main/design/Team_12_Poster.pdf)
**Promotional material:** [link]
(https://github.com/batinion/DECO_3500/blob/main/design/Promotional-material.pdf)
 
**Prototype:** [Launch Sequence source and run instructions](https://github.com/batinion/DECO_3500/tree/main/prototype/src)
 
**To run it:** Install Node.js 18 or newer. In the `server` folder, run `npm install` then `npm start`. Open the second link it prints in a browser on every laptop taking part. No login: one person taps *Start a crew* and shares the code, link or QR, and everyone else joins. To try it alone, tap "Add 2 simulated crewmates". Selfies and voice notes need the HTTPS link it also prints (accept the warning).
 
**Related:** [Ethical Considerations](Ethical-Considerations)
 
---
 
## Summary
 
People keep memories, but almost always alone. Our interviews found that people only sort through memories when something forces them to, that keepsakes are kept but rarely opened, and that remembering is tied to who we are: *"To keep identity, man. At least that's what I believe."* Every similar product we found seals a capsule that one person writes and one person opens.
 
*Launch Sequence* makes remembering something a group does together. A crew of up to six writes short memories about each other across a semester and seals them. Years later (pretend), the crew flies one shared spaceship to rescue the scattered memories, then opens the capsule together.
 
## Process
 
**From domain to opportunity.** We chose nostalgia and reminiscence, then narrowed to the shared case after eleven interviews by three interviewers, covering 14 areas of enquiry. Six themes came out. Two shaped the design most: *recreative curation* and *deliberately unopened memories*. So people add memories from prompts, not an open upload feed, and the capsule stays sealed on purpose.
 
**First build.** A real-time prototype of the whole ritual: memory stars, sealing, launch, time jump, a colouring puzzle to unlock, and a reveal. It had a shared Mission Control screen.
 
**What testing broke.** Two groups of testers tried it on laptops. The reveal was the best moment. Four things failed. Testers didn't realise the prompts were about their teammates. The host screen felt like leader-and-followers, which one tester said doesn't fit adult friend groups. Collecting everything in one day felt like a classroom exercise, not how group memories build up. And it wasn't clear why colouring a picture unlocks a memory. Our tutor also found the reveal too passive.
 
**What we changed.** We turned the feedback into eleven tasks and rebuilt in parallel. We removed the host screen, so everyone uses the same screen. Memories are now collected across a semester, with prompts tied to each course week. A privacy card shows what you sent, and live notifications tell the crew when a memory lands. Memories can also be photos, sketches, selfies and voice notes.
 
**Finding the right unlock.** This was the hardest part. We tried a Guess Who reveal (memories read out with the name blanked), a rescue flight where each player flew their own ship, and a colour game inspired by dialed.gg. In the colour game, players saw a UQ illustration briefly, then recreated its colours from memory to earn letters for a word puzzle. In a recorded test, players enjoyed it and learned it by playing (*"Oh, I see. I understand it now"*). But letters were uneven (one player got none), the word puzzle needed explaining, and remembering colours was hard for some. We scrapped it.
 
Our final unlock is a **shared spaceship**. The whole crew flies one ship. Its five controls (steering, throttle, altitude, memory pick-up and gun) are shared out between the players. Nobody can fly it alone, so the crew must talk and work together to dodge black holes and asteroids and save every scattered memory. Mistakes only add seconds, and anyone can skip. We tested individual and shared controls with three participants. Shared control was clearly preferred: players kept talking (“left, left, left”, “who has the gun?”), while individual control felt like playing alone with others nearby. Altitude was confusing, and players didn’t always know what to collect or why.
 
**The final experience.** After a short briefing clip, each person picks an astronaut and joins a crew. When everyone has added their memories and taps Ready, the crew launches and a time warp jumps ahead to 2050. Each crewmate presses "Summon the rocket"; the hatch blows and the memories scatter. After the rescue, the capsule opens as swipeable memory cards, with emoji reactions that float up on everyone's screen.
In a full-flow test, testers enjoyed the launch, the 2050 reveal and the shooting game. But they didn’t realise the ship controls were shared, the intro moved too fast or was missed by a few participants, requiring all 3 memory categories felt like too much, and visible authorship felt uncomfortable. Next we will show who holds each control, make categories optional and offer anonymity as an option. 
 
**The theory behind it.** Olsson et al.'s (2020) review of technology for people in the same place finds that doing something together works better than just being made aware of each other. The shared ship is that kind of activity. We also used the course's time-space matrix. Adding memories happens at different times and places, which suits digital media (Hollan & Stornetta, 1992). Opening the capsule happens all at once, which is where the activity works. It also fits Grudin's (1994) point that group tools fail when one person does the work and others only gain: we have no host, and everyone has the same controls.
 
**A tension we kept.** Testers wanted collection across a whole year. We think constant uploading would compete with Instagram and Snapchat, and that short, prompted reflection makes this different. A semester of prompted memories is our middle path.
 
**Ethics.** The capsule holds real memories, faces and voices. We checked the risks with the Ethical Disclaimer canvas. [Ethical Considerations](Ethical-Considerations) shows what we have done, plan to do and are not doing.
 
**Limits.** The prototype runs on a local network and pretends the years pass. Everything is stored on the laptop running the server. Testers raised two problems we designed for but did not build: keeping access over years, and reopening across time zones. We have only tested with small groups.
 
## Who did what
 
| Member | Contribution |
| --- | --- |
| Dev | Time-jump design: making the passing of years feel significant, and the opening sequence |
| Vim | First prototype build, two interviews, setup and flow, instruction rewrites, meeting records |
| Shirish | Five interviews; the no-host semester-long rebuild: course prompts, characters, briefing clip, live feedback, timeline reveal, Poster |
| Dattatray | Repository, project board and wiki; documentation throughout; making the experience feel like a friends' activity |
| Dong | Four interviews; Guess Who reveal with end-to-end tests; prototype screenshots and progress records, Refining WIKI for final documentation |
 
## References
 
- Bluck, S., Alea, N., Habermas, T., & Rubin, D. C. (2005). A tale of three functions. *Social Cognition, 23*(1), 91-117.
- Conway, M. A. (2005). Memory and the self. *Journal of Memory and Language, 53*(4), 594-628.
- Grudin, J. (1994). Groupware and social dynamics: Eight challenges for developers. *Communications of the ACM, 37*(1), 92-105. https://doi.org/10.1145/175222.175230
- Hollan, J., & Stornetta, S. (1992). Beyond being there. *Proc. CHI '92*, 119-125. https://doi.org/10.1145/142750.142769
- Olsson, T., et al. (2020). Technologies for enhancing collocated social interaction. *CSCW, 29*, 29-83. https://doi.org/10.1007/s10606-019-09345-0
- Petrelli, D., & Whittaker, S. (2010). Family memories in the home. *Personal and Ubiquitous Computing, 14*(2), 153-169.
- Wardell, V., & Palombo, D. J. (2024). Stability and malleability of emotional autobiographical memories. *Nature Reviews Psychology, 3*(6), 393-406.
- dialed.gg. *Colour toon game.* Inspiration for the colour game we later scrapped.