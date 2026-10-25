# Prototypes and Evaluation

Every prototype we have built, from the paper chit activity to the merged build, what each tested, and what we learned. Newest last.

The product is now called *Space-Cap*. It was *Launch Sequence* for most of the semester and still is in the code, so earlier builds below keep that name.

---

## v0: Lo-fi chit activity (paper)

Our first hands-on test, run on paper with classmates before any code was written. It tested whether people would write about each other, and whether a group activity could be the way to unlock what they wrote.

1. Each person took paper chits labelled with a trait, such as *Critical*, *Fashionable* or *Creative*.
2. On each chit they wrote a note about the group member they most associated with that trait.
3. The group then coloured in a line drawing together, traced from a photo of their own water bottles.
4. Only after the colouring were the notes handed over and read.

![Lo-fi chit activity](https://raw.githubusercontent.com/batinion/DECO_3500/main/user-testing/multi-iteration-evidence/04-lofi-testing.png)
*The trait chits (names blurred) and the colour-in drawing, from our Miro board.*

### What worked

- **People wrote openly about each other.** Writing about a person, rather than about yourself, was easy to start.
- **The reveal was the fun part.** Everyone wanted to know what had been written about them, and who had written it.

### What failed

- **The colouring step.** Nobody could see why colouring a drawing should unlock the notes. It was a task in front of the memories, not part of them.

### What it led to

The chits became the fill-in-the-blank prompts about crewmates in v1, and the curiosity about authorship became the Guess Who reveal (v2a). We carried the colouring unlock into v1 anyway, and it failed again in prototype test 1. Full write-up: [user testing, Round 2](https://github.com/batinion/DECO_3500/blob/main/user-testing/README.md#round-2-lo-fi-chit-activity).

---

## v1: Launch Sequence (Mission Control build)

A real-time multi-device prototype of the full capsule ritual.

| Part | What it is |
| --- | --- |
| **Participant app** | Expo (React Native), one per person, phone or browser |
| **Mission Control** | Shared web page on a laptop, showing the rocket, launch and reveal |
| **Server** | Node.js, Express and Socket.IO, keeping everyone in sync |

No accounts and no cloud. Everyone joins with a session code over one local Wi-Fi network.

### The flow

1. Join with name, server IP and lobby code
2. Wait until all four have joined
3. **Memory stars.** Tap stars in a star field; each opens a fill-in-the-blank prompt about another participant, for example *"___'s '5 minutes' always meant ___."* At least three
4. Add a sketch or photo
5. Submit, and your engine lights up on Mission Control and every phone
6. All submitted, so the rocket launches and orbits
7. Each person receives two **mission-key colours**
8. Time-skip, "3 years pass", and the rocket returns to Earth
9. **Unlock puzzle.** The group colours in a submitted photo together, using only their assigned colours
10. **Reveal.** Every memory is shown on Mission Control

Screenshots of all ten stages are in [`prototype/versions/v2a-guess-who/prototype screenshots/`](https://github.com/batinion/DECO_3500/tree/main/prototype/versions/v2a-guess-who/prototype%20screenshots): login, memory prompt stars, submission, waiting, launch, flying, time passes, assigned colours, earth landing, guess who, final reveal.

---

## Evaluation: prototype test 1

Facilitated walkthroughs with two separate groups, run on participants' own phones. Sessions were recorded and transcribed. Group 2 participants: Noah, Ruben and Ed. Both groups independently raised the same problem with instructions, which is what gave us confidence it was real rather than one person's confusion.

### What worked

- It runs smoothly on phones
- Testers liked the sketch feature, the colour scheme, the space theme and the rocket animation
- **The reveal drew the strongest positive reaction**, seeing what everyone wrote about each other
- One tester: *"I think it's sick. I genuinely like it."*

### What failed

**1. The prompts' focus was unclear, our highest-priority fix.**
Testers didn't realise the memory prompts were about their teammates. One began writing about himself.
> "Oh, I like that. But that was unclear. When I opened it, I wasn't sure. Some instruction at the top saying 'focus on other people' would help, so I don't forget."

Confirmed by a second group.

**2. The collaborative puzzle is the weakest part.**
The colour-in puzzle felt too simple. Testers suggested a Gartic Phone-style chain built from the submitted memories, where one person draws *"Noah looking at the pickup"* and the next person guesses it, and pointed to Jackbox Party Pack as a model for social group games.

**3. A leader and follower model doesn't fit adult friend groups.**
> "The master-screen setup suits workshops, hackathons and internships. As you get older, group experiences are rarely leader-follower. They're more mutual. It'd be better to have one shared space rather than someone leading."

We had designed around the exhibition, a big screen with laptops connected, rather than around real use.

**4. One-day capture is limiting.**
> "A lot of group memories build up over a season... My friends and I do a yearly awards night called 'the Oscars'... Something where you add memories throughout the year and get a recap would be great. As a one-day thing, I'd only use it in a classroom setting."

A second tester raised the same point about a two-week road trip.

**5. No live group feedback.**
Testers wanted Kahoot-style instant shared feedback as people submit, for example highlighting when everyone wrote about the same person, so the group aspect is felt during the activity and not only at the reveal.

**6. Setup and login friction.** Joining via IP address and port confused people, down to "/ versus :". Testers asked who would set up the master screen in real life, and suggested a session with about five unassisted users.

**7. Visual polish.** Testers noted the default component styling looked recognisably AI-generated, which they felt could put people off. Background stars were too dim, and it was unclear whether the rocket was on the ground or already in space.

**8. Long-term access, unresolved.**
> "Three years is a long time. People get hacked. How do you protect access, and how do I keep access? I don't want to lose the memories or miss out."

Their suggestion: periodic reminders and a reliable way to recover access.

**9. Coordinating the reopening, unresolved.** After the time jump, members may be in different time zones. Our answer, advance notice and a rotating organiser, is not designed yet.

**10. A use case we hadn't considered.** Testers saw it as an icebreaker for a *new* group, such as a social sports team: the reveal "deconstructs judgement", because people see how others actually perceived them.

### Our counter-position, recorded

Testers pushed for continuous collection. We argued that continuous uploading competes with Instagram and Snapchat, and that simple, prompt-based, bounded reflection is our differentiator. This tension is addressed explicitly in our design process writeup rather than quietly resolved.

---

## Our response plan

We turned the feedback into eleven numbered tasks with an owner each:

| Area | Owner | Tasks |
| --- | --- | --- |
| Setup and flow | Vim | 1. Review and fix the multi-screen model (Mission Control against personal devices) · 2. Write clearer instructions throughout, especially for memory submission |
| Memory submission | Shirish | 3. Rework prompts so they're specific to the course · 4. Add more substantial content · 5. Design for memories built up over time, not one sitting |
| Time jump | Dev | 6. Make the passing of time feel more significant · 7. Fix the opening so the rocket starts on Earth, not in space |
| Reveal | Dong | 8. Make the reveal more interactive · 9. Support proper reminiscence, with time and prompts to discuss · 10. Plug in more interactive puzzles |
| Overall feel | Dattatray | 11. Reposition it as a real friends' activity rather than a workshop exercise |

---

## v2a: Guess Who reveal (Dong)

Replaces the passive reveal with a group game on the shared screen.

Every memory whose prompt named a friend becomes a flash card, shuffled and shown one at a time with the name blanked out. The crew discusses and guesses **out loud, together**; the screen reveals who it was really about along with a discussion prompt, then moves to the next card. Free-write entries aren't used as cards but still appear in the final capsule, and if nobody wrote anything guessable the phase is skipped automatically. After the last card the full capsule opens.

Two end-to-end test scripts drive the whole flow over real Socket.IO connections, a full four-person run with twelve guessable cards and the zero-card edge case, so the server can be checked after any change without four phones.

This addresses response items 8, 9 and 10, and follows Olsson et al. (2020): collective activity rather than passive awareness.

## v2b: no host, semester-long collection (Shirish)

A larger restructure addressing items 1 to 5.

**No host.** Mission Control is gone. The server serves the app itself, so everyone opens one address on their own phone, with no IP fields, no Expo and no leader. Anyone can start a crew and share a code, link or QR, and everyone has the same controls. Crews of two to six, several running at once. Launch, moon, time jump and return now run automatically instead of waiting for host clicks, and the reveal appears on everyone's phone.

**Collecting across the semester.** A new "collecting" stage runs while the rocket sits on the pad. A crew can live for weeks: memories go in one at a time, each tagged with the semester week. Crews persist to disk, so rejoining with the same name puts you back in. Launch happens only when every member taps "I'm ready for launch", which requires at least three memories each, so the same build supports a single sitting *and* a whole semester. Demo tools let us show a semester in minutes.

**Course-specific prompts.** 33 new prompts about DECO life, covering crits, Miro boards, user testing, studio, the night before a deadline, Merlo coffee and group chats, each tagged start, mid, end or any, so the stars offered fit the current week and skip ones you've already answered.

**More substantial content.** Photos attach to any memory; sketches became their own memory with a caption; a private "My memories" list lets you remove one. The reveal is now a **timeline by week** with awards for most remembered, crew historian and busiest week, and filters for about me, by me, or by person.

**Instructions, addressing the biggest failure.** A four-step "how it works" on the join screen, and a permanent banner on the memory screen: *"These are about your crewmates, not you."*

**Live feedback.** When someone adds a memory, everyone sees a pop-up reading "Ed just added a memory about you", plus a sealed activity feed and a teaser, "3 memories about you are waiting". This answers the Kahoot request without revealing content.

**Crew characters.** Eight original astronaut characters with three expressions each. Your crew stands around the rocket; when someone drops a memory their character hops, a star flies into the rocket, and the person it's about looks surprised. Ready crewmates cheer. At launch, the crew boards.

**Mission briefing and sound.** Testers couldn't follow the flow from text alone, so a 40-second animated briefing now plays on first open, walking through all six steps with spacecraft audio: radio beeps, ignition, memory chimes, countdown, launch rumble and fanfare, all synthesised in the browser, so there are no audio files.

Screenshots: [`prototype/versions/v2b-no-host-semester/screenshots/`](https://github.com/batinion/DECO_3500/tree/main/prototype/versions/v2b-no-host-semester/screenshots).

---

## Choosing an unlock: three versions tested against each other

Test 1 told us the colour-in puzzle had to go, but not what should replace it. Guess Who (v2a) was one answer, and it ended up inside the reveal rather than as the unlock. For the unlock itself, rather than argue it out, we built three versions and tested them side by side in prototype test 2.

| Version | What the crew does | Where it came from |
| --- | --- | --- |
| **Colour restore** | Players see a UQ illustration briefly, then recreate its colours from memory to earn letters for a word puzzle | Inspired by dialed.gg |
| **Rescue flight, individual ships** | Each player flies their own ship and collects memories | Built after test 1 as a more active unlock |
| **Rescue flight, one shared ship** | The crew flies one ship, with its five controls split between them | The same flight, rebuilt so nobody can fly alone |

The colour game is the clearest example of why we tested instead of deciding. It was enjoyable, and players learned it by playing: one said *"Oh, I see. I understand it now"* partway through a recorded session. But the letters it awarded were uneven, and one player earned none at all while others earned three. On the rating that matters most for this project, whether the crew had to work together, it scored lowest of the three. We scrapped it.

---

## v3: the merged build

The two v2 branches are now merged, with the shared spaceship added as the unlock. This is the build demonstrated at the tradeshow.

**Base structure.** Shirish's no-host, semester-long version, so there is one address, no Expo and no leader. The crew code, link and QR appear on screen, and a side panel shows who is ready and who is still writing.

**Collecting.** Memory capsules float above the rocket and fill one at a time, each tagged to a course week. A crew can be any size up to six. After sealing, a privacy card lists exactly what each person sent and offers to take it back out.

**Richer memories.** Memories can now be written answers, photos, sketches, selfies or voice notes of up to sixty seconds.

**The time jump.** A countdown, liftoff and time warp are followed by a sequence on Earth that moves through 2032, 2040 and 2050, ending on the line *"It's time to reunite with old friends from DECO3500"*. The build states on screen that the Earth sequence stands in for 24 years passing.

**The unlock: one shared ship.** The cargo hatch blows on the way home and the memories scatter. The crew flies a single ship together, with steering, throttle, altitude, memory pick-up and the gun shared out between them, past black holes and asteroids until every memory is recovered. Mistakes add seconds rather than ending the run, and any player can skip the activity for the whole crew.

**The reveal.** Dong's Guess Who is folded in rather than kept as a separate phase. The capsule opens as a wall of every memory, colour-coded by author, with filters for everything, photos and sketches, about me, by me, and by person. Tapping a memory opens it and invites the crew to guess who wrote it. Reactions float up on every screen at once, so the crew reacts together rather than reading in silence.

---

## Evaluation: prototype test 2

Two facilitated sessions on 13 and 15 October 2026 with nine participants in total, testing the merged build and comparing the three unlock candidates directly.

### Method

The round was designed around five assumptions, each with a pass or fail criterion written down before testing so we were not arguing about the result afterwards.

| | Assumption under test |
| --- | --- |
| **A1** | People add memories because they want to, not because the app requires it |
| **A2** | The prompts make it obvious you are writing about your crewmates |
| **A3** | The unlock activity genuinely requires the crew to work together |
| **A4** | The reveal is worth the wait |
| **A5** | The social and mobile framing matters: reciprocity between crewmates, balanced contribution, and whether a personal phone beats one shared screen |

Sessions ran in two formats so we did not have to hold one group for more than an hour. Nine participants took part in three crews of three over two days (13 and 15 October). Two crews ran the full experience end to end. The third ran the activities only, with sample memories, so the unlock candidates could be compared without the story around them. Participants rated sixteen statements on a five-point scale on their own phones, gave one word for how each activity felt, and answered open debrief questions. A second person took observation notes in each session, since the facilitator cannot run the session and record at the same time.

### The unlock, compared

| Activity | Responses | "I knew what I was supposed to do" | "We had to work together to finish it" | One-word answers |
| --- | --- | --- | --- | --- |
| **One shared ship** | 4 | **4.5** | **4.5** | Cooperation, Fun, Fun, Fun but confusing |
| Individual ships | 3 | 3.0 | 4.3 | Wholesome, Fun, "I love it, its fun" |
| Colour restore | 2 | 4.5 | 3.0 | Nostalgic, "fun!" |

Ratings are means out of 5, and each activity had only two to four raters. The shared ship led on working together and tied the colour game on knowing what to do. Three of its four ratings came from the activities-only crew, who played it cold; the one person who played it after the full story rated both statements 3. The talk during play, and the tradeshow, are what settled it. Two further results are worth stating plainly rather than summarising away.

The colour game was the easiest to understand and the least collaborative. That combination is exactly what Olsson et al. (2020) would predict matters least for people in the same room, and it is why comprehension alone was never going to be our deciding measure.

Individual ships scored lowest on comprehension, not highest as we expected. Each player assumed they were flying alone, so there was nothing to coordinate and nothing to work out. Sharing the controls made the activity clearer, not harder.

### Assumptions, judged

**A3, collaboration: met, for the shared ship only.** It averaged 4.5 on both measures, with the caveat above, and produced the word "Cooperation" unprompted. It also produced "Fun but confusing" from the same activity, which is the honest version of this result. Participants did not realise the five controls were split between them. One who held only the gun kept looking for the other players to do the flying.

**A4, the reveal: met on the measure that matters.** Among participants who wrote their own memories, "I learnt something about how my crewmates see me" scored 4.3, the highest result in the round. "Opening it was worth the wait" was softer at 3.3. The reveal has now been the strongest moment in both rounds of testing, on two different builds.

**A2, prompt focus: improved, not solved.** "I knew straight away who the memories were meant to be about" scored 3.8 among those who wrote memories, against the banner and briefing clip we added after test 1. One participant still rated it 2, so the fix helped without finishing the job.

**A1, unprompted contribution: not met.** "If this crew were real, I would add something next week without a reminder" had a median of 3 (mean 3.2), and "I wanted to add more memories than I had to" averaged 3.3. This is the weakest result in the round and it sits underneath our main claim to difference from Instagram and Snapchat. We are reporting it rather than working around it.

**A5, social and mobile framing: mixed.** "Having this on my own phone, rather than the group sharing one screen, made it better" averaged 3.5 (median 4), which supports the no-host decision. "Doing this on a phone felt natural rather than awkward" scored 2.7, the lowest figure in the entire dataset.

### What the numbers can and cannot carry

Nine participants across three sessions is directional, not conclusive, and three points of hygiene belong on the record.

Participants in the activities-only session never wrote memories, so their answers to the writing questions are not applicable and were recorded as the lowest value. Those responses are excluded from A1 and A2 rather than averaged in, which would have dragged both down for no reason.

One participant in that session rated the activity 5 of 5 but gave the lowest rating to every other statement, including statements that contradict each other. Because the writing, reveal and phone statements are reported only for the six people who ran the full experience, that response does not affect them.

Participant identifiers were recorded inconsistently between sessions, so we cannot reliably tell whether anyone took part twice.

### What participants told us

**Joining.** Simulated crewmates appeared in the crew automatically, the crew showed as full, and a real participant could not join until the session was restarted. Sharing the crew code by reading it aloud was awkward, with participants spelling it out letter by letter. The briefing text scrolled faster than people could read, and the pause control was too small to notice.

**Collecting.** Arriving to a screen of capsules was confusing, and participants could not tell which were theirs to fill and which were already done. The completion tick was not understood at first. Clicking was too sensitive, memories could not be edited once submitted, and capsules could not be rearranged. The task checklist was too small to notice until someone pointed it out; participants suggested making it larger, moving it to the right, and framing it as a mission with levels. Requiring all three memory categories felt like too much, since group dynamics vary and some people have only one memory worth writing. Participants asked for an option not to upload at all, for voice recording instead of typing, and for a camera so a group could take a selfie together in the moment, such as at the last class. Several wanted to keep adding memories after launch, building a timeline over time rather than closing the capsule in one batch.

**Privacy.** One participant expected the memories to be anonymous, and found that notifications and visible authorship revealed who wrote what about whom, which felt uncomfortable for personal content. They asked for anonymity as an option rather than the default. We noted in the session that optional anonymity carries its own risk, since it removes accountability for unkind entries. Participants also raised consent for photographs of people who had not agreed to appear, and worry about uploading something inappropriate by accident.

**Long-term trust.** Participants asked how access survives years of forgotten logins and possible breaches, and whether the service would still exist in 2050. One asked what happens when the design requires everyone present to unlock and a crew member is unavailable or has died. We treat that as a memorialisation question, closer to how existing platforms handle memorialised accounts than to a bug.

**The shared ship.** Beyond the control-visibility problem above, participants asked to see who holds which control, for example labelling a control with the name of the person holding it, so they know who to talk to. Reaction effects appeared on the host screen but did not propagate to the other devices.

**What they liked.** Participants said it was fun once they understood the whole flow. The rocket launch, the year and time reveal, and the rescue game drew the strongest positive reactions.

---

## Evaluation: the tradeshow

Week 12 studio sessions, 20 and 22 October 2026. Six teams came through the stall, roughly twelve to fifteen classmates, plus teaching staff. Attendance was required and each group sent two members, so visitors arrived without having chosen us and mostly without knowing the concept.

This was a demonstration rather than a controlled session. It is weaker evidence than test 2 on anything measurable, and stronger on things a booked session cannot reach: strangers, no recruitment, no script, and a room full of other people.

### What held up

The shared ship worked. Crews played it, enjoyed it, and coordinated during play without being prompted. It also did the job it was designed for rather than merely being a game. Visitors described the experience as classmates coming back together to relive a period they had shared, which is the reminiscence the concept exists to produce.

The simulated-crewmate fault from test 2 did not recur. It was gated before the stall opened.

Visitors wrote about each other rather than about classmates who were not there, which was our main ethical worry going in and is recorded as U9. Some teams wrote about the team's shared experience rather than about individuals, which we had not anticipated and which the prompts do not currently support directly.

Teaching staff were satisfied with the experience. Their response was strongest when the whole process was explained end to end, including how we tested, what the evaluation found and what we changed in the build because of it, rather than when the prototype was demonstrated on its own.

### What the tradeshow exposed

**The shared controls worked because we told them.** Before each run we explained that the five controls were split between the crew and that they would have to talk to each other. With that one sentence, the confusion recorded in test 2 did not appear. The briefing fixed it; the interface still does not. R15 asks that someone outside the team can use the prototype unassisted, and on this evidence the unlock still cannot be. Naming each control on screen with its holder remains the outstanding fix.

**Writing in the same room destroys the reveal.** This is the most significant thing we learned at the stall, and we did not anticipate it. Visitors filled in prompts while sitting beside the people the prompts were about. Given *"XYZ's favourite song is ___"*, one participant turned to his partner and asked her. When that memory appeared in the reveal, it held nothing for her.

Our design assumes that collecting happens apart and opening happens together. That separation is the point. It is why the capsule seals, why the wait matters, and it is the time-space split the whole design rests on (Hollan and Stornetta, 1992). Collapsing both halves into one room removes the asymmetry that makes the reveal worth anything, and the prototype has no defence against it, because we never imagined the two phases happening at the same table.

This is a boundary condition rather than a defect. In the intended use, a semester of memories written privately on your own phone, it does not arise. But it tells us something the booked sessions could not: the value sits in the separation, not in the content, and anything that shortens the gap takes the payoff with it.

**Facilitation shaped what visitors took away.** With groups queuing, one facilitator moved visitors through the flow rather than explaining why memories are sealed, why the crew launches, and why there is an activity before the capsule opens. Visitors then engaged with the rescue game as a game and paid less attention to what it was in aid of. They enjoyed it, but enjoying the activity is not the same as understanding the ritual. Two things follow. The concept needs its framing to land, and a busy stall is a poor place to deliver it. And our tradeshow evidence is weighted towards the mechanics and away from the meaning, which should be read into everything above.

---

## Where this leaves us

The merged build is complete and was demonstrated at the tradeshow. The shared ship replaced the colour game on the evidence above, and Guess Who now sits inside the reveal rather than beside it.

Four things are clear and unfinished.

The shared ship works as coordination design and still fails as communication. Every measure says the crew cooperates. In test 2, where nobody explained the controls, participants did not know why. At the tradeshow, where we did explain them, the confusion vanished. That is the clearest possible evidence that the gap is in the interface rather than the mechanic. Naming each control on screen with its holder is the smallest change that would close it, and it is the first thing we would build next.

The reveal depends on a separation we cannot enforce. The tradeshow showed people writing beside the person they were writing about, and the surprise disappearing before the capsule ever opened. The concept assumes a gap between collecting and opening that the intended use provides for free and a public demonstration removes entirely. Protecting that gap, rather than assuming it, is a design problem we have not addressed.

Unprompted contribution across a semester is our weakest evidence and our strongest claim. We have argued since test 1 that bounded, prompted reflection is what separates this from a feed. A1 did not support it, and a longer study with a real cohort over a real semester is the only way to settle it. A single session cannot test a habit.

Anonymity is a genuine design tension rather than a missing feature. One participant wanted it, and optional anonymity would remove the accountability that keeps the reveal kind. This is recorded on the [[Ethical Considerations|Ethical-Considerations]] page alongside the risks it touches rather than resolved here.

Still unresolved by design and not by oversight: how people keep access over years, and how a scattered group coordinates the reopening. Both came from testers in both rounds, and both are treated as design problems for the concept rather than implementation details for the prototype.

---

**Reference:** Olsson, T., Jarusriboonchai, P., Woźniak, P., Paasovaara, S., Väänänen, K., & Lucero, A. (2020). Technologies for enhancing collocated social interaction: Review of design solutions and approaches. *Computer Supported Cooperative Work (CSCW), 29*, 29-83. https://doi.org/10.1007/s10606-019-09345-0
