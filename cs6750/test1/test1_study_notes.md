# CS 6750 — Test 1 Study Notes

> **Scope:** Lessons 1.1–1.3, 2.1–2.5, 3.1–3.5 + their readings.
> **Format:** 30 multi-correct MCQs (5 options, 1–4 correct each). 20 from lectures (≈10 Unit 2, ≈10 Unit 3), 10 from readings (≈ evenly spread, so roughly 1 question per reading).
> **Scoring tip:** every option is graded on its own (+1 for each correct pick, +1 for each correct non-pick). Judge each option as a separate true/false statement. Never leave a question blank or select all 5. That gives 0.

Legend: ⭐ = high-yield / likely testable · ⚠️ = common trap

---

## Table of Contents
- [Unit 1 — Intro (1.1–1.3)](#unit-1--introduction-lessons-1113)
- [2.1 Introduction to Principles](#21-introduction-to-principles)
- [2.2 Feedback Cycles](#22-feedback-cycles)
- [2.3 Direct Manipulation](#23-direct-manipulation--invisible-interfaces)
- [2.4 Human Abilities](#24-human-abilities)
- [2.5 Design Principles & Heuristics](#25-design-principles-and-heuristics)
- [3.1 Introduction to Methods](#31-introduction-to-methods)
- [3.2 Ethics & Human Research](#32-ethics-and-human-research)
- [3.3 Needfinding & Requirements Gathering](#33-needfinding-and-requirements-gathering)
- [3.4 Design Alternatives](#34-design-alternatives)
- [3.5 Prototyping](#35-prototyping)
- [Readings](#readings) — DOET Ch1 · MacKenzie Ch1 · CHI of Teaching Online · Cognitive Engineering · DOET Ch2 · Direct Manipulation Interfaces · MacKenzie Ch2 · HCD Considered Harmful · MacKenzie Ch4 · Facebook Emotional Contagion reaction · Survey Research in HCI · Brainstorm/Chainstorm/Cheatstorm · Process of Interaction Design · What do Prototypes Prototype? · Prototyping Tools & Techniques
- [Rapid-fire review / cheat sheet / practice questions](#rapid-fire-review)

---

## Unit 1 — Introduction (Lessons 1.1–1.3)

### 1.1 Introduction to HCI ⭐

**Why HCI fundamentals are "timeless"**
- "**Technology moves fast, but humans move slow.**" We learn fast but **evolve slowly**. HCI means designing for **human strengths and limitations** (eyes, ears, working memory, attention shifting, grasping), and these haven't changed.
- The **process** is also timeless: from **Xerox PARC in the 1970s** (early GUIs and the mouse), to **Amazon smart speakers in the 2010s** (no graphical interface), to **in-helmet HUDs for asteroid miners in the 2050s**. You always go through **gathering requirements → brainstorming designs → rapid prototyping → collecting feedback**.
- What changed is **speed**: **A/B testing platforms** compare designs in minutes; **drag-and-drop** tools build prototypes. ⚠️ But "**nothing replaces understanding your users and getting their feedback.**"
- The field is vibrant. The flagship conference **CHI** has **4,000+ attendees**, publishes **1,000+ papers**, accepts **<30%** of **5,000+ submissions**. (⚠️ MacKenzie's older figure: **24%** acceptance, 1982–2011.)
- **AI** has opened a new paradigm: "not since the smartphone" has there been so much uncharted territory. Each tech leap is followed by a **long tail** of figuring out how people can use it.
- The class has **10,000+ OMSCS** students plus **20,000+** on edX, with 100+ employees each from AT&T, Microsoft, Google, Oracle, Meta, Cisco.

**Humans, Computers, Interaction** ⭐
- **Humans**: perceive the world through **senses** (seeing, hearing, feeling; smell and taste much less relevant). They also bring **memories, experiences, skills, knowledge**, including their **long history of using technology**. HCI considers **every element of the human**.
- **Computers**: not just desktops. Phones, watches, cars, appliances and more are all computers. "**With mobile devices and augmented reality, HCI is quite literally everything**" (example: **Pokémon Go** turns the world into an instance of HCI).
- **Interaction** ⭐⭐: two views:
  1. The human and computer interact **back and forth**. Valid, but misses the more interesting part.
  2. ⭐ **The human interacts with the *task* *through* the computer**; the computer **mediates**. Put differently, **the human and computer together interact with the task**.
- Goal: make the **interface as invisible as possible**, so the user spends **as much time as possible thinking about the task** rather than the interface. Realistically interfaces stay somewhat visible.
- Reflection examples: **video games** (good ones make you feel *inside* the game; controls become invisible **as you learn**) vs. **two remotes** (TV and cable box) for what feels like **one task** (watching TV), which keeps the interface very visible.

**The HCI space** ⭐
- Danger: because we all use computers, **we think we're HCI experts**. **Being expert at *using* computers ≠ being expert at *designing interactions* for other people** (like athletes or scientists who can't necessarily teach).
- **The red-dot diagram**: before studying HCI, what you know (red dot) looks close to what you *think* there is to know (circle). After studying, **your knowledge grows, but your perception of what there is to know grows even more**. You may finish the class **less confident** than you started. "**The first step into a larger world.**"

**HCI in the big picture** ⭐⭐
- Hierarchy (Joyner's preferred presentation; others arrange it differently): **HCI is a subset of human factors engineering**; **UI design** and **UX design** are sub-disciplines **within HCI**. (Some people put UI design under UX, or UX at the same level as HCI.)
- **HCI vs. Human Factors**: human factors = designing interactions between people and **products, systems, or devices**, including **non-computing** parts. Car example: HCI cares about the **dashboard data and radio controls**; human factors also cares about **steering wheel height, mirror size, seat position** (the **entire environment**). Many HCI principles **come from human factors**, applied to computerized systems.
  - ⚠️ **The gap between HCI and human factors is shrinking** as computers become ubiquitous (20 years ago a car wasn't HCI; 10 years ago a watch was industrial design; now shower heads and fridges are computerized). **Tesla Model S** console: "cars have become computers on wheels." "**Computers are everywhere, so HCI is everywhere.**"
- **HCI vs. UI design**: for years HCI **was largely UI design** (light pen, first mouse, screen-focused). UI design contributed **grids** (borrowed from magazines and print), **laws for selection difficulty** (Mac menus at the top of the screen vs. PC menus in each window), **responsive layouts**, and **paper and wireframe prototyping**. UI design became its own field. **HCI goes beyond interaction with a single screen** and covers **general methods for any interface**.
- **HCI vs. UX design** ⭐⭐: closest relationship (ask a dozen people, get a dozen answers).
  - **HCI = *understanding* the interactions between humans and computers.**
  - **UX design = *dictating* the interactions between users and computers.**
  - Joyner considers **UX a subfield of HCI**. The relationship is **symbiotic**: understanding informs designs; design success or failure **informs our understanding** (≈ **design-based research**, ≈ a **feedback cycle**).
- **HCI vs. Psychology** ⭐: **human factors ≈ a merger of engineering and psychology** (plus design and cognitive science). In HCI the engineering side is **software engineering**. The relationship with psychology is **symbiotic**: psychology informs design, and evaluations inform psychology. At Georgia Tech the HCI class is **cross-listed in CS and Psychology**.
  - **Example: Apple psychologists (1992)** observed people forming **piles** of related material (an informal filing system), designed an interface mimicking it, then used the results to understand how people manage workspaces. (This is the **Pile metaphor**, also Example 14 in Houde & Hill.)

**HCI = Research + Design** ⭐⭐
- **Research**: understanding users, their needs, evaluating interactions with prototypes. **Design**: designing interactions using known principles (**distributed cognition, mental models, universal design**).
- ⚠️ **They aren't isolated**: **research informs design and design results inform research**. This mirrors the user's **feedback cycle**. "This is the heart of what HCI is."
- The cycle appears anywhere humans use computers for tasks: desks, phones, watches, touch and gesture, VR and AR.
- The course aims to be **not just *about* HCI but an *example* of HCI**.

**AI and HCI** ⭐ (new content)
- **The fundamentals of HCI remain the same** despite AI.
- **AI as a tool for HCI**: simulate needfinding, build prototypes faster, rehearse evaluations, analyze large A/B data. ⚠️ These **make design faster** (speed and quality) but **don't change the nature of the process**.
- **AI is itself a computer**, so **designing AI agents that interact with humans *is* HCI** (human–AI interaction).
- **Marti Hearst** (keynote at a GT conference): as technology improves, **interaction becomes more *natural***. First we interacted on the computer's terms → the **mouse** (dragging like in the real world) → the **desktop/folder metaphor** → **touch and voice** → **LLMs** (natural language) are **the next step on this path**.
  - What made ChatGPT revolutionary is **how human-like the interaction is**, not just the data. Image AI can't make anything Photoshop couldn't, but **AI tools are new, far more intuitive interfaces to the underlying task**.
- **Jakob Nielsen** ("on the Mount Rushmore of HCI"): AI introduces the **third user interface paradigm** in computing history. **Users tell the computer *what* they want, not *how* to do it** (e.g. "remove that person in the background" vs. selecting pixels and painting over).
- **Think of AI as an interface**: its role is to help a user achieve a task, and **everything about good UIs applies to AI too**. HCI explains why AI is sometimes frustrating (→ the 2.5 discussion of consistency and perceptibility).

---

### 1.2 Introduction to CS 6750 ⭐

**Learning goals** (what you should **understand / know**) ⭐⭐
1. **Common principles** in HCI: the tried-and-true rules for designing good interactions.
2. **The design life cycle**: how interfaces go from **conception → prototypes → evaluation**, especially **the role of iteration**.
3. **The expanse of the HCI field and its current applications**: domains (healthcare), technologies (VR), emerging techniques (**sonification**).

**Learning outcome** (what you should be able to **do**) ⭐⭐
- One outcome: "**To design effective interactions between humans and computers.**" Each part matters:
- **"Design"** takes **two forms**:
  1. An **activity**: **applying known principles to a new problem** (e.g. applying feedback principles).
  2. A **process**: **gather information → develop design alternatives → evaluate with users → revise**.
  - Thermostat: apply feedback and error-tolerance principles **and** create ideas, get feedback, revise.
  - ⚠️ **Both are needed**: don't ignore decades of experience, but **applying principles alone doesn't guarantee a good design**. These two map onto the **principles (Unit 2)** and **methods (Unit 3)** content.
- **"Effective"** ⭐: **defined in terms of your goal**.
  - Usually the goal is **usability** (the default assumption).
  - It could be **research** (deliberately making thermostats **harder to read** to study how people perceive whether they work).
  - It could be **changing behavior** (reducing a home's **carbon footprint**: show **neighbors' usage**, let people set **energy goals**, even make the thermostat **physically harder to turn**).
- **"Between humans and computers"** ⭐: we design **interactions**, not interfaces, programs or tools. **"We're designing tasks… how people accomplish their goals."** Don't set out to design **a thermostat**; design **the way a person controls the temperature in their home** → that leads to the **Nest**. "**That subtle shift in emphasis is powerful.**"

**Learning strategies** (how the knowledge is imparted) ⭐⭐
- **Video material**: **learning by example** (running examples throughout), **learning by doing** (design challenges; optional and unverified), **learning by reflection** (connect to your own experience).
  - ⚠️ Danger: **you are not your user**. Your own experience can give a **false sense of expertise**, so the course pushes you out of your comfort zone.
- **Georgia Tech course**: **peer learning, collaborative learning, learning by teaching, communities of practice** (student, teacher, partner roles) + **project-based learning** (form a team early around a problem; it could become a real product or research).

**Learning assessments** (how we check the goals and outcomes)
- Mirror the outcome: you **design effective interactions**. Start small (improve existing interfaces, small design challenges), then scope up: **investigate individually → merge into teams to prototype and evaluate**.
- ⭐ **Evaluated on the final design *and* the process that produced it.**
- Assessments change semester to semester; check your semester's materials.

**Course structure**: lessons are mostly independent. Order: **principles** (design) → **methods** (research; the iterative design life cycle) → **applications** (the HCI community at large). This mirrors **design informs research ↔ research informs design**.

**5 Tips for doing well in CS 6750** ⭐
1. **Look over the assignments early** (some need coordination with users).
2. **Start the assignments early** (inspiration comes from your daily life).
3. **Participate** (forums: peers' knowledge is as valuable as the videos).
4. **Select an application area to explore** and revisit it mentally.
5. **Leave behind what you know** (or try): HCI is about a **grounded understanding of users' needs**, not assumptions; don't design only from your own experience.

---

### 1.3 Exploring HCI ⭐⭐

- HCI is becoming **ubiquitous** (cars, fridges). Keep **cutting-edge application areas** in mind; you'll revisit your chosen area throughout the course (and in **Unit 4**).
- **Three categories** (the delineation is **artificial; there's lots of overlap**, e.g. AR enables context-sensitive computing):
  - **Technologies** = **emerging technological capabilities** that enable new interactions.
  - **Domains** = **pre-existing areas** that could be **disrupted** by computer interfaces.
  - **Ideas** = **theories about how people interact with interfaces and the world**; they **span** technologies and domains.

| Category | Areas |
|---|---|
| **Technologies** | Virtual Reality · Augmented Reality · UbiComp & Wearables · Robotics · Mobile |
| **Ideas** | Context-Sensitive Computing · Gesture-Based Interaction · Pen- and Touch-Based Interaction · Information Visualization · CSCW · Social Computing |
| **Domains** | Special Needs · Education · Healthcare · Security · Games |

**Technologies**
- **Virtual Reality**: **replaces** real-world visual, auditory (sometimes olfactory or kinesthetic) stimuli. Challenges: **motion sickness**, **feedback on gestural interactions**. Uses beyond games: tourism, commerce, art, education; a **Michigan lab uses VR to treat phobias** (a safe but authentic space).
- **Augmented Reality** ⭐: **complements** what you see and hear in the real world, rather than replacing it (e.g. **Google Glass** overlaying driving directions; live translation; restaurant reviews on the street; museum and park info tailored to students). ⚠️ It relies on **cameras**, which raises **societal concerns** (→ "Interfaces and Politics" in Unit 2).
- **UbiComp & Wearables** ⭐: **ubiquitous (pervasive) computing** = **embedding computing power in more and more everyday objects**; related to the **Internet of Things**; enabled by cheaper microprocessors. Means considering computer use while **driving or running**, and **smart devices that take on cognitive load** (fridges that track contents). **Wearables**: exercise monitors (most common), smartwatches, Google Glass, AR headsets, **advanced hearing aids**, **robotic prosthetics**. Pushes HCI into territory **usually reserved for human factors and industrial design**.
- **Robotics**: an emerging subfield, **human-robot interaction (HRI)**; the **first HRI conference was 2006 in Salt Lake City**. Questions: robots not harming humans through faulty reasoning; integrating robots into social life; loss of demand for human work (HCI + AI + philosophy); concrete ones: natural voice and touch interaction, **subtle feedback confirming input**, **humans teaching robots** (not just programming) or robots teaching humans.
- **Mobile** ⭐: a "**mobile-first world**". Challenges: **limited screen real estate**, **less precise input**, **distracted users**. Opportunities: a computer with you at all times (navigation, stargazing); related to context-aware computing, ubicomp, AR. Joyner's big open question: **why don't people write essays or program on phones?** What would make phones true desktop replacements?

**Ideas**
- **Context-Sensitive Computing** ⭐: "What time is it?" → "You can go ahead and go to lunch". This makes sense only with **context**. **Context is fundamental to human–human interaction**, so computers need contextual knowledge (e.g. a phone that detects you're in the car and opens Maps and Audible).
- **Gesture-Based Interaction**: we naturally communicate with gestures (even an entire **sign language**). Examples: **Microsoft Kinect** (healthcare, gaming), **wristbands** reacting to hand motions. The **fingers have some of the finest muscle movements**, enabling many possible interactions (maybe **typing invisibly in the air** via wrist-muscle sensing).
- **Pen- and Touch-Based Interaction**: technology comes **full circle** (we used to interact directly with things; computers added interfaces; now they capture natural interaction). **Touch shortens the distance between user and task** (a first-time mouse user looks back and forth between screen and mouse). Touch lacks **precision**, which **pen-based** interaction restores (Udacity's on-screen writing; art, music, **web comics**).
- **Information Visualization** ⭐: communicating data-science conclusions to ordinary people. A napkin drawing isn't HCI, but **computers allow complex, animated, interactive re-representation**. ⭐ Fits HCI methods perfectly: a good interface **matches the user's mental model to the task's reality**, and a good visualization **matches the reader's mental model to the phenomenon's reality**. "**A visualization is just a representation of data.**"
- **CSCW (Computer-Supported Cooperative Work)** ⭐⭐: using computers to support **people working together**. Two dimensions: **time** and **place**.

| | **Same place** | **Different place** |
|---|---|---|
| **Same time** | the course film crew (camera, teleprompter, co-located computers) | workplace chat: **Slack, HipChat** |
| **Different time** | **museum kiosk** where visitors enter their hometown to build a map | **this course** (recorded long ago, watched far away) |

  - CSCW often mediates cooperation **across geographic or temporal borders**, but it also helps **co-located, simultaneous** cooperation.
- **Social Computing**: how **computers affect the way we interact and socialize**. Includes **re-creating social norms** in computational systems (**emojis/emoticons** as virtual re-creations of tacit interaction), online gaming, **Wikipedia**, social media, **dating websites**: all areas where computing intersects social life.

**Domains**
- **Special Needs** ⭐: computing can **compensate for disability, injuries, aging**. **Robotic prosthetics** (HCI + robotics: understand intended use and tasks). **Bruce Walker's Sonification Lab (Georgia Tech)**: communicating data to **blind** people **using sound**. Ideas: VR for paralysis; AI + context-aware computing for an **autonomous wheelchair**. A small population, but **indescribable impact**.
- **Education** ⭐: Joyner's favorite. A twist: **you might not always want to make things as easy as possible** ("**desirable difficulties**"), but ⚠️ cognitive load should come from **the material, not the interface**. "The worst thing you can do in HCI for education is raise cognitive load because students are busy thinking about your interface." **Many noble edtech efforts failed due to poor HCI.**
- **Healthcare**: massive data must **connect to real people**: tools for doctors to compare diagnoses; patients monitoring their own health; info-vis of decisions; context-aware warnings; personal health apps (**Fitbit**, **MyFitnessPal**) succeed if usable, ideally invisible. **VR for exercise** and **VR therapy** (confronting fears and anxieties in a safe but authentic place).
- **Security** ⭐: the most secure strategy is weakened **if people refuse to use it**. "**For security to be useful it has to be usable.**" HCI helps by (1) **making actions easier**: **CAPTCHAs** went from distorted letters to a **checkbox** that recognizes **human-like mouse movement**; (2) **communicating the rationale**: password requirements feel **arbitrary** unless explained; a **gamified** password form ranked you against others.
- **Games** ⭐: "**one of the purest examples of HCI**". They show **logical mapping** (controller actions should feel like acting in the world) and **constant feedback cycles**. ⚠️ **Many video game review criticisms are really criticisms of bad HCI** (hard controls, unclear outcomes, penalties too low or high). The tight task–interface connection means **task frustrations quickly reveal interface problems**.

---

## 2.1 Introduction to Principles

### Core idea: Users → Interface → Task ⭐
- HCI = **users use interfaces to accomplish tasks**. The focus is the **user ↔ task interaction *through* the interface**, not just user ↔ interface.
- ⚠️ Novice mistake: **jumping to the interface before understanding the task**.
  - Thermostat example: focusing on the interface leads to button placement and screen layout. Focusing on the **task** ("control the temperature of the house") leads to the **Nest** (learns, acts autonomously). Task focus gives **revolutionary** designs; interface focus gives **iterative** ones.
- Morgan swiping a credit card: the task is **not** "swiping the card". It is **completing a purchase / exchanging goods**.

### 5 Tips for Identifying a Task ⭐
1. **Watch real users.** Don't just speculate or brainstorm.
2. **Talk to them.** Ask about their goals and motives (have them think aloud).
3. **Start small.** Look at the smallest operators first. Don't assume you already understand the task.
4. **Abstract up.** Keep asking *"why?"* until you are beyond your design's scope (swipe card → purchase → acquire goods → repair car).
5. **You are not your user.** You're designing for *everyone* who does the task.

### Useful vs. Usable ⭐
- **Useful** = lets the user achieve the task. It is a **low bar** (a paper map is useful).
- **Usable** = the real concern (a GPS navigation app). Understanding the **task** of navigation let designers **offload cognitive load** onto the interface. Designing "a better map" would never have produced a nav app.

### Three Views of the User ⭐⭐ (very testable)

| | **Processor** | **Predictor** | **Participant** |
|---|---|---|---|
| Human is… | sensory processor: input in, output out (like another computer) | someone who predicts the outcomes of actions (maps input → output) | a participant in a larger **environment / context** |
| Interface must fit… | **known human limits** (sense, memory, physical ability) | **what humans know** (knowledge, expectations; help them learn) | **the context** (competing attention, other people/tasks) |
| Evaluate with… | **quantitative experiments** (timing, reaction speed) | **qualitative studies**, often **ex situ** (task analysis, cognitive walkthroughs) | **in situ studies** (real-world context) |
| Psych roots | **Behaviorism**: Watson (Little Albert), Pavlov (classical conditioning), Skinner (operant conditioning). Only **observable behavior**, no introspection | **Cognitivism**: cognitive revolution of the **1950s**; Chomsky, Susan Carey, McCarthy, Minsky, Newell, Simon (classical AI). What goes on **inside the mind** | **Functionalism**, **systems psychology**; mostly from original HCI / human factors research. Hutchins (**distributed cognition**), Lucy Suchman (**situated action**), Gavriel Salomon (learning with cultural tools), Bonnie Nardi (**activity theory**) |
| ✅ Pros | can use **existing data**; **objective comparisons** | **more complete picture** (the *why*); can target **different expertise levels** (novices) | evaluates **in context**; captures an **authentic** level of attention |
| ❌ Cons | no *why* behind differences; **can't differentiate expertise**; good for **optimization, not redesign** | analysis is **expensive**; **subject to bias**; still **ignores the broader context** | **hard to perform**; needs **real, functional interfaces**; many **uncontrollable variables** |

- ⚠️ In the predictor view, **the user** does the predicting, not the interface.
- The course mostly uses **predictor + participant**. Processor is "not the view we'll generally take for good design".
- ⚠️ The lecture says behaviorism was dominant in "the late 19th century" (that's the lecture's wording; historically it's more early-to-mid 20th).
- **Each model's pros cover another's cons.** Use **all three at different phases** (Tesla example):
  1. **Participant**: ride along with drivers, see them fumble returning to the same locations.
  2. **Predictor**: interviews show they only need "home" and "work" bookmarks.
  3. **Swipe-to-navigate** design (home ↔ work).
  4. **Processor**: time it to measure the efficiency gain.
- **GPS turn warning**: processor view → reaction time is < 1 sec, so warn 1 sec ahead (**bad**). Predictor → they need time to slow down and turn. Participant → screaming toddler, traffic… so give **multiple reminders and plenty of time**.
- Joyner's examples: a timesheet asking for hours per task = **processor** (bad fit). The Udacity classroom (progress bar, transcript) = **predictor**. The Sleep alarm app = **participant**.

### User Experience (UX) at three levels ⭐
- UX design = creating systems that dictate how the user will experience them. **There is always a UX** ("like the weather"), designed or not.
- UX includes the emotional, personal and experiential side, and whether a person **feels the interface was designed for them**.
- **Individual** level: age, sex, race, gender, experiences, expectations.
- **Group** level: e.g. Facebook/email made school reunions less important.
- **Societal** level: Twitter and the Arab Spring (**unintended**). Facebook adding civil-union relationship statuses (**intentional**; it both reflected and helped normalize change).
- Conclusion: the **best interfaces let users spend as much time as possible thinking about the task** (not the interface).

---
## 2.2 Feedback Cycles

### Why feedback cycles matter ⭐
- A **feedback cycle** = the exchange of input and output between a user and a system to accomplish a goal. **We do something → see the result → adjust.** Called "arguably the **most fundamental concept** of HCI".
- They are **ubiquitous**, with or without computers (reading, driving, walking, Rubik's cube).
- Several definitions of **intelligence** are built on feedback cycles:
  - **Colvin**: adjusting to one's environment.
  - **Dearborn**: learning or profiting by experience.
  - **Adaptive behavior**: acting, then changing based on results.
  - **Schank**: getting better over time.
- Nearly all of HCI can be seen as feedback cycles: person ↔ task, person ↔ interface, or multi-person / multi-interface systems.

### Gulf of Execution ⭐⭐
- "**How do I know what I can do?**" It is the distance between the user's **goals** and the **actions** needed to realize them. In other words, the difference between what the user thinks they should do and what they actually have to do.
- **3 components:**
  1. **Identify the goal in the context of the system.** Example: VCR/DVR user wants to *record*; in on-demand video the intention becomes "*call up* the existing show".
  2. **Identify the actions** needed.
  3. **Execute the actions** in the interface. You may know the actions but not where to find them.
- **Microwave example**: goal = heat chili. Intent = microwave 1 min. Actions = Time Cook → 1:00 → Start.
  - A "**press 1**" shortcut **narrows** the gulf (fewer actions) but can **widen** it for novices (harder to identify the action).
  - The microwave keeps both: a hard but **discoverable** way (novices) and a short way (experts).
  - The best bridge may be **helping the user reframe their intention** ("reheat until ready" sensor mode).

#### 5 Tips: bridging the Gulf of Execution ⭐
1. **Make functions discoverable** (clearly labeled, no manual needed).
2. **Let the user mess around.** Make it safe; **no actions that can't be undone**.
3. **Be consistent with other tools** (Ctrl+C / Ctrl+V; floppy-disk save icon).
4. **Know your user.** **Novices** value help *identifying intentions and actions* (menus, discoverability). **Experts** value *executing* actions efficiently (command line).
5. **Feedforward** = feedback on what the user *might* do; it helps predict the result of an action (e.g. Facebook pull-to-refresh icon appears before you finish pulling).

### Gulf of Evaluation ⭐⭐
- The distance between the system's **output** and the user's understanding of whether their **goal was achieved**.
- **3 components:**
  1. **Physical form of the output** (visual, sound, vibration).
  2. **Interpretation**: what does the output mean? (a phone vibrating in your pocket: what was it?)
  3. **Evaluation**: does that interpretation mean the **goal was accomplished**? (A form says "received", but was it *accepted*?)
- On-demand video: menus disappear after pressing play. An expert interprets "loading"; a novice thinks it's broken. **Fix: a buffering icon.**
- **Thermostat example**: is the heat on? You hear a click (easy to miss), or feel the vent (hard to reach). That is a **large gulf of evaluation**. Fix: a "heat on" indicator. Ideally it would also say **why** something failed (e.g. the wrong mode is set).

#### 5 Tips: bridging the Gulf of Evaluation ⭐
1. **Give feedback constantly**, at every step (input received, what input was received, progress).
2. **Give feedback immediately**, even before the full response (icons grey out when tapped).
3. **Match the feedback to the action.** Subtle action → subtle feedback; significant action → significant feedback.
4. **Vary your feedback**: auditory or haptic, not just visual (the screen is where the interaction happens, so visual feedback can get in the way).
5. **Leverage direct manipulation** (dragging, pinching).

### Norman's 7 Stages of Action ⭐⭐
- Goal → **(Execution bridge)** Plan → Specify → Perform → **World** → **(Evaluation bridge)** Perceive → Interpret → Compare → Goal
- Norman calls them **bridges** (not gulfs) because these user behaviors bridge the gulf between **goal** and **world**.
- **The 7 questions** (design checks):
  1. How easily can one **determine the function** of the device?
  2. … tell what **actions are possible**? *(plan)*
  3. … determine the **mapping from intention to physical movement**? *(specify)*
  4. … **perform** the action?
  5. … **perceive** the system state?
  6. … tell if the system is in the **desired state** / interpret it?
  7. … determine the **mapping from state to interpretation** (compare to the goal)?
- As user thoughts: *What do I want to do? What are the alternatives? What can I do? How do I do it? What happened? What does it mean? Is it okay?*
- ⚠️ **Interpreting** = understanding what happened. **Comparing** = checking it against the **original goal**.
- **Levels of processing** (spanning both execution and evaluation):
  - **Visceral**: raw physical activity and perception ≈ *raw reaction*
  - **Behavioral**: specifying behaviors and interpreting outcomes ≈ *deliberation*
  - **Reflective**: planning and comparing to the goal ≈ *metacognition*

### Examples to remember
- **Good:** a phone that quietly clicks per keypress. **Bad:** a phone that loudly shouts every letter. *Small actions → small feedback.*
- **Basement breaker** (Joyner): the goal was clear (reset the breaker), but the reset button was on the outlet. That is a **large gulf of execution**. "You weren't watching?" means no feedback on performance, a **gulf of evaluation**.
- **David's car**:
  - The push-start button sits where the key used to go → **consistency with expectations** narrows the gulf of execution.
  - Must press the **brake + button**; nothing warns you until you get it wrong (**gulf of execution** problem). The dashboard alert afterwards is clear (**short gulf of evaluation**).
  - Improvement: show the alert every time the driver gets in. This helps novices and doesn't widen the gulf for experts. Also use **two distinct sounds** (pressed vs. car started).
- **Credit card readers** ⭐:
  - **Swiping**: no feedback on speed; acceptable input is **bounded on both sides** (too fast or too slow).
  - **Insertion**: physically easier (can't push too far) and gives **rich, immediate physical feedback** (the card stops). But it creates a **new problem: forgetting the card**.
    - Fixes: a buzzer (noisy, like ATMs); pairing with a phone (expensive); **force card removal before the receipt and goods are handed over** (simple).
  - ⚠️ Real lesson: the task isn't "swipe/insert"; it's "**pay for purchases**" → tap-to-pay with a phone.
- **Exploring HCI**: healthcare (interpreting test results); **gestures** have a wide gulf of evaluation (hard to know how a gesture was interpreted, whereas touch is clear).

---
## 2.3 Direct Manipulation & Invisible Interfaces

### Direct Manipulation ⭐⭐
- **Definition:** the user should feel as much as possible like they're **directly controlling the object of their task** (e.g. pinch or drag a photo to enlarge it vs. tapping a "zoom in" button).
- Arguably the **ultimate way to narrow both gulfs**. Common now, but it was **revolutionary** in HCI history.
- **Desktop metaphor**: files and folders mimic physical ones, so *moving* them should mimic physically moving them.
- **Progression of directness:**
  1. **Command line** (`ls`, `mv file folder`): you must *remember* commands and parameter order, get little feedback, and the experience is unlike the physical task. It is **efficient once learned**, though.
  2. **Mouse**: click and drag gives instant feedback (the file disappears, a sound plays). More direct, **but still a gap** (you map hand movement → cursor; clicking ≈ grabbing).
  3. **Touchscreen**: "more direct than ever". Hold and drag the icon itself, no prior knowledge needed.
- General heuristic: **help the user interact as closely as possible with the *target of their task*.**

### Paper Spotlight: Hutchins, Hollan & Norman (1985) "Direct Manipulation Interfaces" ⭐⭐
- Two aspects of directness: **Distance** and **Direct Engagement**.
- **Distance** = the distance between the user's goals and the system (≈ the gulfs).
  - "The feeling of directness is **inversely proportional to the amount of cognitive effort** it takes to manipulate and evaluate the system."
  - **Semantic distance** = the difference between the user's goals and their *expression* in the system → "**how hard it is to know what to do**." Maps to the *identify intentions + identify actions* parts of the gulf of execution.
  - **Articulatory distance** = the distance between that expression and its *execution* → "**how hard it is to actually do what you know to do**." Maps to the *execute actions* part.
  - Figure 6 cycle: goals → intentions → actions (form of input) → execution → system → output (form) → interpret meaning → evaluate against goals.
  - Example: rotating the PDF figure. Pressed rotate, it went the wrong way, interpreted that, pressed twice more.
- **Direct Engagement** = ⚠️ **what sets DM apart** from just a good feedback cycle. It is "the qualitative feeling that one is **directly engaged with control of the objects**, not with the programs, not with the computer, but with the **semantic objects of our goals and intentions**."
- ⚠️ You can have **low distance without being direct manipulation**. Distance applies to all feedback cycles; **direct engagement** is the DM-specific part.

### DM examples ⭐
- **VR**: 3D design in 3D (no 2D→3D translation) and rotating objects by hand. **Challenge:** gesture/VR lacks **haptic feedback** (real objects "push back").
- **Emoji reflection**: insert the emotion matching your *facial expression* (wink to wink) instead of picking from a list.
- **Babies (Lucy, 18 months) and even cats** can use tablets because of DM.
- **Mac touchpad exercise**: what you do to the touchpad should mirror what you'd do to the screen itself.

| Gesture | DM? |
|---|---|
| Press to click | ✅ yes |
| Two-finger tap = right-click | ❌ no (learned, not natural) |
| Two-finger scroll | ✅ yes (pulling the page) |
| Two-finger double-tap zoom | ❌ no |
| Pinch to zoom | ✅ yes (grabbing and stretching) |

- **Making indirect manipulation feel direct**: swiping right-to-left on the touchpad brings up the Notification Center **on the right** (the touchpad acts as a mini screen). **Animation** reinforces it: spreading fingers → windows fly off to the sides; pinch → Launchpad zooms into view.
  - DM is also about designing **interfaces that lend themselves to interactions that feel direct**.
- Gestures/VR: DM depends on **immediate feedback that maps directly to the interaction**, which is hard without touch.

### Invisible Interfaces ⭐⭐
- **Invisible interface** = the user **spends no time thinking about the interface**, only the task. Example: a stylus on a tablet feels like paper (invisible), while drawing with a mouse feels very visible.
- **Good design** = *metaphorically* invisible. **Bad design** = *literally* invisible (gesture interfaces need great feedback for this reason).
- **Invisibility by Learning** vs **Invisibility by Design**:
  - ⚠️ Invisibility through learning **does not mean the design is good**. The steering wheel became invisible through months of practice, classes and a test. Our users might give us a minute, not a year.
  - **Goal: invisible by design**, from the first moment of use. "When you do things right, people won't be aware you've done anything at all." This is why people **underestimate the complexity of HCI**.
  - "This course could be retitled **Creating Invisible Interfaces**." Usable design = interfaces that **disappear between the user and the task**.

### 5 Tips: Invisible Interfaces ⭐
1. **Use affordances.** The visual design shows how it's used (buttons press, dials turn, switches flick).
2. **Know your user.** Invisibility means **natural interactions for novices** and **efficiency for experts**.
3. **Differentiate your user.** Give multiple ways to do a task (Edit menu → Copy for discoverability; Ctrl+C for efficiency).
4. **Let your interface teach.** Menus show the hotkeys next to commands.
5. **Talk to your user.** If they talk about the **interface** rather than the **task**, the interface is visible.

### Examples
- **Portal 2**: "look up at the ceiling" sets the **inverted-Y camera preference** invisibly, with no options screen. This is invisible by design.
- **Universal remote design challenge**: a **voice interface**. Voice commands usually **aren't discoverable**, but TV watching already has a **natural vocabulary** ("watch Community"), so the system figures out the source (DVR, On Demand, live).

---
## 2.4 Human Abilities

### Framework: Input → Processing → Output ⭐
- **Input** = how stimuli from the world are **perceived** (senses).
- **Processing** = **cognition**: how the brain stores and reasons over input (memory, learning, cognitive load).
- **Output** = how the brain controls actions in the world (**motor system**).
- ⚠️ This lesson deliberately takes something like the **processor view** of the user. It treats the human like a computer that consumes input and produces output.

### Sensation & Perception ⭐
| Sense | Key facts | Design implications |
|---|---|---|
| **Visual** | Center of the eye: **focus, color, tracking movement**. Periphery: good at detecting **motion**, poor at color and detail. **Color blindness: ~1 in 200 women, ~1 in 12 men.** Sight is **directional** (look away or close your eyes and you miss it). Acuity **declines with age**. | Put **important details in the center**; use the periphery only for alerts; **don't rely on color** to use the interface (only to emphasize info that's already there); adjustable font sizes. Most HCI concepts tie to vision. |
| **Auditory** | Discerns **pitch and loudness**; very good at **localizing** sound (a near quiet sound vs. a far loud one). **Not directional**: you can't close your ears, so it's **hard to filter out**. | Good for **alerts**, but risks overwhelming the user or **sharing info with people nearby**. |
| **Haptic** | Feels only **direct contact**: **pressure, vibration, temperature**. Can't easily filter it out, **but it is private** (only the touched person feels it). | Good for **personal feedback**. Traditionally natural (keys go down); with **touchscreens, motion control and VR it must be designed in explicitly**. |

- **Design challenge (message alerts)**: alert in a pocket or on a table without disturbing others. Use the **light sensor/camera**: light detected → flash or light the screen; dark → vibrate. Not perfect (purse, face-down), so **iterate**.

### Memory: three kinds ⭐⭐
**1. Perceptual store / working memory**
- Lasts **less than a second**.
- **Baddeley & Hitch (1974)** model:
  - **Visuospatial sketchpad**: visual info for active manipulation ("picture a pencil").
  - **Phonological loop**: verbal and auditory info.
  - **Episodic buffer**: integrates the other systems and handles **chronological ordering**.
  - **Central executive**: coordinates all three.
- Baseball scoreboard flash: **domain expertise** helps.
- **Chess study** ⭐: experts beat novices at remembering **realistic** boards but were **no better on random boards**. Expertise and rehearsal **delay the decay** of the perceptual buffer.

**2. Short-term memory** ⭐ (biggest design concern)
- Capacity: **4–5 chunks** (the old "**7 ± 2**" idea has been revised; ⚠️ the course says 4–5).
- **Chunking** = grouping bits of info into one chunk. Real words < pseudo-words (pronounceable) < random letters (each letter = 1 chunk) in difficulty.
  - Phone-number formatting: 10 digits → 3 chunks.
- **Recognition is easier than recall** → menus and toolbars are everywhere because users only need to **recognize** commands.
- Takeaways: don't make users hold too much; **help them chunk**; **leverage recognition over recall**.

**3. Long-term memory**
- **Seemingly unlimited**, but **harder to get things in**. You generally need to load something into **short-term memory several times**.
- **Leitner system** (flashcards): cards you know move to a less-frequently-reviewed pile, and the ones you miss go back to daily review. The **least-remembered items are loaded into STM most often**, which solidifies them in LTM.

### Cognition: Learning ⭐
- Interfaces should need **minimal learning** but also **teach efficient use over time** (PowerPoint: Edit → Copy shows the hotkey).
- **Procedural** knowledge = **how to do** something (actually pasting). **Declarative** knowledge = **knowledge about** something ("what's the hotkey for paste?").
- **We communicate with declarative knowledge, but HCI is mostly procedural.**
- Experts become **unconsciously competent**, so it's hard to turn procedural knowledge into declarative knowledge. ⚠️ Designers are domain experts, so they tend to **design things easy for themselves but hard for others** (→ "you are not your user").

### Cognition: Cognitive Load ⭐⭐
- Metaphor: the brain has **limited resources** like a CPU. Calculus at home (60%) vs. on a test (+50% stress → not enough). This explains **test anxiety**.
- **Two applications:** (1) **reduce the cognitive load posed by the interface** so users focus on the task; (2) **understand the context**: what else competes for resources (e.g. a GPS while driving).
- **Programming** = very high cognitive load. IDE **inline error checking** offloads work → "**distributing cognitive load**" between user and computer (→ distributed cognition).

#### 5 Tips: Reducing Cognitive Load ⭐
1. **Use multiple modalities** (visual + verbal), so one channel isn't overloaded while the other sits idle.
2. **Let modalities complement each other.** ⚠️ Different content in each channel *increases* load; they should support or illustrate each other.
3. **Give the user control of the pace.** No disappearing-menu timers that cause stress.
4. **Emphasize essential content and minimize clutter.** Balance with discoverability (don't list 500 options; emphasize the common ones).
5. **Offload tasks.** Show what the user entered on a previous screen; automate manual steps.

### Motor System ⭐
- What users can **physically** do: speed and **precision**.
- **Spotify Android widget**: in the notification tray, the **X (close)** is isolated in a corner (fine). On the **lock screen**, X sits **right next to Skip**, so while running or driving users close the app by accident.
  - ⚠️ This is **not a perception or memory error**; it's a **motor/precision error in context**.
  - Fix if constrained: make the interface **error tolerant** (double-tap to close; mute and give 5 seconds to confirm) to **reduce the penalty for errors**.
- Domain mapping: gestures and wearables → **motor**; ed tech → **cognition**; VR → **perception** (plus physical interaction).

---
## 2.5 Design Principles and Heuristics

### The four sets ⭐⭐
| Set | Source | # | Focus |
|---|---|---|---|
| **Don Norman** | *The Design of Everyday Things* | **6** (newer editions add a 7th: **conceptual models**, which is its own lesson) | general usability; "most famous" set |
| **Jakob Nielsen** | *Usability Inspection Methods* | **10 heuristics** | usable for **both design and evaluation** (Norman + Nielsen later formed the **Nielsen Norman Group**) |
| **Larry Constantine & Lucy Lockwood** | *Software for Use* | **6** | general usability |
| **Ronald Mace** (NC State) | **Principles of Universal Design** | **7** | usable by **everyone regardless of age, disability**, etc. |

- Joyner merges the **29** combined principles into **15**. ⚠️ They are **guidelines, not hard rules**, and they often **conflict** (tensions).

### Which set each of the 15 principles comes from (memorize!) ⭐⭐
| # | Principle | Norman | Nielsen | C&L | Universal Design |
|---|---|:-:|:-:|:-:|:-:|
| 1 | **Discoverability** | ✅ | ✅ (recognition over recall) | ✅ (*visibility*) | |
| 2 | **Simplicity** | | ✅ (aesthetic & minimalist) | ✅ | ✅ (simple & intuitive use) |
| 3 | **Affordances** | ✅ | | | |
| 4 | **Mapping** | ✅ | ✅ (match system & real world) | | |
| 5 | **Perceptibility** | (≈ feedback) | ✅ (visibility of system status) | | ✅ (perceptible information) |
| 6 | **Consistency** | ✅ | ✅ (consistency & standards) | ✅ (*reuse*) | |
| 7 | **Flexibility** | | ✅ (flexibility & efficiency) | | ✅ (flexibility in use) |
| 8 | **Equity** | | | | ✅ (equitable use) |
| 9 | **Ease** | | | | ✅ (low physical effort) |
| 10 | **Comfort** | | | | ✅ (size & space for approach and use) |
| 11 | **Structure** | | | ✅ | |
| 12 | **Constraints** | ✅ | ✅ (error prevention) | | |
| 13 | **Tolerance** | | ✅ (user control & freedom) | ✅ | ✅ (tolerance for error) |
| 14 | **Feedback** | ✅ | ✅ (help users recognize, diagnose, recover from errors) | ✅ | |
| 15 | **Documentation** | | ✅ (help & documentation) | | |

> **Norman's 6:** Discoverability (visibility), Feedback, Affordances, Mapping, Constraints, Consistency (+ signifiers and conceptual models in later editions).
> **Nielsen's 10:** Visibility of system status · Match between system and real world · User control and freedom · Consistency and standards · Error prevention · Recognition rather than recall · Flexibility and efficiency of use · Aesthetic and minimalist design · Help users recognize, diagnose, and recover from errors · Help and documentation.
> **C&L's 6:** Structure, Simplicity, Visibility, Feedback, Tolerance, Reuse.
> **Universal Design's 7:** Equitable use, Flexibility in use, Simple and intuitive use, Perceptible information, Tolerance for error, Low physical effort, Size and space for approach and use.

### Principles in detail

**1. Discoverability** ⭐
- Norman: can you figure out **what actions are possible** and where and how to perform them?
- Nielsen: **minimize memory load** by making objects, actions and options visible (→ **recognition over recall**).
- C&L **visibility**: make needed options visible *without distracting with extraneous or redundant info*.
- PowerPoint menus = discoverable. **Mac Cmd+Shift+4 screenshot = not discoverable** (OS-level shortcuts often aren't).
- **Gesture/voice commands aren't discoverable** (flip phone to reject a call, say "shoot" for a selfie). Fix: **in-context tips** (flash a message in the title bar when a gesture could have been used) plus a log of them.

**2. Simplicity** ⭐
- **Tension with discoverability**: too many visible things make it harder to find anything.
- Nielsen: dialogues shouldn't contain irrelevant or rarely-needed info; every extra unit **competes** with relevant info.
- C&L: make **simple, common tasks easy**; use the user's own language; give good shortcuts.
- UD (**simple and intuitive use**): easy to understand **regardless of experience, knowledge, language skills or concentration level**.
- Examples: the **Windows 10 Blue Screen** (softer, plain language, technical detail **de-emphasized but still present**); **NYC parking signs** simplified.

**3. Affordances** ⭐⭐
- Norman: "the **relationship between the properties of an object and the capabilities of the agent** that determine just how the object could possibly be used." The design **tells you how to use it** (door handle, button, knob). Similar to Dix et al.'s *familiarity* principle.
- **An affordance for one person isn't one for everyone.** It depends on the user (e.g. someone who didn't grow up with door handles).
- The virtual world has **no inherent physical connection**, so we **create** it: buttons that look raised and depress when clicked; **visualize the space of options** (a color slider); **physical metaphors** (swipe to turn a page); and **signifiers** when there's no real-world analogy (a "Menu" label, arrows).
- **Vocabulary (technical, Norman)** ⭐⭐:
  - **Affordance** = an **inherent property** of the object (a door bar moves into the crossbar and opens the latch).
  - **Perceived affordance** = a property **attributed by a human observer** ("pushability"). **It can be wrong** (a pull handle on a push door).
  - **Signifier** = anything that **helps the perceived affordance match the actual affordance** (a push plate, a "PUSH" sign).
  - ⚠️ Technically you **can't "add an affordance"**; you **add signifiers** (like "adding tastiness to a dish"). In everyday practice people misuse the terms, and Joyner says that's fine.

**4. Mapping** ⭐⭐
- Norman: a math term, the **relationship between elements of two sets** (interface ↔ world).
- Nielsen: **speak the user's language** and follow real-world conventions (cut / copy / paste rather than "duplicate").
- ⚠️ **Nielsen's heuristic is the general goal; Norman's principle is one way to achieve it.**
- Example: **display-arrangement settings** mirror the physical monitor layout.
- ⚠️ **Affordance vs. Mapping** ⭐: affordance = **how to use it**; mapping = **what the effect will be**.
  - Color slider: the notch on the bar **affords** dragging. The white→black **gradient creates the mapping** (shows the effect).
  - **Light switches**: clear affordance (flip) but **no mapping** (which light?). **Stove dials** with burner icons have a mapping. Joyner's switches turned out to map **left-to-right** to the lights.

**5. Perceptibility** ⭐
- The user's ability to **perceive the state of the system**.
- Nielsen: **keep users informed** through appropriate feedback within reasonable time.
- UD: communicate necessary info effectively **regardless of ambient conditions or sensory abilities**.
- Similar to Norman's "feedback", but Joyner reserves *feedback* for errors.
- Good: light switches and oven dials show their state. **Bad: ceiling fan pull-chains** (no indication of speed setting, unknown number of settings, poor mapping between the two chains, and they only work if the wall switch is on).

**6. Consistency** ⭐⭐
- Norman: "consistency in design is **virtuous**". Lessons transfer. **If a new way is only slightly better, stay consistent.**
- Nielsen: users shouldn't wonder whether different words or actions mean the same thing; **follow platform conventions**.
- C&L (**reuse**): reuse internal and external components; maintain **consistency with purpose, not arbitrary consistency** (window color doesn't matter; renaming "copy" to "duplicate" does).
- Consistency **creates affordances by convention** (blue underlined links; menu order File, Edit, View; Ctrl+C/V/A).
- **Ctrl+Y in Visual Studio** ⭐: everywhere else it means **redo**; in VS it's **delete line** (redo = Shift+Alt+Backspace). Pressing it after undoing deletes a line and **wipes the redo tree**. The reason: consistency with **WordStar → Visual Basic 6**. Being consistent one way violated consistency another way.

**7. Flexibility** (Nielsen + UD) ⭐
- Nielsen: **accelerators** (hotkeys) speed things up for **experts**; cater to novices and experts; let users **tailor frequent actions**.
- UD: accommodate a **wide range of individual preferences and abilities**.
- Dix et al. also have **Flexibility principles** (customizability, multiple ways to do a task).
- Right-click → Cut vs. Ctrl+X: **both users are right**.

**8. Equity** (UD) ⭐
- Useful and marketable to people with **diverse abilities**. Provide the **same means for all users: identical whenever possible, equivalent when not**. **Avoid segregating or stigmatizing.**
- **Seems to clash with flexibility but is complementary**: equity = the **same user experience** for all; flexibility can be the **means**.
- **Password requirements** ⭐: give novices the same **security** experience as experts (security is part of UX). This may frustrate novices, which looks like a flexibility violation.

**9–10. Ease & Comfort** (UD; physical interaction)
- **Ease** (low physical effort): used efficiently and comfortably with **minimum fatigue**.
- **Comfort** (size and space): appropriate size and space for **approach, reach, manipulation and use regardless of body size, posture or mobility**.
- Became more relevant beyond the desktop: car seats with remembered settings, **mobile button sizes for users with tremors**, wearables, VR.

**11. Structure** (C&L) ⭐
- Organize the UI purposefully, based on clear and consistent models; **put related things together, separate unrelated things**, differentiate dissimilar things and make similar ones resemble each other. Helps the **user's mental model match the task**.
- Borrows from **pre-computer design** (newspapers and textbooks): the Wall Street Journal print vs. web layout.

**12. Constraints** ⭐⭐
- Many argue **there is no such thing as user error**: the system should prevent errors or allow recovery from them.
- Norman: constraints are **powerful clues limiting the set of possible actions**.
- Nielsen: **even better than good error messages is a design that prevents the problem**; eliminate error-prone conditions or **ask for confirmation**.
- Password screen: shows its rules (**soft constraint**, warns while you type) and **blocks non-keyboard characters** (**hard constraint**).
- **Norman's 4 types of constraints** ⭐⭐:
  - **Physical**: literally prevents the wrong action (3-prong plug, USB). ⚠️ The constraint shows up only *after* trying it wrong.
  - **Cultural**: social rules (face forward on escalators, form lines). Beware **intercultural differences**.
  - **Semantic**: inherent to the **meaning** of the situation (a rear-view mirror must reflect what's behind). It can change (autonomous cars).
  - **Logical**: **self-evident from the situation** (one screw left, one hole left).
- Constraints are **visible** on purpose. **Nissan Leaf** menu locked while moving: a constraint for **safety, not usability** ("less usable, more safe").

**13. Tolerance** ⭐
- Users shouldn't risk causing too much trouble by accident.
- Nielsen: a clearly marked "**emergency exit**"; support **undo/redo**. **Nielsen focuses on supporting experimentation**, which **enhances discoverability**.
- C&L: reduce the **cost of mistakes**, allow undo/redo, prevent errors. UD: **minimize hazards** and adverse consequences of accidental actions. Dix et al.: **recoverability**. C&L and UD focus more on **recovering from mistakes**.
- **Jef Raskin**: "A computer shall not harm your work or, through inactivity, allow your work to come to harm."

**14. Feedback** (in response to errors) ⭐
- Norman: feedback must be **immediate** and **informative**; **poor feedback can be worse than none** (old Blue Screen of Death: terrifying, cryptic).
- Nielsen: error messages in **plain language (no codes)**, **precisely indicate the problem**, **constructively suggest a solution**.
- C&L: keep users informed of actions, **changes of state**, errors, in clear, concise, unambiguous, familiar language.

**15. Documentation** (Nielsen) ⭐
- Placed **last**: the goal is to **avoid needing documentation**. If needed: **easy to search, focused on the user's task, lists concrete steps, not too large**. Modern docs are **task-framed**.

### Other sets of principles
- **Dix, Finlay, Abowd & Beale**: **Learnability** (how easily a new user grasps it), **Flexibility** (how many ways it can be used), **Robustness** (feedback and error recovery).
- **Jill Gerhardt-Powals**: cognitive engineering principles, reducing **cognitive load** (data processing, visualization).
- **Jef Raskin**, *The Human Interface*: "revolutionary" rules.
- **Foley et al.**: 2D/3D computer graphics.
- **Susan Weinschenk & Dean Barker**: holistic (linguistic and cultural sensitivity, tempo and pace, domain clarity); also a book on speech interfaces.

### AI and Design Principles ⭐ (new content)
- **Consistency** = the **biggest challenge** for AI interfaces. AI's strength is **variation**, but users need to **predict outcomes** (same actions → same results). Example: an email-finding AI with unpredictable success.
- **Perceptibility** ↔ **explainable AI** (making the AI's inner workings perceptible). A coding AI kept making the same unwanted change with no visibility into why. Variations happen, but the **reason** isn't perceptible.
- Conversational AI does well on **simplicity** (mimics conversation; easier to learn than Google or Facebook on day one) and **flexibility**. It has **few constraints** because there's little truly "bad input".
- Usually we design interfaces where **AI is a component, not the whole system**.

### Exploring HCI
- Gestures: **can't physically constrain**, so use feedback/feedforward. Complex domains: how simple *should* it be? Universal design failures carry **ethical and legal** risk.
- Conclusion: principles **only get you so far**. You still need **needfinding, prototyping and evaluation**.

---
## 3.1 Introduction to Methods

### Why methods?
- We rarely design for brand-new tasks; we design **new ways to do old tasks** (Facebook = a new way to socialize). Novelty must have a **purpose** grounded in understanding the user's task.

### User-Centered Design (UCD) ⭐⭐
- **Definition:** design that **considers the needs of the user throughout the entire design process**.
- Contrast: design to a **functional specification** (what the tool must technically do), or designers *believing* they understand users without checking.
- UCD = **prioritize users' needs while recognizing we don't know them**, so involve users at **every stage**.
- ⚠️ **We can't design great interfaces from guidelines and heuristics alone.** We must interact with users.

### ISO's 6 Principles of User-Centered Design ⭐⭐ (memorize)
1. Design is based on an **explicit understanding of users, tasks and environments**.
2. **Users are involved throughout design and development** (from interviews up to joining the design team).
3. Design is **driven and refined by user-centered evaluation**.
4. The process is **iterative** (it continues even after release).
5. The design addresses the **whole user experience**.
6. The design team includes **multidisciplinary skills and perspectives** (psychologists, designers, CS, domain experts).

### Stakeholders ⭐⭐
- **Primary** = **uses the tool directly**.
- **Secondary** = **doesn't use the system directly but interacts with its output**.
- **Tertiary** = **never uses it or its output, but is affected by its existence**.
- **Gradebook example**: teachers = primary; parents (receive progress reports) = secondary; **students = tertiary**. **Administrators**: could be any of the three depending on setup (directly monitor and intervene = primary; see aggregated reports = secondary; never interact = tertiary).
- Consider the effects on all stakeholders (e.g. **helicopter parenting** hurting students' metacognition and self-discipline).

### Reflection
- **Alan Cooper**, *The Inmates Are Running the Asylum* (2004): technology is like a **dancing bear**. People marvel **not because it dances well, but because it dances at all**.
- Joyner's early job: engineers built a config screen with 50+ settings and radio buttons and no grid. It was **technically functional but unusable**.
- UX is now a **major differentiator** in crowded markets (the Stash app for mutual funds).

### The Design Life Cycle (4 phases) ⭐⭐
1. **Needfinding**: a comprehensive understanding of the task (who, context, why).
2. **Design Alternatives**: multiple early ideas, so you **avoid getting stuck on one idea too soon**.
3. **Prototyping**: build the most promising ideas, from low fidelity (paper, verbal descriptions) to high.
4. **User Evaluation**: "**most importantly**". Put prototypes in front of real users; their feedback **restarts the cycle**.
- Each loop improves understanding, designs and prototypes. **It continues after launch** with live users.
- **Design life cycle ≈ feedback cycle**: designers do what users do; the "interface" is our design and evaluation tools.
- Goal of the cycle = **realize user-centered design**. Need users "**early and often**".

### AI in the Design Life Cycle ⭐ (new content)
Three ways AI helps:
1. **Jump-start a baseline** of user perspectives ("pretend you're a user"). ✅ Primes you with domain **vocabulary**. ❌ May **constrain your thinking too early**.
2. **Practice as if it were your user**: generate 20 fake survey responses, rehearse instructions. Like **rubber-duck debugging** with a duck that talks back. Generate **fake evaluation data** and analyze it to check you can answer your research questions (this can reveal data you forgot to collect).
3. **Speed up parts of the cycle**, especially **prototyping** (paper prototyping dates from when real UIs were slow to build).
- ⚠️ **AI is NOT your user. Nothing replaces real user feedback.** AI helps you **make the most of the time with users**.

### Qualitative vs. Quantitative Data ⭐⭐
- **Quantitative** = **numeric**. Allows statistical tests, formal conclusions, objective comparisons. **Strong for a narrow class of things.**
- **Qualitative** = **everything else** (descriptions, accounts, observations, natural language, open-ended responses, transcripts, bug reports). **Broader picture**, but it's **hard to draw formal conclusions**, it's **more prone to bias**, and it's **more expensive to analyze**.
- "**Quantitative gives the *what*; qualitative gives the *how* or *why*.**"
- Early (needfinding, first prototypes): mostly **qualitative**. After several iterations: **quantitative**.
- **Mixed methods** = both from the same participants → a more complete picture. In HCI we **almost always want a mix**.
- Exercise ⚠️: a **1–5 rating scale is quantitative** (measured numerically) even though it isn't continuous. The gaps between values aren't guaranteed equal. Counts of people mentioning office hours, % completing the survey, hours per week = quantitative. "What did you like?" responses, forum reviews, transcripts = qualitative.

### Types of Quantitative Data ⭐⭐
| Type | What it is | Example |
|---|---|---|
| **Nominal** (categorical) | counts of instances in **unordered categories** | how do you commute? (car, bus, bike) |
| **Ordinal** | categories with an **order**, but **unknown gaps** between them | 1–5 satisfaction (Likert) |
| **Interval** | **known, equal differences**, but **no true zero** → **no ratios** | time you leave for work (8 AM isn't "twice as late" as 4 AM); temperature (64° isn't twice as warm as 32°) |
| **Ratio** | interval **plus a true zero** → ratios are meaningful | commute length (30 min = twice 15 min) |

- **Sub-distinctions:**
  - Nominal: **single** vs. **multi-nominal** (can someone be in more than one category? e.g. several commute modes).
  - Nominal and ordinal: **binary** vs. **non-binary**. Binary ordinal = Pass/Fail in driver's ed. Binary data needs different statistical tests.
  - Interval and ratio: **discrete** (countable, e.g. self-reported whole minutes) vs. **continuous** (sensor-measured 31.2513 minutes).
- Joyner: **interval data is rare** in practice; interval and ratio use almost the same tests, and nominal and ordinal share some tests. **Most important: know what kind of data you're collecting.**

### Types of Qualitative Data ⭐
- Qualitative data types are defined **by how they're gathered**: **transcripts** (interviews, focus groups), **field notes** (naturalistic or participant observation), **artifacts** (reviews, existing interfaces).
- **Coding** ⭐ = converting free-form qualitative data into **numeric categories (usually nominal)** for analysis.
  - You lose richness, but the original data is still there.
  - It produces a **documented methodology**, which shows the analysis is **rigorous, not biased**.
- Running design challenge for Unit 3: **improving the MOOC recording process**.

---
## 3.2 Ethics and Human Research

### Why ethics?
- Ethics protect **participants' rights** AND ensure the **value/quality of the data**.
- **IRB (Institutional Review Board)** = the university organization governing **human subjects research**.

### Origins ⭐⭐
- Unethical experiments in the **first half of the 20th century** (Axis powers in WWII, and in the US):
  - **Milgram obedience experiment**: participants were tricked into thinking they gave lethal shocks.
  - **Tuskegee syphilis study**: rural African American men and syphilis (per the lecture: "intentionally injected").
  - **Stanford prison experiment**: participants were psychologically abused.
- **National Research Act of 1974** → created **IRBs** to oversee university research.
- **Belmont Report** → basic ethical principles research must follow **to receive government (federal) support**:
  - **Benefits to society must outweigh risks** to subjects.
  - **Subjects must be selected fairly** (a direct response to **Tuskegee**).
  - **Rigorous informed consent** (know what they're getting into, **can back out at any time**). "Perhaps most importantly."

### Value of research ethics ⭐
- IRB's main task: ensure **potential benefits are worth the potential risks**, and that **benefits are significant**.
- Many steps also ensure **good, useful data**. Example: **perceived coercion** skews data.
- "If the research isn't useful, **even the smallest risks outweigh the nonexistent benefits**."
- Training (certification) is about doing **good** research, not just **ethical** research.

### CITI training & IRB protocols ⭐⭐
- **CITI training** = required training for investigators in human subjects research. GT: **Group 2, Social and Behavioral Research Investigators and Key Personnel**. It is a prerequisite for being on a protocol.
- In this class: **pilot studies** (practice; not published). There is no real IRB protocol because **approval takes 6–8 weeks** and the semester is 17 weeks. **CITI is still required.**
- **IRB protocol** = a description of your study the IRB uses to grant permission. **6 main parts:**
  1. **Description** of the study (benefits and risks)
  2. **People** working on it (all must be trained)
  3. **Recruitment** procedures
  4. **Consent** procedures
  5. **Study** procedures
  6. **Data retention** procedures (storage, authorized access)
  - Plus conflicts of interest and external funding.
- **Amendments**: after approval, **any change** (new researchers, new procedures) must be submitted as an **amendment**.
- If you're **added** to someone's protocol, you must still understand it, because it governs what you do.
- **PI (Principal Investigator) must be added first and must be a faculty member.**
- Protocol contents: description; research design and methodology (what subjects experience, in what order; condition assignment); **duration** of participation; **data collection methods** (surveys, pre/post-tests, interview scripts); **benefits** (⚠️ benefits **don't have to be to the individual participants**, they can be to the community); **risks** (usability studies ≈ risks of normal computer work); statistical analysis plan (may be blank for qualitative work); start and end dates.
- GT used the **IRBWISE** tool. IRB usually responds in **~3 weeks**.

### Human subject interaction details ⭐
- **Number of subjects and genders**: don't waste participants' time; be fair to genders (early research **over-represented men**).
- **Vulnerable populations**: people who may lack capacity for true informed consent (e.g. 10-year-olds) need **special protections**.
- **Scientific justification for the number of subjects**: statistical (effect size) or qualitative (enough perspectives); external limits (class size).
- **Inclusion criteria** (who you target) vs. **exclusion criteria** (who you specifically exclude). Example: undergrads, **excluding** those who've already taken a CS class.
- **Recruitment** (GT subject pool) and **compensation** (often none; money if funded; extra credit in psych classes).
- ⚠️ Recruiting **your own students** creates a **perception of coercion**, so be explicit that declining has no consequences.

### Consent procedures ⭐⭐
- Usually **written consent required** (signed or digitally signed form).
- **Waiver of consent**: narrow circumstances, when **subjects won't be directly affected** (already-anonymized existing data; anonymous coffee-shop observation).
- **Waiver of documentation of consent**: **low-risk** research where the **signed form would be the only record of identity** (surveys, unrecorded interviews). Participants are informed at the start, and **continued participation = implied consent**.
- Always make clear that participants **can withdraw at any time**. Continued participation implies **continued consent**.
- **Deception or concealment** can be proposed. HCI example: telling participants an interface works when **a human is secretly generating the responses** (Wizard-of-Oz "Siri").
- **Data management**: password protection, encryption. Questions about DoD, radiation, nanotechnology (usually "no").

### Research Ethics and Industry ⭐⭐
- IRBs govern institutions that **receive federal support**. **Companies aren't bound by them**, and lots of industry A/B testing **would likely not pass IRB**.
- **Facebook emotional contagion study** ("Experimental evidence of massive-scale emotional contagion through social networks"): tweaked news feeds to see if they could **manipulate users' moods**.
  - Facebook: consistent with its **data use policy** (= consent). Facebook also has an **internal review**, and an external IRB reviewed it (per the lecture).
  - Critics: informed consent must be **specific to an experiment, temporary (a known period), and given without coercion**. "Don't agree → can't use Facebook" looks like coercion.
  - Arguments it was unethical: users **don't read terms of service**; **couldn't opt out** (only by quitting Facebook entirely, and they didn't know when the study ran); **not notified** they were in an experiment.
  - Possible fixes: **separate research consent** from general Facebook consent; **ask users to opt in**; **alert them when the study is done** (without revealing what's manipulated). Trade-off: these could affect results.

### Paper Spotlight: Jackman & Kanerva, "Evolving the IRB: Building Robust Review for Industry Research" ⭐
- Two **Facebook employees**, published in the **Washington and Lee Law Review**.
- Academic ethics guidelines **don't always address industry considerations**, so **create a new set of standards specifically for industry** (rather than just ignoring the irrelevant parts).
- Facebook's internal process **defers to a research-area expert**, and studies are referred to an **external reviewer** who decides whether additional or external IRB review is needed. This replicates IRB's key feature: **reviewers with no incentive to approve unethical studies**.
- ⚠️ Companies have **no strong legal obligation**; they **govern themselves**.

### Research Outside the US ⭐
- **Canada: TCPS-2**. **EU: GDPR** (applies to universities and companies). **Declaration of Helsinki**: international, for **medical** research (it can apply because HCI inherits from **psychology**).
- **University of Zurich / Reddit r/ChangeMyView study**:
  - AI bots posted persuasive replies; **bots were more persuasive than humans**, and the most effective ones **inferred info about the original poster**.
  - Some bots **invented personas** (trauma counselor, domestic violence survivor).
  - **No informed consent** (users didn't know a study was happening); the subreddit's **rules prohibited AI posts**. It ran **4 months: 1,500 posts from 34 accounts**.
  - The ethics committee advised a better approach, informing participants, and following platform rules. **That advice was not binding** and none of it was followed. This shows **gaps between oversight systems**.
  - **Casey Fiesler**: people have a reasonable expectation **not to be in experiments without consent**.
  - Should it be published? Pro: the harm is done, so benefit from the results. Con: rewarding authors **encourages similar unethical research**. The moderators asked the university to block publication; the university declined (so far).

### *Humankind: A Hopeful History* (Rutger Bregman)
- Stanford prison and Milgram are used to support **"veneer theory"** (coined by **Frans de Waal**): **morality is a thin cultural veneer over a selfish, brutish nature**.
- ⚠️ But these studies had **deep methodological flaws**:
  - **Stanford prison**: the PI **coached guards to be abusive** and threatened to remove insufficiently abusive guards.
  - **Milgram**: people continued **because they believed they were contributing to something good**, not out of obedience. Direct orders ("you must continue") made people **stop**; "the experiment requires you to continue" made them continue.
- Humans may have become dominant because we're **prone to cooperate**.

### Conclusion
- Respect participants at every stage: be wary of experiments that harm users, **only ask users to evaluate well-thought-out interfaces** (respect their time), and respect their viewpoints.

---
## 3.3 Needfinding and Requirements Gathering

### Big idea
- Needfinding = **first stage** of the design life cycle; find out what the user **really needs**.
- ⚠️ **Biggest mistake: jumping to design before understanding the user or task.** "When all you have is a hammer, everything looks like a nail." Come in with **as few preconceived notions as possible**.
- Running example: an **audiobook app for people who exercise** (Morgan).

### Data Inventory (7 questions) ⭐⭐
1. **Who** are the users? (age, gender, expertise)
2. **Where** are the users? (environment)
3. What is the **context** of the task? (what competes for attention)
4. What are their **goals**?
5. Right now, what do they **need**? (physical objects, information, collaborators)
6. What are their **tasks**? (physical, cognitive, social)
7. What are the **subtasks**?
- **Every needfinding activity should map to one or more of these questions.** Revisit the inventory at the end.

### Problem space & user types ⭐
- Define the **problem space** broadly. Turning off an alarm: the narrow view is the user ↔ keypad; the broad view asks where and why people need alarms (dorm security systems, office check-in systems).
- Methods go from the **most authentic general observation** toward **progressively more targeted** methods.
- **User types**: kids vs. adults; exercise experts vs. novices; audiobook experts vs. novices (business people who want to exercise while reading vs. exercisers who want something to do). **Do needfinding on all user types.**
- **Sony Walkman** succeeded by identifying different needs for different user types and marketing to each (*Doing Cultural Studies*, **Hugh Mackay & Linda Janes**).

### 5 Biases in Needfinding ⭐⭐ (very testable)
| Bias | What it is | How to avoid it |
|---|---|---|
| **Confirmation bias** | **We see what we want to see**; we notice only what confirms prior beliefs | look for signs you're **wrong**; test beliefs empirically; involve **multiple people** |
| **Observer bias** | **We subconsciously bias users** (more helpful with our own design; leading survey wording) | **separate experimenters with motives from participants**; **heavily script** interactions; have others **review scripts for leading questions** |
| **Social desirability bias** | **Participants want to be nice and help**, so they say nice things about the designer's interface | **hide the socially desirable response**; more **naturalistic observation**; record **objective data** |
| **Voluntary response bias** | **People with stronger opinions are more likely to respond** (reviews skew to 1s and 5s) → oversampling extremes | **limit how much survey content is shown before they begin**; **confirm conclusions with other methods** |
| **Recall bias** | **People are bad at recalling** what they did, thought or felt | study tasks **in context**; **think-aloud**; interview **during the activity** |
- Overall: use **multiple forms of needfinding**.

### Methods (from low intervention → high intervention)

**Naturalistic observation** ⭐
- **Observing people in their natural context** (Joyner watching people exercise in the park from his porch).
- Findings: many types of exercisers (walkers, joggers, bikers: leisurely vs. strenuous); bikers can't easily stop and pull out a phone; groups vs. individuals; stretching before and after could bookend a session.
- **Limits:** **ethically** limited (can't interact directly or capture identifying info like video or photos); **don't know what users are thinking**.
- **5 tips:** (1) **take notes**; (2) **start specific, then abstract** (avoid tunnel vision); (3) **spread out sessions** (several 10–15 min sessions, not 2 hours once); (4) **find a partner** and compare notes; (5) **look for questions** for targeted methods later.

**Participant observation**
- **Experience the task yourself** (Joyner jogging with an audiobook). He wanted to go back, re-listen, take notes vs. leave bookmarks.
- ⚠️ **You are not your user.** Don't over-represent your own experience; use it to **inform what you ask** users.

**Hacks and workarounds** ⭐
- **Hacks = ways users get around the interface** (use it in unintended ways or break out of it). Example: **Post-it notes** on a 6-monitor setup (can't be covered, don't take screen space, visible when the computer is off).
- ⚠️ Don't assume you know *why*. **Ask them.** They may just not know a feature exists (a different design challenge).

**Errors** ⭐⭐
- **Errors = slips or mistakes users make *within* the interface**. They reveal the user's **mental model**.
- **Slip**: the **mental model is correct** but execution goes wrong (typing hotkeys into the email window, forgetting it's active).
- **Mistake**: the **mental model is wrong or weak** (Joyner's confusion about the **Mac maximize button**).
- Hacks and errors are experienced **consciously** → recruit people to describe them.

**Apprenticeship & ethnography** ⭐
- For **complex tasks**: **become an expert yourself**.
- **Ethnography** = research a community or job **by becoming a participant in it**; more than participant observation, it means **integrating yourself and becoming an expert**.
- Example: Udacity **video editors**' complex workflow; Joyner would need to train under them.

**Interviews & focus groups** ⭐⭐
- Interview Morgan: hard to control playback (must stop, pull out the phone, unlock it to rewind).
- **Focus groups**: group interviews. They can elicit info that interviews don't, but risk **overly convergent thinking** (people agree with each other) → use them **together with interviews** and other methods.
- **5 tips for interviews:**
  1. **Focus on the six W's** (who, what, where, when, why, how); avoid yes/no and one-word questions (those suit surveys); use **open-ended, semi-structured** questions.
  2. **Be aware of bias** (smiling only at answers you like).
  3. **Listen**: the participant should do the vast majority of the talking.
  4. **Organize the interview**: introduction, lighter trust-building questions, a summary at the end; push forward or pull back on track.
  5. **Practice**: rehearse the whole interview with friends or colleagues.
- **Interview question exercise** ⭐:
  - ❌ "Do you exercise?" (yes/no) → ✅ "**How often** do you exercise?"
  - ❌ "Do you exercise for health or pleasure?" (**false dichotomy**) → ✅ "**Why** do you exercise?"
  - ✅ "What, if anything, do you listen to while exercising?"
  - ✅ "What device do you use to listen…?" (not "what smartphone", since they may not use one)
  - ❌ "**We're developing** an app… would that interest you?" (**social desirability bias**) → ✅ "Would you be interested in an app for…?"

**Think-aloud** ⭐⭐
- Users verbalize their thoughts **while performing the task, in context** (Morgan uses a voice recorder while running).
- ✅ Captures thoughts users **forget once the task is over**.
- ❌ ⚠️ It makes people think **more deliberately**, which **can change how they act**.
- **Post-event protocol** = get thoughts **immediately after** the activity (still fresh, less effect on performance).

**Surveys** ⭐⭐
- Other methods give **deep data from few users**; surveys give **broad data**: many responses, quickly, **objectively phrased**, **asynchronous, low cost** (Joyner got 150 responses in a week).
- Useful for deciding **what to ask in interviews or focus groups**.
- **Survey design ≈ interface design.**
- **5 tips:** (1) **less is more** (too many questions hurt response rate and reliability); (2) **be aware of bias**; (3) **tie questions to the inventory**; (4) **test it out** with colleagues; (5) **iterate** (let participants give feedback on the survey).

### Writing Good Survey Questions (6 "Be"s) ⭐⭐
1. **Be clear.**
   - **Label every point** on a scale, with parallel labels.
   - **No overlapping ranges** (0–2, 2–5 ✗).
   - **Define terms** ("tablet computer").
   - **Timebox frequency** ("in the past 7 days, how many times…" rather than rarely/occasionally).
2. **Be concise.** Plain language ("How clean was the car?"). ⚠️ **Clear and concise can conflict** (more detail = less concise).
3. **Be specific.**
   - Avoid **big-idea questions** ("satisfied with the interface?") → break into smaller ones.
   - Avoid **double-barrel questions** (asking two things at once: "speed *and* availability").
   - Avoid questions with **internal conflict** ("satisfied with your food?" → taste, temperature, appearance).
4. **Be expressive** (let the user be expressive).
   - **Emphasize opinions** ("too high, too low, or about right?").
   - **Ranges over yes/no**.
   - **At least 5 levels**.
   - **Allow multiple selections**.
   - **Allow "other" categories**.
5. **Be unbiased.**
   - Fixed options without "Other" bias users toward **anticipated answers**; even listed options can **suggest reasons** ("now that you mention it, reputation…") → leave **open-ended** until you know the answer space.
   - **No leading questions** ("Did our brand-new AI interface generate *better* recommendations?").
   - **No loaded questions** ("time **wasted** on social media").
6. **Be usable.**
   - **Progress bar**.
   - **Consistent page lengths**.
   - **Logical question order** (group by topic).
   - **Alert users about unanswered questions, but don't force them**.
   - **Preview it yourself** (actually fill it out, e.g. to catch checkboxes vs. radio buttons).

- **Bad survey exercise** ⭐:
  - Only endpoints labeled.
  - Should use an **odd number of options** (neutral middle).
  - Inconsistent scale sizes (1–4 vs. 1–6).
  - **Reversed scale direction** between questions.
  - "Why do you like to exercise?" is **leading** (assumes they like it).
  - "Have you listened to an audiobook this year?" is **yes/no** (it can't tell 1 from 100).

### Other data gathering methods
- **Critique existing interfaces** with evaluation methods (phone, app, website takeout ordering).
- **User reviews** of existing products (alarm clock apps).
- **Existing logs** (browsing data to predict the next page).

### Needfinding pros and cons exercise ⭐⭐ (likely MCQ material)
| Advantage | Methods |
|---|---|
| **Analyzes data that already exists** | **Naturalistic observation**, **Errors & hacks** |
| **Requires no recruitment** | **Naturalistic observation**, **Participant observation** |
| **No synchronous participation** | **Surveys** (main exception; it's why surveys scale) |
| **Investigates participants' thoughts** | **All except naturalistic observation** |
| **Occurs within the task context** | Naturalistic obs., participant obs., **apprenticeship, think-aloud** (best: you get the user's thoughts in context); errors & hacks debatable; interviews and surveys usually **not** |
| **Cheaply gathers lots of users' data** | **Surveys** |

### Iterative needfinding ⭐
- **Needfinding can be a cycle by itself.** Example: observation (joggers wear **one earbud**) → interview (*why?* to hear cars and people) → survey (how widespread?) → more observation (in which environments?).
- Evaluation results feed back into needfinding. ⚠️ **It's a mistake to do one needfinding stage and then just loop between prototyping and evaluation.** "The output of evaluation is more needfinding."
- **Pay special attention to places where the data conflict.**
- Book-reading design challenge: the hard part is **deciding who the users are**. **Define the user and task**, then design deliberately for them.

### Representing the need ⭐
- Formalize into something usable: **step-by-step task outline** (down to the operator level) → **hierarchical network** → **structural relationship diagram** → **flowchart** with decision points and interruptions. (Similar to the outputs of **task analysis**.)

### Defining requirements ⭐⭐
- **Specific and evaluatable.**
- From **user tasks**: **functionality** (what it can do), **usability** (how interactions must work), **learnability** (how fast users can start), **accessibility** (who can use it).
- From **external project requirements**: **compatibility** (devices), **compliance** (privacy), **cost**.
- Used to **evaluate** interfaces later.
- For AR/VR: first understand how people do the task **now, without your interface**.

---
## 3.4 Design Alternatives

### The two biggest mistakes ⭐⭐
1. **Biggest mistake:** jumping straight to designing an interface **without understanding users or the task** (from 3.3).
2. **Second biggest mistake:** **settling on a single design idea (or a single genre of ideas) too early.**
   - Being **too allegiant to existing designs** (tweaking the thermostat would never produce the Nest) → **distance yourself from existing solutions**, at least initially.
   - Sketching button sizes while observing exercisers → **tunnel vision** that misses voice and gesture.
   - ⚠️ Fleshing out ideas you don't use **is not a waste of time**: you learn more about the problem, and the **final design is usually a combination** of alternatives (the security system has both a **keypad and a key-chain** remote).
   - Design = an iterative process of **brainstorming, combining, abandoning, revising and improving**.

### Problem space vs. design space ⭐
- **Problem space** = the problem itself, defined **as far as possible from current interfaces** ("disabling a security system as we enter a home").
- **Design space** = the area in which we design solutions (currently wall-mounted plus portable devices; it could expand to voice, phones, wearables).
- Goal of this phase: **explore and grow the design space**; don't narrow too early.

### Individual brainstorming ⭐⭐
- ⚠️ **Research says start with *individual* brainstorming** (counter-intuitive): brainstorming is most effective when it generates many ideas, and **groups coalesce around ideas early**.
- Ideas can be a few words or a sentence. **Don't judge, don't reject.** Get silly (design for your cat, for someone with three arms). Joyner's messy page had voice, gestures, transcription, **on-skin interface**, **AR (Google Glass)**, **Twiddler keyboard**.
- **5 Tips:**
  1. **Write down the core problem** and keep it visible (divergent but grounded).
  2. **Constrain yourself** (at least one idea per category; e.g. ≥3 non-traditional interaction ideas; ideas that are too expensive or impossible).
  3. **Aim for 20** ideas.
  4. **Take a break** (days, not minutes; write down new ideas as they come).
  5. **Divide and conquer** (split into subproblems: note-taking and review; hands-free playback control).

### Challenges in group brainstorming ⭐⭐ (Thompson, 2008: four blockers)
1. **Social loafing**: people **don't work as hard in groups**; responsibility is shared and deflected.
2. **Conformity**: people want to agree → **convergent thinking** (fewer, less varied ideas). Brainstorming needs **divergent** thinking.
3. **Production blocking**: **dominant individuals** make it hard for others to be heard; ideas get weight from **volume, not strength**.
4. **Performance matching**: people **converge in passion and performance** → loss of momentum; it usually **saps the energy of enthusiastic people**.
5. *(Joyner's addition)* **Power dynamics and biases**: tacit pressure to build on the boss's ideas; biases based on gender, age, race.
- ⚠️ Group brainstorming isn't to be avoided; go in with **plans to address these issues**, ideally **after individual brainstorming**.

### Rules for group brainstorming ⭐⭐
- **Osborn (1957):**
  1. **Expressiveness**: share any idea out loud, however strange.
  2. **Nonevaluation**: no criticizing or evaluating yet.
  3. **Quantity**: as many as possible.
  4. **Building**: build on others' ideas.
- **Oxley, Dzindolet & Paulus (1996):**
  1. **Stay focused** on the goal.
  2. **No explaining ideas** (say it and move on, no justifying).
  3. **When you hit a roadblock, revisit the problem** (say it aloud again).
  4. **Encourage others** to speak up.
- All 8 are about individuals, so they **only work if *everyone* follows them** → post them publicly and call each other out.

### 5 Tips for group brainstorming (activity design) ⭐
1. **Go through every individual idea** (do individual brainstorming beforehand).
2. **Find the optimal size**: generally **no more than 5 people** (or use intermediate groups).
3. **Set clear rules for communication**, e.g. a **20-second timer** per speaker.
4. **Set clear expectations**: time or number-of-ideas targets so people know where they are.
5. **End with ideas, not decisions**: let ideas percolate, then choose later.

### Fleshing out ideas → narrow to 3–4 to prototype ⭐
- "**You can't generate good ideas without generating a lot of ideas.**"

**Personas** ⭐⭐
- **Fictional characters representing users**, with a name, a face, motivations, when and where they exercise, what books they like, feelings. Lets you **mentally simulate** them ("What would Anika do?").
- Create **at least 3–4 personas** (more for more stakeholders), and make them **quite different** to cover the range.
- Personas are **personal and empathetic**.

**User profiles** ⭐⭐
- **Formulaically generate many profiles** from **variables** (novice/expert; casual/serious readers; high/low motivation; tech literacy; frequent/occasional use) to explore the **full design space**.
- **Frequent users** → prioritize **efficiency**. **Occasional users** → **discoverable and visible** (every visit is like the first). **Both** → efficient-but-discoverable, or **two interaction methods** (menu + hotkeys).
- ⚠️ Inexperienced designers either **design for everybody** (rarely works) or **for no one in particular** (parts suit different users; the whole suits no one).

**Timelines** (≈ journey maps) ⭐
- **Stretch a persona out over time**: what triggers exercising → setup → start audiobook → exercise → stop.
- **Journey maps** usually cover **much longer periods** (a person's whole life, interests, where they're heading). Timelines are **narrower** (the task period).
- Ask: what prompts the task? What leads up to it? **How do they feel at each stage?** How does each alternative affect the experience? (Anika who **hates** exercise → low motivation, so frustration may make her quit. Anika who **loves** it → may forget to start the book, so a location reminder helps.)

**Scenarios & storyboards** ⭐⭐
- **Storyboard** = a **sequence of diagrams or drawings** outlining what happens in a particular scenario.
- Timelines are **general/routine**; scenarios and storyboards are **specific**: a particular person, in a particular way, with particular events.
- **Fire engine scenario**: Morgan misses 30 seconds. **Touch** → stop, pull out the phone, pause. **Voice** → wait until it passes ("too loud to hear the book" also means "too loud for the phone to hear you"), then say "Rewind". **Gesture** → pause with a gesture, then resume.
- **Three degrees of freedom** (persona × scenario × design alternative); you **don't need to explore every combination**.
- Some combinations **rule out alternatives** (loud areas kill voice; carrying weights kills gestures).
- **Video prototyping** = a video mock-up of someone using the interface (storyboards taken to the extreme).

**User modeling** ⭐⭐
- Use **task analysis** (e.g. **GOMS**: goals, operators, methods, selection rules; cognitive task analysis) to map how users achieve goals in each alternative.
- ⚠️ **Personas** = **personal and empathetic**; **user models** = **objective, measurable, comparable** (you can compare efficiency between designs).

### Pros & cons exercise ⭐⭐ (likely MCQ)
| Advantage | Method(s) |
|---|---|
| **Includes the entire task context** | **Scenarios** (arguably personas and timelines) |
| **Includes the user's context** | **Personas, user profiles** (arguably scenarios and timelines) |
| **Delineates the target audience** most cleanly | **User profiles** |
| **Outlines general workflows** | **User modeling** (timelines partly, but they focus on thinking and feeling) |
| **Captures activity over time** | **Scenarios, timelines, user modeling** |
| **Captures edge cases** | **Scenarios** (others focus on routine interactions) |

### Exploring Joyner's ideas
- **Rule out technologically infeasible** ideas (skin interfaces, AR) and **practically infeasible** ones (a small team → no dedicated wearable).
- Timelines showed users **value efficiency in getting started**. Personas showed **high cognitive load** → **sacrifice features for simplicity**.
- **Final 3 alternatives**: (1) **touch/smartphone app** (flexible, but you must pull out the phone); (2) **gestures** (smartwatch or Fitbit); (3) **voice** (doubles as note-taking) → prototyping.
- Choosing a technology first (e.g. AR) is "putting the **cart before the horse**". That's fine for learning: you alter the task rather than the design.
- Healthcare: personas for **nurses, doctors, patients, managers, family**.
- **Goal of the phase:** generate lots of ideas, then **synthesize into a handful worth prototyping**. All of these are **thought experiments**.

---
## 3.5 Prototyping

### Big idea
- Prototyping = **build things you can put in front of users**, but **not the whole interface** first. Get **feedback as quickly as possible**; go from **low fidelity → high fidelity** over iterations.
- **Early prototyping** = rapid revision of preliminary ideas (first few iterations). **Late prototyping** = finishing touches, or revising a live design.

### 4 key concepts ⭐⭐
1. **Representation**: *what is the prototype?* A spectrum of ease to build: **verbal** (just a description, changeable on the fly) → **paper** (drawn, can be crumpled and redrawn) → … → **functional** (takes a lot of time). Only build complex ones once the ideas are **vetted**.
2. **Fidelity**: the **completeness or maturity** of the prototype. **Low** (paper, simple drawings, easy to change) → **high** (wireframes, working interfaces). Representation and fidelity are **closely related / heavily correlated**.
3. **Evaluation** (what each prototype lets you evaluate):
   - **Low fidelity → relative *function*** (can it do what it's designed for? can users tell what to press?).
   - **Wireframes → *readability*** (needs font size, real layout).
   - **High fidelity → *performance*** (task time, which design leads to more purchases).
4. **Scope**: **Horizontal** = covers the **whole design, shallowly**. **Vertical** = a **small portion in great detail**. Facebook: vertical = the status-posting screen; horizontal = the whole site. Usually **horizontal early → vertical later**, though you'll move back and forth.
- Other questions (iterative vs. revolutionary change; how executable it must be) mostly fall under these four.

### Trade-offs ⭐
- **Low fidelity**: easy to create and modify, **not good for detailed or comprehensive evaluation**.
- **High fidelity**: detailed feedback, **hard to build**.
- Start low and move higher once you have **evidence the design is sound**. ⚠️ Don't become a "**runaway train of designing**". Design deliberately, get feedback often.

### 5 Tips for prototyping ⭐⭐
1. **Keep prototypes easy to change** (rapid revision).
2. **Make it clear it's a prototype.** If it looks too good, users focus on **superficial elements** (colors, fonts).
3. **Be creative.** Don't let the prototype type constrain the feedback; do whatever gets feedback.
4. **Evaluate risks.** How much would you lose if users hated the parts they haven't seen yet? **If it's more than a couple of hours of work, get feedback.**
5. **Prototype for feedback.** Prototype for the **kind of feedback you want** (not font choices while exploring big alternatives).

### Types of prototypes ⭐⭐
**Verbal prototype**
- **Literally describing the design** to the user. The **lowest fidelity** possible. Easy to do, **hard to do effectively**.
- Risks: **social desirability bias** (ask for **specific, critical feedback**); **does the user really understand?** (expert blind spot).
- Use **analogies**: "**Instacart = Uber for groceries**."

**Paper prototype**
- **Drawing the interface on paper** (screens or even vehicle control layouts).
- The **nature of paper tells users what feedback you want** (layout, not font). Morgan never commented on color or font. She asked for "where I am in the book", and it was **revised immediately**.
- **Card-based prototyping** ⭐ = **each screen on a different card**; swap cards to **simulate interaction**. Walking through it revealed the note button belongs on the **main screen**.

**Wizard of Oz** ⭐⭐
- For **voice or gesture** interfaces (things paper can't capture). Named after "**Pay no attention to that man behind the curtain**."
- **A human behind the scenes does what the interface would do.** "The user can **interact authentically** with the system while **a human supplies functionality that hasn't yet been implemented**."
- Morgan demo: play / pause / note / bookmark → discovered the need for "**close note**", and Morgan wanted playback to resume **5 seconds back**. Can get very complex.

**Wireframing** ⭐
- More detailed tools to **mark up what an interface might look like**: font size, colors, **screen real estate**.
- Tools: PowerPoint, Google Drawings; paid **Balsamiq, Axure** (professionals and teams); **Visio, InDesign**; free **Pencil Project, FrameBox**.
- An open challenge: prototyping for **VR/AR** (can't use a 2D canvas).

**Physical prototype** ⭐
- For physical or 3D designs. ⚠️ **It doesn't have to actually work.** Many designers wrongly think they need a working version.
- Joyner used his **car key fob** to stand in for a Bluetooth button device: test the intuitiveness of the buttons, and whether holding something disrupts running.

### Prototyping pros and cons exercise ⭐⭐ (likely MCQ)
| Advantage | Verbal | Paper | Card | Wizard of Oz | Wireframe | Physical |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| **Revisable during interaction** | ✅ | ✅ | ✅ | ✅ | | |
| **Disguises superficial details** | ✅ | ✅ | ✅ | ✅ | | |
| **Simulates interaction** | | | ✅ | ✅ | (✅) | (✅) |
| **Easily distributable to remote users** | | | | | ✅ | |
| **Prototypes look and feel** | | | | | ✅ | ✅ |
| **Allows mobility** | | | | ✅ | | ✅ |
- We must move from designing **interfaces** to designing **interactions**; verbal and paper don't really cover interaction.
- **Look and feel** = the **inverse** of disguising superficial details: superficial elements with a significant user impact.
- Paper prototypes depend on the **conversation around them**, so Joyner would only send **wireframes** to remote users.

### Design Life Cycle Revisited ⭐⭐
- ⚠️ **Misconception:** "finish prototyping, *then* evaluate." **Wrong.** **One prototype = one iteration through the cycle.** Paper prototype → **evaluate** → (more needfinding, brainstorming) → raise fidelity only if it was successful; otherwise make another low-fidelity prototype.
- Cycles run on **very different time scales**: **as short as one minute** (sketch a fix while sitting with the user) or **months** (only after several cheaper cycles).

### Multi-Level Prototyping ⭐
- ⚠️ **Not all prototypes have to be at the same fidelity at the same time.** Facebook (a complete app) can prototype a new **status box** with sketches or wireframes.
- Multi-function apps (LinkedIn):
  - **Bottom-up** = design the **individual screens first**, then the overall experience.
  - **Top-down** = design the **overall experience of moving between screens first**, then the screen contents.
- Emerging domains: **gesture and voice → Wizard of Oz**; AR and wearables need **more creativity**.
- Conclusion: prototyping's value = **getting feedback**. **User evaluation is the key to user-centered design.**

---
# Readings

> About 10 questions come from ~15 readings, so expect **roughly one question per reading**. Know each reading's **main argument, key terms, and memorable examples**.

---

## R1.1a — Norman, *The Design of Everyday Things*, Ch. 1: "The Psychopathology of Everyday Things" ⭐⭐

**Main idea:** design failures (not people) cause confusion with everyday things. Good design needs **discoverability** and **understanding**, achieved through the fundamental principles of interaction.

- **"Norman doors"**: confusing doors are named after him (push vs. pull vs. slide).
  - **European post office story**: a friend was **trapped between two rows of glass doors** with no visible hardware or hinges. Designed for **beauty, not utility**; he pushed on the hinge side.
  - Fix: a vertical push plate or visible pillars, which are **natural signals with no labels needed**.
- Two most important characteristics of good design ⭐:
  - **Discoverability**: is it possible to figure out what actions are possible, and where and how to perform them?
  - **Understanding**: what does it all mean? How is the product supposed to be used?
- Example: an Italian **washer-dryer** in England. The engineering-psychologist husband refused to touch it; the physician wife **memorized one setting**.
- **Three design areas** ⭐:
  - **Industrial design**: **form and material**; optimize function, value, appearance for user and manufacturer.
  - **Interaction design**: **understandability and usability**; how people interact with technology.
  - **Experience design**: **emotional impact**; quality and enjoyment of the total experience.
  - **HCD is a philosophy and a set of procedures; the other three are areas of focus** (Table 1.1).
- **Machines** follow rigid rules and require people to be **precise and accurate** (which we're bad at). "**It is the duty of machines and those who design them to understand people.**"
- Engineers are "**too logical**"; they design for people as they wish them to be, not as they are. "Even experts make errors" → **design assuming people will make errors**.
- **Three Mile Island**: operators were blamed ("human error"), but the **control rooms were so poorly designed that error was inevitable**. This changed Norman's view.
- **Human-Centered Design (HCD)** ⭐: an approach that puts **human needs, capabilities and behavior first**, then designs to accommodate them.
  - Good design needs **good communication from machine to person**, especially **when things go wrong**.
  - Understanding comes primarily through **observation** (people are often unaware of their true needs).
  - The HCD principle: **avoid specifying the problem as long as possible**; iterate on repeated approximations with rapid tests.
- **Fundamental principles of interaction** ⭐⭐: discoverability results from five concepts, **affordances, signifiers, constraints, mappings, feedback**, plus a sixth, perhaps the most important: **the conceptual model**. ("Experience" matters; **cognition and emotion are intertwined**.)

### Affordances ⭐⭐
- "A **relationship** between the properties of an object and the capabilities of the agent that determine how the object could possibly be used." **An affordance is not a property, it's a relationship.** A chair affords sitting, and lifting only for agents strong enough.
- **Anti-affordance** = the prevention of interaction (glass blocks passage, but its invisibility hides the anti-affordance, so **birds fly into windows**).
- The concept originated with **J. J. Gibson** (ecological psychology, "**direct perception**", "information pickup"). Norman disagreed with Gibson about internal processing; Gibson would turn off his hearing aids during arguments.
- Affordances exist even when not visible; **visible affordances give strong clues**.

### Signifiers ⭐⭐
- Designers misused "affordance" ("I put an affordance there"), so Norman introduced **signifiers**.
- "**Affordances determine what actions are possible. Signifiers communicate where the action should take place.**" We need both.
- A signifier = **any mark or sound, any perceivable indicator that communicates appropriate behavior**. It can be **deliberate** (a PUSH sign) or **accidental** (a trail through snow; people waiting on a platform; a **bookmark's position shows how much is left**; e-readers lose this).
- **Misleading signifier**: **rubber pipes** blocking a park road (they look like an anti-affordance, but vehicles can drive over them).
- Accidental affordance → signifier: a flat wall top at **KAIST** became a place for drink cups.
- The London hotel **sink stopper** (push down to drain): no signifier, and it forces you to dirty clean hands.
- **Hand-lettered signs on doors = poor design.**
- Summary: affordances = possible interactions (some perceivable, some not); perceived affordances often act as signifiers but can be ambiguous; **signifiers must be perceivable**. **In design, signifiers are more important than affordances.**
- The designer-mentor dialogue (restaurant app with swipe gestures): arrows aren't affordances, they're **signifiers**.

### Mapping ⭐
- A math term: the **relationship between elements of two sets** (switches ↔ lights).
- **Natural mapping** = taking advantage of **spatial analogies** (seat-shaped **Mercedes seat control**; steering wheel). Tillers, tank tracks, wheelchairs all work through a compelling conceptual model.
- Some natural mappings are **cultural or biological** (up = more). **Grouping and proximity** come from **Gestalt** psychology. Many "natural" mappings are **culture-specific**.

### Feedback ⭐
- Communicating the results of an action. Elevator and crosswalk buttons pressed repeatedly show that feedback is missing.
- Must be **immediate** (**even a 0.1-second delay** is disconcerting) and **informative**. Cheap beeps and lights are uninformative.
- **Poor feedback can be worse than none.** **Too much feedback** = a "backseat driver" (the dishwasher beeping at 3 a.m.); too many alarms get **ignored or disabled**.
- Feedback must be **planned and prioritized** (unobtrusive for unimportant, attention-capturing for important).

### Conceptual Models ⭐⭐
- "An explanation, usually highly simplified, of how something works. It **doesn't have to be complete or even accurate as long as it is useful**." (Files and folders; the cloud.)
- **Mental models** = conceptual models in people's minds. People can hold **multiple, even conflicting** models.
- **Scissors** = a good conceptual model (holes are affordances and signifiers; hole sizes are constraints). The **Junghans digital watch** (5 buttons) = no good model.
- **Refrigerator (GE)** ⭐: two controls labeled "freezer" and "refrigerator" suggest **two independent thermostats (a false model)**. In reality there is **one thermostat plus a control for the proportion of cold air**, and a **24-hour** wait for feedback.
- **System image** ⭐⭐ = the combined information available to the user (physical structure, documentation, signifiers, websites).
  - **Figure 1.11**: the **designer's conceptual model** ↔ **system image** ↔ **user's mental model**.
  - Designers can't talk directly to users, so **the entire burden of communication is on the system image**.
- **Paradox of technology** ⭐: the technology that **simplifies life by adding functions also makes devices harder to learn and use** (wristwatch evolution). Solution: agreed-upon **standards**.
- **Design challenge**: needs **multiple disciplines** (marketing: price; engineering: reliability; manufacturing; support) and **great management**. Clashes happen when **disciplines operate independently**.

---
## R1.1b — MacKenzie, *HCI: An Empirical Research Perspective*, Ch. 1 "Historical Context" ⭐⭐

**Main idea:** a history of HCI's emergence (1940s → 1980s) and the role of **empirical research** (observation and experiment, reported so others can **verify or refute** it).

- "In the beginning there were humans. In the **1940s came computers**. In the **1980s came interaction**." Early computers were guarded and used only by engineers and scientists. The **vi editor's lack of mode feedback** is a classic UI foible.
- MacKenzie defines a **user study = "an experiment with human participants."**
- HCI's main ancestor is **human factors / ergonomics** (a science and a field of engineering concerned with human capabilities, limitations, performance, and efficient, safe, comfortable systems). **HCI = human factors narrowly focused on computing**, but it is broad in scope (psychology, sociology, anthropology, cognitive science, CS, linguistics).
- **ACM** founded **1947**. **SIGCHI** = the Special Interest Group on Computer-Human Interaction.

### Timeline ⭐⭐ (memorize)
| Year | Event | Key facts |
|---|---|---|
| **1945** | **Vannevar Bush, "As We May Think"** (*Atlantic Monthly*) | Director of the Office of Scientific Research, adviser to FDR, led 6,000 scientists in WWII. Problem: the growing "maze" of knowledge (≈ information overload). Proposed the **memex** with **associative indexing** (≈ **hyperlinks and bookmarks**); inspired by the **telephone exchange**. Some ideas (dry photography) now seem naïve. |
| **1962** | **Ivan Sutherland's Sketchpad** (MIT PhD, EE) | **Light pen** manipulating geometric objects with **constraints**. "We have been **writing letters to, rather than conferring with**, our computers." The **first direct manipulation interface**. **No user study** (he was an EE student). |
| (1983) | **Ben Shneiderman** (U. Maryland) **coined "direct manipulation"** | DM features: **visibility of objects, incremental action, rapid feedback, reversibility, exploration, syntactic correctness of all actions, replacing language with action** |
| 1977 | **Alan Kay** (Xerox PARC): **Dynabook** concept | never built; the conceptual basis for laptops, tablets, e-books |
| **1963** | **Douglas Engelbart invents the mouse** (SRI; for the **NLS "oN-Line System"** hypertext project) | replaced the **light pen** (fatiguing to hold in the air); two perpendicular **potentiometers** with metal wheels. Patent filed 1967, issued 1970. |
| **1967** | **English, Engelbart & Berman**: **arguably HCI's first user study** | compared **mouse, light pen, joystick (position control and rate control), knee-controlled lever, Grafacon**. Measured **access time** and **motion time**. 13 participants. The knee lever looked fastest only because its **access time = 0**. **Light pen 2.43 s vs. mouse 2.62 s**, but **the mouse error rate was less than half any other device's**. **Counterbalanced**; **no ANOVA**. IV = input method; DVs = **task completion time, error rate**. |
| 1978 | **Card, English & Burr** (Xerox PARC) | re-confirmed the mouse's advantage; **rolling ball** replaced the wheels (Rider, 1974) |
| — | Engelbart honors | **ACM Turing Award (1997)**, first **SIGCHI Lifetime Achievement Award (1998)**. Mouse **commercialized only in 1981 (Xerox Star)** |
| **1981** | **Xerox Star** (8100 Star Information System), launched at the **National Computer Conference** | **first commercial system with a GUI**: **WIMP** (windows, icons, menus, pointing device), **direct manipulation, WYSIWYG**, **desktop metaphor** (really an "office metaphor"), **bit-mapped display**, Ethernet. **"Open a document" rather than "invoke an editor"** (files, not programs). Predecessor: the **Alto** (1973, never sold). Required **event-driven programming** (vs. sequential), **Smalltalk**, **Model-View-Controller** (Alan Kay's team). **~10 years of development.** **Not a commercial success**: **not a personal computer** (a networked office workstation), **$16,000**, **closed** architecture (no VisiCalc) |
| 1977 | Apple II + **VisiCalc** | the first spreadsheet, the first "**killer app**" (700,000+ copies). Commodore PET, VIC-20, C64, TRS-80 were personal but had command-line interfaces for hobbyists |
| **1983** | **"Birth of HCI"**, marked by three events ⭐ | (1) **first ACM SIGCHI conference** (Boston, 59 papers; "CHI", hard k); (2) **Card, Moran & Newell, *The Psychology of Human-Computer Interaction***; (3) **Apple Macintosh** (pre-announced Dec 1983, launched **Jan 1984**) |
| 1969 | SIGSOC (Social and Behavioral Computing) | lobbied from 1978 for a rename; **SIGCHI announced at the 1982 Gaithersburg conference** |
| **1984** | **Mac "1984" Super Bowl ad** (Ridley Scott, Orwell theme) | **one-button mouse** ("no confusion about which button to press"); simple and intuitive |
| 1985–92 | Microsoft Windows | a latecomer; Windows 3.0 (1990) and 3.1 (1992) made it serious |

- **CHI acceptance rate** ≈ **24%** (1982–2011). Other SIGCHI conferences: **UIST, ETRA, ASSETS, NordiCHI**.

### Card, Moran & Newell (1983) ⭐⭐
- From Xerox PARC's **Applied Information-Processing Psychology Project (AIP)**. Goal: "an **applied psychology of HCI**."
- **Model Human Processor (MHP)**: eye and ear → **perceptual processor**; **cognitive processor**, **STM, LTM**; arm, hand, finger → **motor processor**.
- Framed around **text editing** (the choice was between text editing and programming).
- Human behavior modeled as **information processing** (Shannon, Huffman → Miller, **Fitts**, Welford). **Hick's law** (choice reaction time) and **Fitts' law** (rapid aimed movement).
- Newell: **"tools for thought" for designers**, an **engineering-style theory of the user** allowing **back-of-the-envelope calculations**. Dilemma: **experimentation can't be done until it's too late** (once a system exists, the degrees of freedom are bound).
- Models: **KLM (keystroke-level model)** and **GOMS** (goals, operators, methods, selection rules).
- Example 10 (physical matching, YES/NO keys; modern equivalent: T9 predictive text): **reaction time ≈ τP + 2τC + τM ≈ 100 + 2×70 + 70 = 310 ms** (fastman 130 ms – slowman 640 ms). The **big range shows how hard it is to predict human behavior**.
- Commercial "innovations" had **research precedents**: iPhone multi-touch (Rekimoto pick-and-drop, DiamondTouch); Wii (tilt me!); IntelliMouse wheel (roller mouse); Palm **Graffiti** (Unistrokes).

### Growth of HCI research
- Early research focused on the **quality, effectiveness and efficiency** of interfaces (GUI vs. command line).
- Classic topic: **menu design**. Menus require **recognition**; typing requires **recall**; **recognition is preferred** (at least for novices).
  - **Depth vs. breadth**: 64 items as 8² (broad) vs. 2⁶ (deep).
  - Other questions: alphabetical vs. functional ordering, pie menus, tilt navigation.
- Other readings: Kay & Goldberg, "**Personal Dynamic Media**" (1977, Dynabook); **Mark Weiser**, "**The Computer for the 21st Century**" (1991, **ubiquitous computing**): "*The most profound technologies are those that disappear.*"

---
## R1.2 — Joyner (2018), "The CHI of Teaching Online: Blurring the Lines Between User Interfaces and Learner Interfaces" ⭐⭐

**Main idea:** a **case study** of this very course (OMSCS HCI) showing that HCI design principles (**flexibility, equity, consistency, distributed cognition**, plus structure, perceptibility, tolerance, feedback) apply to **learning design**. In fully online courses, **the classroom itself is a user interface**, and the lines between interface design and learning design **blur**.

- Online classes can be **synchronous virtual classrooms** (recreating in-person interaction) or **asynchronous** (they must create the same effects through **different mechanisms**). This course is fully asynchronous.
- Caution: **"desirable difficulties"** (Bjork). An interface designer may undermine learning while chasing user satisfaction. ⚠️ **Different objectives: UI design supports *immediate interaction*; learning design supports *long-term learning gains*.**
- **Program background (OMSCS, launched 2014):**
  - **$170/credit hour + $200 fees/semester**; 30 credits → **$6,100–$7,100** total.
  - **6,500+ students** (Spring 2018; "largest program of its kind"), avg 1.4 classes; courses up to 600 students.
  - **No synchronous or collocated activities**; proctored exams open **3–4 days**.
  - Students are **older, more likely employed, more prior education and experience, more likely from the US**.
  - Forecast to raise annual US MSCS output by **8%**.
- **Course background:**
  - Offered 4 times: three **17-week** semesters and one **12-week** summer.
  - Weekly lectures, written assignments, peer review, forums.
  - **Two projects** (individual and group) and **two timed, proctored, open-book multiple-choice exams**.
  - **1 TA per ~40 students** (TAs only grade); 200–250 students per semester with 5–6 TAs.
  - **Completion rate 92%** (program ≈ 85%). **708** completed across 4 semesters.

### Flexibility ⭐ (UD *Flexibility in Use* + Nielsen's *Flexibility and Efficiency of Use*)
- **Geographic flexibility**: study from anywhere (work trips; disabilities that keep people at home).
- **Temporal flexibility**: work whenever. Asynchronous tools; forums with **10,000+ posts/semester, ~80% student / 20% instructor**.
- **Preference flexibility**: watch lectures before or during assignments, re-watch.
  - **Multiple routes to participation credit**: forums, **peer reviews**, giving instructors feedback, **participating in classmates' needfinding or evaluation studies**.
  - Forced forum participation doesn't address **gender issues** in forum communication.

### Equity ⭐ (UD *Equitable Use*: "same means for all users: identical whenever possible, equivalent when not"; "avoid segregating or stigmatizing")
- **Equity through flexibility**: the biggest benefit is **who can enter** the program at all (no relocation, flexible schedule, lower cost). Requirements are distilled to what the **content** needs (time commitment, background).
  - ⚠️ Acknowledged: the admitted students are generally **already advantaged**, so the takeaway is extending the model to disadvantaged groups (chronic illness, caretakers, expecting parents).
- **Equity through admissions**: **no capacity limit**, so **anyone meeting the minimum requirements is admitted** (on-campus admits only the top few percent).
- **Equity through anonymity**: "**On the internet, no one knows you're a dog.**" Students control what identity they reveal. This helps avoid **stereotype threat** (gender or race mismatch with CS) and removes first impressions based on physical disabilities, obesity, speech impediments, being transgender, behavioral disorders.

### Consistency ⭐ (Norman, Nielsen, C&L *Reuse*)
- **Assignment cadence**: asynchronous classes lose the **"forcing function"** of lectures, so there are **weekly deliverables** (all materials released at the start, so people can work ahead).
- **Announcement cadence**: **Monday morning** (what to do this week) and **Friday evening** (recap) announcements. **The single most well-praised element** of the course; recommended to all program courses.
- **Administrative decisions**: **the smallest unit of time is one week**; everything is due **Sunday 11:59 PM UTC-12 ("Anywhere on Earth")**, which **reduces daily checking** (cognitive load).
  - ⚠️ Lesson: **scheduling** announcements at the exact week start was **counterproductive** (it felt **less personal**). Apply consistency to **things students plan around** (deadlines, release dates), not everything.

### Distributed Cognition ⭐ (Hollan et al. 2000; offload cognition to the interface)
- **Offloading through announcements**: traditional classes are **"push"** (the instructor pushes info); online classes tend to be **"pull"** (students must pull the right info at the right time). Weekly announcements **push** pertinent info, so students don't spend cognitive resources on administration.
- **Offloading through documentation**: the course **errs heavily toward documentation**. No single student reads it all, but **someone will** and can answer on the forum. **Knowledge is distributed among the student body.**
- **Offloading through assessment design**: tests are **open book, notes, video and forum** (any **non-collaborative** information seeking). They assess **the system of student + resources + environment**, not just the student's cognition.
- DCog is simultaneously **a lesson in the course, a principle for students, and a theory for evaluating the course**.

### Additional principles
- **Structure** (C&L): pre-produced videos show the **content's real structure**, not a fixed lecture schedule (other courses front-load ~10 hours of lecture, then do projects).
- **Perceptibility** (Nielsen): **persistent gradebook access**. Note this is **pull** rather than push; an online CS1 course has automated evaluators.
- **Tolerance** (UD): a **2-hour grace window** (hidden close date after the visible deadline) for time-zone conversion mistakes; late submissions attached to the gradebook row cost no extra grading time.
- **Feedback** (Norman): "**likely the most easily transferable** principle" between interface and learning design. Assembly-line grading → faster than on campus. **Peer review incentive**: **1.5 points if within 3 days, 0.5 if more than a week late**. **58% within 3 days, 69% within a week.** This is the **only mid-week semi-deadline**.

### Evaluation
- Student reviews have known problems (correlation with learning is doubted; **gender bias**). They are used here only to show the course is well received, not to compare. **Graduate, mid-career students may be more valid assessors.**
- **Institutional CIOS** (5-point Likert): ratings were **stable across semesters** despite major revisions (Fall 2017 added **1–2 hours of reading per week**, and **61.7%** reported ≥9 hours/week, significantly more than before, yet "amount learned" didn't change).
- High instructor ratings (enthusiasm 4.96, respect 4.96, availability 4.90) counter the stereotype of **detached online instructors**. Attributed to the instructor's ownership of announcements, documentation and scheduling (**immediacy behaviors**).
- Course survey (7-point): most students **re-watch** (occasionally for entire lessons, closer to "frequently" for portions), which aligns with support for **sensory or attentional deficits**. A smaller fraction watch ahead, fall behind, or watch on the go (flexibility).

---
## R2.1 — Norman (1986), "Cognitive Engineering" (Ch. 3 of *User Centered System Design*) ⭐⭐

**Main idea:** Norman introduces **Cognitive Engineering** (applied cognitive science for designing machines) and a **theory of action**: the **Gulfs of Execution and Evaluation**, the **seven stages of action**, and **conceptual models / system image**. It ends with design prescriptions for **user-centered design**.

- **Cognitive Engineering** = "**neither Cognitive Psychology, nor Cognitive Science, nor Human Factors**"; a type of **applied cognitive science**.
- **Two goals:** (1) understand the fundamental principles behind human action relevant to engineering design; (2) make systems **pleasant to use**. "The goal is neither efficiency nor ease nor power… but **pleasant, even fun**": **Laurel's "pleasurable engagement."**

### Task complexity ⭐
- Even **one control for one variable** can be hard (a novice sailor steering by **tiller and compass**, where the mapping is the opposite of expectation). The **right conceptual model** turns a confusing task into a simple one.
- **Psychological variables ≠ physical variables** ⭐: goals and intentions are psychological; the system has physical mechanisms. Often **the variables that are easy to control aren't the ones people care about**.
- **Bathtub faucets** ⭐: users care about **total flow rate and temperature**, but the controls set **hot rate and cold rate**. Problems: (1) **mapping** (which is hot? which direction?), (2) **ease of control** (changing temperature at constant flow needs both faucets at once), (3) **evaluation** (two spouts). Fix: **mixing spouts**, then **single-control faucets** (one dimension = flow, an orthogonal one = temperature) that **control the psychological variables directly**, though they're **less visible** to first-time users.
- **Refrigerator** example: four problems.
  1. Psychological variables don't match the physical ones.
  2. **Mapping** (the controls interact).
  3. **Feedback** is very slow (**24 hours**).
  4. **Conceptual model: none.**
- Formalism: goals G1, G2 → intentions I1, I2; mechanisms M1, M2; variables V1 = f(M1, M2), V2 = g(M1, M2); state S = h(V1, V2).
- **Table 3.1, aspects of a task:** goals and intentions; specification of the action sequence; mapping from intentions to the action sequence; physical state of the system; control mechanisms; mapping between mechanisms and system state; interpretation of system state; evaluating the outcome.
- **Goal** = the state the person wishes to achieve. **Intention** = the decision to act so as to achieve the goal.

### Gulfs of Execution & Evaluation ⭐⭐
- These arise from the **discrepancy between psychological and physical variables**. (Norman credits the idea of a "gulf" to **Hollan and Hutchins**.)
- **Each gulf is unidirectional**: Execution goes **goals → physical system**; Evaluation goes **physical system → goals**.
- **Bridged from both sides**: the **designer** bridges from the system side (input and output characteristics of the interface); the **user** bridges from the psychology side (plans, action sequences, interpretations).
- **Execution bridge (4 segments):** **intention formation → specifying the action sequence → executing → contact with the input mechanisms**. Input devices matter (Buxton), though theorists tend to ignore them.
- **Evaluation bridge (4 segments):** **output displays → perception → interpretation → evaluation** (compare with goals and intentions).
- Extra evaluation problems: **the problem of level** (many levels of outcomes vs. levels of intentions) and **delays** (users forget their intentions).
- Related work: Miller, Galanter & Pribram, *Plans and the Structure of Behavior* (1960); Card, Moran & Newell **GOMS**.

### Seven Stages of User Activity ⭐⭐
1. **Establishing the goal** (the primary, central stage)
2. **Forming the intention**
3. **Specifying the action sequence**
4. **Executing the action**
5. **Perceiving the system state**
6. **Interpreting the state**
7. **Evaluating the system state with respect to goals and intentions**
- ⚠️ Earlier Norman versions had **4 stages** (intention, action sequence, execution, evaluation). He **separated goals from intentions** and added **perception and interpretation** so evaluation mirrors execution: **perception ↔ execution, interpretation ↔ action sequence, evaluation ↔ intention**.
- ⚠️ **Stages are approximations.** Real activity isn't a clean sequence: stages get **skipped, repeated, out of order**. People can be **reactive / event-driven** (monitoring an operation and responding to alarms).
- **Letter-formatting example**: intention 1 "improve the appearance" → intention 2 "change indented paragraphs to block" → intention 3 "change .pp to .sp" → intention 4 "format the file" to evaluate. **Even simple intentions spawn many sub-intentions.**

### Practical implications ⭐
- Only **two ways to bridge the gulfs**: **move the system closer to the user**, or **move the user closer to the system** (training).
- **Requirements for different stages can conflict**: menus help intention formation and action specification but can make **execution** slower; extra evaluation info can distract.
- **Command language vs. menus/icons** = an argument about supporting **execution** vs. **action specification**.
- **Visual presence** helps every stage (reminds you what's possible, translates into actions, pointing aids execution, visual reminders aid evaluation).
- "**The major responsibility should rest with the system designer.**"

### Conceptual Models & System Image ⭐⭐
- We change the interface on the **system side through design** and on the **human side through training and experience**.
- A conceptual model = **scaffolding** for building bridges across the gulfs. Most important during **learning and troubleshooting**; **experts can usually do without them**.
- **Three concepts** (two mental, one physical):
  - **Design Model**: the designer's conceptual model (ideally based on the user's task, requirements and capabilities, including STM limits).
  - **User's Model**: the user's mental model, ⚠️ **formed from the System Image, NOT from the Design Model**.
  - **System Image**: the physical structure **plus documentation, instructions, help, error messages**.
  - ⚠️ "The primary task of the designer is to **construct an appropriate System Image**." People don't read documentation, so **the major burden is on the image the system projects**.
- Mental models are **neither complete nor accurate**, but they **guide behavior**.
- Good examples where the user's model matches the design model: **spreadsheets (VisiCalc)**, **HP stack calculators**, the **office desk metaphor** (Xerox Star, Apple Lisa, Mac).
- **Specialized tools** (single task, single user set) make it **easier** to design a consistent model; **general-purpose** systems (OS, programming languages) are **harder**.

### Quality of Interaction ⭐
- Norman wants systems that are **enjoyable**, with a **strong sense of understanding and control**: **Illich's "convivial tools."**
- **Over-automation** makes the user a **passive observer**; **too little power** leaves too-large gulfs. Either way the user **feels out of control**.
- **Laurel ("Interface as Mimesis")**: **pleasurable engagement**; the computer should be **invisible**.
- **Good systems viewed as tools**: **Smalltalk**, **Xerox Star**, **UNIX** (small composable operations, **pipes**; flawed interface but good ideas), **Interlisp** (**DWIM, "Do What I Mean"**), **spreadsheets**, **Steamer** (intelligent graphics for a ship steam plant), **Bill Budge's Pinball Construction Set** (**no illegal operations, no error messages**).
- **The problem with tools**: **simple tools need too much skill**; **intelligent tools may not show how they operate**, so the user becomes a **bystander** (lack of control). **Ehn & Kyng**: automation reduces jobs to **algorithmic procedures**; tools keep **the worker in control**.
- The **two critical mappings**: (a) **psychological → physical** variables (execution) and (b) **physical → psychological** (evaluation). The more direct, the easier and more pleasant. "**Design efforts must focus on the mappings much more than the stages.**"
- **Problem of level** ⭐: tools that are **too primitive** (the "**Turing tar-pit**") are hard to use; tools that are **too high-level** are **too specialized** (apple peeler, spell checker). **The level of the tool has to match the level of the intention.**

### Design Issues ⭐
- **Approximate science suffices**, but the designer must **know the model's limits**.
  - **Five-slot STM model**: **5 slots**, each item **decays with a half-life of 1.5 s**, and most loss comes from **interference**.
  - Fovea: **~5 saccades/second**; reaction/decision cycles ≈ **100 ms**.
- **Design is a series of trade-offs**: "there are **no correct answers, only trade-offs**", but **there IS a worst solution**, and some designs are better on all dimensions.
- **Prototypical trade-off: information vs. time** (and space). More informative displays mean more space and slower response. "**User friendly**" took on a **negative meaning** because of badly engineered trade-offs for hypothetical first-time users. **Beginners need knowledge; experts need ease of specification.**
- **First- vs. second-order issues** ⭐: **conceptual models (design model, system image, user's model) are first order**. "If you don't have the right design model, all else fades to insignificance."
  - **VisiCalc** succeeded despite **cryptic commands** (second order) because (1) it was **self-contained** and (2) **typical users were frequent users**. Its design team was **two people: a user (a Harvard Business School student) and a programmer**.
- **Prescriptions:**
  1. **Create a science of user-centered design** (get a good first pass).
  2. **Take interface design seriously as an independent problem.** It needs **three kinds of knowledge**: (1) **design, programming, technology**; (2) **people** (mental computation, communication); (3) **the task** → **multidisciplinary teams**.
  3. **Separate the interface design from the system design (modularity).** Only the interface module should talk to the user (bad error messages: "longjmp botch, core dump", "Fatal error in pass zero").
  4. **Do user-centered system design: start with the user's needs.** "**From the point of view of the user, the interface *is* the system.**" User needs dominate interface design, and the interface dominates the rest of the system.

---
## R2.2 — Norman, *The Design of Everyday Things*, Ch. 2: "The Psychology of Everyday Actions" ⭐⭐

**Main idea:** how people act (the **gulfs** and **seven stages of action**), the **three levels of processing** (visceral, behavioral, reflective), how people build **stories / conceptual models** and **blame the wrong things**, and the **seven fundamental design principles**.

- Opening: the **landlady and the stuck filing cabinet**. She blamed herself ("I'm so bad at mechanical things"), but the machine should apologize. Norman had a **conceptual model** (misaligned mechanism) → wiggle → force → **bang it**.

### Gulfs ⭐⭐
- **Gulf of Execution** = figuring out **how to operate** it. **Gulf of Evaluation** = figuring out **what happened** (what state it's in, whether the goal was met).
- Gulf of Evaluation = the **amount of effort to interpret the physical state** and see how well expectations and intentions were met. It's small when the info is **easy to get, easy to interpret, and matches how the person thinks** about the system.
- ⭐ **Bridge Execution with: signifiers, constraints, mappings, conceptual model.** **Bridge Evaluation with: feedback, conceptual model.**
- People **blame themselves** ("I'm being stupid") for simple devices and **give up** on complex-looking ones. **Both explanations are wrong**: the difficulty is in the **design**.

### Seven Stages of Action ⭐⭐
- **1 goal + 3 execution + 3 evaluation**:
  1. **Goal** (form the goal)
  2. **Plan** (the action)
  3. **Specify** (an action sequence)
  4. **Perform** (the action sequence)
  5. **Perceive** (the state of the world)
  6. **Interpret** (the perception)
  7. **Compare** (the outcome with the goal)
- Example: dusk while reading → goal "more light" → plan (open curtains? lamp?) → specify → perform.
- **Skilled** actions make most stages **subconscious** (an expert driver thinks "left"); **learners** do them consciously.
- Not all stages are conscious; behavior **doesn't have to go through all stages in sequence**; there are many feedback loops, goals → subgoals, plans → subplans.
- **Goal-driven** behavior starts from the top (a goal). **Data-driven / event-driven** behavior starts from the world (e.g. the lamp example began with an environmental event).
- **Opportunistic actions** take advantage of circumstances (less precise, less effort). **Self-triggering**: ask someone to set you a deadline.
- **Root cause analysis** ⭐ = **keep asking "Why?"** until the fundamental cause. Hierarchy: satisfy hunger → eat → cook → read cookbook → get light.
- **Theodore Levitt** (Harvard Business School): "People don't want a quarter-inch drill, they want a quarter-inch **hole**." ⚠️ Norman says **Levitt stopped too soon**: they want to **install bookshelves** (→ maybe e-books). **Radical innovation comes from reconsidering goals**; most innovation is **incremental**.

### Human thought is mostly subconscious ⭐
- **Overlearning** → automatic performance.
- **Declarative memory** (facts: capitals) vs. **procedural memory** (doorknob side of a house you lived in three houses ago: imagine doing it).
- **Cognition and emotion cannot be separated.** **Cognition = understanding; emotion = value judgments.** We use logic **after the fact** to justify decisions.
- **Table 2.1**: **Subconscious** = fast, automatic, multiple resources, controls skilled behavior. **Conscious** = slow, controlled, limited resources, invoked for **novel situations, learning, danger, things going wrong**.
- **Positive affect** → creative, exploratory, easily distracted (too much = **scatterbrained**). **Negative affect** → focus (too much = **tunnel vision**).

### Three Levels of Processing ⭐⭐ (from *Emotional Design*)
| Level | Description | Design relevance |
|---|---|---|
| **Visceral** ("lizard brain") | fast, automatic, subconscious; protective; minimal learning (sensitization, desensitization, adaptation, classical conditioning); startle reflex, fear of heights; tied to the **motor system** (fight or flight); **precursors to emotion** | **immediate perception, appearance, aesthetics** (attraction or repulsion), unrelated to usability |
| **Behavioral** | **learned skills** triggered by matching patterns; largely subconscious | **every action has an expectation** → positive or negative **valence** (hope, dread, relief, frustration). **Feedback** resolves expectations; lack of feedback means lack of control. **Home of interaction and expectation-based emotions** |
| **Reflective** | **conscious cognition**, deep and slow, often **after the fact**; assigns **causes** → guilt, pride, blame, praise | ⭐ **"Perhaps the most important level"** for designers. **Memories last longer than experiences** and drive recommendations. **"Attractive things work better"** (positive visceral responses can outweigh behavioral problems in reflection) |
- **Understanding** = behavioral + reflective. **Enjoyment requires all three.**
- Emotion vs. cognition first? **Both can happen** (a loud noise → flee → infer fear; vs. imagining danger in a dark street → fear → flee).
- Mapping to the 7 stages (Fig 2.4): visceral = calm or anxious; behavioral = **hope and fear (execution), relief and despair (evaluation)**; reflective = goals and plans, **satisfaction, pride, blame, anger**.
- **Flow** ⭐ (**Mihaly Csikszentmihalyi**): complete immersion; lose track of time. The **challenge slightly exceeds skill**. Too easy = **boredom/apathy**; too hard = **frustration/anxiety**.

### People as storytellers ⭐
- People seek causes and form **stories**; **conceptual models are a form of story**, often built from **fragmentary evidence** and **naive psychology**.
- **Thermostat folk theory** ⭐: people think a thermostat is a **valve** (turn it to max to heat faster). Actually it's an **on/off switch**: setting extremes **doesn't speed things up** and causes **overshoot** (wasted energy).

### Blaming the wrong things ⭐
- People assume causation when events occur in **succession**. No feedback → **repeat the action harder** (repeated presses may intensify or cancel).
- **Fire exits**: people died pushing **inward-opening doors** → laws require **outward-opening doors with panic bars** (a good affordance plus signifier).
- Feedback within **0.1 second**; progress bars; **under-predict** (say it'll take longer than it will).
- **Attribution asymmetry** ("**Tom, the office terror**"): we blame **our own** failures on the **environment** and **others'** failures on their **personality** (the reverse for successes). ⚠️ But with everyday objects people **blame themselves**, which contradicts the normal pattern.
- **Conspiracy of silence**: everyone thinks the fault is their own, so no one admits trouble.

### Learned helplessness & positive psychology ⭐
- **Learned helplessness** = repeated failure → believe the task can't be done (by them) → stop trying (it can lead to depression). Norman coins "**taught helplessness**" (math curricula, technology phobias). A **self-fulfilling prophecy**.
- **Positive psychology**: replace "failure" with "**learning experience**". **IDEO's creed: "Fail often, fail fast."**
- **Advice to designers:**
  - **Don't blame people** when they fail.
  - Treat difficulties as **signifiers of where the product can be improved**.
  - **Eliminate all error messages**; give **help and guidance**.
  - Let people **correct problems directly** from help messages; **never make people start over**.
  - **Assume what people did is partially correct.**
  - Think positively.

### Falsely blaming yourself ⭐
- **Return vs. Enter key** story: confusing them **lost minutes of work**. The designer said "Didn't you read the manual?" and claimed no complaints; **employees did it a lot but blamed themselves**, so they never reported it.
- ⭐ "**Human error usually is a result of poor design: it should be called *system error*.**" Blaming the person **doesn't fix the root cause**.
- **Credo:** **eliminate the term "human error"**; think of it as **communication and interaction**. Human–machine interaction should be a **collaboration**, but people do all the accommodating.
- Machines need **precision and accuracy**; people are **flexible and creative**, are **constantly interrupted**, and are bad at precise input. Designers: minimize inappropriate actions (**affordances, signifiers, mapping, constraints**), and make errors **discoverable and correctable** (**feedback + conceptual model**).
- "The hard and necessary part of design is to make things work well **even when things do not go as planned**."

### Technology accommodating behavior
- **Nest thermostat** = an **explicit conceptual model**: wakes when you approach; **orange = heating, blue = cooling**; learns patterns; "**Now 75°, will be 72° in 20 minutes**"; phone app shows energy use.
- **Flexible input formats**: **Microsoft's calendar** accepts many date, time and phone formats ("a week from Thursday"). Rigid formats come from **lazy programming**.

### Seven Stages as design aids → 7 questions ⭐⭐
1. What do I want to accomplish?
2. What are the alternative action sequences?
3. What action can I do now?
4. How do I do it?
5. What happened?
6. What does it mean?
7. Is this okay? Have I accomplished my goal?
- ⭐ **Feedforward** = information that helps answer **execution** questions (*what can I do?*), achieved with **signifiers, constraints, mappings** + conceptual model. (A term borrowed from **control theory**.)
- ⭐ **Feedback** = information that helps understand **what happened**.

### Seven Fundamental Principles of Design ⭐⭐
1. **Discoverability**: you can determine possible actions and the current state.
2. **Feedback**: full, continuous info about results and the current state.
3. **Conceptual model**: the design projects the info needed for a good model → **understanding and a feeling of control**.
4. **Affordances**: the proper affordances exist to make the desired actions possible.
5. **Signifiers**: ensure discoverability and intelligible feedback.
6. **Mappings**: controls ↔ actions via **spatial layout and temporal contiguity**.
7. **Constraints**: **physical, logical, semantic, cultural**.
- Hotel shower example: bad design may really be **poor communication** among the designer, contractor and plumber. Norman's rule: "**Don't criticize unless you can do better.**"

---
## R2.3 — Hutchins, Hollan & Norman (1985), "Direct Manipulation Interfaces" (*HCI* journal, vol. 1) ⭐⭐

**Main idea:** a **cognitive account** of why direct manipulation (DM) feels direct. There are two phenomena: **distance** (semantic and articulatory, across the gulfs of execution and evaluation) and **direct engagement** (model-world vs. conversation). DM has **costs as well as benefits**.

- Opening example: a **statistics program done by connecting icons** (data matrix → graph icon; log-transform icon; ANOVA icon); **circle clusters** in a scatter plot to analyze them separately. No hidden operations, no syntax; **"what you see is what you get"**; you **can't point at a nonexistent object** (eliminates some syntax errors). Requires **task-domain expertise, minimal computing knowledge**.

### Shneiderman's definition ⭐ (he coined "direct manipulation")
- **Properties:** (1) **continuous representation** of the object of interest; (2) **physical actions or labeled button presses instead of complex syntax**; (3) **rapid, incremental, reversible operations** whose impact is **immediately visible**.
- **Claimed virtues:**
  1. **Novices learn quickly** (often from a demo).
  2. **Experts work rapidly.**
  3. **Intermittent users retain concepts.**
  4. **Error messages are rarely needed.**
  5. Users **see immediately** whether actions further their goals.
  6. **Reduced anxiety** (comprehensible, reversible).
- The authors: "Can this really be true?" There are **trade-offs**. **A checklist of surface features won't capture the real sources of power.**
- **Early examples**: **Sutherland's Sketchpad** (1963: "converse rapidly through the medium of line drawings"; display as "sheets of paper", pointing devices, constraints; it took **20 years** to have impact, mostly because of **hardware limits**), **Borning's ThingLab** (Smalltalk), **Bill Budge's Pinball Construction Set**, **Steamer**, **spreadsheets**. **Alan Kay (1984)**: spreadsheets hint that text-based programming will become obsolete.

### Goal & key assumption ⭐
- "Directness" is **not a unitary concept**; it's an **orienting notion**, **an impression or feeling** about an interface. It is **always relative**.
- ⭐ **The feeling of directness results from committing fewer cognitive resources.**
- Part of the feeling comes from **user adaptation**, so the designer **can't fully control it or take full credit**.

### Two aspects: Distance & Engagement ⭐⭐
- **Distance**: between the user's thoughts and the physical requirements of the system. ⚠️ **Directness is never a property of the interface alone**; it's a **relationship between the task and the interface**.
  - "**The feeling of directness is inversely proportional to the amount of cognitive effort it takes to manipulate and evaluate a system.**"
  - Bridge execution: make commands match the user's goals. Bridge evaluation: output that presents a good conceptual model.
- **Engagement**: two metaphors ⭐
  - **Conversation metaphor**: the interface is a **language medium**, an **implied intermediary** talking about an assumed, unrepresented world. Historically **most interfaces**.
  - **Model-world metaphor**: the interface **is itself a world** where the user acts; **no intermediary**. → **Direct engagement**.
- **Direct engagement** ⭐: "the qualitative feeling that one is directly engaged with control of the objects: not with the programs, not with the computer, but with the **semantic objects of our goals and intentions**." **Laurel**: "**first-personness**".
- **Requirements for the model world:**
  - **Output expressions behave as if they *are* the objects**: **diSessa's "naive realism"**.
  - **Inter-referential I/O** (term coined by **Draper**): **an output expression can serve as part of an input expression** (point at a file's icon to act on it). In conversation you can refer to what was said but **can't operate on it**.
  - ⚠️ This **does not require pictures or icons**; it can be done with words, as long as objects **behave** and can be referred to.
  - Screen editors meet this; **typical file-listing commands don't** (operating on names doesn't affect the objects).
  - Like a theater audience, users **willingly suspend disbelief**.

### Two forms of distance: Semantic & Articulatory ⭐⭐
- Every interface-language expression has a **meaning** and a **form**. There are **two dialects**: an **input** and an **output** interface language. Output languages are often **impoverished** and don't share vocabulary with input.
- **Semantic distance** = the relation between **what the user wants to say** (intentions) and the **meaning** of expressions in the interface language.
  - Questions: (1) **Can you say what you want** in this language (does it encode domain concepts the way the user thinks)? (2) **Can it be said concisely?**
- **Articulatory distance** = the relation between the **meaning** of an expression and its **physical form**.
- **Semantic distance in execution** = **how much of the required structure is provided by the system vs. by the user**.
  - **Turing tar-pit (Perlis)**: "Beware the Turing tar-pit in which **everything is possible but nothing of interest is easy**." The interface is at the bit-shuffling level, so the user carries the whole burden.
- **Semantic distance in evaluation** = the processing needed to decide whether the goal is achieved. **Water tank example** (Steamer): the meter shows only the **level**, so the user must compute the **rate**. Displaying the **rate of change** directly reduces semantic distance.
- **Two ways to reduce semantic distance:** the **designer** moves the system toward the user (higher-level or specialized languages), or the **user** builds mental structures (automation, learning to think in the system's language).
  - **Higher-level languages** ✅ make tasks easier to specify; ❌ **lose generality**. **Extensible** systems (**Lisp, UNIX**) let users move the interface closer, but they grow **huge, hard to learn and maintain** ("not even experts know all of it").
  - **Make output show semantic concepts directly**: screen editors vs. line editors, **WYSIWYG**, spreadsheets. Same **generality vs. power** conflict.
  - ⚠️ **Automated behavior does NOT reduce semantic distance** ⭐⭐. Practice makes an interface **feel** direct (the **vi** expert: "I think 'delete that word', my fingers type 'dw'… how could anything be more direct?"), but the **gulfs remain the same size**; planning is replaced by memory retrieval. Automation "**gives the system credit for the work the user has done**." Designers must distinguish these.
  - **The user can adapt to the system representation** → **linguistic determinism**. The interface language should give a **powerful, productive way of thinking** about the domain. ⚠️ Changing the user's conception may **prevent some intentions from arising at all**. The implied model should be **coherent and consistent**.
  - **Virtuosity** ⭐: **piano vs. violin**. For **producing a middle C**, the **piano is more semantically direct** (one key per note; the violin has infinite vocabulary items, many not proper notes). For **expressive playing** (vibrato), the **violin is more direct** ("the piano throws hammers at strings"). **Semantic directness depends on the task.**
- **Articulatory distance**: make the form structurally similar to the meaning, like **onomatopoeia** ("boom", "cock-a-doodle-doo", "looooong").
  - Input: **mimic the action** (moving a cursor via a mouse, finger or light pen).
  - Output: a **moving graphical display** vs. a **table of numbers** (equal semantic directness, but the graph has **more articulatory directness**).
  - Arbitrary mappings can still be easier to learn (memorable command names).
  - Articulatory directness is **highly dependent on I/O technology**. The mouse is powerful because we map many relationships onto **spatial metaphors**. (Galton 1894: arithmetic by **smell**.)

### Direct engagement requirements ⭐⭐
1. Execution and evaluation exhibit **both semantic and articulatory directness**.
2. Input and output are **inter-referential**.
3. The system is **responsive**: no delays except where the domain requires them.
4. The interface is **unobtrusive**: if it's noticed, it stands in a **third-person relationship** and breaks engagement.
- **Rapid feedback** helps maintain the **illusion**, lets you modify actions mid-execution, lets you use **perceptual** faculties to evaluate, and reduces the **cognitive load** of holding state in mind.

### Space of interfaces (Figure 7) ⭐
- Axes: **Engagement** (interface as conversation ↔ interface as model world) × **Distance** (low-level ↔ high-level language).
- **Least direct**: **low-level language in the conversation metaphor**.
- **Low-level world**: engaging at first, but it feels **clumsy with experience** (too many actions at the wrong level). These **only appear** to be DM.
- **High-level language** (integrated programming environments) can be efficient and, for some tasks, **better than DM**.
- **Direct manipulation** = **minimize distances + maximize engagement**.

### Problems with DM ⭐⭐
- **Repetitive operations** are better done with **scripts** (symbolic descriptions).
- Trouble with **variables** and with distinguishing **an individual from a set or class**.
- **Accuracy**: mimetic action puts the burden of **precision** on the user.
- ⚠️ **Fundamental problem**: DM supports how we *already* think, so we may **miss new ways of thinking** that technology could offer.
- **Not a panacea.** It trades **directness for generality** or for ease of abstraction; pointing has a cost (moving hands between devices, precision).
- ⚠️ **Directness ≠ ease of use.** If the interface is invisible, **task-domain difficulties transfer directly to the user** (DM can't fix poor domain knowledge).
- "The interface disappears" is better put as "the interface is **no longer recognized as an interface**."
- **Programming**: there are **no really useful DM programming environments** (variable scoping is tricky).
- Will DM live up to its promise? "**Yes and no**": good for some purposes, poor for others. We'll still have conventional programming languages.
- Irony: DM looks like an **"atavistic" return to concrete thinking** after 2,000 years of abstract formalism, but **the illusion is made possible by the technology of abstraction**.

---
## R2.4 — MacKenzie, *HCI: An Empirical Research Perspective*, Ch. 2 "The Human Factor" ⭐⭐

**Main idea:** humans bring **variability**, so HCI work is **always approximate** ("know thy user", Shneiderman & Plaisant). The chapter uses descriptive models of the human (**sensors → brain → responders**), then covers language, and **human performance** (reaction time, visual search, skill, attention, error).

- Big "why" questions ("why do humans make mistakes?") are **too broad for empirical enquiry**. Narrow to a **population, task, system, environment**.
- **Descriptive models** = **tools for thinking** (delineate and categorize a problem space), **not prediction**.

### Newell's Time Scale of Human Action ⭐⭐
| Band | Time scale | Labels | HCI topics | Methods |
|---|---|---|---|---|
| **Social** | days–months (10⁵–10⁷ s) | — | workplace habits, groupware, social networking, privacy, online dating | **mostly qualitative** (interviews, observation, case studies) |
| **Rational** | minutes–hours (10²–10⁴ s) | **Task** | web navigation, search strategies, UCD, collaborative and ubiquitous computing | mixed |
| **Cognitive** | 100 ms–10 s | **Deliberate act (100 ms), Operations (1 s), Unit task (10 s)** | **selection techniques, menu design, force/auditory feedback, text entry, gestures** | **mostly quantitative** (with some qualitative, e.g. a post-experiment interview) |
| **Biological** | 100 µs–10 ms | organelle, neuron, neural circuit | — | experimental |
- **Logarithmic** scale (each level ×10). The **most common DV in HCI is time**. The transition between qualitative (top) and quantitative (bottom) is **gradual**. Newell also speculated on **historical** and **evolutionary** bands.

### Human factors model (Kantowitz & Sorkin)
- The human operator monitors the machine via **sensors ← displays** and controls it via **responders → controls**. **Interaction happens at the interface** (the dashed line), where researchers **observe and measure**. Simplified human = **sensors, responders, brain**.

### Sensors ⭐
- **Sensation is physiological**; **perception** adds brain processing (identification, awareness, understanding).
- **Vision** ⭐:
  - About **80% of information** comes through sight.
  - **Fovea** = sharp central vision, **~1° of visual angle (a thumb width at arm's length)**; **~1% of the retina but ~50% of the visual cortex**.
  - Visible light runs from **violet (390 nm) to red (750 nm)**. **Frequency → color**. **Luminance** in **cd/m²**; **brightness** is subjective.
  - **Fixations** (eyes stationary, **≥200 ms**) and **saccades** (rapid repositioning, **30–120 ms**).
  - **Yarbus (1965)**: eye-movement patterns on **Repin's *The Unexpected Visitor*** **differ by task**; a single viewer's patterns are more similar to each other than to other viewers'.
  - **Scanpaths** on web pages; gender differences exist.
- **Hearing** ⭐: four properties.
  - **Loudness** ↔ intensity, in **dB**: hearing starts at **0–10 dB**, **speech 50–70 dB**, **pain 120–140 dB**.
  - **Pitch** ↔ frequency, **20 Hz–20 kHz** (the upper limit drops with age).
  - **Timbre**: **harmonic structure** (trumpet vs. oboe; a flute ≈ sine wave).
  - **Envelope**: build-up and decay; the **attack** helps identify instruments.
  - Two ears help with **localization**. Sound is crucial for **blind users**.
- **Touch (tactition)**: part of the **somatosensory system** (touch, temperature, pain, limb position).
  - Tactile identifiers on **F, J and keypad 5** support touch typing.
  - **Solenoid-pin mouse** (Akamatsu) pulses when crossing boundaries; phone **vibration**.
- **Smell & taste**: rarely designed in. **Brewster et al. (2006)**: smell tags for photo search gave **poorer recall than word tags**. **Bodnar et al. (2004)**: smell notifications performed worse. These are still good **empirical methodology** examples.
- **"Other senses"**: urgency, direction, **moral sense** (Greene & Haidt: like taste receptors for fairness and cruelty).

### Responders ⭐
- **Penfield's motor homunculus**: the **hand and fingers** have the **largest cortical area**. **Card et al. (1991)**: large-area muscle groups are "**heuristically promising**" places for input transducers (with caveats).
- **Limbs**: **proprioception** (coordination of limb movement and position via stimuli in muscles and tendons).
  - **Handedness is a continuum**: **8–15% are left-handed**.
  - **Edinburgh Handedness Inventory (Oldfield 1971)**: **−100 to −40 = left, −40 to +40 = ambidextrous, +40 to +100 = right**.
  - Hand **occlusion** on touch displays ("**hook posture**").
- **Voice**: speech recognition; **18 wpm seated vs. 13 walking**. **Non-verbal voice interaction (NVVI)**: "volume up, aaah"; the **vocal joystick** (good for accessibility).
- **Eyes as responders** ("**double duty**": sensor and responder): **eye tracking** with **dwell-time selection (~750 ms)**, **eye typing**, **soft controls**.

### Brain ⭐
- **Perception**: associations and meaning. **Psychophysics** (since the late 19th century) studies the relationship between physical stimuli and perception. **Just Noticeable Difference (JND)**; it is used in **MP3 compression**.
  - **Ambiguity**: **Necker cube**, **Rubin vase**.
  - **Illusions**: **Ponzo lines**, **Müller-Lyer arrows**, the auditory **Shepard scale / Shepard-Risset glissando** (seems to rise forever), the haptic **phantom limb**.
- **Cognition**: hard to measure directly. Reaction-time breakdown (Bailey): sensory reception **1–38 ms**, transmission to brain **2–100 ms**, **cognitive processing 70–300 ms**, transmission to muscle **10–20 ms**, muscle latency **30–70 ms** → **total 113–528 ms**. Example: Blackjack at 16.
- **Memory**: **declarative/explicit** (≈ data) vs. **implicit/procedural** (≈ code). The computer analogy is used **cautiously** ("reverse anthropomorphism").
  - **Short-term/working memory ≈ 7 units**: **Miller (1956), "The Magical Number Seven, Plus or Minus Two"** (an **essay**; absolute judgment of uni-dimensional stimuli ≈ 7 levels).
  - Class demo: **~90% correct at 5 digits, ~50% at 7, ~20% at 9**.
  - **Chunking**: 16 bits → 4 decimals; **BSCBMICRA → CBS IBM RCA**.
  - ⚠️ MacKenzie says **~7**; Joyner's lecture says **4–5 chunks** (newer research). Know both.

### Language ⭐
- Speech is learned **effortlessly**; writing **needs years of effort**. "Humankind is defined by language; **civilization is defined by writing**" (Daniels & Bright). Recorded history ≈ **6,000 years**.
- **Corpus**: e.g. the **British National Corpus** (100M words, late 20th-century British English). **Word-frequency list**: **"the" ≈ 6.8%** of words. **No overlap in the top 5 between English and SMS English.** **POS tagging** helps predictive systems.
- **Redundancy** ⭐: we can fill in missing parts. Removing vowels from the *Dorian Gray* passage (29% shorter) keeps it readable. **SMS shorthand essay**: 48.7% fewer characters. Strunk & White: "**Omit needless words**."
- **Entropy** ⭐ = what we **don't** know. **Shannon's letter-guessing experiment (1951)**: **errors are more common at the start of words**. Entropy ≈ **4.25 bits/letter** from letter frequencies alone; ≈ **1 bit/letter** with long-range context → **~75% redundancy** in printed English.

### Human performance ⭐⭐
- **Speed–accuracy trade-off**: go faster and errors increase ("haste makes waste"). **Research on speed must also consider accuracy.** Performance varies across people, contexts and repetitions (typing: most 30–70 wpm, some 150+, some 5).
- **Simple reaction time** (Fitts & Posner) = the delay between a single fixed stimulus and the response initiation. By modality: **auditory ~150 ms, visual ~200 ms, smell ~300 ms, pain ~700 ms**.
- **Class experiment (14 students, counterbalanced)**:
  - simple RT = **276 ms**
  - **physical matching** ≈ twice that (**482 ms match / 538 ms no-match**)
  - **name matching was NOT slower** than physical (insufficient font variability)
  - **class matching** hardest (~**565 ms**; needs multiple references to LTM)
  - Physical-matching modern example: **T9** predictive text.
- **Choice reaction**: n stimuli ↔ n responses (Hick's law, Chapter 7).
- **Visual search**: RT grows **linearly** with the number of items, **RT = 498 + 41N ms**, **R² = .9929**. **No-match trials take longer** (exhaustive search), visible at N = 16 and 32.
- **Olympic false start** = reacting **< 100 ms** after the pistol. That's close to the lower bound of RT (**113 ms**; Card et al. say **105 ms**).
- **Skilled behavior**: performance **improves with practice**. **Sensory-motor skill** (darts, gaming) vs. **mental skill** (chess, programming) (**Welford**); **laparoscopic surgery** needs both. Studied via **longitudinal** studies.
- **Attention** ⭐: attending to one thing means you can't attend to another (**Keele**); typing needs attention, walking doesn't.
  - **Divided attention** (several tasks at once: texting while driving → **23× collision risk**).
  - **Selected/focused attention** (ignore extraneous events, the "cocktail party"; **your own name** intrudes).
  - **Wickens**: a plane crash while the crew focused on an **irrelevant malfunction** and missed the altimeter. A **Tamagotchi** distracted a driver into a fatal crash.
  - **Channels**: events in a **single channel are processed in parallel**; events in **different channels are processed serially** (per MacKenzie).
  - Office interruptions (Czerwinski); mobile **psychosocial tasks** (Oulasvirta).
- **Human error**: error rate = incorrect trials / all trials (accuracy is the inverse). Look at *how and why* errors happen (device gain, key size, environment, secondary tasks).
  - ⚠️ **Industrial accidents are usually systemic**: **Casey**: **design-induced errors**. A design where a single operator slip can be catastrophic is **faulty design**. Safety-critical systems must **accommodate** errors.

---
## R2.5 — Norman (2005), "Human-Centered Design Considered Harmful" (*interactions*, July–Aug 2005) ⭐⭐

**Main idea:** a deliberately **provocative essay**. HCD has become **accepted wisdom without criticism** (dangerous). Its principles "can be helpful, misleading, or wrong… even harmful." **Activity-Centered Design (ACD) might be superior.**

- **The paradox**: "**know your user**" is sacred, yet many products designed for **almost anyone in the world** work well **without user studies or HCD methods**. And companies proud of HCD still ship **complex, confusing products**.
- Examples of success without HCD:
  - **The automobile**: no systematic user studies; it **evolved** (copied horse-carriage seating and steering, tillers and rods, then various controls) until the current scheme.
  - **Everyday objects**: kitchen utensils, garden tools, typewriters, cameras, sporting equipment. Broadly similar across cultures, and people learn them.
- **Why they work: activity-centered design.** They were built with a **deep understanding of the activities**. Many weren't "designed" at all but **evolved** ("**slow, evolutionary folk design**") from builders' own experience and customer feedback.

### Activities vs. tasks ⭐⭐
- A hierarchy (Norman's brand of **activity theory**, from **Russian and Scandinavian** research):
  - **Activities** → made of **tasks** → made of **actions** → made of **operations**.
- **An activity = a coordinated, integrated set of tasks.** Example: a **mobile phone** combining calendar, notes, texting, camera supports the **communication activity** ("one activity, many tasks").

### What adapts: technology or people? ⭐⭐
- HCD corollary: **technology should adapt to people**. Norman: history shows **people adapt to tools**.
  - **Clock/watch**: arbitrary divisions of time rule our lives (eat when the watch says, wake to an alarm; **classes in one-hour periods for scheduling convenience**). An outgrowth of the factory.
  - **Writing systems**: printing, handwriting, typing are **artificial and unnatural** and take years to learn (**Graffiti** is another unnatural one that succeeded).
  - **Musical instruments**: difficult; cause **repetitive stress injuries**. Notation is **modal** (treble vs. bass clef) and has existed ~**1,000 years**. "**Neither the instruments nor the notation would pass any HCD review.**"
- Why do such non-HCD designs succeed? **(1) Activity-centered nature; (2) communication of the designers' intention.** The **violin** takes years, but it communicates the relationship between strings and sounds.

### HCD vs. ACD ⭐⭐
- ACD is **much like HCD**; many of HCD's best attributes carry over. The **first difference is attitude** (the designer's mindset).
- ACD **still requires a deep understanding of people**, **plus** a deep understanding of **the technology, the tools, and the reasons for the activities**.
- **Tools define the activity** ⭐: HCD's mantra is "**learn the activity, and the tools are understood**". Norman says maybe it's the converse: "**Learn the tools, and the activity is understood**" (oil painting: understand the oil, brushes, surfaces).
  - ⭐ "To the HCD community, the tool should be invisible… **With activity-centered design, the tool *is* the way.**"
- **People do adapt to technology**: sleep, dress, eating, social and family structure. ACD understands this and **might exploit it**.

### Why HCD might be harmful ⭐⭐
1. Focusing on particular people may **make things worse for others**. The more tailored a design, the less it fits others.
2. **The individual is a moving target**: design for today's user and it's wrong tomorrow. **The more successful the product, the less appropriate the original design** (users gain proficiency and invent unanticipated uses).
3. **More serious:** focus on humans **detracts from support for the activities themselves**.
4. **Too much attention to user needs → lack of cohesion and added complexity.**

### Static screens vs. dynamic sequences ⭐
- **Christine Frederick (*The Labor-Saving Kitchen*, 1919)**: "work in the kitchen does not consist of independent, separate acts, but of a **series of interrelated processes**."
- HCD methods center on the **static** understanding of each screen or control, so **sequential operations are poorly supported**. Sequence support is well understood in **industrial engineering, human factors, ergonomics** (time-and-motion studies), but less so in HCI.

### Too much listening to users ⭐⭐
- Listening is wise, but **acceding to requests leads to overly complex designs** (software gets more complex with each release).
- ACD gives a **cohesive design model**: **if a user suggestion doesn't fit the model, discard it**. You need a **strong, authoritative designer**.
- "**Paradoxically, the best way to satisfy users is sometimes to ignore them.**"
  - **Southwest Airlines** ignored the two most popular complaints (**reserved seating, inter-airline baggage transfer**) to keep fast turnaround, and passengers still prefer it.
  - **Apple** replaced its respected interface design team with **a single authoritative ("dictatorial") leader**, and usability didn't suffer.
- "Listen to your users" → **incoherent** designs. "Ignore your users" → horror stories, **unless** the person in charge has a **clear vision (conceptual model)**. "Yes, listen to customers, but **don't always do what they say**."
- Challenge to HCD methods: did **personas** ("a 37-year-old single mother studying for an MBA at night") really help lay out a control panel or design action sequences? "**Show me a *major* technology developed according to HCD principles**, rapid prototyping, or user modeling."

### Good vs. great ⭐
- **HCD guarantees good products** (avoids failures, ensures usability). But **great design comes from breaking the rules**: ego-centric, **vision-directed** design, which yields both great successes and great failures.
- ⚠️ Norman admits his precepts are **themselves dangerous**: most designers **lack the deep activity understanding plus a clear conceptual model**. Many bad designs are profitable.
- Failures in organizational computer systems may come from **not understanding the activities**. **Safety-critical** applications need deep activity knowledge (safety is a **system** issue).
- ACD **doesn't mean discarding HCD knowledge**. Activities involve people, so supporting activities means supporting people. It's time to **re-examine fundamental suppositions**.
- Norman: co-founder of the **Nielsen Norman Group**, professor at **Northwestern**, author of *Emotional Design*.

---
## R3.1 — MacKenzie, *HCI: An Empirical Research Perspective*, Ch. 4 "Scientific Foundations" ⭐⭐

**Main idea:** what research is, what makes it **empirical**, the three **research methods** (observational, experimental, correlational), **measurement scales**, **testable research questions**, **internal vs. external validity**, **comparative evaluations**, **causal vs. circumstantial** relationships, and how to find a topic.

### What is research? ⭐
- **Three definitions:** (1) careful or diligent **search**; (2) **collecting information** about a subject; (3) "**investigation or experimentation aimed at the discovery and interpretation of facts and revision of accepted theories or laws in light of new facts**" (the most relevant one).
- An HCI experiment = a "**user study**". **Empirical** research is broader than experimental (it includes non-experimental work such as **modeling**).
- ⚠️ **In HCI research "we don't prove things"**: we gather facts and test evidence.
- **Theory** (≈ hypothesis; once confirmed, an accepted body of principles) vs. **law** ("**invariable under given conditions**"), of questionable relevance to HCI given human variability. **Fitts' law** is really a **model** (behavioral, descriptive and predictive); Fitts never called it a law.
- **Research must be published** ("**publish or perish**") in **archived, peer-reviewed** venues. ⚠️ **A patent is a publication too.**
- **Citations** are like hyperlinks; **citation count = impact**. **H-index** (Hirsch, 2005): **n papers with ≥ n citations each**.
- **Research must be reproducible**: "Research that cannot be replicated is useless." **Louis Pasteur's** standardized methodology. **Lowry et al. (1951)** protein method paper, 200,000+ citations (it reads like a recipe).
- **Research vs. engineering vs. design** ⭐: engineers and designers **build products** (form = design emphasis, function = engineering emphasis). **Form trumping function**: a seamless **touchpad with no tactile edge**, fixed by a user with **duct tape**. **Research is narrowly focused, incremental, precedes engineering and design, and has no deadlines.**
  - **IDEO's Tim Brown**: prototypes should take only as much effort as needed for feedback; the more "finished" one looks, the less creators heed feedback.
  - The mouse took **~20 years** to become a product. The **iPhone** "brought together decades of research" (pinch gestures from the 1980s, tilt from the 1990s).

### Empirical ⭐
- Definitions: **based on observation or experience**; relying on observation **without due regard for system and theory** (not blinded by preconceptions: **Copernicus** and heliocentrism); **capable of being verified or disproved** by observation or experiment.

### Three research methods ⭐⭐
| Method | Description | Relevance vs. precision | Causal? |
|---|---|---|---|
| **Observational** | interviews, field investigations, contextual inquiry, case studies, focus groups, think-aloud, walkthroughs, cultural probes; **mostly qualitative**; natural settings; the **why/how**; notes, photos, video | **high relevance, low precision** | ❌ |
| **Experimental** (scientific method) | **controlled lab experiments**; at least **one manipulated (independent) variable with ≥2 levels** + a **response (dependent) variable** (most common: **task completion time**) | **high precision, lower relevance** | ✅ **cause and effect** |
| **Correlational** | look for **relationships between variables** (e.g. privacy settings vs. personality); quantitative; surveys, questionnaires | **balance** | ❌ **circumstantial only** |
- ⚠️ A "**usability evaluation**" of a **single** interface has **no manipulated variable**, so it is **not experimental research** (it fits definition 2). A **user study** implies a controlled experiment comparing configurations.
- HCI experimental methods come from **experimental psychology**. A full user study **also uses observational methods** (comments, fatigue, frustration).

### Observation & measurement ⭐
- The observer is either a **human** (manual logging, useful for **pilot testing**) or the **apparatus** (software logs; some behaviors, like **mouse clutching** or attention switches, are hard to capture).
- **Lord Kelvin**: without measurement, "your knowledge is of a meager and unsatisfactory kind."
- **Four scales** (crude → sophisticated):
  - **Nominal**: arbitrary codes or categories (license plates, gender, handedness, scrolling method); **only equivalence**. **Counts of categories are ratio-scale.** Example: **1,527 students observed, 13.1% using phones while walking**.
  - **Ordinal**: **order or rank**, unequal intervals; **> and < are possible, but you can't validly compute a mean**.
  - **Interval**: equal intervals, **no absolute zero** (°C/°F); **means are OK, ratios are not**. ⚠️ **MacKenzie classifies Likert-scale responses as interval data** (equal gradations, with debate: Kaptein et al. found extremes are perceived as farther apart). **Joyner's lecture treats Likert as ordinal.** Know both perspectives.
  - **Ratio**: **absolute zero**; all arithmetic. **Time** (the most common), counts, physical measures, age.
- ⭐ **Normalize counts** ("count per something"): **20 wpm** rather than "10 words in 30 s"; **4% error rate** rather than "2 errors". (Magerkurth & Stenzel reported raw error counts, which is hard to compare.)

### Research questions ⭐
- Informal questions ("Is it any good? Better than QSK?") are **not testable**. Narrow them progressively to "**Is the measured entry speed (wpm) higher with the new technique than with the Qwerty soft keyboard after one hour of use?**", which is **testable**.

### Internal vs. External validity ⭐⭐
- **Internal validity** = **the extent to which an observed effect is due to the test conditions** (not participant variability, time of day, distractions). High internal validity = the effect **really exists**. Associated with **narrow, accurately answerable** questions.
- **External validity** = **the extent to which results generalize to other people and other situations**. Needs **representative participants (random sampling)** and **realistic environments and procedures**. Associated with **broad** questions.
- ⚠️ **There's a tension: improving one usually hurts the other.**
  - **Remote pointing devices** tested with a **live audience**: more external validity, but participants may be **distracted or show off** (less internal).
  - **Free text entry** (participants type whatever, with punctuation and corrections): more external validity, but adds **pondering and fiddling**, and errors are hard to measure without **source text** (less internal).
- Remedy: **pose multiple narrow, testable questions** covering the outcomes behind the broad question (fast, accurate, learnable, comfortable…).
- **Ecological validity** = about the **methodology** (realistic materials, tasks, situations). **External validity** = about the **outcome** (generalizable results).

### Comparative evaluations ⭐
- Evaluating a **single** design is questionable as research. **Compare** with alternatives or a **baseline** (an established design).
- The baseline (1) **checks the methodology** (results should match prior literature) and (2) **allows comparison across studies** ("Device A was about 8% slower than a conventional mouse").
- **Tohidi et al. (2006)**: participants who saw **three thermostat interfaces** found **more problems**, were **more critical**, and **inflated ratings less** than those who saw one.

### Causal vs. circumstantial relationships ⭐⭐
- A properly controlled experiment allows **cause-and-effect** conclusions. The manipulated variable is often **nominal** (device, method); the measured variable is often **ratio** (time, errors).
- **Smoking and cancer** (correlational) → **circumstantial**: smokers also drank more, ate fattier food, etc.
- **T9 vs. multi-tap street study**: T9 users were **50% faster (18 vs. 12 wpm)**, but T9 users were **more tech-savvy and texted more**. Circumstantial, not causal. (Maybe tech-savvy people were also more willing to participate.)
- Causality needs **random selection and random assignment** (or **balanced groups**).
- ⚠️ **Naturally occurring attributes** (gender, personality, handedness, first language, political view) **can't be assigned**, so **cause-and-effect conclusions are unreliable** (**confounding variables**).
- **Reporting non-significant results is also valuable** (others needn't pursue the idea).

### Research topics & ideas
- Most research is **incremental**, not about products. Big "new" features usually **bring existing research to market** (the **flick** gesture is in **Sketchpad**, 1960s; **two-finger rotation**: **Herot & Weinzapfel 1978**).
- "**ABD**" (all but dissertation). Ideas come from **human experience**: **Archimedes "Eureka!"** in the bath; **Rodin's *The Thinker*** in *Dobie Gillis*; **Jack Dorsey** conceived Twitter on a children's slide eating Mexican food; **pie menus** (Don Hopkins, 1988; inspiration: a pie).
- **Four tips for finding a topic** ⭐:
  1. **Think small!** (an air-traffic-control UI is too big; narrow it to a small aspect).
  2. **Replicate!** (replicating an existing experiment builds deep understanding; don't demand novelty).
  3. **Know the literature!** (tabulate papers in a spreadsheet: rows = papers, columns = conditions and results).
  4. **Think inside the box!** (you *are* in the box; question your own everyday interactions). MacKenzie's **elevator**: he pressed the **button label** instead of the button (the label was more prominent and round). A **slip** (right intention, wrong action).

---
## R3.2 — Hallinan, Brubaker & Fiesler (2019/2020), "Unexpected Expectations: Public Reaction to the Facebook Emotional Contagion Study" (*New Media & Society*) ⭐⭐

**Main idea:** the **Facebook emotional contagion (FEC) study** treated as a **mediated controversy**. The authors **thematically analyzed news-article comments** and found **fundamental disagreements about what Facebook is and what users' relationship to it should be**. There's **no "common sense"** about social media research. They propose a **relational, contextual approach** to research ethics.

### The FEC study itself ⭐
- **Kramer et al. (2014)**, "Experimental Evidence of Massive-Scale Emotional Contagion", in **PNAS**, published **2 June 2014**.
- A collaboration between **Facebook and academic researchers**.
- Goals: replicate emotional-contagion findings, and **test the claim that positive content on Facebook makes users unhappy** through negative social comparison (Turkle).
- **~700,000 English-speaking users**. The News Feed was modified via **automated sentiment analysis** into three groups: **more positive**, **more negative**, **less emotional content overall**.
- Findings: exposure to emotional content made users **slightly** more likely to post similar emotions (**for up to 3 days**). **Less emotional content → users posted less** (fewer posts, fewer words). This **challenged** the idea that positive content makes people sad. **Small effect sizes**, meaningful only at Facebook's scale.
- Aftermath:
  - **The Guardian poll**: **61% surprised**, **84% lost trust**, **66% considering closing their account**.
  - **Facebook and the lead author apologized**; **PNAS issued an editorial expression of concern**.
  - **The backlash surprised the researchers, the journal, and Facebook.**

### Theory & method ⭐
- **Controversy analysis** (science and technology studies): mediated controversies **surface beliefs and values otherwise taken for granted**.
- **Expectancy Violation Theory (EVT)** (communication; **Burgoon**): people have expectations about others' communicative behavior, and **violations make them reassess the relationship**. Extended here to platforms.
- **Why news comments?**
  - Efficient.
  - Capture sense-making as it unfolds.
  - **Include non-users** and people **unwilling to participate in research**, which avoids **participant response bias** (surveys and interviews only reach willing participants).
  - Comments influence other readers.
  - Downside: new biases (people with internet access who comment). The sample is **US/UK-biased**.
- **Data**: started from **James Grimmelmann's** collection of coverage plus LexisNexis/Google News → **20 articles** (Atlantic, Slate, Forbes, NYT, Guardian, Wired, WSJ, WaPo, FT, Telegraph, Chronicle of Higher Ed) → **2,790 comments** (2–850 per article; median 42).
- Analysis: **thematic analysis (Clarke & Braun)**, open coding, themes developed **inductively**; started from "What bothered people about the study?"
- Ethics of using public comments: comments are arguably **more public** than social network posts (addressed to strangers). **Quotes are verbatim but unattributed**, chosen so they're **not easily searchable**, and contain nothing personal or sensitive.

### Four themes ⭐⭐ (memorize)
1. **"Living in a lab"**: surprise that **Facebook experiments at all** (any experiment violates the idea of Facebook as a place to connect with friends). "We did not decide to jump in a **petri dish**." People conflate academic, collaborative and commercial research (nearly **2/3 of Twitter users didn't know** academics use public social media data). There are **no clear start or end points**, so people **can't tell if they participated**, which creates a **sense of secrecy**. Research is framed as **exploitative and dehumanizing** ("**lab rats**", "**guinea pigs**", Stanford prison, Nazi experiments). ⚠️ The public **rarely considered benefits**: institutions weigh harm vs. benefit; commenters saw only harm.
2. **"Manipulation anxieties"**: "manipulation" appears **only once** in the paper but **constantly** in headlines and comments. Many **didn't know the News Feed is algorithmically curated** (they expected a "**neutral arbiter**"), so they were upset about **any** algorithm. Concerns:
   - **Missing important posts** (which also manipulates relationships with friends).
   - **Dystopian extrapolations** (*1984*, *Brave New World*).
   - **Emotions → identity, political control** ("a herd of docile consumers").
   - **Mental health**: the **negative-content group got the most attention**, with fears about **vulnerable populations** (depression, suicide).
   - Schechter & Bravo-Lillo found **more support for a positive-only version** of the study. **People lack a frame of reference for the scale of harms.**
3. **"Wake up, sheeple"**: **not surprised**; the study **confirms existing negative views** of Facebook and Silicon Valley. These commenters **shift accountability to users** ("should have their internet competency licence revoked"). **Many identified as non-users**; "users are the product". Solutions: **quit social media** or **nihilistic resignation**.
4. **"No big deal"**: unsurprising and **unremarkable**. **A/B testing is standard industry practice**; people are "**masters of their own minds**"; companies can do what they want with their platform (**control model of privacy**, **market approach**); all media manipulates emotions. Solution: **education**. These views are **most aligned with the researchers and Facebook**.

### Discussion & recommendations ⭐⭐
- **Norms around platforms are neither unified nor settled.** Even the **public was surprised by their peers' expectations**. There's **no single answer** to what bothered people, so **no single fix**.
- Think about platform research **holistically** (academic, collaborative, industry). **Don't assume the public understands** what platform research involves.
- **Terms of service ≠ understanding or acceptance.** Researchers "**badly read the room**". Facebook's **pre-existing lack of public trust** amplified the reactions.
- **Relational approach to ethics** (inspired by **Ellis's relational ethics**): consider the **public's relationship to platforms**. **The platform acts as a third party** whose relationship with subjects **precedes and outlasts** any study (like an ethnographer maintaining community relationships).
- **First step: understand public expectations** (via EVT, empirical ethics research, **folk theories** of platforms). Formal practices (**IRB review, ToS compliance**) **don't capture user norms**.
- ⭐ **Broaden ethical stakeholders to include non-users.**
- Can't define a **universal baseline** of expectations; **study expectations empirically** and cultivate **informal norms** (more flexible than legislation).
- Concrete: **implicit consent via ToS is unpopular**. A **specific opt-in** (even with a hidden study design) or even an **opt-out** would address secrecy, not knowing whether you participated, and vulnerable populations.
- Controversies can drive change: Facebook's **industry review process** (**Jackman & Kanerva, 2016**, the lecture's paper spotlight).
- Funded by **NSF PERVADE** (Pervasive Data Ethics for Computational Research).

---
## R3.3 — Müller, Sedley & Ferrall-Nunge (2014), "Survey Research in HCI" (in *Ways of Knowing in HCI*) ⭐⭐

**Main idea:** a practical guide to surveys. A survey = **gathering info by asking questions to a subset of people, with results generalizable to the wider target population**. Covers when to use or avoid surveys, **sampling**, **question design and biases**, **pretesting**, launch, and **analysis**. (Authors from **Google** and **Twitter**.)

### Uses ⭐
- Habits and behaviors; demographics and **psychographics**; product experience feedback; attitudes and perceptions; intents and motivations; quantifying task success; **awareness**; comparisons over time and across groups.
- ⚠️ Surveys **don't allow observing context or asking follow-up questions**.

### History ⭐
- Ancient censuses → **19th-century US political polling** → **Francis Galton** (first psychology survey, **1876**; nature vs. nurture; led to **psychometrics**).
- Failed polls: **Literary Digest predicted Landon (1936)**, **Gallup predicted Dewey (1948)** → **random sampling** became the **gold standard** (Kiaer, Bowley, Neyman; US Census Bureau).
- **Thurstone & Likert** (1920s–30s): attitude measurement. **Stanley Payne, *The Art of Asking Questions* (1951)**: question wording.
- **Tourangeau (1984)**: **four cognitive steps** of answering: **comprehend → retrieve → judge → map** onto the answer options.
- **Krosnick & Fabrigar (1997)**: scale length, labels, "no opinion".
- **Groves (1989)**: **four survey errors**: **coverage, sampling, measurement, non-response**.
- **Couper (2008)**: web survey visual design.
- **CMU 1983**: computer vs. paper questionnaires gave **less socially desirable answers and longer open-ended answers digitally** (Kiesler & Sproull).
- Usability questionnaires (SUS, QUIS, SUMI) in the 1980s. **Satisfaction** is a pillar of **ISO 9241-11** (with **efficiency and effectiveness**). **Google's HEART** framework (happiness). **Georgia Tech** started **annual online surveys in 1994** (internet usage).

### When appropriate vs. not ⭐⭐
- **Appropriate** to **represent an entire population**, **measure differences between groups**, and **identify changes over time**:
  - **Attitudes**: statistically reliable; benchmarkable.
  - **Intent**: e.g. via an **online intercept survey** while using the app (minimizes recall problems).
  - **Task success** (quantified).
  - **UX feedback**.
  - **User characteristics** (demographic, technographic, psychographic → segments).
  - **Interactions with technology**.
  - **Awareness** (is low usage due to low awareness?).
  - **Comparisons** (segments, time, geographies, competitors, experimental vs. control).
- **Avoid** surveys for:
  - **Precise behaviors**: **log data is always more accurate** (or diary studies, observation, experience sampling).
  - **Underlying motivations**: people often **can't explain their subconscious motivations**; use ethnography or **contextual inquiry**.
  - **Usability evaluations**: surveys can measure task success but **not why** people fail; use usability studies.
- **Combining with other methods** (Fig. 2): survey **after** qualitative work ("is it just anecdotal or representative?") or **before** it ("what are the reasons for trends?"). A usability study finds a problem, then a survey quantifies its frequency. **Surveys + A/B tests**: logs may show more engagement while the survey shows **less satisfaction**. Psychophysiological data (EEG, electrodermal activity) can accompany surveys.

### Six stages of survey research ⭐
1. Research goals and constructs
2. Population and sampling
3. Questionnaire design and biases
4. Review and pretesting
5. Implementation and launch
6. Data analysis and reporting

**1. Goals & constructs**: a **construct** = a **unidimensional attribute that can't be directly observed** (e.g. happiness with Google Search → overall satisfaction, perceived speed, perceived utility). Validate with correlation, regression, **factor analysis**. Avoid "**nice-to-know**" questions (they lengthen the survey and cause drop-off). Plan for **longitudinal** use and the needed number of responses.

**2. Population & sampling** ⭐⭐
- **Population** ⊇ **sampling frame** (the people you *can* contact) ⊇ **sample** (those invited) ⊇ **respondents** (those who answer).
- If the frame **systematically excludes** some people (e.g. very dissatisfied users who've left) → **coverage error**.
- **Probability (random) sampling** = the **gold standard**: everyone in the frame has an **equal, nonzero chance** → minimizes **sampling (selection) bias**. Examples: random-digit dialing, address-based mail, **intercept surveys**, list-based samples, pre-recruited probability panels, existing frames (**National Change of Address database**, General Social Survey).
- **Non-probability**: volunteer opt-in panels, self-selected links, **snowball** (friends of friends), **convenience** samples (mall shoppers, **university psychology students**, which suit studies of young people). It has high sampling bias but is sometimes necessary (HIV/TB patients via **clinic waiting rooms**; Down syndrome users via **listservs**).
- **Sample size**: needs **population size**, **margin of error** (commonly 5% or 3%; avoid >10%), and **confidence level** (99/95/90%; avoid <90%). **Krejcie & Morgan** table: for a population >100,000, **384 responses → 95% confidence, ±5%**. Above ~20,000 people the required size barely grows. **500 responses ≈ ±4.4%**.
- Work backward to invitations: a **30% response rate, 50% incidence, 384 needed → invite 2,560**. If the needed sample exceeds the frame, consider qualitative methods.
- **Modes**: mail, phone, face-to-face, **internet** (cheap, fast, global reach, **anonymity lowers bias**, **skip logic**). ⚠️ The internet's main downside is **coverage error** (no internet access) plus lower motivation.

**3. Questionnaire design** ⭐⭐
- **Measurement error** = deviation of answers from true values (from the **respondent** or the **instrument**). You usually get **one shot**, with no probing.
- **Open-ended** when: the **answer universe is unknown**; there are **too many options**; **natural metrics** (counts, age; "how many times do you use your tablet in a typical week?"); **qualitative experience** ("what's most frustrating?").
- **Closed-ended** when: the **answer universe is known and small**; **rating a single object on a dimension**; **quantities without natural metrics** (importance, certainty).
- **Four closed-ended types**: **single-choice**, **multiple-choice** ("select all that apply"), **ranking**, **rating**.
- **Rating scales** ⭐:
  - **Fully label** each point (not just numbers); **equal width** for each point.
  - **Unipolar** constructs (zero → extreme; no natural midpoint: importance, interest, usefulness, frequency) → **5-point**: *Not at all, Slightly, Moderately, Very, Extremely*.
  - **Bipolar** constructs (negative ↔ positive with a natural midpoint: satisfaction, speed, ease, visual appeal) → **7-point**: *Extremely, Moderately, Slightly, Neither nor, Slightly, Moderately, Extremely*.
  - **Include a midpoint**: it **increases reliability**, has no effect on validity, and **shortcutters don't over-pick it**. Omitting it **adds random error**.

### Five questionnaire biases ⭐⭐ (very testable)
| Bias | What it is | How to minimize |
|---|---|---|
| **Satisficing** | using **suboptimal cognitive effort**, picking the **first acceptable** answer (Krosnick; Simon). **Weak** satisficers are careless across all four Tourangeau steps; **strong** ones **skip retrieval and judgment** (random answers). More likely with **low ability, low motivation, hard questions** | avoid complex questions; ⚠️ **avoid "no opinion / don't know / N/A / unsure" options** (screen out people without opinions first); avoid **same-scale back-to-back** questions (prevents **straight-lining / non-differentiation**); keep surveys **short**; **explain the survey's importance**; ask people to **justify answers**; **trap questions** ("enter the number 5") |
| **Acquiescence** | tendency to **agree** with agree/disagree, yes/no, true/false statements regardless of content. More likely with low ability or motivation, hard questions, **agreeable personality**, politeness norms, satisficing, **lower self-perceived status** (deferential agreement) | **avoid agree/disagree formats**; ask **construct-specific** neutral questions; **reverse-keyed constructs** (ask positively and negatively, then combine) |
| **Social desirability** | answering to be **perceived positively** (Goffman): over-report good behavior, under-report bad (voting, religion, sex, bigotry, illegal acts, charity). More likely with norm-violating views, **sensitive topics**, fear of disclosure, **identity captured**, **interviewer present** | **anonymity**; **self-administered** surveys |
| **Response order** | picking items at the **beginning (primacy)** or **end (recency)**; strongest with **long lists** or lists that can't be seen whole | **randomize unrelated options**; order rating scales **negative → positive**; **randomly reverse ordinal scales** across respondents (this adds variability) |
| **Question order** | earlier questions **prime** later ones | **funnel: broad → specific**; **easy, on-topic questions first**; **sensitive, complex, non-critical questions last**; **group related questions**; split into **pages with labeled sections** |

### Other question types to avoid ⭐⭐
- **Broad** ("Describe the way you use your tablet") → focused questions (which apps last week? where?).
- **Leading** ("This app was ranked #1 in satisfaction. How satisfied are you?"; agree/disagree statements also lead).
- **Double-barreled** (usually contain "**and**": "satisfied with your smartphone **and** tablet?").
- **Recall** ("how many times in the past 6 months?"; "prefer the previous or current version?") → ask about the **present** or a **recent time frame** (past hour). Compare versions with **separate surveys**.
- **Prediction** ("over the next month, how often will you…?").
- **Hypothetical** ("Would you buy more groceries if the store played your favorite music?").
- **Prioritization** of future features ("which features would make you more satisfied?"). ⚠️ These **should be excluded entirely**.

### Established questionnaires ⭐
- **NASA-TLX** (Hart & Staveland 1988): cockpit **workload**: mental, physical, temporal demand, performance, effort, frustration.
- **QUIS** (Chin, Diehl & Norman 1988): overall reaction: software, screen, terminology, system info, learnability.
- **SUMI** (Kirakowski & Corbett 1993): efficiency, affect, helpfulness, control, learnability → one satisfaction score.
- **CSUQ** (**IBM**, Lewis 1995).
- **SUS** (Brooke 1996): **10 questions → one score**; effectiveness, efficiency, satisfaction; one of the most used.
- **VisAWI** (Moshagen & Thielsch 2010): visual aesthetics: **simplicity, diversity, colorfulness, craftsmanship**.

### Visual design (Couper) ⭐
- **Context-shaping images** frame answers: a **hospital-bed image → higher self-rated health** than a jogger image.
- **Uneven spacing** → more picks of wider options (use **even spacing**).
- **Drop-downs** are harder, slower, and cause more accidental selections than **radio buttons**.
- **Larger text fields** → more text but may intimidate (break-offs).
- Questions on the **same page correlate more** (measurement bias).
- **Progress bars** help **short** surveys but can **mislead or intimidate** in **long** or skip-logic surveys (more break-offs).

**4. Pretesting** ⭐⭐
- **Cognitive pretesting**: an in-person **think-aloud** with a few potential respondents. For each question: (1) "**describe it in your own words**", (2) "**answer while explaining your thought process**", (3) "**describe any confusing terminology or missing answer choices**". ⚠️ It **can't reveal contextual influences** on break-off or non-participation.
- **Field testing (pilot)**: launch to a **subset** to check the sampling approach, **break-off points**, **completion times**, open-ended answers; add a feedback question.

**5. Launch**: tools (SurveyMonkey, Google Forms, LimeSurvey, Qualtrics-like tools).
- **Piping** = merging survey responses with **behavioral log data** (self-reported usage is less valid than logs).
- **Paradata** ⭐ (AAPOR definitions):
  - **Click-through rate** = opened / invited
  - **Completion rate** = finished / opened
  - **Response rate** = finished / invited
  - **Break-off rate** = dropped per page / started
  - **Completion time**
- Typical response rates: **e-mail 30–40%** (follow-up reminders help); **intercept ≤15%**; **mail 40–55%**; internet ≈ **10% lower than mail**. Rates have declined over decades (stagnating since ~1995).
- **Dillman's Total Design Method** (mail, **~70%+ response**): **4 mailings**: initial survey (week 1), reminder postcard (week 2), replacement survey to non-respondents (week 4), **certified-mail** replacement (week 7). Based on **social exchange theory** (personalized letters, official stationery, explain usefulness, confidentiality, on-topic first questions). Later: the **Tailored Design Method** (internet and mixed mode).
- **Break-off causes** (Peytchev): **respondent** factors (topic salience, ability), **survey design** (length, progress indicators, incentives), **question design** (fatigue, intimidating open-ended and grid questions).
- **Incentives** ⭐: **monetary > non-monetary**; **non-contingent** (given to everyone up front) **beats contingent** (on completion), **even when smaller**. Strategy: small non-contingent incentive, then a larger contingent one for non-respondents. **Lotteries' efficacy is unclear.** ⚠️ Incentives raise response rates but **don't necessarily improve representativeness**.

**6. Analysis & reporting** ⭐
- **Cleaning**: listwise vs. pairwise deletion.
  - Remove **duplicates**.
  - Remove **speeders** (suspiciously fast).
  - Remove **straight-liners** and patterned answers.
  - Handle **missing data and break-offs** (run a **non-response study**; impute if needed).
  - Check for **low inter-item reliability** (e.g. "very fast" and "very slow" for the same construct).
  - Handle **outliers** (top/bottom 2% or beyond 2–3 SD; or use the **median**).
  - Remove garbage open-ended answers ("asdf").
- **Descriptive stats** (frequency distribution, central tendency, dispersion) vs. **inferential stats** (**estimation** with margin of error and confidence intervals; **hypothesis testing** with **t-test, ANOVA, Chi-square**).
- Relationships: **bivariate correlation**, **linear regression**, **logistic regression** (binary outcomes), **decision trees**, **factor analysis** (reduce variables), **cluster analysis** (segments).
- **Open-ended analysis**: from **grounded theory**; **coding** (assign codes from a coding scheme). **Deductive** (codes defined top-down before reading) vs. **inductive** (bottom-up, emerging from the data; ⭐ **recommended**, but needs more coordination). **Intra-rater reliability** (same coder re-codes) vs. **inter-rater reliability** (two or more coders; **Cohen's kappa**).
- **Representativeness / non-response bias**: early adopters are over-represented. ⚠️ **Groves (2006) meta-analysis: no meaningful correlation between response rate and non-response error** (surprising and seminal).
- **Report**: rigor (sample sizes, p-values, margins of error, confidence levels), **paradata**, full methodology (population, sampling, mode, invitations, screenshots of questions), comparison with the population, and potential **biases**.

---
## R3.4a — Faste, Rachmel, Essary & Sheehan (CHI 2013), "Brainstorm, Chainstorm, Cheatstorm, Tweetstorm: New Ideation Strategies for Distributed HCI Design" ⭐⭐

**Main idea:** a **design-driven study** at **Carnegie Mellon's HCI Institute**. Its provocative conclusion: **ideation need not require generating new ideas**. The value of brainstorming is less about creating novel ideas than the **cultural influence of unconventional ideas** on the team. Ideation = "**the radical re-distribution of ideas to 'unconventionalize' a given context**."

### Background on brainstorming ⭐⭐
- Brainstorming comes from **Alex Osborn's *Applied Imagination* (1953)**. Osborn was an **advertising executive** (1940s–50s).
- **Three phases**: (1) **Fact-finding** (problem definition, preparation); (2) **Idea-finding** (idea production and development, "the part most likely to be neglected"); (3) **Solution-finding** (evaluation and adoption).
- **Osborn's four rules** (as given in this paper):
  1. **Criticism is ruled out** (defer judgment).
  2. **"Free-wheeling" is welcomed** ("the wilder the idea the better; it's easier to tame down than to think up").
  3. **Quantity is wanted.**
  4. **Combination and improvement are sought** (build on others).
  - Later adaptations: "Gleefully suspend judgment", "Leapfrog off the ideas of others"; IDEO-style "be visual", "stay focused on the topic", "**one conversation at a time**".
- **Criticism began with Taylor, Berry & Block (Yale, 1958)**: randomly assigned groups vs. **pooled individuals** ("**nominal groups**"); groups produced **fewer good ideas per hour of effort**. ⚠️ But that study **didn't test the rules** (the same rules applied to both conditions). Osborn himself said "**group brainstorming is recommended solely as a supplement to individual ideation**."
- ⭐ **Three explanations for lower group productivity** (Diehl & Stroebe):
  1. **Production blocking**: only one person speaks at a time; ideas get **suppressed or forgotten** and passive listening **interrupts thought**.
  2. **Evaluation apprehension**: **fear of criticism**. Studies: being told **"undercover" experts were in the group → productivity loss**; being told experts watched through a **one-way mirror → no major difference** (Maginn & Harris).
  3. **Free riding**: ideas are pooled and **not attributed**, so motivation drops.
- Proponents tend to be **practitioners** (business, design); detractors tend to be **researchers** divorced from the practice's context. Effectiveness is **hard to study empirically** (many social variables).
- The authors care more about how social factors introduce "**strangeness**": new ideas come from **novel combinations** or **existing concepts in unfamiliar contexts**. Related techniques: extreme characters, interaction labeling, **random input (de Bono)**, **oblique strategies**, "trigger concepts" ("like pebbles dropping in a pond").

### Three social configurations of ideation ⭐
1. **Face-to-face group brainstorming**: **15–45 minutes**, a **trained facilitator** enforces the rules, simultaneous participation, **vote at the end** for closure (Kelley et al.). **Osborn suggested groups up to 12**; recent literature **doesn't agree on an optimal size**.
2. **Nominal (individual) idea generation**: not exposed to others' ideas or real-time criticism. Research suggests **benefits in both quality and quantity**.
3. **Computer-mediated ideation / electronic brainstorming**: here defined narrowly as software interactions **specifically asking for creative responses to a prompt** (not suggestion portals or critique forums).
- These approaches **can be combined** (e.g. nominal first, then face-to-face evaluation).

### Design research process ⭐
- A team of 4 (design consulting, software engineering, anthropology, management). Phases: **opportunity finding → electronic brainstorming → concept selection and refinement → experimentation**.
- **Opportunity finding**: concept sketches → Post-its on a **2×2 matrix: "Fun Impact" vs. "Social Impact"** → **7 opportunity areas**.
- **Electronic brainstorming**: 7 "**How could we…?**" questions in **Google Docs**; **30+ HCI students** contributed ≥5 ideas each over a **4-day weekend**; target ≥50 ideas per question → **350 ideas**. **7 lab members voted** → **35 favorites**.
- **Selection**: ideas placed on an **Impact/Achievability matrix** → two concepts in the "**easy + high-impact**" quadrant: "**idea factories**" (a "broken telephone" game → **chainstorming**) and "**creative judgment tasks**" (voting on pre-existing ideas → **cheatstorming**).

### Taxonomy (Figure 1) ⭐⭐
- **Ideation**: the generation and elaboration of ideas.
- **Brainstorming**: generation and elaboration of (usually) language-based ideas, following **Osborn-like rules**.
- **Electronic brainstorming**: (usually) text-based ideas, **mediated by computers**.
- **Chainstorming**: brainstorming by **passing ideas (and rules) along communication chains**, inspired by **"broken telephone" / Chinese whispers**.
- **Cheatstorming**: ⭐ **brainstorming without the "generation" component**. Previously generated ideas are delivered to a new prompt and you **jump directly to voting/selection**.
- **Tweetstormer**: a **digital chainstorming application (using Twitter) that leverages cheatstorming**, in order to study it (being built).

### Study 1 (pilot cheatstorming) ⭐
- Random prompts (e.g. "What is the easiest way to make the most people happy cheaply?") + **60+ random solution concepts** ("magnetic cellphones", "magic annoying elf that re-arranges your clothing"). One prompt + **10 random concepts → pick the 4 best**, repeated 4 times.
- Results: **fast, fun, low effort**, with **unexpected, fresh** combinations. "Illuminate large cities to reduce nocturnal crime" → screen-based light-emitting ideas + "**airbag for walking**" (→ illuminated clothing or padded streets). "Reduce global warming in 5 minutes" → **biodegradable vehicles + micro-financing** → green-vehicle crowdfunding.

### Study 2 (four conditions) ⭐
- Inputs from **5 prior brainstorms** (digital mind mapping, tangible computing, AR, narrative fiction ×2); each set **color-coded**; prior winners marked with an asterisk. Prompt for all conditions: **Q5, "craft and curate aesthetically pleasing narrative products"**. Each condition reduced **50 ideas → 10 winners**.
  - **A: brainstorming baseline** (set 5's original winners).
  - **B: overlapping diverse input** (sets 2, 3, 4; set 4 is from the same project).
  - **C: unrelated diverse input** (sets 1, 2, 3).
  - **D: unrelated narrow input** (set 1 only).
- **Process findings**: cheatstorming is **fast and enjoyable**, ≈ "**technology brokering**" across cultures. You must **force inventive connections**. ⭐ **Tighter constraints work better** (Study 1's 10→4 was quick; Study 2's 50→10 felt **tedious**). Suggest **time limits**.
  - Biases: **color-coding** introduced a value judgment (they tried to use colors evenly). **Repeated ideas** across rounds (~1/3 reappeared) felt "less interesting" → **remove previously used ideas**; unconventional content must **not be familiar**.
- **Results** (independent judge from the narrative project; ⚠️ she had helped pick the baseline winners, a likely bias):
  - All cheatstormed winners were **dramatically technological** (inputs came from tech projects).
  - **A** felt the **most useful and applicable**.
  - **B** was the **most palatable** of the rest ("fresh ideas grounded in something familiar").
  - **C** was "**the most random**" (exciting but out of touch).
  - **D** was the **most technologically immersive** ("magic story wand"; "nice if I had a team of designers and developers, but would change the project's focus").
  - Ideas **reflect the spirit of their source brainstorm**. A **diverse mix of somewhat related ideas broadens** ideation.
- Methodology: the study is **design-oriented** (**Fallman**: giving form to non-existent artifacts to uncover knowledge). **Isaksen**: evaluating group ideation is fraught with methodological problems. Even holding everything constant, repeating it would likely produce different results.

### New model of ideation: four stages ⭐⭐
1. **Prompting**: the facilitator presents a challenge.
2. **Sharing**: participants communicate ideas through the medium.
3. **Selecting**: voting or picking favorites.
4. **Committing**: final criteria to prioritize which ideas move forward.
- ⚠️ Unlike **Jones' "divergence, transformation, convergence"** or **Nijstad's dual pathway** model, this model **does not view creativity as "generative"**. **Ideas are transferred/shared, and the act of sharing and (mis)interpretation is the source of ideation.**
- The **only requirement**: shared ideas must be **unconventional ("strange") to the ideating individual, team or culture**, and be **interpreted as relevant (or not) to the prompt**.
- **Chainstorming**: the first person posts a prompt plus 1–2 ideas → it is sent to friends → each person sees the prompt plus a **subset** of prior ideas and builds on them. This **embeds collective creativity in social networks with low cognitive effort** (like evolutionary algorithms where humans pick the "fittest" ideas). "**Constructive strain**."
- Cheatstorming can "**dial in strangeness**", more nuanced than **future workshops** or **inspiration card workshops**.
- Open issues: lack of context in prompts, how many prior ideas to pass along, redundancy, dead ends, parallel chains.

---
## R3.4b — Rogers, Sharp & Preece, *Interaction Design*, Ch. 6 "The Process of Interaction Design" ⭐⭐

**Main idea:** what "doing" interaction design involves: **4 basic activities**, **3 key characteristics**, practical questions (who are the users? what are needs? how to generate and choose alternatives?), and **lifecycle models** from software engineering and HCI. Ends with an **interview with Gillian Crampton Smith**.

- **Design** (OED) = "**a plan or scheme conceived in the mind and intended for subsequent execution**." It must be informed by use, domain, and practical constraints (materials, cost, feasibility; e.g. multi-level roads). In interaction design, **users' concerns direct development rather than technical concerns**. Design = **trade-offs**.
- **Marc Rettig**: "**To get a good idea, get lots of ideas.**" Interaction designers aren't usually trained to generate alternatives, but it **can be learned** (Danis & Boies: graphic-design techniques stimulated innovation).
- Designs must be **communicated** (sketches, natural-language descriptions, diagrams, **prototypes**). For users, **a form they can interact with** is most effective.

### Four basic activities ⭐⭐
1. **Identifying needs and establishing requirements** (fundamental to a user-centered approach).
2. **Developing alternative designs**: the **core activity**. Two sub-activities:
   - **Conceptual design**: the **conceptual model**, i.e. what the product should do, behave and look like.
   - **Physical design**: details (colors, sounds, images, menus, icons).
3. **Building interactive versions** of the designs. ⚠️ **Not necessarily software**: **paper prototypes** are quick, cheap, effective early, with role-play.
4. **Evaluating designs**: determining **usability and acceptability** (errors, appeal, match to requirements). It **complements, not replaces**, QA and testing.
- Analogy: architecture's RIBA stages (inception → feasibility → the brief → detail design → building).
- Activities 2–4 are **intertwined** (iteration).

### Three key characteristics ⭐⭐
1. **User focus**.
2. **Specific usability criteria**: identified, **documented, agreed upon at the start**; used to choose alternatives and check progress.
3. **Iteration**: "designers **never get the solution right the first time**" (**Gould & Lewis, 1985**). Innovation rarely emerges whole.

### Who are the users? ⭐⭐
- Broad definitions: **Holtzblatt & Jones (1993)** include managers of direct users, recipients of output, testers, **purchase decision-makers**, users of competitive products.
- **Eason (1987)**: three categories ⭐
  - **Primary** = **frequent hands-on users**.
  - **Secondary** = **occasional users or those who use the system through an intermediary**.
  - **Tertiary** = **those affected by the system's introduction or who influence its purchase**.
  - ⚠️ These definitions **differ from Joyner's lecture** (Joyner: secondary = interacts with the **output**; tertiary = **affected but never interacts**).
- **Stakeholders** (**Kotonya & Sommerville, 1998**) = "**people or organizations who will be affected by the system and who have a direct or indirect influence on the system requirements**." Includes the dev team, managers, users, output recipients, **people who may lose their jobs**…
- **Dix et al.**: "the formal 'client' who orders the system **falls very low on the list** of those affected. **Be very wary of changes which take power, influence or control from some stakeholders without returning something tangible.**"
- Calendar example: user = you; stakeholders also include people you make appointments with and **paper-calendar companies**. **Supermarket checkout** stakeholders: operators, customers, managers and owners, warehouse staff, suppliers, owners' families, **local shop owners**.

### What are "needs"? ⭐
- You can't just ask "what do you need?", because **people don't know what's possible** (nobody in the late 1990s said they needed interactive TV or a smart fridge; Suzanne Robertson's "**un-dreamed-of requirements**").
- Understand **user characteristics and capabilities** (physical: hand size, height, strength for a child's toy, though changing batteries may deliberately need adult strength; cultural diversity, experience, nervousness about tech), **what they're trying to achieve, how they do it now**.
- New inventions (the **microwave oven**) have no existing users. **Designers may design what they'd like**, so consult representative users.
- **Netpliance** (internet appliance): developers observed **focus groups**; "always tempting for developers to create products they would want."
- ⭐ "**A good indication of future behavior is current or past behavior.**" Cell phones were derived from standard-phone tasks (look-ups, messages, last caller); e-commerce builds on non-electronic habits. New everyday items require **culture change**, which takes time.

### Generating alternatives ⭐
- Tendency to stick with "**good enough**", so alternatives never get considered.
- **Very little is completely new**: innovations come from **cross-fertilization**, **evolution** of existing products (the word processor grew out of the typewriter), or **copying**. The **steam engine** was inspired by a kettle lid lifting.
- **Case-based reasoning**: designers draw on prior similar problems. **Schank**: "An expert is someone who gets reminded of just the right prior experience."
- **Browsing a collection of designs** inspires alternatives. Constraints may limit alternatives (Windows look and feel; upgrades keeping familiarity). **Windows 95** initially **focused too much on consistency** with 3.1 (Kent Sullivan).
- **IDEO's TechBox** (Box 6.1) ⭐: a flatbed filing cabinet with **~200 gizmos and materials** in categories (Amazing Materials, Cool Mechanisms, Interesting Manufacturing Processes, Electronic Technologies, Thermal & Optical). Taken to brainstorms; **online catalog**; a **curator**; items removed once commonplace. IDEO made the **first commercial mouse** and the **PalmPilot V**. Example: a hand-held medical device redesign (deep draw, metal injection molding, **flexy battery**; the fiber-optic magnifier was rejected for cost).
- **Dilemma: copying for inspiration**: **copyright protects the *expression* of an idea, not the idea**; **patents protect the idea**. Software is rarely patented, but there's a trend toward business-process patents: **Amazon's "one-click" patent (1999)**.

### Choosing among alternatives ⭐⭐
- Decisions are about **externally visible and measurable features** vs. **internal characteristics**. **Interaction design focuses on external, visible behavior** (a 4-second database response matters to users; why it takes 4 seconds is internal).
- **Let users and stakeholders interact with designs** → needs **prototypes** (static documentation can't capture dynamics). **Box 6.2, notebook-production exercise**: the team produced 10 books twice, wrong both times, until they **prototyped one book** to check requirements.
- **"Quality"** varies by stakeholder ("fast" = <1 s for some, 2–3 s for others) → **write down clear, unambiguous, measurable criteria early**.
- **Usability engineering** (**Whiteside et al., Nielsen 1993**): specify **quantifiable performance measures** in a **usability specification** and assess the product against them.
- Activity 6.4 usability goals: **effectiveness, efficiency, safety, utility, learnability, memorability** (measurable). **User experience goals** (satisfying, enjoyable, fun) are **subjective and hard to measure**.

### Lifecycle models ⭐⭐
- A **lifecycle model** = a model capturing **a set of activities and how they're related** (sophisticated ones also say when to move on and what deliverables are). Popular because they give **managers an overview** (track progress, deliverables, resources). Every model is a **simplified abstraction**. A structured process gives a **stable framework for creativity**.
- **Microsoft's "synch and stabilize"** (Box 6.3, Cusumano & Selby):
  - Scale up a **small-team culture** (Windows 95: 11M+ lines of code, 200+ programmers).
  - **Planning** phase: vision statement, specification, schedule; feature teams of **1 PM + 3–8 developers + 3–8 testers**. The feature list **changes ~30%** during development.
  - **Development** phase: **3–4 sequential subprojects/milestones**, most critical features first; **daily builds**.
  - **Stabilization** phase: internal and external (**beta**) testing, the "golden master".
  - **Buffer time 20–50%**. Used for Excel, Office, Windows 95, NT, Word.
- **Simple interaction design lifecycle (Fig 6.7)**: identify needs/requirements → (re)design → build interactive version → evaluate → (back to any) → **final product**. ⚠️ **Not prescriptive.** Multiple alternatives may iterate in parallel. **Development ends with an evaluation** confirming the usability criteria; resources limit the number of iterations.

**Software engineering models:**
| Model | Key features | Notes |
|---|---|---|
| **Waterfall** (1970) | **linear**; each step completes before the next: **requirements → design → code → test → maintenance** | ⚠️ main flaw: **requirements change over time** (freezing them for months doesn't work). Iteration was **not embedded** in its philosophy; limited feedback was added later; **no user review/evaluation built in** |
| **Spiral** (**Barry Boehm, 1988**) | **risk analysis + prototyping** in an **iterative** framework; each loop can use a different model; **explicitly encourages alternatives** | ⚠️ iteration was motivated by **controlling risk, not user involvement**. **WinWin spiral** (1998) adds **stakeholder "win" conditions and negotiation** |
| **RAD (Rapid Applications Development)** (1990s) | user-centered; minimizes the risk of changing requirements. **Time-boxing** (~**6-month** cycles delivering a system or partial system) + **JAD (Joint Application Development) workshops** (users and developers thrash out requirements; all stakeholder groups represented) | phases: project set-up → JAD workshops → iterative design and build → engineer and test final prototype → implementation review. **DSDM** (Dynamic Systems Development Method) = an industry-standard RAD method; the first of its **9 principles: "active user involvement is imperative."** Critique: user involvement **limited to JAD**; iteration **limited to design and build** |
- **Netpliance i-opener** (Box 6.4): an internet appliance for **non-PC users**; RAD-based **spiral**; concept to delivery in **7 months**; components revised 4–12 times; only **3 functions** (email, categorical content, web); **interface designed first**, then hardware and software to fit it; **usage scenarios**; "**eating your own dogfood**"; instrumented field tests.

**HCI models:**
| Model | Key features | Notes |
|---|---|---|
| **Star lifecycle** (**Hartson & Hix, 1989**) | derived **empirically** from how interface designers work: **analytic mode** (top-down, organizing, judicial, formal; systems view → user view) and **synthetic mode** (bottom-up, free-thinking, creative, ad hoc; user view → systems view). **No ordering of activities**: move from any activity to any other, **but only through evaluation**. **Evaluation is central** | activities: task/functional analysis, requirements/specification, conceptual/formal design, prototyping, implementation, evaluation. ⚠️ **Not widely used for large industry projects**: too flexible, so managers struggle to control progress |
| **Usability Engineering Lifecycle** (**Deborah Mayhew, 1999**) | **holistic**, detailed; shows how usability tasks **integrate with traditional software engineering** (rapid prototyping, **OOSE**). **Three tasks: requirements analysis → design/testing/development (largest; 3 levels: conceptual model, screen design standards, detailed UI design) → installation** | produces **usability goals captured in a style guide**. Mayhew: "I did not invent the concept." Some steps can be skipped for simple apps (websites). ⚠️ Difference from the ID model: **design–evaluation iteration is contained within phase 2**; going back to requirements happens only after the conceptual model and detailed designs are prototyped and evaluated |

### Interview: Gillian Crampton Smith ⭐ (Director, **Interaction Design Institute Ivrea**; formerly **Royal College of Art**, Computer Related Design)
- "Things should **work** but they should also **delight**." Interactive systems must gain **cultural meaning** like clothes and furniture.
- Architecture puts much more into **initial design** than software does.
- **Four stages of design**: (1) **research** (find out about people; be **inspired by users, not constrained** by what they know is possible); (2) **what it should do** (conceptual design); (3) **how to represent it / give it form**; (4) **crafting details** (pixels, type size).
- Software becomes "**a load of functions strung together**" without a conceptual model. **Word has no coherent conceptual model.**
- ⭐ **Engineers are trained to focus in on a solution from the beginning; designers focus out first (try many alternatives), then focus in.**
- Don't try to create "renaissance people". Build **teams of confident specialists** who respect other approaches (scientific, engineering, design); "**know what you don't know**."
- Traditional design brings **visualization** (quick sketches and models) and making things people **like** (aesthetics of looks and of how it works).
- Designers' **protectiveness** = vice and virtue (it keeps **coherence**, like a **film director**). **Trade-offs are a matter of values** (cultural, emotional, aesthetic), not engineering: games prioritize enjoyment; **fighter cockpits prioritize safety**.
- ⚠️ **Should users be part of the design team? "No… it's an abdication of responsibility."** Users should **inspire, suggest, and evaluate**, but "if designers aren't better than the general public at designing things, what are they doing as designers?"

---
## R3.5a — Houde & Hill (1997), "What do Prototypes Prototype?" (*Handbook of HCI*, 2nd ed.; Apple Computer) ⭐⭐

**Main idea:** stop describing prototypes by their **incidental attributes** (the **tool** used, how **finished** they look: "paper", "C", "hi-fi/lo-fi"). Describe them by **what aspect of the future artifact they explore**. The **model**: a triangle with three dimensions, **Role, Look and Feel, Implementation**. Focusing on purpose leads to better decisions about which prototype to build and helps communication.

### The problem with prototypes ⭐
- Interactive systems are **complex** (e.g. the **Apple Newton**: OS, case, ports, GUI, audio). Users experience the **combined** effect. Choosing **the focus** of a prototype = "the art of identifying the most important open design questions."
  - New functionality → focus on **role**. Known role, novel presentation → **look and feel**. New technique → **implementation**.
- **Three audiences** (Erickson): **intended users**, **the design team**, **the supporting organization** (managers, clients, professors).
- ⚠️ "**Prototypes are not self-explanatory: looks can be deceiving.**"
- "Prototype" means different things to different disciplines: industrial designers → **molded foam model**; interaction designers → **simulation of on-screen appearance and behavior**; programmers → **test program**; user-studies experts → **storyboard**. Organizations have their own "**prototyping cultures**" (**Schrage**), respecting only certain kinds.
- ⭐ **"Is a brick a prototype?"** Yes, **if it's used to represent the weight and scale** of a future artifact. What matters is **how it's used**, not the medium.
- Current terminology misleads: tools can be used in many ways (cardboard prototypes are useful for user testing, **Ehn & Kyng**; HyperCard is fine). **A finished-looking prototype doesn't mean a finished design** (a polished 3D concept model may come early; a rough one may come late).
  - **Resolution** = **amount of detail**; **fidelity** = **closeness to the eventual design**. Neither necessarily corresponds to design solidity or process stage.

### Definitions ⭐
- **Artifact** = the interactive system being designed (a product or a research concept).
- **Prototype** = **any representation of a design idea, regardless of medium** (including **pre-existing objects** used to answer a design question).
- **Designer** = **anyone who creates a prototype in order to design, regardless of job title**.

### The model ⭐⭐
- **Role**: questions about **the function the artifact serves in a user's life** (how it's useful).
- **Look and feel**: questions about the **concrete sensory experience** of using it (what the user sees, feels, hears).
- **Implementation**: questions about the **techniques and components** through which it performs its function, the "**nuts and bolts**".
- The triangle is **drawn askew** to show **no dimension is more important** than another. Marker positions are **relative and subjective**.
- Implementation usually needs a **working system**; look and feel needs the **concrete experience simulated or created**; role needs the **context of use** established.
- A marker shows what a prototype explores and, **equally important, what it does NOT explore**.

### Three prototypes of one system: 3D space-planning app (Houde 1990–92) ⭐
- **E1, Role**: an **interactive slide show** of selecting furniture from an online catalog and placing it in your room (the idea came from user studies). Operated by the designer. Near the role corner, slightly toward look and feel.
- **E2, Look and feel**: a **"handle box"** UI (hand-shaped controls to **slide, lift, turn** a chair; a foam-core model test showed these were the key manipulations). Built in **Macromedia Director** with pre-drawn chair images; the interactivity didn't explore real implementation.
- **E3, Implementation**: a working prototype exploring **real-time 3D rendering performance** on the **Macintosh II fx**. Its on-screen controls were the programmer's own, not look-and-feel exploration.
- ⚠️ They were built **almost in parallel** (not role → look → implementation in order), by different team members. Results **informed each other** (rendering limits constrained the role and handle detail; the role limited manipulations, simplifying implementation). **E3 evolved into an integrated prototype.**

### Four categories, with examples ⭐⭐
**Role prototypes** (what the artifact could do for a user):
- **E4: storyboard** for a student pen-and-finger **notebook computer** (paper still counts as a prototype).
- **E5: interactive story** for an OS UI (a single fixed click-through sequence; hand-drawn elements in Director). ⚠️ **The organization became enamored with the sketchy style and considered using it in the final product**: prototype effectiveness depends on the audience.
- **E6: Apple's Knowledge Navigator video (1987)**: a professor with an intelligent agent "**Phil**". Placed **directly on the role corner**; visual details were **placeholders**. Highly produced because the **audience was very broad** (public, employees). Broad audiences need high resolution.
- **E7: Integrated Communicator appearance model** (Udagawa 1995): high finish for **customer research** (would they buy it? price? features?). High-quality appearance models are **costly**; two reasons to make one: a **visceral response** (make it seem "real") and **verifying look and feel before production tooling**. Side effect: a powerful **prop for promoting the project internally**.

**Look and feel prototypes**:
- **E8: 20-minute animation of a fashion design workspace** (RCA): a novel UI **without implementing the underlying tech**. ⚠️ **Inexperienced audiences assume on-screen prototypes are more functional than they are.**
- **E9: "GloBall" learning toy**: one ball hid a **walkie-talkie** (a hidden operator spoke), another a **radio-controlled car** (rolled toward or away from the child). **Wizard of Oz** ("man behind the curtain") simulation of speech and motion at minimal cost.
- **E10: pizza-box architect's computer** ⭐: a **pizza box weighted** to the expected weight, carried by an architect on a site visit. The **rectilinear form and weight were awkward**, which led to softer forms (a **shoulder bag**). An extremely efficient prototype.

**Implementation prototypes** (technical feasibility):
- **E11: digital movie editor** (in C): marking points in a movie to attach scripts. ⚠️ Discussion got derailed by the **incidental UI** (confusing cascading menus): "**neither good enough nor bad enough**" to avoid misunderstanding. The leader wanted a working prototype because the org respected those more than "**smoke and mirrors**". Lesson: **stress that look and feel isn't the focus**, or pair it with a separate look-and-feel prototype.
- **E12: C++ fluid dynamics simulation** (car engines): showed object-oriented C++ was **faster than FORTRAN** for list copying.
- ⚠️ Implementation prototypes often **sneak into the final system** → hard to maintain, and **temporary UIs never get redesigned** → **treat them as disposable**.

**Integration prototypes** (center of the triangle; the **complete user experience**):
- They **balance and resolve constraints** across dimensions, **verify completeness and coherence**, and find synergy. They are **most able to simulate the final artifact**, but **hardest and most time-consuming** to build.
- **E13: SoundBrowser** (browse audio from a marking tape recorder; high-speed playback). Even late on, the team **copied screenshots into a paint program** to try visual options faster than coding: use **different tools** and low-fi prototypes for specific problems.
- **E14: Pile metaphor**: document **proxies** stacked; a "**viewing cone**" shows summaries. Integrated in order to **communicate to a broad audience**; it inherited role and look from earlier prototypes.
- **E15: Garment history browser** (SuperCard, **2 months, 2 designers**): motivating with **real user data**, but designers had **mixed feelings**: a big investment for a **narrow role**.

### Summary recommendations ⭐⭐
1. **Define "prototype" broadly.** Efficient prototypes answer the most important questions in the least time (pizza box, storyboard).
2. **Build multiple prototypes.** An integrated prototype may be impossible early; **be prepared to throw some away** and use **different tools**.
3. **Know your audience.** The necessary resolution and fidelity depend on the audience (rough is fine for the team; broader audiences need more). Organizations expect certain kinds (**engineering → implementation**; visual design → look and feel and role).
4. **Know your prototype; prepare your audience.** Be clear about what is **and isn't** explored. **Prototypes don't communicate their own purpose**, especially beyond the immediate team.

---
## R3.5b — Beaudouin-Lafon & Mackay, "Prototyping Tools and Techniques" (Ch. 52, *HCI Handbook*) ⭐⭐

**Main idea:** prototypes as **design artifacts** (analyzed along **four dimensions**) and as part of the **design process** (**expanding and contracting the design space**). Then specific techniques: **rapid** (off-line and on-line), **iterative**, and **evolutionary** prototyping, plus the software tools and architectures behind them.

- Opening quote: "**A good design is better than you think**" (Rex Heftman, cited by Raskin).
- **Prototype definition** ⭐: "**a concrete representation of part or all of an interactive system**." **A tangible artifact, not an abstract description that requires interpretation.**
  - Unlike an **architectural prototype (a scaled-down model)**, interactive prototypes must present the interface **at full scale** (they can limit data, e.g. a small pseudo-database, but the display and interaction are full size).
  - Most successful software prototypes **evolve into the final product**.
- Engineers prototype to test **feasibility** systematically against benchmarks; creative designers prototype to **express and reflect on ideas** (discovery). HCI combines **science, engineering, and design**. **Prototyping is primarily a design activity.**
- Successful prototypes (1) **support creativity**, (2) **encourage communication**, (3) **permit early evaluation**.

### Four dimensions for analyzing prototypes ⭐⭐
1. **Representation**: the **form** of the prototype.
   - **Off-line (paper) prototypes**: no computer needed (paper sketches, illustrated storyboards, **cardboard mock-ups**, **videos**). **Created quickly, early, usually thrown away.**
   - **On-line (software) prototypes**: animations, interactive video, scripting-language programs, interface builders. **Costlier**; usually more effective **later**, once the basic design strategy is set.
   - ⚠️ Programmers often argue for software prototypes even early. "**In twenty years of prototyping… we have yet to find a situation in which this is true.**" Why off-line first:
     - (1) **cheap and fast** → rapid iteration, prevents **attachment to the first solution**;
     - (2) **less likely to constrain thinking** (tools make scroll bars easy but zoomable UIs hard);
     - (3) ⭐ **anyone can create and modify them**, not just programmers → more participation, better communication, better acceptance.
   - But they're **not a panacea**: rapid feedback or complex dynamic visualizations need software (though **video and Wizard of Oz** can get sophisticated).
2. **Precision**: "**the relevance of details with respect to the purpose of the prototype**". Informal and rough vs. highly polished.
   - Prototypes **force designers to show the interaction** ("the user opens the file": *how?*).
   - ⭐ **A detailed representation need not be precise**: nonsense words or squiggles for labels show a label is *needed* without specifying the text. **Imprecise parts = open for discussion and exploration.**
   - Precision = the tension between **what the prototype states (evaluated)** and **what it leaves open (explored)**.
   - ⚠️ Authors **prefer "precision" over "low/high fidelity"**: precision refers to the **content of the prototype itself**, not its relation to the not-yet-defined final system.
   - Graphic designers like **hand sketches** because the drawing style shows what's imprecise.
3. **Interactivity**: how much the user can actually interact (watch-only vs. fully interactive).
   - Many systems (websites) have a good "**look**" but a poor "**feel**". Interaction quality is tied to users' **work practices** (a typographer's vs. a secretary's word processor).
   - ⚠️ **Interactivity and precision are orthogonal** (an imprecise but highly interactive paper prototype with a person playing the system; a precise but non-interactive animation).
   - **Three levels** ⭐:
     - **Fixed prototypes**: **non-interactive** (video clips, pre-computed animations); illustrate or test **scenarios**.
     - **Fixed-path prototypes**: **limited interaction** along pre-specified paths (each step triggered by a pre-specified action; the click position is irrelevant). Good for **scenarios, horizontal and task-based** prototypes.
     - **Open prototypes**: **large sets of interactions**, work like the real system with limits (partial coverage, as in **vertical** prototypes; limited error handling; lower performance).
4. **Evolution**: the expected life span.
   - **Rapid prototypes**: built for a specific purpose, then **thrown away**; early; cheap; off-line or on-line.
   - **Iterative prototypes**: **evolve through several design iterations** (increasing precision or exploring alternatives); a tension between evolving and exploring unexpected directions.
   - **Evolutionary prototypes**: a special case of iterative prototypes that **evolve into part or all of the final system** (**software only**). Example: the **Apple Lisa** evolution (1979 → 1980). **Extreme Programming (Beck, 2000)** advocates this. Needs **more planning**; it's harder to explore alternatives.
   - The authors advocate a **combined approach**: start with rapid prototypes, then iterative or evolutionary as needed.

### Prototypes in the design process ⭐
- HCI is **user-centered** (Norman & Draper) and **iterative** (multiple design–implement–test loops ≈ Boehm's **spiral**). Prototypes let users **experience the system long before it's built** and help **re-analyze needs in context**.
- **Participatory (cooperative) design** ⭐ (**Greenbaum & Kyng**): users are **partners throughout** all phases, not just consulted at the start and end. The final evaluation then **fine-tunes** rather than discovering major problems. ⚠️ **Misconception: designers abdicate responsibility.** No: **designers and users work together**. Users are best at **context of use and subtle problem aspects**; **designers are responsible for considering a wide range of options and balancing trade-offs**. Prototypes are an effective shared medium.

### Exploring the design space ⭐⭐
- **Design is not a natural science**: the goal is to **create something new**, not describe what exists.
- **Design space** (from architecture and graphic design) **constrains possibilities along some dimensions and leaves others open**. Ideas come from existing systems, other designs, other designers, external inspiration, accidents.
- The process is **cyclic, not reductionist**: **expand** (generate ideas) and **contract** (choose a direction, which closes part of the space but **opens new dimensions**), repeating until satisfied. Design principles guide both phases.
- **Constraints aren't necessarily bad** (you can't be creative along all dimensions), but some come from **poor problem framing**. ⭐ Unlike traditional engineering (which treats the problem as given), **designers are encouraged to challenge and change the initial design problem**. At an impasse: **generate new ideas or redefine the problem**. Great solutions often come from **reframing the design brief**.
- ⚠️ **Keep expanding and contracting separate**: expansion needs **no criticism** (silly and impractical ideas are welcome); contraction needs **critical evaluation**, and **rejecting ideas is necessary** to make progress.

**Expanding (generating ideas):**
- **Brainstorming (Osborn, 1957)**: group synergy. Challenged by **Collaros & Anderson (1969)** and **Diehl & Stroebe (1987)** (pooled individuals produce as many ideas; **production blocking, free-riding, evaluation apprehension**). But the authors value it for **group-building and participatory design**, and **de Vreede**: consider **elaboration** of ideas.
- Simple brainstorming: a small group; **quantity not quality**; **two phases** (generate, then reflect); the **generation phase ≤ 1 hour**; a **moderator** (time, participation, no critique; discussion only to clarify) plus a **recorder**; after a break, **each person marks their 3 favorite ideas**.
- Variant: **write ideas on cards/Post-its** first (so non-dominant people contribute); the moderator reads them aloud; authors **elaborate but don't justify**.
- **Video brainstorming** ⭐ (**Mackay, 2000**): participants **act out ideas in front of a video camera** with paper or cardboard mock-ups. **2–5 minutes per idea.** Video clips are **easier to understand and remember** than notes (raw notes are useless after a few weeks). It **forces deeper thinking** about how users interact, **in context**. Run a standard brainstorm first; each person "**directs**" at least two ideas. **It gets even the quietest members participating.**

**Contracting (selecting alternatives):**
- Discrete, independent options → **simple experiments** (psychology methods): typical tasks, controlled conditions, **keep everything the same except the options**. Use **quantitative** (speed, errors) and **qualitative** (impressions) measures. Results are often ambiguous, and experiments can reveal **other problems** or **reformulate the problem**.
- Complex, interacting alternatives → **heuristic evaluation**, ergonomic criteria, design principles, or **scenarios** (who, where, what, over time; including **common, repeated, successful, break-down and error events, typical and unusual**). Users "**walk through**" the same scenario once per alternative.
- **Video prototyping** ⭐: the contracting counterpart to video brainstorming. ⚠️ **Video brainstorming *expands* the design space (many unconnected individual ideas); video prototyping *contracts* it (shows how a specific collection of design choices works together).**

### Prototyping strategies ⭐⭐
- **Horizontal**: develop **one entire layer** of the design at once (common with large teams). UI horizontal prototypes give an **overall picture** and address **consistency, coverage, redundancy**. Software horizontal prototypes **tend to be evolutionary** (they need scaffolding).
- **Vertical**: ensure you can implement the **full working system from the UI layer down to the system layer**, often to **assess feasibility** of a feature. Example: **magnetic guidelines in CPN2000** (testing the interaction, layout algorithm and performance). **Generally high-precision software prototypes**, **often thrown away** (built early, one question; e.g. a spell checker without the text editor).
- **Task-oriented**: organized around tasks from a **task analysis**; include **only the functions needed** for those tasks. They combine the **breadth of horizontal** with the **depth of vertical**.
- **Scenario-based**: like task-oriented but follow a **realistic scenario** of real-world use (common and unusual situations, patterns over time; **Bødker's checklist**). Start with **use scenarios** (from observing or interviewing real users) → turn them into **design scenarios** (the same situations with the new system's functionality).

### Rapid prototyping techniques ⭐⭐
- Goal: **shorten the prototype–evaluation cycle**. "Rapid" depends on context (minutes for sketches; <1 week can be rapid if the system takes years). **Off-line is generally faster**, though iterating an on-line prototype can be faster than building new off-line ones.

**Off-line:**
- **Paper & pencil**: paper, transparencies, Post-its. Designers play both user and system. Special effects: a **triangle on a transparency strip as a mouse pointer**; **Post-its as pop-up menus**; an **overhead projector onto a whiteboard** makes an interactive wall display. Good for **horizontal, task-based, scenario-based** prototypes.
- **Mock-ups**: **cardboard or foamcore** physical prototypes (a hand-held device with a carrying handle; a scaled **air traffic control table**). Focus on **physical design** (button and screen positions); compare input options (buttons vs. trackball); fit into a physical space.
- **Wizard of Oz** ⭐: coined by **Kelley (1983/93)** after the **1939 film** (Dorothy's dog pulls back the curtain to reveal a frail old man working levers). A **hidden designer (the wizard)** responds to the user to create the **illusion of a working system**; the user may be **unaware**. It also lets a human **override unimplemented features or bugs** in partially working systems. **First used for natural language interfaces** (Chapanis). Best where **rapid responses from users are not critical**.
- **Video prototyping** (**Mackay, 1988**): refine a **single design**. Process: review user data and video brainstorm ideas → write a **use scenario** → **storyboard** (comic-book-like sketches with dialog and annotations; **~1 paragraph of scenario ≈ 1 page of storyboard**; cards can be rearranged) → shoot the video.
  - "**Editing-in-the-camera**" (no post-editing; **title cards** like silent films; a narrator).
  - **Time-lapse tricks**: stop the camera, add a dialog box, restart, which **simulates immediate feedback**.
  - A **second live camera as a Wizard-of-Oz tool** (the wizard manipulates paper objects; the image is projected to the user).
  - **Combining WoZ and video is particularly powerful**: interacting directly > watching a video > hearing about it. **A video prototype can act as a specification for developers.**

**On-line** (higher precision; to communicate, fine-tune, reveal problems, or for **dynamic interactions or visualizations** that are hard to do off-line), sorted by interactivity:
- **Non-interactive simulations**: computer animations "**over the user's shoulder**", made in **Macromedia Director** (**sprites**, paths, **timeline**), Flash, After Effects. **Start with a storyboard.** Dave Curbow's file-copy **accountability** animations (made in a few hours). **Photoshop layers** for web mock-ups. **CPN2000 transparency**: the OpenGL version took **an order of magnitude more time** than the Photoshop mock-up.
- **Interactive simulations**: Photoshop layers as Wizard of Oz; **HyperCard** (a **stack** of **cards** sharing a **background**; **HyperTalk** scripts; "on click goto next card end click"); **Director** (behaviors attached to sprites and frames; **Lingo**). Fixed-path or multi-path interaction.
- **Scripting languages**: the **most advanced** rapid tools; lightweight, interpreted, easy to learn but forbidding (**not strongly typed**, errors silently ignored). Throwaway prototypes in hours or days; "glue" between components. **Tcl/Tk** (**Ousterhout**): a button in **one line** (vs. 5–20 in traditional toolkits); the **text widget** (a novel search-and-replace prototype) and **canvas widget** (a rotated/folded window manager). **Pad++** (zoomable UI in C as a Tk widget). **Caméléon**: an augmented **paper flight strip** board for air traffic control (hardware + Tk + C++).

### Iterative prototypes & software tools ⭐
- High-precision and evolutionary prototypes need traditional dev tools. **Even shipped products aren't "final".**
- ⭐ **50–80% of development cost is spent on the UI** (Myers & Rosson, 1992).
- Interactive systems are **reactive and real-time**: they handle input and output at any time, at human perception–action rates (**20–200 ms**).
- **Tool hierarchy (low → high)**: **graphical libraries** (direct drawing: Xlib, QuickDraw, Win32 GDI, **OpenGL**; or **scene-graph** based) + **window systems** (window manager; event-driven input queue; **the event loop is at the heart of almost every interactive system**) → **UI toolkits** (**widgets** with **presentation, behavior, application interface** ≈ MVC; arranged in a **tree**) → **UI builders** (draw the widget tree interactively; ⚠️ **only cover presentation**, despite the name) → **application frameworks** (**MacApp**: Document, View, Command, Application; **Unidraw**) → **model-based tools** (derive the UI from domain objects; ⚠️ **still research, no commercial tool**) → **UIDEs** (**Garnet/Amulet**; **Silk** by **Landay & Myers**: **sketch a UI that becomes functional**, combining off-line and on-line).
- ⚠️ **It's not always best to use the highest-level tool for prototyping**: high-level tools help long-term maintenance and porting (irrelevant for throwaway or vertical prototypes) but **constrain or stereotype interfaces** (limited widgets; frameworks assume menu bars and documents, unsuited to games). **Developers are more productive with familiar tools.**
- Widget application interfaces: **callbacks** (the logic is split into a "**spaghetti of callbacks**"), **active variables** (bind a widget to a variable; declarative; data widgets only; **Tcl/Tk**), **listeners** (objects; fit MVC; **Java Swing**). Many toolkits provide a "**blank**" widget (Tk Canvas, Motif Drawing Area, Swing JFrame) for custom techniques. Toolkits struggle with **multi-widget** techniques like drag-and-drop and **toolglasses/magic lenses**.

### Evolutionary prototypes & architectures ⭐
- Prototypes are rarely robust or complete, so evolving them can be **impractical or dangerous** → think carefully about **architecture** and use **design patterns**.
- **Software architecture** = **assignment of functions to modules** (ideally one function per module, minimal dependencies).
- **Seeheim model** (workshop in **Seeheim, Germany, 1985**; Pfaff): the **first generic architecture**. User interface = **Presentation** (lexical level: input and output) + **Dialogue Controller** (syntactic: assembles commands, immediate feedback, error detection) + **Application Interface** (semantic: calls the functional core) + the **Functional Core**.
- **Arch model** (1992, a modern Seeheim; aka the **"Slinky" model** because component sizes vary): **Interaction Toolkit, Presentation, Dialogue (the keystone), Domain Adapter, Domain-Specific (functional core)** components. Problem: performance when the UI must query the domain (drag-and-drop highlighting) → **semantic delegation** (move some domain functions toward the UI; faster but creates dependencies).
- **MVC (Model-View-Controller)**: Krasner & Pope 1988, created for **Smalltalk-80**; concrete; triplets in a tree.
  - **Model** = info; **View** = displays it; **Controller** = interprets input into model changes. Model changes notify views.
  - A model with no view or controller = **abstract**; with a view but no controller = **non-interactive**.
  - Easy **multiple views**.
- **PAC (Presentation-Abstraction-Control)** (**Coutaz, 1987**): a tree of **PAC agents**; Presentation (I/O), Abstraction (data), Control (communication between facets and agents). ⚠️ **An abstract model with no reference implementation** (unlike MVC). **MVP** (Model-View-Presenter) is close to PAC.
- **Design patterns** (Gamma et al., **23 patterns**): interactive systems mostly use **behavioral** patterns. There's a "**battle for control**": the UI should be in control (event-driven), but the functional core often wants it too (legacy). Useful patterns: **Command, Chain of Responsibility, Mediator, Observer**. MVC is **both a pattern and an architecture**. **Software prototypes should be built by experienced developers** who know patterns.

### Summary
- Prototypes **increase creativity, allow early evaluation, help solve design problems, support communication**. **Precise aspects offer specific solutions; imprecise aspects highlight what needs refinement.** Design = **expanding and contracting the design space**. Prototypes are "**one of the most effective means for designers to communicate**" with each other, users, developers and managers.

---
# Rapid-fire Review

## ⚠️ Places where sources disagree (classic multi-correct traps)
| Topic | Joyner lecture says | Reading says |
|---|---|---|
| STM capacity | **4–5 chunks** (7±2 is outdated) | MacKenzie Ch2: **~7 (Miller 1956)**; Norman Cog. Eng.: **5-slot model, 1.5 s half-life** |
| Likert scale data type | **ordinal** (1–5 rating is quantitative but not continuous) | MacKenzie Ch4: **interval** (equal gradations, debated) |
| Secondary / tertiary users | secondary = **interacts with the output**; tertiary = **affected but never interacts** | Eason (Rogers et al.): secondary = **occasional or via an intermediary**; tertiary = **affected by it or influence its purchase** |
| Number of Osborn rules | 4 (expressiveness, nonevaluation, quantity, building) + 4 from Oxley, Dzindolet & Paulus | Faste: 4 (criticism ruled out, free-wheeling, quantity, combination and improvement) |
| Who should be on the design team | ISO UCD: users **involved throughout**, even **on the design team** | Crampton Smith: users on the design team = "**abdication of responsibility**"; Norman 2005: sometimes **ignore users**; Beaudouin-Lafon & Mackay: participatory design ≠ designers abdicating |
| Fidelity terminology | low → high fidelity | Beaudouin-Lafon & Mackay prefer **precision**; Houde & Hill split **resolution** (detail) vs **fidelity** (closeness to final) |
| CHI acceptance rate | **<30%** (5,000+ submissions, 1,000+ papers, 4,000+ attendees) | MacKenzie Ch1: **24%** (1982–2011) |
| Brainstorm group size | **≤5 people** | Osborn: **up to 12**; Faste: no agreement |
| Number of stages of action | Norman (lecture/DOET): **goal, plan, specify, perform, perceive, interpret, compare** | Cognitive Engineering (1986): **goal, intention, action specification, execution, perception, interpretation, evaluation** (earlier versions had 4 stages) |

## "Who said / made what" quick list ⭐
- **Norman**: DOET; 6 principles (+ signifiers, conceptual models); 7 stages of action; gulfs; visceral, behavioral, reflective; system image; "HCD Considered Harmful" → **ACD**; Nielsen Norman Group.
- **Nielsen**: 10 heuristics (*Usability Inspection Methods*); usability engineering (1993).
- **Constantine & Lockwood**: *Software for Use*; structure, simplicity, visibility, feedback, tolerance, reuse.
- **Ronald Mace (NC State)**: 7 Principles of Universal Design.
- **Dix, Finlay, Abowd, Beale**: learnability, flexibility, robustness (+ familiarity, recoverability).
- **Jef Raskin**: *The Human Interface*; "a computer shall not harm your work…"
- **Hutchins, Hollan, Norman (1985)**: DM, distance (semantic/articulatory) + direct engagement. **Hutchins**: distributed cognition. **Suchman**: situated action. **Nardi**: activity theory. **Salomon**: learning with cultural tools.
- **Shneiderman**: coined "direct manipulation" (1983). **Sutherland**: Sketchpad (1962–63). **Engelbart**: mouse (1963). **Vannevar Bush**: "As We May Think" (1945), memex. **Card, Moran & Newell**: *Psychology of HCI* (1983), MHP, GOMS, KLM.
- **Baddeley & Hitch (1974)**: working memory model. **Miller (1956)**: 7±2. **Shannon (1951)**: letter-guessing, entropy. **Yarbus**: eye movements. **Newell**: time scale of human action. **Penfield**: motor homunculus. **Csikszentmihalyi**: flow. **Levitt**: drill/hole. **Gibson**: affordances (ecological psychology). **Laurel**: interface as mimesis, pleasurable engagement. **Illich**: convivial tools. **Perlis**: Turing tar-pit.
- **Osborn** (1953/57): brainstorming. **Thompson (2008)**: 4 group-brainstorming blockers. **Oxley, Dzindolet & Paulus (1996)**: 4 extra rules. **Taylor, Berry & Block (1958, Yale)**: nominal groups beat groups. **Diehl & Stroebe**: production blocking, evaluation apprehension, free riding.
- **Boehm (1988)**: spiral. **Hartson & Hix (1989)**: Star. **Mayhew (1999)**: Usability Engineering Lifecycle. **Eason (1987)**: primary/secondary/tertiary users. **Kotonya & Sommerville**: stakeholder definition. **Gould & Lewis (1985)**: never right the first time. **Rettig**: to get a good idea, get lots of ideas.
- **Houde & Hill (Apple, 1997)**: role / look and feel / implementation. **Beaudouin-Lafon & Mackay**: representation, precision, interactivity, evolution; video brainstorming and prototyping. **Kelley**: named Wizard of Oz.
- **Tourangeau (1984)**: 4 cognitive steps of answering. **Groves (1989)**: 4 survey errors; **Groves (2006)**: response rate ≠ non-response error. **Krosnick**: satisficing. **Dillman**: Total/Tailored Design Method. **Krejcie & Morgan**: sample size (384).
- **Jackman & Kanerva**: Evolving the IRB (Facebook). **Kramer et al. (2014)**: emotional contagion. **Hallinan, Brubaker, Fiesler**: public reaction. **Casey Fiesler**: comment on the Reddit/Zurich study. **Frans de Waal**: veneer theory. **Bregman**: *Humankind*.

## Key numbers ⭐
- Color blindness **1/12 men, 1/200 women** · STM **4–5 chunks** (lecture) · perceptual store **<1 s** · Baddeley & Hitch **1974**
- 15 merged principles from **29** · Norman **6** · Nielsen **10** · C&L **6** · UD **7**
- National Research Act **1974** · IRB approval **6–8 weeks** (GT, per lecture) · IRB response **~3 weeks** · semester **17 weeks**
- Group brainstorm **≤5 people**, **20-second** talking timer · aim for **20** ideas individually · **3–4** personas · observation sessions **10–15 min**
- Survey: **≥5** scale levels (lecture); Müller: **5-pt unipolar, 7-pt bipolar**; **384** for ±5% at 95%
- Reddit study: **4 months, 1,500 posts, 34 accounts** · FEC: **~700,000 users**, Guardian poll **61/84/66%**
- OMSCS: **$6,100–7,100**, **6,500+** students, HCI completion **92%**, **1 TA per 40**
- Mouse study **1967** (mouse error rate < half of others); Xerox Star **1981**, **$16,000**; birth of HCI **1983**; Mac **1984**
- Reaction times: auditory **150**, visual **200**, smell **300**, pain **700 ms**; visual search **RT = 498 + 41N**

## Practice questions (multi-correct, like the real exam)
> Judge **each option on its own** as true or false. Answers are below each question.

**Q1. Which of the following are views of the user discussed in Lesson 2.1?**
A) Processor B) Predictor C) Participant D) Programmer E) Producer
<details><summary>Answer</summary>A, B, C</details>

**Q2. Which statements about the processor model are true?**
A) It is rooted in behaviorism B) It evaluates with in situ studies C) It allows objective comparisons D) It is good for redesign E) It can use existing data
<details><summary>Answer</summary>A, C, E (it's good for optimization, not redesign; it uses quantitative lab experiments, not in situ)</details>

**Q3. Which belong to the gulf of evaluation?**
A) Physical form of the output B) Identifying the actions C) Interpretation D) Evaluation against the goal E) Executing the actions
<details><summary>Answer</summary>A, C, D</details>

**Q4. According to Hutchins, Hollan & Norman, which are true?**
A) Semantic distance is how hard it is to know what to do B) Articulatory distance is the gap between an expression's meaning and its form C) Automation reduces semantic distance D) Direct engagement is what sets DM apart from good feedback cycles in general E) Inter-referential I/O lets output expressions be used as input
<details><summary>Answer</summary>A, B, D, E (automation only makes the interface *feel* direct; the gulfs stay the same size)</details>

**Q5. Which principles come from the Principles of Universal Design?**
A) Equity B) Structure C) Ease D) Comfort E) Documentation
<details><summary>Answer</summary>A, C, D (structure = C&L; documentation = Nielsen)</details>

**Q6. Norman's four types of constraints include:**
A) Physical B) Cultural C) Semantic D) Logical E) Temporal
<details><summary>Answer</summary>A, B, C, D</details>

**Q7. In the gradebook example, which are correct?**
A) Teachers are primary stakeholders B) Parents are secondary stakeholders C) Students are tertiary stakeholders D) Administrators are always tertiary E) Students are primary stakeholders
<details><summary>Answer</summary>A, B, C (administrators depend on the setup)</details>

**Q8. Which data types are correctly matched?**
A) Commute mode → nominal B) 1–5 satisfaction → ordinal C) Time you leave home → interval D) Commute duration → ratio E) Temperature in °C → ratio
<details><summary>Answer</summary>A, B, C, D (°C has no true zero, so it's interval)</details>

**Q9. Which needfinding methods require no recruitment?**
A) Naturalistic observation B) Surveys C) Participant observation D) Think-aloud E) Focus groups
<details><summary>Answer</summary>A, C</details>

**Q10. Which are among Thompson's (2008) blockers in group brainstorming?**
A) Social loafing B) Conformity C) Production blocking D) Performance matching E) Confirmation bias
<details><summary>Answer</summary>A, B, C, D</details>

**Q11. Which prototypes disguise superficial details?**
A) Verbal B) Paper C) Wizard of Oz D) Wireframe E) Card-based
<details><summary>Answer</summary>A, B, C, E</details>

**Q12. Per Houde & Hill, which are dimensions of their prototype model?**
A) Role B) Look and feel C) Implementation D) Fidelity E) Evolution
<details><summary>Answer</summary>A, B, C (evolution is a Beaudouin-Lafon & Mackay dimension)</details>

**Q13. Per Müller et al., which help reduce satisficing?**
A) Offer "don't know" options B) Avoid back-to-back identical scales C) Keep surveys short D) Use trap questions E) Explain why responses matter
<details><summary>Answer</summary>B, C, D, E ("no opinion" options *invite* satisficing)</details>

**Q14. Which were themes in Hallinan et al.'s analysis of the Facebook study?**
A) Living in a lab B) Manipulation anxieties C) Wake up, sheeple D) No big deal E) Informed consent works
<details><summary>Answer</summary>A, B, C, D</details>

**Q15. Which are true about Norman's "HCD Considered Harmful"?**
A) He proposes activity-centered design B) He argues people adapt to tools C) He says listening to every user request adds complexity D) He says HCD guarantees great products E) Activities are made of tasks
<details><summary>Answer</summary>A, B, C, E (HCD gives *good* products; *great* ones come from vision and rule-breaking)</details>

**Q16. Which lifecycle models are correctly described?**
A) Waterfall: linear, no built-in user evaluation B) Spiral: iteration driven by user involvement C) Star: evaluation is central, no fixed order D) RAD: time-boxing + JAD workshops E) Star: widely used for large industry projects
<details><summary>Answer</summary>A, C, D (the spiral's iteration was driven by **risk**, not users; Star is **not** widely used in industry because it's too flexible to manage)</details>

**Q17. According to the ethics lesson, which come from the Belmont Report / National Research Act era?**
A) Benefits must outweigh risks B) Subjects selected fairly C) Rigorous informed consent D) Companies must have IRBs E) IRBs oversee university research
<details><summary>Answer</summary>A, B, C, E (companies aren't bound)</details>

**Q18a. According to Lesson 1.1, which statements about HCI's related fields are correct?**
A) HCI is a subset of human factors engineering B) UX design is about understanding interactions; HCI is about dictating them C) The gap between HCI and human factors is shrinking D) HCI and psychology have a symbiotic relationship E) HCI focuses only on interaction with a single screen
<details><summary>Answer</summary>A, C, D (it's reversed: HCI = understanding, UX = dictating; going beyond a single screen is what separates HCI from UI design)</details>

**Q18b. In Lesson 1.3's CSCW time/place matrix, which pairings are correct?**
A) Slack: same time, different place B) Museum location kiosk: different time, same place C) This recorded course: different time, different place D) Film crew's cooperating computers: same time, same place E) Slack: different time, same place
<details><summary>Answer</summary>A, B, C, D</details>

**Q18c. Which are listed as Ideas (not Technologies or Domains) in Exploring HCI?**
A) Context-sensitive computing B) Augmented reality C) Information visualization D) Security E) Social computing
<details><summary>Answer</summary>A, C, E (AR is a technology; security is a domain)</details>

**Q18. Which are Nielsen heuristics (original names)?**
A) Visibility of system status B) Recognition rather than recall C) Equitable use D) Help and documentation E) Structure
<details><summary>Answer</summary>A, B, D</details>

---

*Good luck! Strategy reminder: 120 minutes for 30 questions ≈ 4 min each. If your exam allows notes (the CHI of Teaching Online reading describes the course's tests as open-book, open-note; check the current syllabus), use Ctrl+F on these notes.*
