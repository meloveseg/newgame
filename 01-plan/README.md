# Energy Trail — work board

**Studio:** Lantern Loop Studio · **Game:** Energy Trail · **Slogan:** Choose your lane. Save your spark.  
**Logo and one-page idea sheet:** [Open the visual game sheet](index.html).  
**Audience/device:** Casual players around ages 10–16; desktop or tablet browser with keyboard, mouse, or touch.

## Core play rules

- A run starts in the center lane. Gates approach on a repeating center, left, right pattern, one gate per second.
- Left/right moves change one lane at no cost; extra moves past the outer lane do nothing.
- Jump spends 40 of 100 energy, lasts about 0.6 seconds, and starts only when grounded. If energy is below 40, show a clear blocked-jump message.
- Energy recharges at 18 points per second while grounded, up to 100. A same-lane gate hit while grounded ends the run; a gate in another lane is safe.
- Distance adds 10 meters per second. On collision, freeze the score and offer a restart that resets lane, energy, score, and gates.
## Eight studio jobs and how they connect

| Job | Teammate | Responsibility and handoff |
|---|---|---|
| Design | Mira, Game Designer | Sets lane, gate, energy, score, and restart rules; gives code and art a shared spec. |
| Code | Dev, Programmer | Builds controls, hazards, energy, collisions, score; asks design about edge cases. |
| Art | Kai, Artist | Draws runner, track, gates, and cues; checks readability with code and testers. |
| Sound | Rowan, Sound Designer | Makes original jump, warning, and crash cues; syncs them with code and tests volume. |
| Testing | Lee, QA Tester | Checks controls, fairness, readability, and restart; sends reproducible bugs to code/design. |
| Ads | Noor, Marketing Lead | Makes an honest short description and preview using approved art. |
| Player support | Ash, Support Lead | Answers player questions; sends repeated confusion to design. |
| Project management | Alex, Producer | Tracks scope, schedule, decisions, and handoffs; prepares release checklist. |

A design change to gate timing changes code pacing, how quickly art must read, sound cue timing, and QA expectations. If testing or support finds confusion, design updates the spec, art and code adjust it, then QA retests before release.

## Task board

| Stage | Task | Owner | Done when |
|---|---|---|---|
| **Try it** | 1. Write the one-sentence promise and core loop | Design | A new player can explain the goal |
| **Try it** | 2. Sketch three lane/gate layouts | Design + Art | Each layout has a safe or costly choice |
| **Try it** | 3. Paper-test lane choice vs. energy jump | Design + Testing | Players understand both options |
| **Make it** | 4. Draw runner, track, gates, lane cue | Art | Shapes stay distinct at small size |
| **Make it** | 5. Build three-lane keyboard/touch movement | Code | Player moves within all lanes |
| **Make it** | 6. Add gate rhythm, collision, distance, restart | Code | A complete run can start and end |
| **Make it** | 7. Add energy cost, recharge, jump feedback | Code + Sound | Meter changes correctly and jump reads clearly |
| **Test it** | 8. Check keyboard, mouse, and touch controls | Testing | Inputs work; failures are logged |
| **Test it** | 9. Check next-gate cue at speed | Testing + Art | Players can name the next hazard lane |
| **Test it** | 10. Test energy limits, collision, restart | Testing + Code | No free jump or stuck state |
| **Test it** | 11. Ask two players where a choice feels unfair | Testing + Design | Feedback and a decision are recorded |
| **Release it** | 12. Freeze scope and verify build | Producer + Code + QA | Must-have checklist passes |
| **Release it** | 13. Prepare preview and short description | Marketing + Art | Copy matches the real game |
| **Release it** | 14. Publish build and help note | Producer + Support | Players can open it and find help |

## Idea to release and support

Try the core choice on paper → make the five must-have features → test controls, cue visibility, energy rules, and player understanding → fix issues and freeze the build → release with a clear help note → collect questions and bug reports → prioritize a support update.

## Challenge and revision

Weak spots: gate cues could be hard to read at speed; players might stay in one side lane; a blocked jump might feel unfair without warning.  
**Chosen fix:** repeat the next-gate cue on the track and in a persistent label, then teach the choice on the opening screen. This makes hazards readable, losses more learnable, and gives art, code, and testing one shared target.


