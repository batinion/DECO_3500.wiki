# Prototypes and Evaluation

Every prototype we have built, what each tested, and what we learned. Newest last.

---

## v1 — Launch Sequence (Mission Control build)

A real-time multi-device prototype of the full capsule ritual.

| Part | What it is |
| --- | --- |
| **Participant app** | Expo (React Native) — one per person, phone or browser |
| **Mission Control** | Shared web page on a laptop, showing the rocket, launch and reveal |
| **Server** | Node.js + Express + Socket.IO, keeping everyone in sync |

No accounts and no cloud — everyone joins with a session code over one local Wi-Fi network.

### The flow

1. Join with name, server IP and lobby code
2. Wait until all four have joined
3. **Memory stars** — tap stars in a star field; each opens a fill-in-the-blank prompt about another participant, e.g. *"___'s '5 minutes' always meant ___."* At least three
4. Add a sketch or photo
5. Submit — your engine lights up on Mission Control and every phone
6. All submitted → the rocket launches and orbits
7. Each person receives two **mission-key colours**
8. Time-skip — "3 years pass" — the rocket returns to Earth
9. **Unlock puzzle** — the group colours in a submitted photo together, using only their assigned colours
10. **Reveal** — every memory is shown on Mission Control

Screenshots of all ten stages are in [`prototype_versions/prototype-dong/prototype screenshots/`](https://github.com/batinion/DECO_3500/tree/main/prototype_versions/prototype-dong/prototype%20screenshots) — login, memory prompt stars, submission, waiting, launch, flying, time passes, assigned colours, earth landing, guess who, final reveal.

---

## Evaluation — Prototype test 1

Facilitated walkthroughs with two separate groups, run on participants' own phones. Sessions were recorded and transcribed. Group 2 participants: Noah, Ruben and Ed. Both groups independently raised the same problem with instructions, which is what gave us confidence it was real rather than one person's confusion.

### What worked

- It runs smoothly on phones
- Testers liked the sketch feature, the colour scheme, the space theme and the rocket animation
- **The reveal drew the strongest positive reaction** — seeing what everyone wrote about each other
- One tester: *"I think it's sick. I genuinely like it."*

### What failed

**1. The prompts' focus was unclear — our highest-priority fix.**
Testers didn't realise the memory prompts were about their teammates. One began writing about himself.
> "Oh, I like that. But that was unclear. When I opened it, I wasn't sure. Some instruction at the top saying 'focus on other people' would help, so I don't forget."

Confirmed by a second group.

**2. The collaborative puzzle is the weakest part.**
The colour-in puzzle felt too simple. Testers suggested a Gartic Phone-style chain built from the submitted memories — one person draws *"Noah looking at the pickup"*, the next person guesses it, and so on — and pointed to Jackbox Party Pack as a model for social group games.

**3. A leader–follower model doesn't fit adult friend groups.**
> "The master-screen setup suits workshops, hackathons and internships. As you get older, group experiences are rarely leader-follower. They're more mutual. It'd be better to have one shared space rather than someone leading."

We had designed around the exhibition — a big screen with laptops connected — rather than around real use.

**4. One-day capture is limiting.**
> "A lot of group memories build up over a season… My friends and I do a yearly awards night called 'the Oscars'… Something where you add memories throughout the year and get a recap would be great. As a one-day thing, I'd only use it in a classroom setting."

A second tester raised the same point about a two-week road trip.

**5. No live group feedback.**
Testers wanted Kahoot-style instant shared feedback as people submit — for example, highlighting when everyone wrote about the same person — so the group aspect is felt during the activity, not only at the reveal.

**6. Setup and login friction.** Joining via IP address and port confused people, down to "/ versus :". Testers asked who would set up the master screen in real life, and suggested a session with about five unassisted users.

**7. Visual polish.** Testers noted the default component styling looked recognisably AI-generated, which they felt could put people off. Background stars were too dim, and it was unclear whether the rocket was on the ground or already in space.

**8. Long-term access, unresolved.**
> "Three years is a long time. People get hacked. How do you protect access, and how do I keep access? I don't want to lose the memories or miss out."

Their suggestion: periodic reminders and a robust recovery method.

**9. Coordinating the reopening, unresolved.** After three years, members may be in different time zones. Our answer — advance notice and a rotating organiser — is not designed yet.

**10. A use case we hadn't considered.** Testers saw it as an icebreaker for a *new* group, such as a social sports team: the reveal "deconstructs judgement", because people see how others actually perceived them.

### Our counter-position, recorded

Testers pushed for continuous collection. We argued that continuous uploading competes with Instagram and Snapchat, and that simple, prompt-based, bounded reflection is our differentiator. This tension is addressed explicitly in our design process writeup rather than quietly resolved.

---

## Our response plan

We turned the feedback into eleven numbered tasks with an owner each:

| Area | Owner | Tasks |
| --- | --- | --- |
| Setup and flow | Vim | 1. Review and fix the multi-screen model (Mission Control vs. personal devices) · 2. Write clearer instructions throughout, especially for memory submission |
| Memory submission | Shirish | 3. Rework prompts so they're specific to the course · 4. Add more substantial content · 5. Design for memories built up over time, not one sitting |
| Time jump | Dev | 6. Make the passing of time feel more significant · 7. Fix the opening so the rocket starts on Earth, not in space |
| Reveal | Dong | 8. Make the reveal more interactive · 9. Support proper reminiscence, with time and prompts to discuss · 10. Plug in more interactive puzzles |
| Overall feel | Dattatray | 11. Reposition it as a real friends' activity rather than a workshop exercise |

---

## v2a — Guess Who reveal (Dong)

Replaces the passive reveal with a group game on the shared screen.

Every memory whose prompt named a friend becomes a flash card, shuffled and shown one at a time with the name blanked out. The crew discusses and guesses **out loud, together**; the screen reveals who it was really about along with a discussion prompt, then moves to the next card. Free-write entries aren't used as cards but still appear in the final capsule, and if nobody wrote anything guessable the phase is skipped automatically. After the last card the full capsule opens.

Two end-to-end test scripts drive the whole flow over real Socket.IO connections — a full four-person run with twelve guessable cards, and the zero-card edge case — so the server can be checked after any change without four phones.

This addresses response items 8, 9 and 10, and follows Olsson et al. (2020): collective activity rather than passive awareness.

## v2b — No host, semester-long collection (Shirish)

A larger restructure addressing items 1–5.

**No host.** Mission Control is gone. The server serves the app itself, so everyone opens one address on their own phone — no IP fields, no Expo, no leader. Anyone can start a crew and share a code, link or QR; everyone has the same controls. Crews of 2–6, several running at once. Launch, moon, time jump and return now run automatically instead of waiting for host clicks, and the reveal appears on everyone's phone.

**Collecting across the semester.** A new "collecting" stage runs while the rocket sits on the pad. A crew can live for weeks: memories go in one at a time, each tagged with the semester week. Crews persist to disk, so rejoining with the same name puts you back in. Launch happens only when every member taps "I'm ready for launch", which requires at least three memories each — so the same build supports a single sitting *and* a whole semester. Demo tools let us show a semester in minutes.

**Course-specific prompts.** 33 new prompts about DECO life — crits, Miro boards, user testing, studio, the night before a deadline, Merlo coffee, group chats — each tagged start, mid, end or any, so the stars offered fit the current week and skip ones you've already answered.

**More substantial content.** Photos attach to any memory; sketches became their own memory with a caption; a private "My memories" list lets you remove one. The reveal is now a **timeline by week** with awards — most remembered, crew historian, busiest week — and filters for about me, by me, or by person.

**Instructions, addressing the biggest failure.** A four-step "how it works" on the join screen, and a permanent banner on the memory screen: *"These are about your crewmates — not you."*

**Live feedback.** When someone adds a memory, everyone sees a pop-up — "Ed just added a memory about you 👀" — plus a sealed activity feed and a teaser, "🔒 3 memories about you are waiting". This answers the Kahoot request without revealing content.

**Crew characters.** Eight original astronaut characters with three expressions each. Your crew stands around the rocket; when someone drops a memory their character hops, a star flies into the rocket, and the person it's about looks surprised. Ready crewmates cheer. At launch, the crew boards.

**Mission briefing and sound.** Testers couldn't follow the flow from text alone, so a 40-second animated briefing now plays on first open, walking through all six steps with spacecraft audio — radio beeps, ignition, memory chimes, countdown, launch rumble, fanfare — all synthesised in the browser, so there are no audio files.

Screenshots: [`prototype_versions/prototype-shirish/screenshots/`](https://github.com/batinion/DECO_3500/tree/main/prototype_versions/prototype-shirish/screenshots).

---

## Where this leaves us

The two v2 branches were built in parallel and are **not yet merged**. Shirish's version restructures the whole experience but still carries the Miro placeholder for the unlock step; Dong's version has the working Guess Who game but keeps Mission Control. The merge — Shirish's no-host, semester-long structure with Dong's Guess Who reveal dropped into the unlock slot — is our next piece of work, and it is what we intend to demonstrate at the tradeshow.

Still unresolved by design, not oversight: how people keep access over several years, and how a scattered group coordinates the reopening. Both came from testers, and both are being treated as design problems for the final concept rather than implementation details.

---

**Reference:** Olsson, T., Jarusriboonchai, P., Woźniak, P., Paasovaara, S., Väänänen, K., & Lucero, A. (2020). Technologies for enhancing collocated social interaction: Review of design solutions and approaches. *Computer Supported Cooperative Work (CSCW), 29*, 29–83. https://doi.org/10.1007/s10606-019-09345-0