# Ethical Considerations

Structured with the **Ethical Disclaimer** canvas from [ethicsfordesigners.com](https://www.ethicsfordesigners.com/ethical-disclaimer). The canvas is a living document, so this page is revisited after each round of testing and before the tradeshow.

Our tutor flagged specifically that protection, ethics, privacy and data handling need to be well justified for this project — not a box-ticking section.

---

## 1. Current situation

Friend groups at the end of something shared scatter with their memories spread across personal camera rolls and group chats. Existing time-capsule products are built for one person writing to their future self.

*Launch Sequence* is a group ritual: a crew writes short memories **about each other**, seals them together, and reopens them together years later.

## 2. Stakeholders

| Stakeholder | How they are affected |
| --- | --- |
| **Crew members as writers** | Want a meaningful way to mark the end of something shared |
| **Crew members as subjects** | Every memory is written *about* someone else in the crew. They didn't choose what is said about them, and it is revealed to the whole group |
| **People in uploaded photos** | May not be in the crew, and have not agreed to be included |
| **Whoever runs the server** | Their machine holds every crew's memories and photos |
| **Test participants and tradeshow visitors** | Give us real memories about real friends |
| **The team as researchers** | Responsible for consent, de-identification and safe storage |

## 3. Design intentions

To strengthen a small group of friends by having them remember each other together, at a point when they are about to scatter, and to give them a reason to come back together later.

Not intended for strangers, for large groups, for groups in unresolved conflict, or anywhere memories could be used against someone.

## 4. Unethical scenarios

| # | Scenario | Who is affected | Where it comes from |
| --- | --- | --- | --- |
| U1 | **A private disclosure is exposed to the group.** Someone writes a confession about a friend, which then appears in the reveal with that friend's name on it | Subjects | The prompt *"I never told ___ this but ___"* |
| U2 | **A joke lands badly.** A teasing prompt is filled in unkindly and the subject sees it for the first time in front of everyone | Subjects | Prompts such as *"never let ___ near ___"* and *"Nobody could get ___ to stop ___"* |
| U3 | **Someone is barely written about**, and the reveal makes that visible to everyone. The awards in the timeline reveal — "most remembered" — make it explicit | Subjects | Writers choose who each memory is about; nothing guarantees coverage |
| U4 | **The reveal "deconstructs judgement" in a way the subject didn't ask for.** Testers saw this as a feature for new groups; it can equally surface how people really saw someone | Subjects | Noted by a tester as a use case for a new sports team |
| U5 | **Photos of people who never agreed** — a group photo including someone outside the crew | People in photos | Photo attachment on any memory |
| U6 | **Memories sit on someone's machine indefinitely.** Crews and memories persist to disk, with no deletion step | Everyone | `server/data/crews.json` and the submissions folder |
| U7 | **A promise we cannot keep.** The experience implies years of safekeeping, but the prototype only holds data locally for the session or semester | Crew members | The time-jump narrative |
| U8 | **People lose access to their own memories.** Raised directly by a tester: *"Three years is a long time. People get hacked. How do you protect access, and how do I keep access? I don't want to lose the memories or miss out."* | Crew members | No accounts, no recovery |
| U9 | **Research without informed consent.** Testers and tradeshow visitors write real memories about real friends | Test participants | Our testing sessions |

## 5. Responsibility

| We take responsibility for | How we address it | Outside our control |
| --- | --- | --- |
| U1, U2 — hurtful or private content | Remove or rewrite prompts that invite confession or teasing; a visible "keep it kind" line before writing; consider letting a subject preview and skip their own card before the group reveal | What friends choose to say to each other offline |
| U3 — exclusion | Require each writer to cover every crewmate at least once; make awards about the crew rather than ranking individuals | Existing dynamics in a friend group |
| U4 — unwanted exposure | Frame the experience as reminiscence among people who already know each other, not as an assessment of anyone | How someone feels about honest feedback |
| U5 — third-party photos | A clear line at upload: only add photos of people who are here and happy to be included | Photos taken outside the app |
| U6 — stored data | Tell participants what is stored and where; delete crew data after each test session; add a clear-data control before the tradeshow | |
| U7 — long-term promise | State plainly in the pitch, poster and briefing that the prototype simulates the wait | |
| U8 — long-term access | Treat it as a design problem for the concept: periodic reminders and a recovery path, as the tester suggested, documented even where not built | Whether a real service would still exist in five years |
| U9 — research consent | Plain-language consent before every session; first names or invented names only; de-identify notes before they go in the repository; the test transcript we hold uses first names only, with participants aware they were recorded | |

---

## What changed because of this

- The team is reviewing the prompt bank, with the confession-style prompt first in line.
- Crew data deletion is on the list before the tradeshow, where strangers will use the system.
- Long-term access moved from "unresolved tester question" to an owned design task.