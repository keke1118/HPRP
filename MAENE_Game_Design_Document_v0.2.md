# Multi-Agent Emergent Narrative Engine (MAENE)
## Game Design Document v0.2
### Author: [keke1118]
### Date: 2026-12-08
### Status: Concept / Architecture Design
### Reference Implementation: Harry Potter (Years 1-7)

---

## 1. Overview

A text-based interactive fiction engine where:
- Every major NPC is powered by an independent AI agent with its own knowledge, goals, and personality
- Information does not travel instantly or perfectly between characters
- The game world runs with or without player input
- Player actions create butterfly effects across a canonical timeline
- The engine is IP-agnostic and can be applied to any franchise

This document uses **Harry Potter** as its complete reference implementation.

---

## 2. Core Architecture

### 2.1 System Components

```
Player (single character)
       ↕
Director AI (LLM-0): World state management, information routing,
                      entropy injection, event scheduling
       ↕
Character Layer:  LLM-1 (Harry)     LLM-4 (Snape)      LLM-7 (Voldemort)
                  LLM-2 (Hermione)  LLM-5 (Dumbledore)  LLM-8 (Fudge)
                  LLM-3 (Ron)       LLM-6 (Draco)       LLM-9 (Umbridge)
                                                          LLM-10 (Lucius)
       ↕
Public Opinion Layer:
       LLM-P1 (Gryffindor opinion)
       LLM-P2 (Slytherin opinion)
       LLM-P3 (Ravenclaw opinion)
       LLM-P4 (Hufflepuff opinion)
       LLM-P5 (Faculty opinion)
```

### 2.2 Director AI (LLM-0)

The Director AI does NOT role-play any character. Its responsibilities:

- **Information Routing:** When the player acts, the Director determines which NPCs would realistically learn about the action, in what form, and with what delay.
- **Information Degradation:** As information passes through layers (direct witness → gossip → rumor → public opinion), it degrades. The Director controls this degradation. "Player talked to Draco for 3 minutes" might become "Someone was seen with Malfoy" by the time it reaches Gryffindor public opinion.
- **Canonical Event Scheduling:** Key events from the source material trigger on fixed in-game dates (e.g., June 6, 1994 = Shrieking Shack incident). The Director manages whether these events proceed as canon or are altered by player intervention.
- **World Persistence:** When the player is not acting, the Director continues to simulate NPC decisions and world changes at a reduced resolution.

### 2.3 Information Isolation (Critical Design Principle)

Each Character LLM's context window contains ONLY:
- Its own character profile and personality
- Information it has directly witnessed or been told
- Its own internal monologue history

Each Character LLM does NOT have access to:
- Other characters' thoughts or plans
- The player's private actions (unless witnessed)
- Information from public opinion layers (unless the character would realistically hear gossip)

This creates genuine information asymmetry. When Draco's LLM says "I don't know what Potter is planning," it genuinely does not know — because it has never been given that information.

### 2.4 Public Opinion Layer

Independent AI modules that simulate collective sentiment. Each module:
- Receives filtered information from the Director about events visible to that group
- Generates "what people are saying" — rumors, gossip, opinions
- Feeds back into Character LLMs (characters hear rumors and react)
- Tracks the player's **Reputation Score** within that group

**Hogwarts implementation — five sub-modules:**

Each house has its own information culture, reflecting canonical characterization:

- **Gryffindor opinion:** Fast-spreading, loud, emotionally driven, often inaccurate. Gossip passes through three people and mutates. The quickest to react, the least reliable.
- **Slytherin opinion:** Private, family-network-based, politically calculated. Information arrives via owl post from parents. "Draco, I've heard that the Ministry…" Slow but high-value intelligence.
- **Ravenclaw opinion:** Analytical, slow, source-checked. "According to records, this is the seventh student this century to…" Accurate but delayed — by the time Ravenclaw confirms something, Gryffindor has already spread four versions.
- **Hufflepuff opinion:** Kitchen-sourced via house-elves. Ground-truth intelligence. House-elves clean every room, hear every conversation, see every secret. Hufflepuff has access to the most accurate information in the castle — and the least idea what to do with it.
- **Faculty opinion:** Professional layer, separate from student gossip. Occasionally leaks into student layer (a student overhears McGonagall in the corridor). Faculty members have their own internal dynamics — McGonagall, Snape, and Umbridge interpret the same event differently.

These five modules run independently. The same event produces five different narratives. The player's reputation score is tracked separately in each module.

---

## 3. Player Systems

### 3.1 Character Creation

Character creation determines initial conditions, difficulty, and available narrative paths.

**Blood Status × Wealth Matrix:**

| | Wealthy | Poor |
|---|---|---|
| **Pure-blood** | **Easy Mode.** Access to all houses (Slytherin-weighted). Draco trust +10, Harry/Ron trust -10. Rich information network via family owls. Difficult to enter main storyline naturally. Can enjoy Hogwarts as a pure life simulator — classes, Quidditch, Hogsmeade. Late-game option: join the Death Eaters. | **Normal Mode.** Weasley-adjacent. Easy access to main storyline via Ron. Draco contempt +10, bullying probability +10. Economic constraints limit purchases at Diagon Alley and Hogsmeade. Same Hogwarts, different experience — you watch others buy things you can't. |
| **Half-blood** | Similar to wealthy pure-blood with slight social complications in Slytherin. | **Varies by house.** In Gryffindor/Hufflepuff/Ravenclaw: similar to poor pure-blood. **In Slytherin: Nightmare Mode.** Isolated. Draco doesn't bully you (Slytherins don't bully their own) but doesn't engage with you either. No allies. No invitations. Maximum loneliness. BUT: maximum free time (see §3.3). Snape attention +1 — this is potentially the most valuable +1 in the entire game (see §3.4). |
| **Muggle-born** | N/A | **Hard Mode.** Hermione trust +10. Cannot enter Slytherin (canonical). Risk of petrification in Year 2 — your character may be immobilized for months (zero AP during petrification; world continues without you). Year 7: cannot remain at Hogwarts under Voldemort's regime. Must survive outside — a completely different gameplay experience from other origins. |

### 3.2 Action Point System

Each in-game day is divided into Action Points (AP):

| Time Slot | AP Cost | Notes |
|---|---|---|
| Dawn | 1 | Early morning — common room, grounds, early encounters |
| Morning classes (×2) | 2 | Two class periods — may trigger academic events |
| Lunch | 1 | Great Hall — social hub, gossip exchange point |
| Afternoon classes (×2) | 2 | Two class periods |
| Evening/Night | 1 | After hours — curfew-breaking, secret meetings, astronomy tower |
| **Total** | **7/day** | |

Each AP = 1 AI interaction cycle = 1 token consumption unit.

**Overtime AP:** Players may spend additional AP within a single time slot for complex actions. Canonical precedent: the break-in to Gringotts and the Battle of Hogwarts occur on the same day — a player involved would need many extra AP for that single day. This is where narrative intensity and monetization scale together.

**Monetization model:** Players purchase AP packages. The packaging presents this as "time in the wizarding world" rather than API calls. A "Hogwarts Term Pass" might include 210 AP (30 days × 7 AP). Overtime AP sold separately for high-intensity story days.

### 3.3 Relationship System: Affinity = Time Tax

High affinity with an NPC grants:
- Access to storylines, secrets, and exclusive information
- Emotional narrative depth and unique dialogue
- Ability to influence NPC decisions (at very high levels)

High affinity with an NPC **costs:**
- **Time.** The NPC will invite/expect the player to participate in activities.

**Examples:**
- Harry trust 80 → "We're going to the Forbidden Forest tonight. Coming?" Refusing does not decrease affinity. It creates **Rift.**
- Hermione trust 70 → "S.P.E.W. meeting today." Attending costs 1 AP.
- Draco trust 60 → Pure-blood social gatherings. Participation expected.
- Dumbledore trust 90 → Missions. "I need you to do something for me."
- Death Eater membership → "You have to work." Regular obligations.

**Rift mechanic (critical):**

Rift ≠ affinity decrease. Rift = the NPC's permanent awareness that "you are not fully on my side." Rift cannot be repaired through repeated positive interactions. Rift is knowledge — the NPC knows you said no. The NPC doesn't forget.

Canonical precedent: Ron and Harry refuse to join S.P.E.W. Hermione doesn't stop being their friend. But Hermione stops sharing certain thoughts with them. "You wouldn't understand." That's Rift.

**Low-affinity advantage:** No one asks you for anything. No obligations. No invitations. No "coming tonight?" All 7 daily AP belong entirely to the player. This enables the solo exploration paths — centaur diplomacy, house-elf intelligence network, school newspaper, board game entrepreneurship, independent romance pursuits.

### 3.4 Reputation System: Double-Edged

Reputation is generated by the Public Opinion Layer based on player actions. **The player does NOT directly control reputation.**

| | High Reputation | Low Reputation |
|---|---|---|
| **Benefits** | Slughorn notices → Slug Club → information + connections. Students approach → social opportunities. Influence over collective opinions. | Invisible to authorities → maximum covert freedom. Can operate without scrutiny. Umbridge doesn't know your name. |
| **Costs** | Umbridge notices → surveillance → harder to operate covertly. More social obligations (time tax). Gossip about you increases. | Cannot rally others. Voice has no reach. Cannot lead movements. Slughorn doesn't invite you. |

**Reputation is per-layer.** A player can simultaneously have:
- Low student reputation ("who is that?")
- High faculty reputation (Dumbledore trusts them)
- High Slug Club reputation (Slughorn invites them)
- Zero Slytherin reputation (invisible to Slytherin)

This enables the **"Invisible Strategist" route:** unknown in the hallways, decisive in the Order of the Phoenix. The most satisfying power fantasy in the game — not being the hero everyone cheers for, but being the person no one knows is pulling the strings.

### 3.5 Character Temperament System

The Director AI tracks the player's established behavioral patterns across all interactions, categorizing temperament (e.g., playful, serious, cautious, reckless). This temperament is NOT chosen at character creation — it **emerges** from how the player actually role-plays.

The same action produces different consequences depending on temperament:

**Example: Simultaneously confessing romantic feelings to two characters.**

| Temperament | Targets: Draco + Zabini | Targets: Draco + Harry |
|---|---|---|
| Playful | Low impact. "Oh, they're at it again." Gossip level: low. May attract characters who enjoy playfulness (e.g., Pansy). | Medium-high impact. Cross-faction scandal, but softened by "everyone knows they're not serious." |
| Serious | High impact. Both targets feel genuinely betrayed. Gossip level: high — "the most serious person in school did WHAT?" Contrast amplifies shock. | **Maximum impact.** School-level event. Both house opinion systems explode simultaneously. Faculty opinion triggered. Front-page gossip for weeks. |

---

## 4. Canonical Timeline Integration

### 4.1 Fixed Events

Key events from the source material trigger on predetermined in-game dates. These events WILL occur unless the player has taken specific, sufficient action to prevent or alter them.

**Selected timeline (not exhaustive):**

| Date | Event | Alterable? |
|---|---|---|
| 1991-09-01 | Sorting Ceremony | Player's house is determined by creation + behavior |
| 1992-10-31 | Chamber of Secrets opens | Requires very high trust + specific knowledge to prevent |
| 1993-06-06 | Sirius / Shrieking Shack | Alterable — see §4.2 examples |
| 1994-10-31 | Triwizard Tournament begins | Cannot prevent; can influence participation |
| 1995-06-xx | Voldemort returns (graveyard) | Extremely difficult to alter |
| 1996-06-xx | Battle of the Dept. of Mysteries | Alterable if Sirius situation was changed earlier |
| 1997-06-xx | Battle of the Astronomy Tower | Alterable if Draco's situation was changed earlier |
| 1998-05-02 | Battle of Hogwarts | Final event — shape determined by all prior choices |

### 4.2 Player Intervention Examples

**Example 1: Preventing the Shrieking Shack incident**

If the player tells Dumbledore "Scabbers is Peter Pettigrew" before June 1994 — AND has Dumbledore trust above a threshold — Dumbledore may act. Pettigrew may be captured early. Sirius may be cleared without the Shrieking Shack confrontation. This changes:
- Year 4: Voldemort may need a different servant for his return ritual → delayed or altered return
- Year 5: Sirius is free → cannot be lured to Department of Mysteries → battle may not occur
- Year 5: Harry has a legal guardian → may leave the Dursleys → protective magic implications

One intervention. Cascading consequences across three years.

**Example 2: Blocking the trio from reaching the Shrieking Shack**

If the player physically prevents Harry/Hermione/Ron from going → Pettigrew is never exposed → Sirius never meets Harry → no godfather relationship → Year 5's climax cannot happen as written.

**Example 3: Altering romance timelines**

If the player pursues Harry romantically starting in Year 3 — before Cho Chang — and builds sufficient affinity, Harry's LLM may not develop interest in Cho. If Harry doesn't date Cho → Cho's Year 5 arc changes. If the player maintains the relationship through Year 6 → Harry may not "notice" Ginny → Ginny's arc changes. The player's romantic choice reshapes two other characters' storylines.

### 4.3 Passive Play

If the player does not intervene in any canonical event, the story proceeds exactly as written. The player watches from their unique vantage point. This is a valid and complete play style — experiencing the canonical Harry Potter story from the perspective of a background character. Costs minimal AP beyond daily life.

---

## 5. Advanced Skill Systems

### 5.1 Animagus Training (Case Study in Time-Investment Trade-offs)

**Route A: McGonagall mentorship**
- Requirements: McGonagall trust threshold (moderate)
- Cost: ~100 AP
- Result: Learned efficiently under expert guidance
- Consequence: **Registered with the Ministry.** Your form is on file. In Year 7, Death Eaters control the Ministry and can look up your form. Your Animagus — intended as an escape tool — becomes a tracking vector.

**Route B: Self-study**
- Requirements: None (but see below)
- Cost: ~300+ AP (200 finding the method + 100 practicing)
- Finding the method requires: Restricted Section access (need a professor's signature — but asking McGonagall leads to Route A), OR purchasing obscure books during holidays (costs money), OR learning from Sirius Black (requires Sirius trust, requires Sirius to be alive)
- Result: Unregistered. No one knows your form.
- Consequence: **Maximum freedom in Year 7.** Death Eaters cannot look up what you turn into. 300 AP buys not just the skill but the secrecy.

**Route C: McGonagall mentorship without registration (text RP exclusive)**
- Requirements: McGonagall trust 90+ AND Dumbledore trust 80+
- This route has no button prompt. The player types: "Professor, I want to learn, but I don't want to register."
- McGonagall's response depends entirely on trust level:
  - Trust 30: "Registration is the law. Please leave."
  - Trust 60: "...I need to speak with Dumbledore about this."
  - Trust 90: McGonagall removes her glasses. Cleans them. Puts them back. "You remind me of Potter's parents." She teaches without registering. **McGonagall's character is permanently altered** — she has made an exception, and this exception influences her future decisions for the rest of the game.
- Cost: ~100 AP + years of trust-building investment
- Result: Best of both worlds. Efficient learning. No registration.

**Design principle:** The 200 extra AP in Route B don't buy a stronger Animagus. They buy **the same Animagus + freedom.** The currency of this game is not power — it's information asymmetry. What others don't know about you is worth more than what you can do.

---

## 6. Reward System: POV Unlocks

### 6.1 End-of-Year POV

At the end of each in-game school year, players can spend remaining AP to unlock other characters' internal monologues from that year.

**Critical design constraint:** POV entries MUST be generated in real-time during gameplay, with accurate timestamps. They are NOT written retroactively after the year ends.

**Rationale:** Retroactive generation allows the AI to reverse-engineer narratives that fit the known outcome ("I was secretly in love with the player all along"). Real-time generation captures the genuine uncertainty of the moment. On October 14, Draco's LLM doesn't know what happens in December. Its October 14 entry reflects only what Draco knows and feels on October 14.

**Example POV entries — same day, same corridor, four perspectives:**

**Draco, October 14:**
> "That person was in the corridor again. Third time this week."

**Snape, October 14:**
> "Corridor. Yeats passed Malfoy. Malfoy's gaze followed. Noted."

**Harry, October 14:**
> "Corridor. Went to class. Nothing happened."

**Draco, November 3:**
> "She wasn't in the corridor today."

The player, reading these at year's end, reconstructs a reality they never knew existed. Draco was counting. Snape was watching Draco count. Harry noticed nothing. And on November 3, the player skipped the corridor to go to the library — not knowing that Draco noticed the absence.

### 6.2 Seven-Year Total Archive

Upon completing the full seven-year timeline, players can unlock the COMPLETE record of every NPC's internal monologue across all seven years.

This is the game's true ending — not the Battle of Hogwarts.

**What players discover in the archive:**
- Patterns they never noticed. Snape recorded what books the player read in the library. For four years.
- Hidden orchestration. Dumbledore asked Lupin to watch the player. Lupin's casual "be careful" in Year 5 was not random kindness — it was an assignment.
- Missed connections. A character who never spoke to the player had an internal monologue about them. For years.
- The gap between perception and reality. Every "coincidence" was intentional. Every "random encounter" was arranged by someone. The game the player thought they played is not the game that was actually happening.

**Commercial note:** The total archive is the ultimate monetization event. Players who have spent seven in-game years with these characters will pay to see the complete truth. This is not a loot box or a cosmetic. This is — the answer to every question the game made them ask.

---

## 7. Technical Requirements

### 7.1 Minimum System (MVP)
- 10 character agents + 1 Director + 5 opinion modules = 16 LLM instances
- Text-only interface (no 3D assets, no motion capture, no voice acting)
- Single canonical timeline (Harry Potter Years 1-7)
- Real-time POV logging with timestamp preservation
- Production cost: Primarily engineering + prompt design + author consultation

### 7.2 Current Feasibility (2026)
- Multi-agent LLM orchestration: Technically possible (demonstrated in research)
- Information routing middleware: Requires custom development
- Real-time POV generation with timestamp logging: Possible but storage-intensive
- Consumer cost per session at current token rates: Prohibitively high

### 7.3 Projected Feasibility (2028-2030)
- LLM inference costs: Projected 10-100× reduction from 2026 levels
- Specialized small models: NPC agents may not require frontier-scale models
- Edge computing: Some agents may run locally on consumer devices
- Estimated viable consumer price point: $10-30/month for moderate play

### 7.4 Canon Accuracy Assurance
- Author involvement (J.K. Rowling or authorized representatives) in reviewing and approving NPC character prompts
- Marketing value: "These characters are authentic" — a selling point no fan-made RP tool can offer
- Competitive moat: The combination of official IP license + AI architecture creates a product that cannot be replicated by unauthorized parties

---

## 8. Competitive Analysis

| Product | What it does | What it lacks |
|---|---|---|
| AI Dungeon | Single-LLM text RPG | No information isolation, no independent NPCs, no canonical timeline |
| Crusader Kings III | Emergent political narrative | Not text RP, scripted NPCs, god-view perspective |
| Dwarf Fortress | Deep emergent simulation | Not character-level RP, no information isolation |
| SillyTavern / Tavern | Multi-character text RP | Single LLM playing all roles — no true information isolation between characters |
| Inworld AI | Independent NPC AI agents | No world simulation when player is absent, no opinion layer, no emergent narrative |
| Versu (discontinued) | Multi-agent social simulation | Small scale, discontinued, no commercial product |
| Hogwarts Legacy | Official HP game, open world | NPCs are scripted, world doesn't breathe, no emergent narrative, no text RP depth |

**This engine's unique combination — no existing product offers ALL of:**
1. Multi-agent architecture (each NPC = independent AI with isolated knowledge)
2. True information isolation between agents
3. Public opinion simulation layer with per-group tracking
4. Reputation as double-edged mechanic
5. Relationship affinity as time cost (not pure buff)
6. Fixed canonical timeline with player-alterable events
7. Real-time POV generation with timestamps (not retroactive)
8. End-of-timeline total archive unlock
9. Character temperament affecting consequence severity
10. Action Point = token monetization wrapper

---

## 9. IP Adaptability

This engine architecture is not Harry Potter-specific. The core systems — multi-agent information isolation, public opinion simulation, canonical timeline with player intervention, AP-based monetization, and POV unlock rewards — can be adapted to any franchise built on:

- Multiple characters with independent knowledge and goals
- Political intrigue or social dynamics
- Information asymmetry as a narrative driver

Potential future applications include franchises with varying complexity levels. Worlds with larger geographic scope would require additional systems for communication delay and multi-region opinion modeling. Worlds with deeper political intrigue would require more complex NPC reasoning, increasing per-AP token cost and enabling premium pricing tiers.

The engine is designed to scale: the same core architecture serves both a single-location school setting and a continent-spanning political drama, with complexity and pricing adjusted accordingly.

---

## 10. License & Prior Art Notice

This document constitutes a record of original game design concepts authored on 2026-12-08. The architecture, systems, and mechanics described herein — including but not limited to:

- The Multi-Agent Emergent Narrative Engine (MAENE) concept
- The information isolation routing system between independent NPC agents
- The public opinion layer design with per-group sub-modules
- The "Affinity = Time Tax" relationship mechanic
- The "Reputation as Double-Edged" system
- The AP-as-token monetization model
- The real-time POV generation with timestamp constraint (non-retroactive)
- The end-of-timeline total archive concept
- The character temperament system affecting consequence severity
- The Animagus registration trade-off as a case study in information-asymmetry-as-currency

— are original works of game design.

This document is published to establish prior art and authorship.

**GitHub:** https://github.com/keke1118
**Date of first publication:** 2026-12-08

---

*Designed in a futon in Tokyo, in conversation with an AI collaborator, starting from the question: "Why doesn't my RPG feel alive?"*
