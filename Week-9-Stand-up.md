# Week 9 Stand-up — Team NO_PARKING(!)

**Present:** Dev, Vim, Shirish, Dattatray, Dong

---

## Where we are

**Launch Sequence** is a group time-capsule ritual for a circle of friends at the end of something shared. Each person uses their own phone to write short fill-in-the-blank memories *about the others*; the crew's rocket fills as memories go in. When everyone is ready the capsule launches, time jumps forward, and the crew opens it together.

**What has changed since the proposal**

- Built a working multi-device prototype of the full ritual
- Tested it with two separate groups and took tutor feedback
- Turned that feedback into eleven owned tasks, and rebuilt in two parallel branches — which we are now merging

---

## User research findings

Detail: [[Research Findings|Research-Findings]]

**Ten semi-structured interviews** across four interviewers, spanning ages 20s to 60+ and Australian, Indian and American participants, against 14 defined areas.

| Finding | What it changed |
| --- | --- |
| **Recreative curation** — people only sort memories when forced | Prompt-led contribution with a small minimum, rather than an open upload feed |
| **Deliberately unopened memories** — keeping and revisiting are different needs | The capsule seals deliberately; the wait is the point |
| **Memory is identity** — *"To keep identity, man"* | Memories are written about each other, so the capsule reflects how the group saw you |
| **Physical keepsakes are kept but rarely opened** — *"every six months or 12 months"* | The reveal needs an occasion, not an inbox |
| **Looking back changes the memory** — *"It did teach me about how naive I was"* | The reveal gives time to discuss, not just display |
| **Place-triggered recall** | Not yet used — a candidate for the reopening moment |

---

## Experience requirements

17 requirements, each traced to evidence: [[Requirements]]

The ones driving the current build: no host and no leader (R1); everyone must contribute before sealing (R2); the interface must keep saying the memories are about *other people* (R3); live shared feedback during the activity (R4); collection across a semester (R6); a genuinely collaborative unlock (R9); and joining with no IP addresses (R14).

---

## Early prototypes

**v1 — Launch Sequence, Mission Control build.** Expo app per person plus a shared screen, real-time over Socket.IO. Full flow from joining through sealing, launch, time jump, puzzle and reveal. Ten stages captured in [screenshots](https://github.com/batinion/DECO_3500/tree/main/prototype_versions/prototype-dong/prototype%20screenshots).

**v2a — Guess Who reveal.** Each memory becomes a flash card with the name blanked; the crew guesses out loud together before each reveal. Covered by two end-to-end test scripts.

**v2b — No-host, semester-long build.** One shared web app with no Mission Control, memories collected week by week across a semester, 33 course-specific prompts, eight crew characters, a 40-second animated briefing with synthesised spacecraft audio, and a reveal laid out as a timeline with awards.

---

## Evaluation findings

**Prototype test 1** — facilitated walkthroughs with two separate groups on their own phones, recorded and transcribed.

**Strongest signal:** the reveal. Seeing what everyone wrote about each other drew the best reaction of the session. *"I think it's sick. I genuinely like it."*

**Most urgent failure:** testers didn't realise the prompts were about their teammates — one started writing about himself — and a second group said the same.

**Structural failure:** *"As you get older, group experiences are rarely leader-follower. They're more mutual."* Our host/Mission Control model existed only because of the exhibition setup.

**Scope failure:** *"A lot of group memories build up over a season… As a one-day thing, I'd only use it in a classroom setting."*

Also: the colour-in puzzle was too simple (testers suggested Gartic Phone and Jackbox as models), joining by IP and port confused people, testers wanted Kahoot-style live feedback during submission, and the default styling read as AI-generated.

Full detail, including the two unresolved problems testers raised — long-term access and coordinating a reopening years later — is on [[Prototypes and Evaluation|Prototypes-and-Evaluation]].

---

## Functional prototype progress

| Working | Simulated | Next |
| --- | --- | --- |
| No-host join by link or QR, crews of 2–6 | The years passing (time jump animation) | Merge the two v2 branches |
| Memory collection across weeks, persisted to disk | The unlock step in Shirish's branch (still a Miro placeholder) | Drop Guess Who into the unlock slot |
| 33 course-specific prompts, week-aware | | Replace or extend the puzzle with a Gartic-style option |
| Live "someone added a memory about you" notifications | | Design long-term access and reopening coordination |
| Crew characters, briefing clip, synthesised audio | | Third round of testing before the tradeshow |
| Guess Who flash-card reveal (Dong's branch) | | |
| Timeline reveal with awards and filters | | |

---

## Issues and changes

- **The two v2 branches aren't merged.** Shirish's restructures the experience; Dong's has the working reveal game. Merging them is the critical path.
- **Two tester questions remain unanswered by design** — how people keep access over years, and how a scattered group coordinates reopening. We are treating both as design problems, not implementation details.
- **An open tension we have chosen to keep.** Testers want continuous collection; we argue that competes with Instagram and Snapchat, and that bounded prompt-based reflection is our differentiator. The semester-long prompted collection is our attempt at a middle path, and it needs testing.
- **Local Wi-Fi only**, so the tradeshow needs our own hotspot.

---

## Who did what

| Member | Since the proposal | Next |
| --- | --- | --- |
| **Dev** | Time-jump area owner — making the passing of time feel significant, and fixing the opening so the rocket starts on Earth rather than in space | Time-jump work in the merged build |
| **Vim** | Built the prototype into the repo and applied the first round of feedback; owns setup and flow — reviewing the multi-screen model and rewriting instructions; set up Teams recording and transcription for meeting records | Flow and instruction work in the merged build |
| **Shirish** | Ran five interviews (60+, late 20s, early 20s, 50, 34); built the no-host, semester-long version — course prompts, crew characters, briefing clip, live feedback, timeline reveal | Merging his branch with the Guess Who reveal |
| **Dattatray** | Set up the repository, README, contributing guide, issue templates, project board and this wiki; owns overall feel — repositioning it as a real friends' activity rather than a workshop exercise | Documentation, ethics page, Week 13 submission |
| **Dong** | Ran two interviews; built and documented the Guess Who reveal with end-to-end tests; captured the prototype screenshots; wrote the prototype progress record | Reveal and puzzle work; third testing round |

---

## Next steps

| Action | Owner | Due |
| --- | --- | --- |
| Merge the no-host build with the Guess Who reveal | Shirish, Dong | Wk 10 |
| Replace or extend the unlock puzzle, Gartic-style option | Dong | Wk 10 |
| Design long-term access and reopening coordination | Dev | Wk 10–11 |
| Third round of user testing on the merged build | Shirish, Dong | Wk 11 |
| Custom component styling so it no longer reads as default output | Vim | Wk 11 |
| Ethical Considerations page | Dattatray | Wk 11 |
| Tradeshow poster (A2) and pitch | Vim | Wk 11–12 |
| Tradeshow network setup on our own hotspot | Dong | Wk 11 |