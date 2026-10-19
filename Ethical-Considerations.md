# Ethical Considerations
 
Structured with the **Ethical Disclaimer** canvas from [ethicsfordesigners.com](https://www.ethicsfordesigners.com/ethical-disclaimer). The canvas is a living document, so this page is revisited after each round of testing and before the tradeshow. This version has been updated for the final prototype.
 
Our tutor flagged specifically that protection, ethics, privacy and data handling need to be well justified for this project, not a box-ticking section. So for every risk below we say what we have **done**, what we **plan** to do before the tradeshow, and what is **outside our control**.
 
---
 
## 1. Current situation
 
Classmates and friends at the end of something shared scatter, with their memories spread across personal camera rolls and group chats. Existing time-capsule products are built for one person writing to their future self.
 
*Launch Sequence* is a group ritual. A crew of up to six people adds short memories **about each other over the whole semester**: written prompts about the course, photos and sketches, selfies and voice notes. The memories stay sealed. When everyone is ready the rocket launches, "three years pass" (simulated), and the crew flies one shared spaceship together to rescue the scattered memories. Then they open the capsule together.
 
## 2. Stakeholders
 
| Stakeholder | How they are affected |
| --- | --- |
| **Crew members as writers** | Want a meaningful way to mark the end of something shared. They also give us their face (selfies) and their voice (voice notes) |
| **Crew members as subjects** | Every memory is written *about* someone else. They didn't choose what is said about them, and it is revealed to the whole group with the author's name on it |
| **People in uploaded photos and screenshots** | May not be in the crew and have not agreed to be included. A group-chat screenshot also shows other people's names and messages |
| **Classmates named in memories who are not present** | At the tradeshow, visitors write about classmates who are not at the stall |
| **Whoever runs the server** | Their machine holds every crew's memories, photos, selfies and voice recordings |
| **Test participants and tradeshow visitors** | Give us real memories about real people. Test sessions were also audio-recorded |
| **Players with different abilities and devices** | The shared game needs touch or keyboard control, quick reactions and attention to sound and visual cues |
| **Creators of material we borrow** | The time-lapse GIFs and any other outside media |
| **The team as researchers** | Responsible for consent, de-identification and safe storage of recordings, transcripts and uploads |
 
## 3. Design intentions
 
To strengthen a small group of classmates or friends by having them remember the semester together, at a point when they are about to scatter, and to give them a reason to come back together later.
 
Not intended for strangers, for groups larger than six, for groups in unresolved conflict, for children (we assume adult university students), or anywhere memories could be used against someone.
 
## 4. Unethical scenarios
 
| # | Scenario | Who is affected | Where it comes from |
| --- | --- | --- | --- |
| U1 | **A private disclosure or a hurtful comment is exposed to the group.** Someone writes a confession or a criticism about a friend, and it appears in the reveal with both names on it | Subjects | Prompts such as *"I never told ___ this, but ___"* and *"The tutor feedback that hit ___ hardest was ___"*. The author is always shown in the reveal |
| U2 | **A joke lands badly.** A teasing prompt is filled in unkindly and the subject sees it for the first time in front of everyone | Subjects | Prompts such as *"never let ___ near ___"*, *"Nobody could get ___ to stop ___"* and the "worst photo" prompt |
| U3 | **Someone is barely written about**, and the reveal makes that visible to everyone | Subjects | Writers choose who each memory is about; nothing guarantees coverage |
| U4 | **The reveal surfaces how people really saw someone** in a way they didn't ask for. A tester saw this as a feature for a new sports team; it can equally hurt | Subjects | The reveal shows every memory and every author |
| U5 | **Photos and screenshots of people who never agreed.** A group photo that includes someone outside the crew, or a group-chat screenshot that shows other people's names and messages | People in photos and chats | Photo attachments, and prompts that ask for a photo together or a chat screenshot |
| U6 | **Memories sit on someone's machine indefinitely, and the app describes this misleadingly.** Crews, memories and uploaded files persist on disk. Removing a memory deletes its record but not its uploaded file. The privacy card says "cloud" and "never used for anything else", but everything is stored on the laptop running the server | Everyone | `server/data/crews.json`, the submissions folder, and the privacy card wording |
| U7 | **A promise we cannot keep.** The experience implies years of safekeeping, but the wait is simulated and the prototype holds data locally for the session or semester | Crew members | The time-jump narrative |
| U8 | **People lose access to their own memories.** Raised directly by a tester: *"Three years is a long time. People get hacked. How do you protect access, and how do I keep access? I don't want to lose the memories or miss out."* | Crew members | No accounts, no recovery |
| U9 | **Research and the tradeshow without informed consent.** Testers and visitors write real memories about real people, and some of those people are not there | Test participants, visitors, named classmates | Our testing sessions and the stall |
| U10 | **Faces and voices are more identifying than text.** Selfies and voice notes (up to 60 seconds) are stored as files, and a recording can capture other people's voices in the background | Crew members, people nearby | Selfie and voice-note capsules |
| U11 | **One person holds the crew back, or is pressured.** The crew cannot launch until everyone has added three memories and tapped Ready, and cannot come home until everyone presses "Summon the rocket". There is no way to leave a crew | Slow or reluctant members | The ready and summon steps |
| U12 | **Some players cannot take part fully in the shared game.** One ship, five controls dealt out at random. A player may get a control that is hard for them, for example one needing fast timing | Players with different abilities | The shared spaceship game |
| U13 | **Borrowed media with unclear rights.** The time-lapse GIFs came from outside sources, and some of the files in the repository are labelled with TV show names | Original creators | `server/public/future/` |
| U14 | **Weak security habits.** Camera and microphone need an HTTPS page with a self-signed certificate, which shows a "not private" warning that people learn to click through. The certificate's private key is also stored in the repository | Everyone | `server/certs/` |
 
## 5. Responsibility
 
| We take responsibility for | What we have done and will do | Outside our control |
| --- | --- | --- |
| **U1, U2: hurtful or private content** | **Done:** the prompt bank was rewritten around the shared course journey, so most prompts ask for funny or positive course moments. At the tradeshow visitors are asked for joyful memories.<br>**Planned:** remove or rewrite the four prompts that still invite confession, teasing or criticism (*"I never told ___ this, but ___"*, *"never let ___ near ___"*, *"Nobody could get ___ to stop ___"*, *"The tutor feedback that hit ___ hardest was ___"*) and reconsider the "worst photo" prompt; add a visible "keep it kind" line before writing.<br>**Considering:** letting a subject preview and skip their own card before the group reveal | What friends choose to say to each other offline |
| **U3: exclusion** | **Done:** the reveal does not rank people (awards are no longer shown) *(confirm)*.<br>**Considering:** asking each writer to cover every crewmate at least once | Existing dynamics in a friend group |
| **U4: unwanted exposure** | **Done:** the experience is framed as reminiscence among people who already know each other, not as an assessment of anyone | How someone feels about honest feedback |
| **U5: third-party photos and screenshots** | **Planned:** a clear line at upload: only add photos or screenshots of people who are here and happy to be included, and hide or crop other people's names | Photos taken outside the app |
| **U6: stored data and misleading wording** | **Done:** our README tells whoever runs the server to delete the data and submissions folders after every session.<br>**Planned:** change the privacy card to say plainly that data is stored on the team's laptop and to list photos, sketches, selfies and voice recordings; delete uploaded files when a memory is removed; delete all crew data and files after the tradeshow | Copies participants keep elsewhere |
| **U7: long-term promise** | **Planned:** state plainly in the briefing, poster and pitch that the prototype simulates the wait | |
| **U8: long-term access** | **Considering:** treat it as a design task for the concept, with periodic reminders and a recovery path as the tester suggested, documented even where not built | Whether a real service would still exist in five years |
| **U9: research consent** | **Done:** consent was collected before testing, and sessions were audio-recorded on team phones with participants aware. Our test transcript uses first names only.<br>**Planned:** a short plain-language notice at the stall (what is stored, where, for how long, and that you can remove a memory before launch); de-identify notes before they go in the repository; delete the audio recordings once transcribed | What visitors tell friends about the stall |
| **U10: faces and voices** | **Done:** voice notes are capped at 60 seconds.<br>**Planned:** list selfies and voice notes on the privacy card; remind people not to record others without asking; make sure players can skip these capsules *(confirm)* | Recordings people make elsewhere |
| **U11: pressure and being held hostage** | **Done:** a visible skip button lets any player bring the memories home straight away *(confirm it shows for every player, not only in demo mode)*.<br>**Considering:** a way to leave a crew, and letting the crew continue when someone has stepped back | Social pressure inside the group |
| **U12: inclusion in the shared game** | **Done:** control of one ship is shared across the crew, so nobody has to do everything; arrow keys and WASD work as well as touch; mistakes add a penalty to the crew's tally but the game only ends once every memory is saved *(confirm)*.<br>**Considering:** letting players swap roles, and testing with a wider mix of people | Individual differences in ability and devices |
| **U13: borrowed media** | **Planned:** replace outside GIFs with our own or properly licensed ones, or credit the sources; remove unused files from the public repository | |
| **U14: security habits** | **Planned:** remove the private key from the repository and generate a new one on each machine; explain the one-time warning at the stall | Browsers' own warning wording |
 
## 6. Evidence from the semester
 
- **Tester feedback:** the long-term access concern (U8) came directly from a tester.
- **UQ colour-game test:** one tester said *"No letter for me?"* while others had two or three, and another said they had not memorised part of the picture. The colour game was later scrapped. It still taught us to ask whether anyone can end up with nothing to do, which is why the final game gives every player a control.
- **Tutor feedback:** our tutor asked for protection, ethics, privacy and data handling to be well justified.
- **Readings:**
  - Winner (1980) argues that exclusion often comes from neglect, not bad intent, and that early design choices harden. We apply this to U11 and U12.
  - Akrich (1992) shows designers build assumptions about users into their products. Ours assumes everyone is happy to be named in a memory, enjoys group play and has a capable phone.
  - Huang et al. (2026) warn that "one person's memory may be another person's trauma" and describe "a worry of being judged" on social platforms. We apply this to U1 to U4.
  - Zhang et al. (2026) call for "emotional safety and user control" when people revisit memories. This is why we are considering a subject preview and a skip.
## 7. What changed because of this
 
**Done**
- The prompt bank is built around the journey of the course.
- Consent was collected and sessions were recorded with agreement.
- Voice notes are capped at 60 seconds.
- The final game shares one ship across the crew and has a skip button.
**Planned before the tradeshow**
- Remove or rewrite the four risky prompts.
- Fix the privacy card wording and add the consent notice at the stall.
- Delete uploaded files when a memory is removed, and delete all crew data after the tradeshow.
- Add the photo and screenshot reminder at upload.
- Replace or credit the GIFs, and remove the private key.
- State plainly that the wait is simulated.
**Not doing, and why**
- **Invented memories at the stall.** We want authentic memories from the course, so we reduce the risk with joyful prompts, a consent notice and deletion instead.
- **Real accounts and login.** The brief says not to build them. Long-term access is documented as a design task (U8).
- **A moderation system.** We reduce harm through the design instead of policing what people write.
## Change log
 
| When | Change |
| --- | --- |
| Earlier draft | First version using the Ethical Disclaimer canvas |
| Final prototype update (Oct 2026) | Updated for the final build: selfies and voice notes, the shared spaceship game, the removed colour game, the misleading privacy wording, third-party media and security, with a done / planned / not-doing status for every risk |
 
## References
 
- Ethics for Designers. *Ethical Disclaimer.* https://www.ethicsfordesigners.com/ethical-disclaimer/
- Loke, L., & Matthews, B. (2020). Scaffolding of interaction design education towards ethical design thinking. In G. Melles (Ed.), *Design Thinking in Higher Education* (pp. 165-181). Springer. https://doi.org/10.1007/978-981-15-5780-4_8
- Huang, Z., Cao, X., Deng, Y., Li, J., Yuan, K., & Ma, X. (2026). Exploring the grassroots understanding and practices of collective memory co-contribution in a university community. *Proc. ACM Hum.-Comput. Interact., 10*(1), GROUP009. https://doi.org/10.1145/3799444
- Zhang, Z., Xu, M., Wang, M., Xu, L., Zhang, X., & Fan, M. (2026). From memory to meaning: A systematic review of reminiscence technologies in HCI. *CHI '26.* https://doi.org/10.1145/3772318.3791453
- Winner, L. (1980). Do artifacts have politics? *Daedalus, 109*(1), 121-136.
- Akrich, M. (1992). The de-scription of technical objects. In *Shaping Technology / Building Society* (pp. 205-224). MIT Press.