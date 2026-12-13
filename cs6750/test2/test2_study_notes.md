# CS 6750 — Test 2 Study Notes

> **Scope:** Lessons **2.6–2.10** and **3.6–3.8**, plus their readings.
> **Format:** 30 multi-correct MCQs (5 options, **1–4 correct** each). **20 from lectures** (≈10 Unit 2, ≈10 Unit 3), **10 from readings** (spread evenly over **24 readings**, so roughly one question for every two or three readings). 120 minutes.
> **Scoring:** every option is graded on its own (+1 for each correct tick, +1 for each correct non-tick). Treat each option as a **separate true/false statement**. Never leave a question blank or tick all five; either one scores 0.
> ⭐ = high-yield · ⚠ = trap.
> **Companion file:** Lessons **2.6, 2.7, 3.6** and their readings (DOET Ch. 5, MacKenzie 3.4/3.8, West-Wong-Vera, MacKenzie Ch. 5, Nielsen & Molich, Polson et al.) are already covered in full depth in [../test1/quiz3.md](../test1/quiz3.md) (Part 2). This file gives a **refresher** of those and **full depth** on everything new.

---

## Table of Contents
- **Part 1 — Easy-Recall Guide**
  - [The one-picture summary](#the-one-picture-summary-of-test-2)
  - [2.6 Mental Models (refresher)](#26-mental-models--representations-refresher) · [2.7 Task Analysis (refresher)](#27-task-analysis-refresher)
  - [2.8 Distributed Cognition](#28-distributed-cognition) · [2.9 Interfaces & Politics](#29-interfaces-and-politics) · [2.10 Conclusion to Principles](#210-conclusion-to-principles)
  - [3.6 Evaluation (refresher)](#36-evaluation-refresher) · [3.7 HCI & Agile](#37-hci-and-agile-development) · [3.8 Conclusion to Methods](#38-conclusion-to-methods)
  - [All 24 readings, one hook each](#all-24-readings--one-hook-each)
  - [Trap list](#test-2-trap-list)
- **Part 2 — Detailed Notes**
  - [2.8](#d28-distributed-cognition) · [2.9](#d29-interfaces-and-politics) · [2.10](#d210-conclusion-to-principles) · [3.7](#d37-hci-and-agile-development) · [3.8](#d38-conclusion-to-methods)
  - **Readings:** [Hutchins](#r28a--hutchins-1995-how-a-cockpit-remembers-its-speeds) · [Nardi](#r28b--nardi-1996-studying-context-a-comparison-of-activity-theory-situated-action-models-and-distributed-cognition) · [Winner](#r29a--winner-1980-do-artifacts-have-politics) · [Cowan](#r29b--cowan-1976-the-industrial-revolution-in-the-home) · [Friedman et al. VSD](#r29c--friedman-kahn--borning-value-sensitive-design-and-information-systems) · [2.10 CHI'25 papers](#r210--the-five-chi-2025-papers) · [Chamberlain et al.](#r37a--chamberlain-sharp--maiden-2006-towards-a-framework-for-integrating-agile-development-and-user-centred-design) · [Wania et al.](#r37b--wania-atwood--mccain-2006-how-do-design-and-evaluation-interrelate-in-hci-research) · [3.8 papers](#r38--the-five-lesson-38-papers)
- **[Part 3 — Practice Questions](#part-3--practice-questions-multi-correct)** (44 questions, 1–4 correct each, grouped by lesson)

---

# Part 1 — Easy-Recall Guide

<div class="howto" markdown="1">

**How to use this guide**

1. Read the **Big Idea** first. If you understand the *why*, the details stick.
2. Learn the **Memory Hook** (mnemonic, picture or story). It's the trigger that unpacks the details.
3. **Cover the right column** of each *Recall check* table and answer out loud before looking.
4. Do the **practice questions** option by option. Each option is its own true/false statement.
5. Redo the ones you missed the next day, then three days later.

</div>

## The One-Picture Summary of Test 2

<div class="bigidea" markdown="1">

**Test 2 is the "zoom-out" test.**

- **Unit 2 (Principles)** keeps zooming out from the user's head:
  **2.6** what's *in the head* (mental models, errors) → **2.7** the *task* (GOMS, CTA) → **2.8** the *room*: people + artifacts as one thinking system (distributed cognition) → **2.9** *society* (politics, values) → **2.10** the recap: **processor → predictor → participant**.
- **Unit 3 (Methods)** closes the design life cycle:
  **3.6** *check* the design (qualitative / empirical / predictive evaluation) → **3.7** *speed up* the cycle (agile, live prototyping, A/B tests) → **3.8** *put it all together* (several full passes on the audiobook app; participatory design, action research, design-based research).

</div>

<div class="hook" markdown="1">

**Memory hook: "Head → Task → Room → World."**
2.6 = the **head**, 2.7 = the **task**, 2.8 = the **room** (cockpit), 2.9 = the **world** (bridges, bicycles, Facebook). Then 2.10 names them: **Processor** (head), **Predictor** (task), **Participant** (room + world).
Unit 3 = "**Test it, speed it, ship it**": 3.6 evaluate · 3.7 agile · 3.8 iterate forever.

</div>

---

## 2.6 Mental Models & Representations (refresher)

> Full detail: [quiz3.md › 2.6](../test1/quiz3.md).

<div class="bigidea" markdown="1">

A **mental model** is the user's **inner simulation** of how a system works. The designer is a **teacher who can't talk**, so the interface's **representations** must do the teaching. When the model is wrong or attention slips, you get **errors** (slips vs. mistakes).

</div>

<div class="hook" markdown="1">

- **Dix's learnability principles → "Please Stop Forgetting Good Concepts"**: **P**redictability (see the *future*: grayed-out button) · **S**ynthesizability (see the *past*: undo history) · **F**amiliarity · **G**eneralizability (*across* interfaces) · **C**onsistency (Dix = *within one* interface).
- **Good representations → "Explicit, Together, Trim, Natural"**: make relationships **explicit** · put objects and relationships **together** · **exclude extraneous** detail · expose **natural constraints** (the wolves-and-sheep puzzle).
- **Slip = right plan, wrong hands. Mistake = wrong plan.**
  - Slips: **action-based** · **memory-lapse**.
  - Mistakes: **rule-based** (read the situation right, chose wrong) · **knowledge-based** (read the situation wrong) · **memory-lapse** (forgot to finish the plan).
- **Learning curve** = expertise vs. experience. "Steep" technically = **fast learning = good** (Joyner says "rapid").
- **Learned helplessness** = no mapping between input and output, so the user gives up. **Expert blind spot** → "**I am not my user**."

</div>

| Recall check | Answer |
|---|---|
| Two ways to match the user's model? | Act as they expect; teach them through the design |
| Downside of analogies (Medium = WordPress + HuffPost + Facebook)? | Users don't know where the analogy **ends** |
| Flipped Save dialog, clicked "No"? | **Slip** (action-based) |
| Experts make more ___, novices more ___? | Slips; mistakes |

---

## 2.7 Task Analysis (refresher)

> Full detail: [quiz3.md › 2.7](../test1/quiz3.md).

<div class="bigidea" markdown="1">

Two families of task analysis: **GOMS** treats the user as an **input/output processor** (observable steps; *predicts time*). **Cognitive Task Analysis** treats the user as a **thinker** (memory, attention, load). **Both suit experts better than novices.**

</div>

<div class="hook" markdown="1">

- **GOMS**: **G**oal = where to · **M**ethods = routes · **O**perators = steps (atoms) · **S**election rules = which route.
- **GOMS family**: **KLM** sums operator times · **CMN-GOMS** strict goal hierarchy · **NGOMSL** natural language · **CPM-GOMS** parallel tasks (John & Kieras 1996).
- **CTA steps → "Collect, Identify, Populate, Analyze, Format"**: collect preliminary knowledge → identify knowledge representations → populate them → analyze and **verify with users** → format for use.
- **Hierarchical TA** = Lego blocks: reusable subtasks (checkout → PayPal); gives abstraction, modularity, organization.

</div>

| Recall check | Answer |
|---|---|
| Smallest unit in GOMS? | Operator |
| What nests in GOMS: goals or operators? | **Goals** (operators are atoms) |
| GOMS weakness? | Assumes experts; ignores novices and errors |
| CTA weakness? | Very time-consuming; de-emphasizes context; not for novices |

---

## 2.8 Distributed Cognition

<div class="bigidea" markdown="1">

**Thinking doesn't stop at the skull.** Distributed cognition (DCog) makes the **unit of analysis** a **system of minds + artifacts + their relationships**, not one mind. Pen and paper don't make you smarter, but **you + pen + paper** can add 1,238 + 6,437 when you alone can't. Interfaces don't just make life *convenient*; they take on **cognitive roles** (they remember, perceive, learn, act).
Three cousins also look at context: **social cognition**, **situated action**, **activity theory**.

</div>

<div class="hook" markdown="1">

**Memory hooks**
- **The four context theories → "Cockpit, Coworkers, Improv, Motive"**
  - **Distributed cognition** = the **cockpit** remembers its speeds.
  - **Social cognition** = your **coworkers** shouldn't see how much you game (only people who share the behavior see it, an *in-group*).
  - **Situated action** = **improv**: the task appears *as you do it* (filming with his daughter; "the task is what we **do**, not what we **design**").
  - **Activity theory** = **motive**: ask *why* (required vs. chosen use).
- **Cockpit memory (lecture version) → "Book, Card, Bugs = Long, Short, Working"**: speed-card **booklet** = long-term memory · selected **card** pinned up = short-term memory · **speed bugs** on the speedometer = working memory.
- **Activity theory's 3 contributions → "Why, Build-up, Slide"**: (1) unit = **activity**, not task (*why*); (2) **operations build up into actions** (like GOMS operators → methods); (3) actions **slide** up and down the hierarchy (gear shifting becomes automatic).
- **Nardi's comparison → "3 G's: Goals, Glue, Gap"**
  - **Goals**: AT and DCog are goal-driven; SA says goals are made up **afterwards**.
  - **Glue** (persistent structures): central to AT and DCog; a *tension* for SA.
  - **Gap** between people and things: AT says **yes, a gap** (only people have consciousness); DCog says **no gap** (artifacts are cognitive agents too).

</div>

**Stories to remember**
- **Morgan paying bills**: *in* the system: Morgan, the **two piles** (external memory of paid/unpaid), the **bills** (amounts, addresses), the **checkbook** (carbon-copy record keeping), the **pen** (carries information between parts). *Not* in it: chair, table, lamp (they help, but play no cognitive role).
- **Driving**: the **GPS** takes over navigation; **cruise control** takes over tracking speed. Every artifact you add lowers **your own** cognitive load.
- **Email** = Joyner's long-term memory; marking a message *unread* = a to-do list.
- **JIRA** at Udacity: a project is done by "the team + JIRA".
- **Mom's favors**: she remembers them because each sits in a **story** (why it matters). He forgets because they're a bare **list**. That's situated action explaining why **recognition beats recall**: context cues memory.
- **Suchman, *Plans and Situated Actions***: plans don't drive actions; **plans are interpretations of actions** after the fact. Design implication: ask "**once the user is on *this* screen, how do they know what to do next?**" Focus on the **resources available right now**.

| Recall check | Answer |
|---|---|
| Is DCog a design principle? | **No**: it's a **lens** for looking at designs |
| What does DCog add to cognitive load? | Artifacts add **cognitive resources**; the same load is spread wider |
| Cockpit = ? | Controls, sensors, interfaces **and the pilots** |
| Who wrote "How a Cockpit Remembers Its Speeds"? Year? | **Edwin Hutchins**, 1995 (also co-author of the Direct Manipulation paper) |
| Situated action sees humans as? | **Improvisers** facing novel problems |
| AT's unit of analysis? | The **activity** (task + why + what it means) |
| Main AT vs. DCog difference (Nardi)? | **Symmetry of people and artifacts** |
| SA vs. AT/DCog difference? | SA **de-emphasizes goals** (constructed retroactively) |
| Nardi's book (1996)? | *Context and Consciousness* |

---

## 2.9 Interfaces and Politics

<div class="bigidea" markdown="1">

**Artifacts have politics**: designs can carry **authority or power**, for good or bad. Sometimes on purpose (**by design**), sometimes by accident (**by happenstance**). So HCI has a **third goal** besides usability and research: **changing behavior** in line with a value. **Value-sensitive design** (VSD) makes users' **values** a design dimension alongside *useful* and *usable*. And it runs both ways: **society shapes technology** too.

</div>

<div class="hook" markdown="1">

**Memory hooks**
- **Three goals of HCI → "Help, Understand, Change"**: *help* a user do a task (usability) · *understand* how they do it (research) · *change* how they do it because of a value (seat-belt beep, speed cap).
- **Winner's two kinds of political artifacts → "Born political vs. Used politically"**
  - **Inherently political** (born): only compatible with certain power structures: **nuclear → authoritarian**; **solar → egalitarian**.
  - **Technical arrangement as a form of order** (used): nothing political about it, but *used* for a political end: **Moses's low bridges**, **McCormick's** union-busting molding machines (1880s Chicago).
- **The 2 × 2 of change**

| | **By design** (intended) | **By happenstance** (unintended) |
|---|---|---|
| **Positive** | Facebook **Like** button (only positive interactions; anti-cyberbullying); new **relationship and gender** options | **Bicycle** → women's independence (and a wardrobe change). Bijker; Susan B. Anthony |
| **Negative** | **Robert Moses's** low parkway bridges block buses → keep poor people out of Long Island parks | **Internet rollout** follows existing infrastructure → richer areas get fast internet first |

- **VSD's 3 investigations → "C-E-T: Think, Ask, Test the tech"**: **Conceptual** (thought experiments; *who are the direct and indirect stakeholders?*) · **Empirical** (study **real users**; how do they weigh values vs. usability?) · **Technical** (study the **system**; does it support the values?).
- **VSD 5 tips → "Early · Users · Stakeholders · Possibilities · Support-or-Prescribe"**: start **early** · know your **users'** values · consider **direct and indirect stakeholders** · brainstorm how the system **could be** used (time-tracking → used to fire people) · choose carefully between **supporting** and **prescribing** values.
- **Bijker's book**: *Of **Bicycles**, **Bakelites**, and **Bulbs*** → bicycles (positive by happenstance) and **bulbs** (society changing tech: GE's 1938 fluorescent bulb was deliberately made worse to protect power companies).

</div>

**Other examples**
- **Central Park** = the opposite of Moses: designers refused carriage-only areas, so the park was open to all.
- **Net neutrality**: without it, companies could make "fast lanes" for their own content.
- **Facebook reactions** (love, haha, wow, sad, angry): still mostly positive. "Angry" usually means *angry on your behalf*.
- **Supporting vs. dictating change**: adding *civil union* and *domestic partnership* didn't create them, but **validated** an ongoing social trend.
- **Morgan sitting all day**: a crowdsourced **weather app** that buzzes hourly to "go outside and take a reading"; **Pokémon GO**. Behavior change as a **side effect**.
- **Right to be forgotten** (EU): one culture's value (privacy) clashes with another's (free speech), so you may need **different systems for different cultures**.
- **Online education**: positive (removes superficial barriers such as social anxiety or disability) and a risk (early users mostly middle-class white American men → "a **luxury** more than an **equalizer**").
- **Reversing the relationship**: five streaming subscriptions because of **licensing**, not technology; **console exclusivity** deals.

| Recall check | Answer |
|---|---|
| Winner's essay, year? | "Do Artifacts Have Politics?", **1980** |
| Moses's bridges are which type? | **Technical arrangement as a form of social order** (bridges could have been taller) |
| Nuclear power is which type? | **Inherently political** |
| Like button: what was traded away? | **Usability** (can't express all reactions), for positive change |
| Direct vs. indirect stakeholder? | Uses the system vs. **doesn't use it but is affected** (bank employees vs. bank customers) |
| Best-developed VSD area? | **Privacy by design** |
| VSD lab? | University of Washington (Batya Friedman) |
| "Technology changes society, but…" | "…society changes technology too" |

---

## 2.10 Conclusion to Principles

<div class="bigidea" markdown="1">

The whole principles unit is **one zoom-out**: **Processor** (the human as a computer: what they can sense, remember and do; GOMS) → **Predictor** (the human predicting the task: gulfs, mental models, errors, CTA; *where we spend most of our time*) → **Participant** (the human in context and society: DCog, situated action, activity theory, social cognition, politics and values). **Principles are necessary but not sufficient.** They're "**only half the picture**"; the other half is **methods**.

</div>

<div class="hook" markdown="1">

**Memory hooks**
- **3 P's = 3 zoom levels: Processor → Predictor → Participant.**
- **5 on-screen UI tips**, think of a **newspaper page**: laid out on a **grid** · short paragraphs with **whitespace** · related items **grouped** (Gestalt: proximity, similarity, common motion) · **no clutter** · still readable when printed in **grayscale** (color only emphasizes).
- **Explore HCI reflection**: looking back across the unit, are you designing **bottom-up** (from low-level interactions up to high-level effects) or **top-down** (from the desired outcome down to individual operations)? No right answer; the point is to **reflect on your own reasoning**.
- **Stoplight**: red means stop for most people, but **red is always on top**, so red-green colorblind (deuteranopic) drivers still understand it. Color **emphasizes**; it must not be **required**.
- **Teleprompter** (Joyner's example): simple interactions; a good mental model (pause, play, back, forward); **DCog**: it remembers the words **and** paces his speed. "**Me + teleprompter > me.**"

</div>

| Recall check | Answer |
|---|---|
| Which view do GOMS models take? | **Processor** |
| Gulfs of execution and evaluation belong to? | **Predictor** |
| Activity theory, DCog, politics belong to? | **Participant** |
| Reduce clutter how, without drawing boxes? | Use whitespace, grids and Gestalt grouping |
| Why are principles "only half"? | Every domain, task and audience is unique; you still need real users (methods) |
| Course fonts? | Ubuntu Condensed (diagrams), Oswald |

---

## 3.6 Evaluation (refresher)

> Full detail: [quiz3.md › 3.6](../test1/quiz3.md).

<div class="bigidea" markdown="1">

**Three types**: **Qualitative** (*why*; feedback, think-aloud) · **Empirical** (*proof*; controlled experiments, statistics) · **Predictive** (*no users*; heuristics, models, cognitive walkthrough). Match the type to the stage of design.

</div>

<div class="hook" markdown="1">

- **Terms (Amanda's clock)**: **Reliable** = same answer every time · **Valid** = actually right · **Generalizable** = holds beyond the sample · **Precise** = specific ("1:31:27").
- **What to evaluate → "Every Accurate Learner Must Smile"**: Efficiency, Accuracy, Learnability, Memorability, Satisfaction.
- **Formative** (improve) vs. **summative** (final verdict) = *purposes*, not methods.
- **7 design steps**: task → performance measures (avoids confirmation bias) → develop experiment → recruit → do → analyze → summarize.
- **Stats picker**: nominal → **χ²** · interval/ratio, 2 groups → **t-test** · 3+ groups → **ANOVA** · success/fail → **binomial** · number predicts number → **regression**. Repeated t-tests inflate **Type I** (false positive) error.
- **Capturing sessions**: video (sees everything, painful to analyze) · notes (cheap, slow) · logs (automatic, but blind beyond the screen; useless for paper or Wizard-of-Oz prototypes).
- ⚠ Predictive evaluation **only where you'd otherwise do no evaluation**.

</div>

| Advantage | Qual | Emp | Pred |
|---|:-:|:-:|:-:|
| No users needed | | | ✓ |
| Provable advantages | | ✓ | |
| Informs ongoing design | ✓ | | ✓ |
| Investigates thought process | ✓ | | ✓ |
| Generalizable conclusions | | ✓ | |
| Uses actual participants | ✓ | ✓ | |

---

## 3.7 HCI and Agile Development

<div class="bigidea" markdown="1">

**The internet made software cheap to ship and free to update**, and usage data now flows in on its own. So there's a new niche for **agile, rapid** HCI: build something real fast and learn from **real users**. Agile **doesn't replace** the design life cycle; it "**caffeinates**" it (same cycle, faster, with working prototypes and live evaluation). Use it only when **stakes are low**, **requirements change often**, and the **team is small and comfortable with change**.

</div>

<div class="hook" markdown="1">

**Memory hooks**
- **Then vs. now**: Miyamoto: "**A delayed game is eventually good, but a rushed game is forever bad.**" No longer quite true: **day-one patches**, **Tesla over-the-air updates**.
- **Boehm & Turner's conditions → "Low stakes, Shifting needs, Small team"**: **low criticality** (agile lets *users* do some of the testing) · **requirements change often** (Udacity yes; thermostat no) · **small teams comfortable with change** (not big teams that thrive on order).
- **Chamberlain, Sharp & Maiden (2006)**: agile and UCD **agree on the fundamentals** (iteration, users, team coherence) and **disagree on documentation and up-front research**.
- **Live prototyping** = "a bit of an oxymoron": **Optimizely**; building the real thing is as easy as a prototype.
- **A/B testing** = statistically just a **t-test**; what's new is **rapid tests of small changes with real users**, rolled out to a **few users first**. (Udacity: "420 hours" vs. "N hours per week".)
- **5 tips → "Start traditional, Stay small, Sprint ahead, Stay consistent, Stack (nest) cycles"**:
  1. **Start more traditional** (Nielsen: foundational user research), then go agile.
  2. **Small changes**, not whole new sites.
  3. **Parallel track**: HCI runs **one sprint ahead** of developers (two-week sprints).
  4. **Careful with consistency**: frequent users hate constant change (a museum kiosk can change freely).
  5. **Nest** many small cycles inside a bigger traditional cycle.
- "**You can't download a car**": if your design depends on **hardware**, agile is hard.

</div>

**When to go agile exercise (very testable)**

| App | Agile? | Why |
|---|:-:|---|
| Smartwatch game (5-minute sessions) | ✓ | Existing device, low stakes |
| Mobile news-feed aggregator | ✓ | Existing device, low stakes |
| Camera interface for MOOC recording | ✗ (for Udacity) | No access to the camera platform (would change if you worked at the camera company) |
| Visualizing patient info in **surgery** | ✗ | **High stakes**: someone could die |
| **Wearable** keyboard device | ✗ | **Hardware** is expensive; can't be updated like software |
| Navigation app for an **electric car** console | ✗ (Joyner's view) | Stakes fairly high; some cars need a shop visit to update |

| Recall check | Answer |
|---|---|
| What does agile emphasize? | Earlier delivery, continuous improvement, rapid feedback cycles |
| What drove the change? | Cheap development, **free distribution and updates**, free usage data |
| Still use the long process for? | Big sites, complex apps, **hardware**, high-profile first impressions, **high stakes** |
| What does live prototyping *not* solve? | Getting feedback **before** a bad design reaches everyone |
| HCI traditionally vs. agile? | HCI does feedback **behind the scenes**; agile does it **live** |

---

## 3.8 Conclusion to Methods

<div class="bigidea" markdown="1">

The design life cycle is **iterative and never really ends**. The audiobook-for-exercisers app goes round several times: each **evaluation becomes the next needfinding**, fidelity rises, the design becomes a **voice + touch hybrid**, and after launch **real usage data** starts the cycle again. **Design principles are condensed lessons from past cycles**: they speed you up but **never replace talking to real users**. You can push user involvement further with **participatory design**, **action research** and **design-based research**.

</div>

<div class="hook" markdown="1">

**Memory hooks**
- **Audiobook iterations → "Three low-fi, two mid-fi, one hybrid, then forever"**
  1. Park observation + interviews + surveys → brainstorm with personas and scenarios → **Wizard of Oz** (voice, gesture) + **paper** (screen) prototypes.
  2. Evaluation = new needfinding (gestures are hard while moving; people want **rewind**) → gesture tech isn't feasible → simple voice (count utterances), a **wireframe** screen, a person running alongside → more **objective** measures → voice fails in **loud** places; the screen is **too distracting** (high gulf of execution).
  3. **Hybrid**: voice most of the time, **touch as a fallback** → good enough to build.
  4. Launch → logs, reviews → "back **5 s / 15 s**", people using it while **driving** → **nested cycles** (weekly → monthly → yearly). "**Your interface becomes like a child.**"
- **3 stronger forms of UCD → "Join, Do, Test-by-building"**
  - **Participatory design** = users **join** the design team (⚠ don't over-represent that one user).
  - **Action research** = users **do** the research themselves, solving a real problem as they study it (a teacher trying a new activity, a manager trying a new review system).
  - **Design-based research** = like action research but **outsiders can do it** (common in **learning sciences**): build an intervention based on your theory and see if it works (a clearer sign at the **jaywalking** intersection).

</div>

**Principles feed every stage of the life cycle**

| Stage | Principles that help |
|---|---|
| **Needfinding** | Human abilities, **task analysis**, **cognitive load** |
| **Design alternatives** | **Direct manipulation**, **mental models**, **distributed cognition** (design *systems*, not just interfaces) |
| **Prototyping** | Design principles and heuristics, **representations**, **invisible interfaces** |
| **Evaluation** | **Gulfs** of execution and evaluation, **politics and values**, heuristics |

| Recall check | Answer |
|---|---|
| What prototypes came out of iteration 1? | Wizard-of-Oz voice and gesture; paper on-screen |
| Why was gesture dropped? | Tech not ready on the go; holding a device conflicts with hands-free |
| Final design? | **Hybrid** voice + touch |
| Who does action research? | The **actual users** themselves |
| How does design-based research differ? | Outside practitioners can do it |
| Do principles remove the need for users? | **No** |

---

# All 24 Readings — one hook each

| Lesson | Reading | One-liner | Signature hooks |
|---|---|---|---|
| 2.6 | **Norman, DOET Ch. 5** | "Human error" is usually **bad design** | Slips vs. mistakes; Swiss cheese; Five Whys; poka-yoke; checklists *(see quiz3.md)* |
| 2.6 | **MacKenzie 3.4** | Metaphors stand in for missing physical analogies | Desktop metaphor; avoid implementation models *(quiz3.md)* |
| 2.6 | **MacKenzie 3.8** | Big errors get fixed; **small ones linger** | Caps Lock; focus uncertainty *(quiz3.md)* |
| 2.7 | **West, Wong & Vera** | GOMS can model **organizations** as distributed cognitive systems | Satellite maneuvers; three levels of analysis *(quiz3.md)* |
| 2.8 | **Hutchins (1995)** | The **cockpit system**, not the pilot, remembers the speeds | MD-80; speed-card booklet; **speed bugs**; **salmon bug ≈ 10 knots wide**; PF vs. PNF; "speed bugs **don't help pilots remember**" |
| 2.8 | **Nardi (1996)** | Compares **AT vs. SA vs. DCog**; **activity theory wins** | Cottage cheese; nature walk (birder / entomologist / meteorologist); AT asymmetric, DCog symmetric |
| 2.9 | **Winner (1980)** | Artifacts embody **power** | Moses bridges; McCormick; **tomato harvester**; Paris boulevards; Engels's *On Authority*; nuclear vs. solar |
| 2.9 | **Cowan (1976)** | Home "industrial revolution" **didn't free** middle-class housewives | **Servants vanished**; housewife = jane-of-all-trades; **guilt**; housework as love; advertisers as "ideologues" |
| 2.9 | **Friedman, Kahn & Borning** | **Value Sensitive Design**: conceptual, empirical, technical | **Cookies** (informed consent), **Room with a View** (plasma window), **UrbanSim**; 8 features; **interactional** theory |
| 2.10 | **Harvey et al., "Don't Forget the Teachers"** | Edtech firms fix **technical** LLM harms; teachers worry about **broader** harms | 6 providers + 23 educators; three harm categories; educator mediation |
| 2.10 | **Ye et al., "From Awareness to Action"** | **Experiential learning** (DPTrek) teaches **dark patterns** better | Kolb cycle; 5 categories (Nagging, Obstruction, Sneaking, Interface Interference, Forced Action); 38 participants |
| 2.10 | **Li et al., "I am a Technology Creator"** | Black girls build **technosocial change agency** in a robotics camp | 7 girls aged 9–12; 20 hours; Hummingbird kit; Jada "No → No, I am? → Yeah" |
| 2.10 | **Deuber et al., "Moving Beyond the Simulator"** | **Drunk-driving detection** in a **real car** from driver cameras + CAN data | 54 participants, test track; AUROC **0.84 / 0.80**; WHO limit **0.05 g/dL**; "passive" systems |
| 2.10 | **Pataranutaporn et al., "Synthetic Human Memories"** | **AI-edited media implant false memories** | 200 participants, 4 groups × 50; AI video of AI-edited image = **2.05×** false memories, **1.19×** confidence; Loftus |
| 3.6 | **MacKenzie Ch. 5** | How to design an HCI experiment | IV/DV; within vs. between; Latin squares *(quiz3.md)* |
| 3.6 | **Nielsen & Molich (1990)** | Aggregate **3–5** heuristic evaluators | 9 heuristics; individuals find 20–51% *(quiz3.md)* |
| 3.6 | **Polson et al. (1992)** | **Cognitive walkthrough** simulates learning by exploration | Label-following; supergoal kill-off *(quiz3.md)* |
| 3.7 | **Chamberlain, Sharp & Maiden (2006)** | Agile + UCD fit; **5 integration principles** | Media company; Projects I, S, M; **power struggles**; design prototyping faster than development |
| 3.7 | **Wania, Atwood & McCain (2006)** | HCI literature **doesn't split** into design vs. evaluation | **Author cocitation analysis**; **7 clusters**; centre = **context of use** |
| 3.8 | **Hu, Chancellor & De Choudhury (2019)** | How **homeless bloggers** talk on **Tumblr** | LIWC, Word2Vec, LDA; more negative emotion; "**car**" |
| 3.8 | **Kidd et al. (1999), Aware Home** | Georgia Tech's **living laboratory** house | Two identical floors; **Smart Floor** footsteps; **lost objects**; aging in place; privacy |
| 3.8 | **Kozubaev et al. (2019), Spaces and Traces** | Smart home tech in **public housing** | Atlanta Housing; **participatory design workshops**; surveillance; privacy by design |
| 3.8 | **Liu, Nersessian & Stasko (2008)** | **DCog as a framework for InfoVis** | Cognition as an **emergent property of interaction**; Jigsaw at VAST 2007; Tower of Hanoi isomorphs |
| 3.8 | **Shahmiri et al. (2019), Serpentine** | **Self-powered cord sensor** | Triboelectric (TENG); **6 gestures**; 12 participants; **95.7%** / **92.17%** |

<div class="hook" markdown="1">

**Reading mnemonics**
- **2.10's five CHI'25 papers → "5 T's: Teachers, Tricks, Tinkerers, Tipsy, Tampered"**: Teachers (LLM harms in education) · Tricks (dark patterns) · Tinkerers (girls building robots) · Tipsy (drunk driving) · Tampered memories (AI-edited media).
- **3.8's five papers → "5 H's: Homeless, Home, Housing, Head-in-the-viz, Hoodie strings"**: Hu et al. · Aware Home · Spaces and Traces · DCog for InfoVis · Serpentine (hoodie-string application).
- **Hutchins's two moves**: memory + arithmetic → **seeing** (needle near the bug?) → **hearing** ("five knots fast").
- **Winner's numbers**: tomato growers **~4,000 → ~600**; **~32,000 jobs** lost; harvester **> $50,000**; McCormick machines **$500,000**, abandoned after **3 years** (the union was already broken).
- **VSD case studies → "Cookies, Window, City"**: Cookies (informed consent) · Window (Room with a View: privacy of passers-by) · City (UrbanSim: fairness, accountability, democracy).
- **Informed consent = "Informed (Disclose, Comprehend) + Consent (Voluntary, Competent, Agree)"**, plus a criterion the empirical work added: **minimal distraction**.

</div>

---

# TEST 2 TRAP LIST

<div class="warn" markdown="1">

| Trap | Truth |
|---|---|
| "Distributed cognition is a design principle" | It's a **lens / way of looking** at designs |
| "Speed bugs are memory aids that help pilots remember" | Hutchins: they **don't** help pilots remember; they're part of how the **cockpit system** remembers |
| "Hutchins's paper says the speed card = short-term memory" | That's the **lecture's** mapping. The paper calls the **booklet** long-term memory and the bug settings a short-lived memory for *this* approach |
| "Situated action: plans generate actions" | Plans are **interpretations of actions** after the fact (Suchman) |
| "Activity theory and DCog differ mainly on goals" | Both are goal-driven; they differ on **symmetry of people and artifacts** |
| "Activity theory treats people and artifacts as equivalent" | That's **DCog**. AT: humans have **consciousness**, so they're different |
| "Activity theory is new" | It's the **oldest** (1920s Soviet psychology) and **predates HCI** |
| "Moses's bridges are an inherently political technology" | They're a **technical arrangement used as a form of order** (bridges could have been taller) |
| "Nuclear power is political because of how it's used" | Winner: it's **inherently political** (needs top-down control) |
| "The bicycle liberated women by design" | **Happenstance**: the inventor didn't plan it |
| "Uneven broadband was deliberate" | **Happenstance**: building on existing infrastructure is natural, with bad effects |
| "Facebook kept only Like for usability" | It **hurt** usability; the goal was **positive social change** |
| "Indirect stakeholders use the system indirectly" | They **don't use it at all** but are **affected** |
| "VSD technical investigations = coding the system" | They **examine whether the system supports the values** (and can include design) |
| "VSD says values are built into technology" | VSD is **interactional**: neither inscribed (endogenous) nor purely social (exogenous) |
| "Principles are enough for good design" | **Necessary but not sufficient**: the other half is methods |
| "Design in full color first" | **Design in grayscale**; color only emphasizes |
| "Agile replaces the design life cycle" | It **caffeinates** it: same cycle, faster |
| "A/B testing is a new statistical method" | Statistically like a **t-test**; what's new is **speed, small changes, real users** |
| "Agile is great for healthcare apps" | Needs **low criticality**; users effectively test it |
| "Start agile from day one" | **Start traditional** (foundational research), then go agile |
| "Agile and UCD clash on fundamentals" | They agree on **iteration, users, team coherence**; clash on **documentation and up-front research** |
| "In participatory design, the user on the team represents everyone" | Danger: **over-representing one user's view** |
| "Action research is done by outside researchers" | It's done by the **actual users**; **design-based research** can be outsiders |
| "Cowan: appliances cut housework time" | Time stayed about the same; **servants disappeared**, standards and **guilt** rose |
| "Wania et al. found a design cluster and an evaluation cluster" | **Seven** clusters, **each mixing** design and evaluation; split by **philosophy** |
| "Older adults were more prone to AI-induced false memories" | **Younger** participants were more susceptible (small effect) |
| "Edtech providers focus on broader impacts" | Providers focus on **technical** harms; **educators** worry about broader ones |
| "Breathalyzer interlocks count as 'passive' detection" | **No**: that's why camera + CAN detection matters |
| "Serpentine needs a battery to sense" | **Self-powered** (triboelectric), though the demos still used external power for recognition |

</div>

---

# Part 2 — Detailed Notes

## D2.8 Distributed Cognition

### Why zoom out? ⭐
- HCI often looks narrowly at **user ↔ computer**, or **user → computer → task**. Lesson 2.8 zooms further out, to the **context** in which that interaction happens.
- Four theories of context: **distributed cognition** (the main one: interplay of multiple **agents, artifacts and contexts**), **social cognition**, **situated action**, **activity theory**.

### Distributed cognition ⭐⭐⭐
- **Cognition** = thought processes and experiences, normally placed *inside* the mind. **DCog** says models of cognition should **extend outside the mind**.
- **Unit of analysis**: from **a single mind** → **a mind + other minds + artifacts + the relationships among them**.
- **Pen-and-paper example**: Joyner can't add **1,238 + 6,437** in his head (he can't even remember the numbers). With pen and paper he gets **7,675**. Did he get smarter? No. But **the system (him + pen + paper)** can do more than his mind alone. The paper **remembers the numbers** and **tracks progress**, so he only adds single digits (8+7, 3+3, …).

### Paper spotlight: Hutchins, "How a Cockpit Remembers Its Speeds" (1995) ⭐⭐⭐
- Published in *Cognitive Science* (1995). **Edwin Hutchins** also co-wrote the **Direct Manipulation** paper with Don Norman.
- The title's twist: we say *people* remember. Here **the cockpit remembers**.
- **Cockpit** = controls + sensors + interfaces + **the pilots**. "**No individual part in isolation remembers what the system as a whole can remember.**"
- **The problem**: during descent, pilots must change the **wing configuration** (flaps and slats) at specific **speeds**. Those speeds vary per flight (with weight), so each flight has a **unique set of speeds** (plural, hence the title). It's a high-load task where mistakes kill.
- **How the cockpit does it (lecture's mapping)**:

| Artifact | Memory role (lecture) |
|---|---|
| **Booklet** of speed cards (all parameters) | **Long-term memory** |
| The **card** for today, pulled out and pinned up where both pilots can see it | **Short-term memory** (and lets the pilots check each other) |
| **Speed bugs** set on the speedometer | **Working memory**: just compare visually, with no numbers and no math |
| Pilots | Reason, interpret, decide |

- Isolate a pilot and they can't recite the speeds; take away the pilots and the card is meaningless. **Only the whole system lands the plane.**
- Key takeaway: **these interfaces serve cognitive roles in the system**, which is deeper than "interfaces help us do tasks".

### DCog and cognitive load ⭐⭐
- **Cognitive load** = the mind handles only so much at once. **Artifacts add cognitive resources**, so the **same load spreads over more resources** ("like plugging extra memory into your brain").
- **Driving**: tracking cars, speed, route, traffic, fuel or charge, plus a passenger or child. **GPS** offloads navigation (cognition is now spread across you + GPS); **cruise control** offloads speed tracking (now the car too). **Every task you offload to an artifact lowers your own load.**

### Exercise: Morgan paying bills ⭐⭐
- What counts? **Anything performing some of the cognition** for Morgan.
- **In**: Morgan; the **two piles** (external memory of what's paid vs. still to pay); the **bills** (remember amounts and destinations); the **checkbook** (**carbon copies** do the record keeping); the **pen** (**communication between** parts of the system).
- **Out**: chair, table, overhead light. They make it *possible* but serve **no cognitive role**.

### DCog as a lens ⭐⭐
- ⚠ **DCog isn't really another design principle**; it's a **way of looking at interface design** that puts your attention on **extending the mind across artifacts**.
- Many design principles can be viewed **as** DCog. Joyner's calendar, always open on the right, offloads his schedule from working memory (but it doesn't track *where* meetings are, so he once ended up at home instead of Georgia Tech). A **clock** offloads tracking time.
- Focus: **what systems as a whole can accomplish**, as opposed to individuals alone.

### Reflections ⭐
- Silly extremes are valid ("the system of me + microwave heats dinner"), but we care about places where the system **does more** **because** the interface has **cognitive qualities**: it **perceives, remembers, learns, acts on our behalf**.
- Joyner's **email** = an extension of **long-term memory**; marking messages **unread** = an external memory of tasks waiting on him.

### Distributed → social cognition ⭐⭐
- DCog covers distribution across **artifacts and individuals**. Designers focus on artifacts (that's what we build), but distributing across **people** matters too: before GPS, your **spouse or friend read the map**.
- **JIRA** at Udacity splits projects into pieces, moves them through steps, assigns people. A finished project is completed by **the system of team members + JIRA**.

### Social cognition ⭐⭐
- Two concerns: (1) how **social connections create systems** that can accomplish tasks together (you + the friend navigating); (2) the **cognitive underpinnings of social interaction itself**: how **perception, memory and learning** relate to social phenomena.
- Why designers care: **everything is becoming social** (Facebook tells you friends are nearby; Udacity connects learners; games push sharing achievements). Interfaces are often **at odds with how we really think about social interaction**: the **PlayStation** finds real-life friends and shares gaming habits (he doesn't want Amanda to know about **six hours of Skyrim**).

### Design challenge: social gaming with coworkers ⭐
- Problem: coworkers seeing you play may conclude you have free time, or should take on more work.
- Idea: a **Tinder-like mutual reveal**: contacts can't look up your habits; they only see you're playing if **they're playing or interested too**. Social-cognition concept: an **in-group**. Behavior is visible only to people who **share it** and so aren't in a position to judge.

### Situated action ⭐⭐⭐
- Like DCog, it's about **context**. **Unlike** DCog, it isn't interested in **long-term, enduring** interactions (it doesn't deny long-term memory; it just has a different focus).
- **Humans as improvisers**: interested in **novel, situational problems**, not ones solved before (Joyner filming with his daughter for the first time, with no contingency plan).
- Three lessons for designers:
  1. Examine interfaces **in the context where they're used**.
  2. The **task users perform grows out of their interaction** with the interface; **we don't define it**.
  3. We can try to structure it, but **until users start, the task doesn't exist**; then they help define it. "**The task is what we do, not what we design.**"

### Situated action and memory ⭐⭐
- **Recognition is easier than recall** partly because **memory is context-dependent**: recognition supplies the **context** to cue the answer; recall supplies little.
- **Mom's favors**: after surgery she'd ask Joyner for four or five favors. He forgot some; she never did, and she made no list (so DCog finds no external memory). Situated-action explanation: **she has the context** (why each task matters, what happens if it's undone; a **narrative**). For him they're **isolated list items**.

### Paper spotlight: Suchman, *Plans and Situated Actions* ⭐⭐
- Lucy Suchman's book (the lecture dates it **1985**; Nardi cites it as 1987) is the seminal work on situated action. It compares two views of human action:
  1. Action's organization and significance **derive from plans** (users make plans and carry them out; the usual design assumption).
  2. **People simply act**, and **plans are derived from actions**: **plans are interpretations of actions**, not their cause.
- Design implication: **forget the history of actions** that led to this screen. Ask: "**Once they're here, how do they know what to do next?**" Focus on **the resources available to the user at any given time**.

### Activity theory ⭐⭐⭐
- Massive, well-developed, **predates HCI**; one of the first places the idea of **interacting *through* an interface** came from.
- **Three contributions**:
  1. **Unit of analysis: task → activity.** Not just *what* the user does but **why** and **what it means** to them. Designs differ if users are **required** to use a system vs. **choose** to. (Parallel to DCog, which widened *person → system*. **Both zoom out.**)
  2. **Low-level operations build up into higher-level actions** (like GOMS methods made of operators). Historically, until activity theory reached HCI in the **1980s**, HCI fixated on minute things (how fast you click or type a command). AT helped zoom out to **user needs at the action and activity level**.
  3. **Actions move up and down the hierarchy.** Shifting gears was once a **conscious action** (grab, push, release); with practice it becomes an **operator**. Links: **learning curves** (how fast an action becomes subconscious) and **invisible interfaces** (letting users focus on actions in the task, not operators on the system).

### Paper spotlights: Nardi ⭐⭐
- **Bonnie Nardi** edited ***Context and Consciousness*** (**1996**).
  - "**Activity Theory and HCI**" (short, four pages): AT offers **perspectives and concepts for describing activity**, exactly what HCI needed to describe **context, situation and practice**.
  - "**Studying Context: A Comparison of Activity Theory, Situated Action Models, and Distributed Cognition**" (the assigned reading; see [R2.8b](#r28b--nardi-1996-studying-context-a-comparison-of-activity-theory-situated-action-models-and-distributed-cognition)):
    - **AT and DCog are driven by goals**; **SA de-emphasizes goals** in favor of **improvisation**: goals are **constructed retroactively** to interpret past actions.
    - **Persistent structures**: important to AT and DCog; **a tension for SA**.
    - **AT vs. DCog**: the main difference is **symmetry between people and artifacts**. **AT**: fundamentally **different** (humans have **consciousness**). **DCog**: artifacts serve cognitive roles, so they're **conceptually equivalent** to humans.

### Exploring HCI and conclusion ⭐
- DCog lets you treat anything from **desktop notes** to **the whole Internet** as an extension of memory; **Gmail's automatic filtering** offloads cognitive work. Focus on **what people + interfaces do together** that neither could alone. (AR and wearables offload cognition; ask what systems of users + interfaces accomplish in edtech and healthcare.)
- **Common ground of all four theories**: emphasis on **context and integrated systems**. SA adds **ad hoc improvisation**; AT adds **users' motives beyond their goals**. **Interfaces sit not just between user and task, but inside a greater context.**

---

## D2.9 Interfaces and Politics

### Introduction ⭐⭐
- **Langdon Winner (1980)**, "**Do Artifacts Have Politics?**" Answer: yes. (Joke: "toasters are Democrats, thermostats Labour, automobiles Green Party.")
- "Politics" here = whether artifacts can **personify specific forms of authority or power**, for good or bad. Artifacts **change the world** the way politicians and businesses do.
- Two dimensions: **designing for change** and **anticipating the change** our designs cause. Plus the field of **value-sensitive design**.

### Change: a third motivation ⭐⭐⭐
- Usually we design for **usability** (a GPS with fewest taps). Sometimes for **research** (a speed visualization to see if it changes perceived speed). The **third** motivation: **change user behavior** in response to a **value**, which may **conflict** with usability (to discourage a bad habit, make that habit *less* usable).
- Cars: the **seat-belt beep**, **speed caps**. They serve no usability goal; they serve **safety**.
- **The three goals of HCI**: **help** a user do a task · **understand** how a user does a task · **change** the way a user does a task due to a value (safety, privacy).

### Paper spotlight: Winner ⭐⭐⭐
- Opens with: **nuclear power** is said to need a **totalitarian** society (danger, complexity, resources → top-down control), while **solar** pushes toward a **distributed, egalitarian** society. Nuclear power has no consciousness, but pushing a technology **brings necessary political adjustments**.
- **Two ways artifacts are political**:
  1. **Inherently political technologies**: by their design, **only compatible with certain political structures** (nuclear → authoritarian; solar → egalitarian).
  2. **Technical arrangements as forms of order**: no inherent leaning, but **used in a context for a purpose** to achieve political goals. Example: **1880s Chicago factory** replaced workers with machines producing **inferior goods** to **bust the union**.

### Negative change by design ⭐⭐⭐
- **Robert Moses**, NYC planner (early 1900s), built beautiful **Long Island parks** and **parkways** (where the word comes from). The bridges were **too low for buses**, so public transit couldn't reach the parks and **only car owners (the wealthy)** could visit. **Intentional**: he wanted to keep poor people out.
- Winner's category: **technology as a form of social order**. The bridges *could* have been taller; it was **how they were used**.
- Opposite: **Central Park**'s designers refused to make carriage-only areas for the affluent, and kept the park accessible to all.
- Today: **net neutrality**. Without it, fast lanes could favor a company's own content or slow down competitors and critics.

### Positive change by design ⭐⭐⭐
- Positive change through **natural interaction with the system**, beyond "be nice" rules or bans.
- **Like button**: Facebook resisted a Dislike button. By design it supports **only positive interactions**, so it **dodges cyberbullying and negativity**. **A usability weakness** (some interactions are impossible) that wasn't designed with usability in mind.
- **Reactions** (love, haha, wow, sad, angry): still positive overall. Sad and angry read as **sympathetic** (angry *on your behalf* about a car accident). They could be used negatively (angry at a political post), but mostly foster positive interaction.
- **Supporting change, not dictating it**: relationship statuses grew from married / engaged / in a relationship / single / it's complicated → added separated, divorced, widowed (as the audience broadened) → later **civil union** and **domestic partnership**. That didn't create them (they already existed legally), but it **supported an ongoing trend, gave validity**, and made people feel part of the target audience. Same with **custom gender**.

### Design challenge: change by design ⭐
- Morgan should get up hourly without being **directly reminded or rewarded**. Idea: a **crowdsourced weather app** that buzzes hourly to go outside and take readings or photograph the sky. Movement is a **side effect** of an unrelated activity. **Pokémon GO** gets people exercising without ever telling them to.

### Positive change by happenstance ⭐⭐⭐
- **Bijker, *Of Bicycles, Bakelites, and Bulbs***: before bicycles, women depended on men for transport (carriages were expensive, typically owned by men). Bicycles were **affordable and individual**, so women could go out **alone**. This also forced a **wardrobe change** (no dresses on bikes) and challenged **gender roles**.
- **Susan B. Anthony**: "I think bicycling has done more to emancipate women than anything else in the world."
- The inventor didn't intend that: an **unintended positive side effect**.

### Negative change by happenstance ⭐⭐⭐
- The **Internet** piggybacked on **phone lines → cable TV lines → fiber**. Each upgrade comes first where infrastructure is already good, which tends to be **wealthier** areas, so the **already advantaged get faster internet first**. Poor US areas get slow, capped **satellite**; parts of the world have none.
- **Not intentional** (unlike Moses): building on existing infrastructure is natural. But **innocent, logical design ideas can perpetuate negative effects**.

### Value-sensitive design ⭐⭐⭐
- Interfaces **integrate into everyday life**, so they should **share users' values**.
- UW **Value Sensitive Design Lab** definition: VSD "seeks to provide **theory and method to account for human values in a principled and systematic manner throughout the design process**."
- VSD = **another dimension** of design: not just **useful** and **usable**, but **consistent with users' values**.
- Best-developed application: **privacy by design**. You can build useful, usable interfaces that ignore privacy, which is why values are an **extra** dimension.

### Paper spotlight: Friedman, Kahn & Borning ⭐⭐⭐
- **Batya Friedman** co-directs the UW VSD lab; paper "**Value Sensitive Design and Information Systems**."
- **Three investigations**:
  - **Conceptual**: thought experiments. Who are the **direct and indirect stakeholders**? How is each affected?
  - **Empirical**: go out to **real users**. How do stakeholders **apprehend values** in the interactive context? How do they **prioritize values vs. usability**?
  - **Technical**: like empirical but targeting **systems instead of users**. Are the systems **compatible with users' values**?
- Fundamental features include: VSD should be **proactive**; VSD **distinguishes usability from human values**.

### VSD across cultures ⭐⭐
- **Values differ across cultures**. The Internet makes one global interface technically possible but not always practically possible.
- **Right to be forgotten** (EU law): individuals get some control over what's online about them. Google wasn't built with that value, so it took an extraordinary effort to support it. Critics say it amounts to **censorship**: **privacy vs. free speech**.
- To reach many cultures, **understand their values**, even if that means **different systems for different people**.

### 5 tips: value-sensitive design ⭐⭐⭐
1. **Start early**: identify values early and keep checking; they may touch the **core of the task**, not just the interface.
2. **Know your users**' values. Some values conflict (**privacy vs. record-keeping**).
3. **Consider direct and indirect stakeholders**. Direct = people who use the system. **Indirect = people who don't use it but are affected** (a bank's internal system: employees use it, customers are affected).
4. **Brainstorm the interface's possibilities**: not just how it's *meant* to be used but how it **could** be used (an hours tracker could help employers find **unjust cause for termination**).
5. **Choose carefully between supporting and prescribing values**. Designing for change prescribes values; don't impose values on everyone, but some (gender equality, economic justice) we may want to change. Be **deliberate**.

### Exploring HCI: online education ⭐
- Positive: reduces **superficial obstacles** (social anxiety, disabilities that make physical classes or interaction hard) by moving everything to forums, email, text and video.
- Risk: early data suggests most consumers are **middle-class American white males**, with little evidence of reaching minorities, women, international or economically disadvantaged students. Risk of being a "**luxury more than an equalizer**."

### Reversing the relationship ⭐⭐
- **Politics shapes technology** too. Bijker's **bulbs**: in **1938**, **General Electric**'s energy-efficient **fluorescent bulb** threatened power companies' profits. After a long battle involving the **US Antitrust Division** and the **Department of War**, the bulbs sold were **not as good as they technically could be**, to protect business interests.
- Today: compatibility and usage policies are set by **business and political needs**, not technical limits. Joyner's **five TV subscriptions** (cable, Hulu, Prime, Netflix, HBO): one unified experience is technically possible but blocked by **ownership, licensing and IP agreements**.
- "**Technology changes society, but society changes technology too.**"
- Reflection example: **console exclusivity** (a developer releases only on Nintendo in exchange for advertising). No technical reason; it's a **business relationship**. In such cases the technology performs suboptimally or has features **because someone besides the user benefits**.

### Conclusion ⭐
- Interfaces interact with **power structures and political motivations**: negative or positive, by design or happenstance; values differ across **cultures**. User experience exists in **individuals, groups and societies**.

---

## D2.10 Conclusion to Principles

### Zooming out: three views of the user ⭐⭐⭐
| View | Picture | What we study | Tools / topics |
|---|---|---|---|
| **Processor** | Two computers interacting; one is human. Actions approached **computationally** | What humans can **sense, remember, physically do** | **GOMS** (goals, operators, methods, selection rules); externalizable |
| **Predictor** | User **through** an interface **to** a task; predicts what to do and what will happen. **Where most of our time goes** | **Gulfs** of execution and evaluation; invisible interfaces; **mental models** matching the task; **errors**; representations; **expert blind spot**; **learned helplessness** | **Cognitive task analysis**, **hierarchical task analysis**; design principles |
| **Participant** | User interacting with **other interfaces, other people, society** | **Motivations** (activity theory); **artifacts + minds** (DCog); **situated context** (situated action); **social norms and relationships** (social cognition); **positive or negative social change** (politics) | Design for a more **equal society** |

### Reflection and the teleprompter ⭐⭐
- **Good HCI disappears** between the user and the task, so people **underestimate** how complex it is. The unit "pulled back the curtain."
- Reflect on interfaces that were **never visible** (not ones that became invisible through learning).
- **Teleprompter**: made things easier **the very first time** (no new learning curve). **Simple interactions** (quick presses for everything needed); a **good mental model** (while recording he only needs pause, play, scroll back, scroll forward; everything else stays out of the way). **DCog**: it **remembers what to say** and **controls his speed** (he can't read what hasn't appeared). **Me + teleprompter records better than me alone.**

### Design challenge: audiobooks for exercisers ⭐
- Revisit Morgan's audiobook problem (bookmarks, notes on the go), zooming out from physical interactions → task → world → society.
- The question isn't **what** you design but **how you'll develop and evaluate it**. Principles only give a **baseline**; you **need the methods**.

### Explore HCI: pulling the unit together ⭐
- Revisit the HCI area you chose at the start of the course. You've looked at it through each **model of the human's role**, through **design guidelines**, and in terms of **society and culture**.
- Question: how did moving through those levels change your designs? Are you building **up from low-level interactions to high-level effects**, or **starting at the top with the desired outcome** and working **down to individual operations**?
- "There are no right or wrong answers here. The important thing is **reflecting on your own reasoning process**."

### 5 tips: on-screen UI design ⭐⭐⭐
1. **Use a grid**: guides users' sight, highlights and groups content (newspapers and magazines have done it for decades).
2. **Use whitespace**: users consume **small chunks** well (short news paragraphs). Works **with** grids to give context and guide visual perception.
3. **Know your Gestalt principles**: how users perceive **groups**: objects that are **close**, **visually similar**, or **moving together** read as a group.
4. **Reduce clutter**: the eye struggles with cluttered information. Grids, whitespace and Gestalt **invisibly communicate** structure (surround controls with whitespace instead of drawing a box; separate content with a grid instead of headers).
5. **Design in grayscale**: relying on color clashes with **universal design** (many colorblind people). **Color can emphasize content and structure but shouldn't be needed to understand it.** Stoplight: red on top, green on bottom, so it works for **deuteranopic** (red-green colorblind) drivers.
- Take a dedicated UI course (typography!). Course fonts: **Ubuntu Condensed** (diagrams) and **Oswald**.

### Only half of the picture ⭐⭐⭐
- Guidelines, heuristics and principles are **necessary but not sufficient**. You can't grab them off the shelf and expect a perfect first interface.
- Every **domain, task and audience** has unique requirements, so **understand your specific user** ("that isn't you"): find needs, get inside their head, prepare **multiple ideas**, **evaluate with real users**, improve, repeat. **The other half is the methods.**

---

## D3.7 HCI and Agile Development

### Introduction ⭐⭐
- Decades of HCI research still apply, but the **Internet** brought new methods. Many developers use **agile**: **earlier delivery, continuous improvement, rapid feedback cycles**.
- Exciting for HCI (we love feedback cycles) but scary: our long paper → wireframe → live-demo processes with slow qualitative methods are still valuable. Sometimes we just want to **build fast and get it in front of real users**.

### The demand for rapid HCI ⭐⭐⭐
- **Before the Internet**: development was **expensive** and specialized; distribution was physical (bought in a store like **coffee mugs or bananas**); fixing a bad release meant **mailing update disks**; the only feedback was **bringing users in**. So there was an enormous need to **get it right the first time**.
- **Shigeru Miyamoto** (Nintendo): "**A delayed game is eventually good, but a rushed game is forever bad.**"
- **Now**: development is **cheaper** (one person in a day does what took a team months 20 years ago; app-store **imitators**). **Distribution and updates are essentially free** (auto-updates; **Tesla** pushes updates over the internet; **day-one patches** are standard). **Usage data** is gathered automatically and essentially free, along with reviews, error reports and buzz. So there's **more incentive to ship fast and get real feedback early**.
- ⚠ **Not a reason to throw out the design life cycle.** Most HCI still uses the longer process: **big websites, complex apps, anything with hardware, high-profile first impressions, anything even somewhat high-stakes**. But there's a **new niche** for rapid development (a simple Android game).

### Exercise: when to go agile ⭐⭐⭐
- Good candidates use **existing devices** and have **low stakes**: the **smartwatch game** and the **news-feed aggregator**.
- **Camera interface for MOOC recording**: no access to that platform (unlike app stores or desktops); would change if you worked at the camera company. Goal: get products in front of users **as soon as possible**.
- **Doctors' patient visualization in surgery**: **high stakes**; a misleading visualization could kill.
- **Wearable keyboard**: hardware is **expensive to produce** and **not easily updated**.
- **Electric car navigation console**: Joyner says stakes are high enough (wrong turns, wrong neighborhood, missed appointments); and **not all EVs are like Tesla**, since some need a factory or shop visit to update.

### When to go agile: Boehm & Turner ⭐⭐⭐
1. **Low criticality**: agile means **users do some of the testing**, so avoid it where bugs or poor usability have big repercussions (**healthcare, financial investing**), though standards are being developed. Smartphone games and social apps are fine.
2. **Requirements change often**: agile adjusts quickly. A **thermostat** rarely changes requirements; **Udacity** constantly does.
3. The **team**: **small teams comfortable with change**, not **large teams that thrive on order**.
- (1) and (2) are about the **problem**; (3) is about the **team**.

### Paper spotlight: Chamberlain, Sharp & Maiden (2006) ⭐⭐⭐
- Agile and UCD **overlap significantly**:
  - Both use **iterative development building on feedback** (the whole design life cycle).
  - Both put heavy emphasis on the **user's role**.
  - Both stress **team coherence**.
  - So they agree on the most fundamental element: **the importance of the user**.
- **Conflicts** (relatively light, in Joyner's view): UCD values **documentation** and **research before design begins**; agile doesn't.
- **Five principles for integration**: two were shared already (**high user involvement**, **close team collaboration**); UCD's prototyping emphasis appears as **design running a sprint ahead of developers**; this requires **strong project management**. (The paper's own list: user involvement, collaboration and culture, prototyping, project lifecycle, project management; see [R3.7a](#r37a--chamberlain-sharp--maiden-2006-towards-a-framework-for-integrating-agile-development-and-user-centred-design).)

### Live prototyping ⭐⭐⭐
- "A bit of an **oxymoron**", which shows how far tools have come: building **real working interfaces is as easy as building prototypes**.
- **Optimizely** (used at Udacity): drag-and-drop creation of **live** webpages, like wireframe tools, but you click a button and it's public.
- ⚠ It only solves **one** reason we prototype (ease of construction). We also prototype **to get feedback before rolling a bad design out to everyone**.
- Reasonable when making **small tweaks**, when you're **experienced**, when **the cost of failure is low** and **the potential benefit is high**, e.g. **e-commerce** (risk a few lost sales today for more sales every day after).

### A/B testing ⭐⭐⭐
- We don't want to roll out an untested interface to everyone (it **erodes trust** and **wastes users' time**), hence **A/B testing**: **rapid software testing between (typically) two alternatives**, A and B.
- **Statistically no different from t-tests.** What's unique: **rapidly testing small changes with real users**.
- Roll the **B (new) version to a small number of users**, make sure nothing goes terribly wrong or performance doesn't dip, so the change is **positive or at least neutral**, then roll out to everyone.
- Feedback comes **automatically** from **real users** in **normal usage**: **no recruiting cost**, feedback **instant**.
- **Udacity example**: the program overview shows **420 hours**. Would "**N hours per week**" work better? Edit, click *Start Experiment*. If it hurts, roll back; if it helps, roll out.
- This is a **microcosm of the design life cycle**: need (users must know the timeline) → design (hours per week) → prototype (it happens to be live) → evaluate (watch usage) → roll back or roll out.

### Agile HCI in the design life cycle ⭐⭐⭐
- Agile techniques **don't replace the design life cycle; they "caffeinate" it**:
  - **Needfinding** still happens, more **tacitly** (reading feedback, interaction logs).
  - **Brainstorming** happens mostly **in your head**, moving straight to prototyping.
  - **Prototypes** are still prototypes; **they just happen to work**.
  - **Evaluation** = rolling changes out to **some participants first**.
- What changes is the **rate** of iteration and the **types of prototypes and evaluation**.
- Chamberlain et al. still advocated an **initial needfinding step**: you rarely go from *no interface* to a working prototype as fast as you revise one. So do **initial needfinding the normal way**, then go agile once there's a **working prototype** to tweak.

### 5 tips: mitigating risk in HCI and agile ⭐⭐⭐
1. **Start more traditional**: traditional needfinding and prototyping first. **Jakob Nielsen** calls it **foundational user research**. Once something is running you can probe further, but you need a **solid start**.
2. **Focus on small changes**: live prototyping and A/B testing tweak an existing interface; they don't build a site from scratch.
3. **Adopt a parallel-track method**: with **two-week sprints**, have **HCI research one sprint ahead** of implementation (needfinding, prototyping, low-fidelity evaluation), then hand results to developers for their next sprint.
4. **Be careful with consistency**: if your interface serves **frequent** users, be conservative about changing their expectations. A **museum kiosk** can change more freely.
5. **Nest your design cycles**: many small rapid cycles each give a little information; feed it into a **broader, traditional cycle** aimed at **long-term substantive improvement**, not just small optimizations.

### Exploring HCI: agile development ⭐⭐
- Questions: **high stakes** (healthcare, autonomous vehicles)? What's the **cost of failure**? Agile is built on **learning from real failures of real users**: fine if a gamer unfairly misses a level, **not** fine if a doctor enters the **wrong dosage**.
- **Development costs**: agile needs quick, frequent releases. **Hardware dependence** is a challenge: you can update a car screen's software, but "**you can't download a car**" to fix hardware.

### Conclusion ⭐⭐
- HCI and agile are a nice match: both emphasize **feedback cycles**, **user feedback** and **rapid change**. But **HCI traditionally does these behind the scenes before reaching real users; agile does them live**.
- Agile is a more complex suite of workflows and stakeholders; read more before integrating with an agile team.

---

## D3.8 Conclusion to Methods

### Introduction ⭐
- The unit covered the **design life cycle** (needfinding → design alternatives → prototyping → evaluation with real users), the **ethics** of research, and **agile**. This lesson walks through full cycles and ties methods to principles.

### Designing audiobooks for exercisers: iteration 1 ⭐⭐⭐
- **Needfinding**: going to a **park** to observe exercisers; **interviews and surveys** for targeted info.
- **Design alternatives**: brainstormed many; used **scenarios and personas** to narrow down.
- **Prototyping**: **Wizard-of-Oz** prototypes for **voice** and **gesture**; **paper prototypes** for **on-screen** interfaces.
- **Evaluation**: put them in front of users (one user, Morgan, in the video; you'd use more).
- Result: **three low-fidelity prototypes** with some feedback, **but no app**, so go again.

### Iteration 2 ⭐⭐⭐
- **Results feed back into needfinding** (not from scratch): prototyping and evaluation **increase understanding of the task**. For example, gestures are tough even for hands-free exercisers **because they move so much**; new questions arise (Morgan wanted to **rewind**; how common is that?). "**Synthesizing our experiences with the evaluation is our next needfinding process.**"
- **Design alternatives**: expand and flesh out current ideas in the context of personas and scenarios; maybe new ideas.
- **Prototyping at higher fidelity** reveals limits:
  - **Gesture recognition on the go isn't technologically ready**.
  - It could work if users **held a device**, but that's **too expensive** and **conflicts with hands-free**.
- Build what you can to **reach feedback fast**: **voice** that recognizes very simple commands (maybe just the **number of utterances**); a **wireframe** for the screen that moves between screens but isn't connected to a real system; **someone still runs alongside** to play the book on command. Focus on **usability**, not integration or transcription, which might prove unnecessary.
- **Evaluation gets more objective**: still qualitative, but also **time to perform actions** and what **prevents** use. Findings: **too loud** for voice in many places; pulling out the screen is **too distracting and limiting**.

### Iteration 3 ⭐⭐⭐
- Two prototypes, each with weaknesses: voice fails in **loud areas**; the screen has too high a **gulf of execution**. But we now have a nuanced view.
- Needfinding says **hands-free is more usable**, **gesture isn't feasible**, **voice isn't perfectly reliable**.
- New alternative: a **hybrid**. Voice and touch aren't incompatible: use **voice most of the time**, **touch when voice won't work**. Full functionality always, maximum usability.
- New prototype (merging the two) is still **low fidelity**, because the next level is expensive and we want to know it's worth pursuing. Evaluate → **good enough to produce**.

### Iteration 4 (after launch) ⭐⭐⭐
- It's not the end ("submit to the App Store and watch the money roll in"). Now **hundreds of users** use it in **unexpected ways**, so the cycle restarts with **usage tracking, error logs, reviews and submitted feedback**.
- New needs: finer **rewind/fast-forward** control → prototype "**back 5 seconds**" or "**back 15 seconds**". Novel use: people using it **while driving** (hands and eyes busy, but with unique needs, like running alongside a **navigation app**).
- **It never really ends**: interfaces are rarely put up once and never changed by design (only if designers got busy or the company died).
- **Nested feedback cycles**: week-to-week small edits → month-to-month updates → year-to-year reinventions. "**Your interface becomes like a child.**"

### Research methods meet design principles ⭐⭐⭐
- Principles are **deeply integrated throughout the life cycle**; they **don't supplant it** but **streamline** it. They **capture takeaways from past design cycles** in a transferable form.
- **Needfinding**: needs driven by understanding of **user abilities**; **task analysis** describes tasks formally; **cognitive load** reminds us how much users are asked to do.
- **Design alternatives**: **direct manipulation** gives a family of techniques; **mental models** show how alternatives mesh with users' understanding; **distributed cognition** supports design at a **larger granularity**: designing **systems, not just interfaces**.
- **Prototyping**: **design principles** as rules of thumb; **representations** ensure prototypes match users' mental models; **invisible interfaces** remind us the interface is a **conduit**, not the focus.
- **Evaluation**: the vocabulary of **feedback cycles and gulfs** describes evaluations; **politics and values** let us judge the **society** an interface creates or preserves; **usability heuristics** let us mentally simulate users.
- Leveraging these lessons **speeds us to usable interfaces**, but **doesn't remove the need to talk to real users**.

### Exploring HCI: methods revisited ⭐
- How feasible is your life cycle? What users do you need, how many, when? Ideally **users early and often** (UCD). Edtech: teachers, students, parents to contact often. CSCW: a community to visit. Ubicomp: maybe a specialist in **low-fidelity 3D prototypes**.

### Approaches to user-centered design ⭐⭐⭐
- Minimum UCD: involve users throughout via surveys, interviews, evaluations. Taken further:
  - **Participatory design**: **all stakeholders, including users, are members of the design team**, not just a data source, so the user perspective is **omnipresent**. ⚠ Danger: generally **we are not our user**; here one designer **is** a user, but **not the only user**, so don't **over-represent** that person's view.
  - **Action research**: addresses an **immediate problem** and **researches it by trying to solve it**; data on the success of approaches informs understanding and future approaches. **Undertaken by the actual users** (a **teacher** trying a new class activity and reflecting; a **manager** trying a new evaluation system).
  - **Design-based research**: similar to action research but **can be done by outside practitioners**; **common in learning sciences**. Designers create **interventions based on current theory**, then use their success to **improve the theory**. Example: you think jaywalking happens because **signs are hard to see**. Instead of only interviewing, **build a more visible sign**; if jaywalking drops, the theory is supported.
- In all three, **iteration** remains central. **Interface design is never really done.**

### Conclusion ⭐
- Purpose: a **strong focus on user-centered design** throughout. Start by **understanding needs**, get **feedback throughout**; understanding of the user and task improves and the design with it; after release, modern tech lets the **feedback cycle continue**.

---

# Part 2 — Readings in Detail

> Readings for **2.6, 2.7 and 3.6** → see [../test1/quiz3.md](../test1/quiz3.md) (sections R2.6a–c, R2.7, R3.6a–c).

## R2.8a — Hutchins (1995), "How a Cockpit Remembers Its Speeds"

*Cognitive Science* 19, 265–288 · Edwin Hutchins, UC San Diego · ⭐⭐⭐

### The argument ⭐⭐⭐
- Cognitive science normally takes the **individual** as the unit of analysis. But many outcomes (like a **successful flight**) come from a **system** of pilots + technology and **can't be inferred from individuals alone**.
- Hutchins proposes a framework that takes a **distributed, socio-technical system** as the **unit of analysis**. It's **explicitly cognitive**: it asks **how information is represented** and **how representations are transformed and propagated**.
- Classical cognitive-science questions apply **with little modification** to a unit **larger than a person**. Bonus: many of the system's representations are **directly observable** (outside heads), so it may be **easier** than inferring what's inside a mind.
- Structure in the environment provides **much more than external memory**.

### Setting ⭐⭐
- **McDonnell Douglas MD-80**; procedures from a major airline's manual. Hutchins is a **pilot** and an **ethnographer**: **100+ flights** as a cockpit observer.
- Setting approach speeds is a "**killer item**": missing it can cause a fatal crash. He never saw a crew fail to do it.
- **Slats** (leading edge) and **flaps** (trailing edge) extend to change the wing's shape and lower the **stall speed**, allowing slower flight. They must be extended at the right speeds (**minimum maneuvering speed** for each configuration) and **not too early**, because air loads stress them.
- **Vref** = reference (landing) speed: slow enough to stop flying at touchdown, fast enough for control and a go-around.
- Speeds depend on **gross weight**. "If weight were not a factor, there would be only one set of speeds."
- **Crew roles**: **Pilot Flying (PF)** controls the aircraft. **Pilot Not Flying (PNF)** handles ATC, systems and checklists.

### Three descriptions of the same activity ⭐⭐
1. **Procedural** (what a pilot would say).
2. **Cognitive: representations and processes outside the pilots.**
3. **Cognitive: representations and processes inside the pilots.**

### Procedure ⭐⭐
- After starting descent and **before 18,000 ft**, the PNF prepares landing data: read **gross weight** (fuel quantity indicator) → pick the matching card in the **speed card booklet** (one page per weight band) → **post the card** prominently → set **speed bugs** on **both** airspeed indicators (ASIs).
- Done **25–30 minutes before landing**, when **workload is low** and the weight estimate is accurate. Workload rises sharply later.
- External bugs are slid by hand; the **salmon bug** (orange, internal) shows the speed commanded to the flight director and autothrottle.
- **Final approach checklist**: "Flight instruments and bugs / **Set and cross-checked**." At **500 ft** the PNF calls e.g. "**Five hundred feet, plus four, seven down**." After final flaps, the PNF calls out any deviation of more than **±5 knots**.

### The system's memory, in Hutchins's own terms ⭐⭐⭐
- **Speed-card booklet = long-term memory**: functionally and physically **durable**, **nonvolatile**, not changed by the crew. **Gross weight acts as a filter**; opening the booklet to one page makes **one set of speeds** accessible. The open booklet then remembers **both the chosen weight and the speeds** (and the **decision** made earlier).
- **Posted card**: **distributes access** across both pilots (social space) → **redundant storage and processing**, a new route for information to reach the PF, and an **enduring resource for cross-checking** (card weight vs. displayed weight).
- **Spoken values**: **ephemeral**; use **auditory** resources (**vision is overtaxed** in the cockpit; hearing is underused). The PF reads back the values, making yet another representation and another check.
- **Speed bugs**: a **malleable** memory that fits **this approach**, **resistant to disruption**, redundant (two ASIs).
- ⚠ The lecture's simpler mapping (booklet = long-term, card = short-term, bugs = working memory) is Joyner's gloss. Know both.

### How representation changes the task ⭐⭐⭐
- Without bugs: remember the speed, read the scale, find the speed, compare. With bugs: the pilots see **meaningful regions** on the dial ("flaps 0 region", "danger") and just judge **spatial proximity** of the needle to a bug. **A memory-and-reading task becomes a perceptual judgment.**
- The **salmon bug's base is about 10 knots wide**, so "within ±5 knots" = "is the needle pointing at any part of the bug?" A **conceptual task done by perceptual processes**. Engineers never specified the base width for that purpose (a 757/767 detail); it's **opportunistic use of structure designers never anticipated**.
- The PNF then turns the **visual** judgment into an **auditory** cue ("five knots fast"), freeing the PF's eyes.
- **Speed bugs are part of a "functional system" (Luria)**: a constellation of internal and external structures performing an invariant task.
- ⭐ **Key quote**: "**Speed bugs do not help pilots remember speeds; rather, they are part of the process by which the cockpit system remembers speeds.**" Calling them a pilot's "memory aid" mistakes the **reorganized system's** properties for a **component's** properties. Individual memory isn't enhanced; the **memory function becomes a property of a larger system**.

### Cognitive properties of the system ⭐⭐
- Representations in **different media** with different properties (permanent booklet; ephemeral speech; durable bug positions; pilot memory of unknown persistence).
- **Distribution across social space**: the PF watches the flight path while the PNF watches airspeed and **converts visual → auditory**.
- **Distribution across time**: compute during low workload, **save the result** for later. A set bug is much less likely than a pilot to "**forget**".
- **Highly redundant**: redundant memory, **processing** and **checking**. The PF *calls* flaps and the PNF *moves* the handle, originally so the PF keeps hands on the controls, with the side effect of extra cross-checks.
- The analog ASI maps abstract **speed onto physical space**, so conceptual operations become **simple perceptual procedures**.
- **Conclusion**: "The cockpit system remembers its speeds… the memory of the cockpit is **not made primarily of pilot memory**." A theory of individual memory explains **why** the system needs so many external components. Factors like a representation's **endurance**, **sensory modality**, **vulnerability to disruption** and **competition for resources** shape the system's cognition. New cockpit technology changes the **flow of information**.

---

## R2.8b — Nardi (1996), "Studying Context: A Comparison of Activity Theory, Situated Action Models, and Distributed Cognition"

Chapter 4 of *Context and Consciousness* (ed. Nardi) · ⭐⭐⭐

### Why compare? ⭐⭐
- The unaided individual is no longer the model user. But **what is context**, and what's the right **unit of analysis**?
- Brooks (1991): HCI specialists help most with (1) **comparative understanding across domains**, (2) **high-level analyses** of major design decisions, (3) information that **suggests actual designs**. That needs an abstraction that "**discards irrelevant details**."
- Nardi compares the three approaches on: **unit of analysis**, **categories for describing context**, whether action is **structured before or during** activity, and **whether people and things are conceptually equivalent**.

### Situated action models ⭐⭐⭐
- Emphasize the **emergent, contingent** nature of activity: it **grows out of the particulars of a situation**.
- **Suchman (1987)**: "the organization of situated action is an **emergent property of moment-by-moment interactions**."
- **Lave (1988)**: unit of analysis = "**the activity of persons-acting in setting**" (a **relation** between person and environment). **Arena** = stable institution (a supermarket). **Setting** = a person's "**personally ordered, edited version**" of the arena (the aisles *you* use).
- **Cottage cheese story** (Lave): a Weight Watchers dieter needs **¾ of ⅔ cup**. He fills ⅔ cup, pats it into a **circle**, marks a **cross**, removes **one quadrant**, and serves the rest. One-time improvisation; it says nothing about Weight Watchers' structure or the measuring cup's design.
- Other examples: Lave's grocery studies; **Suchman's copier experiments** (novices figuring out **double-sided copying**); airport baggage forms.
- A **reaction** against AI/cognitive science treating problem solving as rigid, **pre-specified plans** in the head. Useful corrective.
- Methods (Suchman & Trigg): stationary **video**, **shadowing**, tracing artifacts and **instrumenting computers**, event-based analysis. **Interviews are absent**: treated as unreliable rationalizations.

### Activity theory ⭐⭐⭐
- **Oldest and most developed**: **Soviet Union, 1920s** (Vygotsky, **Leont'ev**, Luria).
- **Unit of analysis = an activity**, made of:
  - **Subject**: person or group.
  - **Object**: the **"objectified motive"** that directs the activity (behind it, a need or desire). Example: a Danish detective wants software that can handle a "**Palme case**" (the 1986 assassination of the Swedish prime minister). Objects can transform, but not moment-to-moment.
  - **Actions**: **goal-directed**, **conscious** processes (≈ **tasks** in HCI).
  - **Operations**: **routinized, unconscious** ways actions are carried out; depend on **conditions**.
- **Levels move both ways**: gear shifting goes action → operation with practice. When your **mail program breaks**, sending mail becomes a conscious **action** again. Unlike **GOMS**, AT **doesn't predict each step**, because changing conditions realign the activity (Bødker).
- **Mediation by artifacts** (instruments, signs, language, machines) that carry **culture and history** and persist across time and space. Kaptelinin: reframe HCI as "**computer-mediated activity**."
- **Context = the activity itself**: internal (objects, goals) and external (artifacts, people) are **fused**. **Rostropovich and his cello** = a **functional organ**.

### Distributed cognition ⭐⭐⭐
- A **new branch of cognitive science** (Flor & Hutchins): studies representations of knowledge **inside heads and in the world**, its **propagation** between individuals and artifacts, and **transformations**.
- **Unit = a cognitive system of individuals + artifacts** (the cockpit), sometimes called a **functional system**. **Systems have goals** ("successful completion of a flight").
- Emphasizes **representations** and **finely detailed analyses of artifacts** (nomograms, navigation tools, cockpits, **spreadsheets**, CAD, door handles), seeking **stable design principles**, plus **coordination** among agents (two programmers maintaining software; the spreadsheet as a coordinating device).

### Differences ⭐⭐⭐
1. **Structuring of activity (goals)**: **AT and DCog** start from an **object / system goal**; an object **precedes and motivates** activity. **SA**: goals aren't a condition for action; they're "**retrospective and reflexive**" ("**plans are retrospective reconstructions**", Suchman). Nardi calls SA slightly **behavioristic** (a reaction to a situation). SA is confined to roughly AT's **action and operation** levels. AT can define an activity from the **subject's own object**; SA's "situation" is **defined by the researcher**.
2. **Persistent structures**: central to **AT** (history, mediating artifacts) and **DCog** (most serious about artifacts; **Hutchins's navigator using a map** = remote "**collaborative manipulation**" with the cartographer). **SA** struggles; its later "**routine practices**" open "a chink in the situated armor."
3. **People and things**: **AT** = **asymmetrical** (motive and consciousness are human; artifacts **mediate**). **DCog** = **symmetrical** (both are "agents"). Nardi calls this "the somewhat **illogical** notion that artifacts are cognizing entities", since an artifact can't *know*. **SA** = qualitatively different (Suchman), though it may portray people as **reactive ciphers**. Bertelsen: **Fitts's "law"** is really an **effect**; treating humans as channels risks treating them as **mechanical**.
- On interviews: people can't articulate **operations** (how you type), but can articulate **actions and objects** (ask an executive about next quarter's goals).

### Deciding among them ⭐⭐⭐
- All have merit: SA **corrects rationalistic cognitive science**; DCog's artifact analyses are useful for design. **AT and DCog are close and may merge.**
- **Activity theory is richer and deeper** than SA. The **nature walk**: a **bird watcher**, an **entomologist** and a **meteorologist** are in the **same situation**; what differs is each one's **object**. The birder and the meteorologist may both look skyward (**identical on video**) but be doing different activities.
- **Suchman's canoe example** ("deck is stacked"): the "situation" of running the rapids ignores all the **planning** needed to get to the falls.
- **Holland & Reeves**: three student programming groups, same assignment and resources, radically different outcomes: one built a tool **demoed at a conference**, one wrote **12 lines of code and got an A**, one got consumed by **interpersonal struggles**. The **situation can't explain it**; their **redefined objects** can.
- SA's two key problems: (1) doesn't account for **regularities** and durable phenomena; (2) **ignores the subjective**.
- **Methodological implications of AT**: (1) a **long research time frame** to understand objects; (2) **broad patterns**, not narrow episodes; (3) **varied data collection** (interviews, observation, video, **historical** materials) without over-relying on one; (4) commitment to **users' points of view**. Lab usability testing becomes a **second phase** after field research.
- **Conclusion**: AT is the **richest** framework. Best path: **AT as the backbone**, plus **DCog's focus on representations**, plus **SA's commitment to everyday flux**.

---

## R2.9a — Winner (1980), "Do Artifacts Have Politics?"

*Daedalus* 109(1) · Langdon Winner · ⭐⭐⭐

### Framing ⭐⭐
- Claim: artifacts can be judged not just for efficiency or environmental effects but for how they **embody specific forms of power and authority**. "**Politics**" = **arrangements of power and authority in human associations**.
- **Lewis Mumford**: two technologies have always coexisted: **authoritarian** (system-centered, powerful, unstable) and **democratic** (man-centered, weaker, resourceful, durable).
- **Denis Hayes**: nuclear power **must lead toward authoritarianism**; dispersed **solar** fits **equity, freedom and pluralism**.
- Positions Winner's view against **naive technological determinism** (technology develops by itself and molds society) and the **social determination of technology** (it's social forces, not things, that matter). His "**theory of technological politics**" is a **complement**, not a replacement.

### Type 1: technical arrangements as forms of order ⭐⭐⭐
- **Robert Moses** (NYC builder, 1920s–1970s): overpasses on Long Island parkways too low for **12-foot buses**. Per Caro's biography, this reflected **class bias and racial prejudice**: poor people and Black people, who relied on transit, were kept away from **Jones Beach**. He also **vetoed a Long Island Rail Road extension**. The structures outlive him and keep shaping the city.
- **Baron Haussmann's** broad Paris boulevards (for Louis Napoleon) prevented a repeat of the **1848** street fighting.
- **1960s–70s university campuses**: huge concrete plazas designed to **defuse student demonstrations**.
- **Cyrus McCormick's reaper plant**, Chicago, **mid-1880s**: **pneumatic molding machines** (cost about **$500,000**) introduced to "**weed out**" skilled union workers (National Union of Iron Molders). Run by unskilled labor, they made **inferior castings at higher cost** and were **abandoned after three years**, by which time **the union was destroyed**.
- **No conspiracy needed**: designs that excluded **disabled people** (buses, buildings, sidewalks, plumbing) came from **neglect**, not intent, but justice still demands a remedy.
- **Mechanical tomato harvester** (University of California, late 1940s on): one pass per row; new **hardier, less tasty** tomatoes bred for it; costs **over $50,000**, so it suits only **concentrated** farming. Growers fell from **~4,000 (early 1960s) to ~600 (1973)**; **~32,000 jobs** lost by the late 1970s. No plot, just **entrenched patterns** where science, invention and corporate profit reinforce each other. The harvester **embodies** a social order.
- **Two kinds of choices**: **yes/no** decisions (build it or not) and **design features after the decision** (adding electronic sorters changed the harvester's social effects). "**The greatest latitude of choice exists the very first time**" a technology is introduced; then choices get **fixed** in equipment, investment and habit.

### Type 2: inherently political technologies ⭐⭐⭐
- Technologies that appear to **require**, or be **strongly compatible with**, particular political relationships.
- **Engels, "On Authority" (1872)**: **cotton-spinning mills, railways, ships at sea** need authority and subordination regardless of social system ("the automatic machinery of a big factory is much more despotic than the small capitalists"). **Plato**: a ship needs one captain and an obedient crew.
- **Two versions**: (1) the technology **requires** certain social conditions (Engels; "if you accept nuclear power plants, you also accept a **techno-scientific-industrial-military elite**"); (2) it is **strongly compatible with** but doesn't strictly require them (**solar** fits democracy). Also **internal** (inside the system) vs. **external** (society at large) conditions.
- **Atom bomb**: needs rigid authority nearby; democracies must keep that from spilling over.
- **Chandler, *The Visible Hand***: **railroads** "demanded the creation of the first administrative hierarchies in American business." Arguments like "**that's no way to run a railroad**" can neutralize claims for liberty and equality.
- **Plutonium recycling** (Ayres): the risk of theft could justify **surveillance, wiretaps, background checks**, even martial law, eroding civil liberties.
- **Closing**: "A ship at sea may well require… a single captain and obedient crew. But a ship out of service, parked at the dock, needs only a **caretaker**."

---

## R2.9b — Cowan (1976), "The 'Industrial Revolution' in the Home"

*Technology and Culture* 17(1) · Ruth Schwartz Cowan · ⭐⭐⭐

### The view she challenges ⭐⭐
- **Functionalist sociology**: before industrialization, families were large, rural and self-sustaining, and women were busy. Industrialization stripped families' functions, so **women have little to do**, which leads to role anxiety, divorce, joining the labor force, and "burning bras."
- Cowan: little evidence supports this (pre-industrial families were often small; English villages had servants and tradespeople), and the logic compares apples and oranges.

### Her study ⭐⭐
- **Middle-class American women**, defined as readers of better-quality women's magazines (***Ladies' Home Journal***, *American Home*, *Parents' Magazine*, *Good Housekeeping*, *McCall's*). Articles and ads as evidence.
- The decade between **WWI and the Depression** saw the most drastic change. **Electrification**: **24.3% (1917) → 47.4% (1920) → ~80% (1930)**.
- **Electric irons**: by 1929, **98 of 100 Ford employees** had them. **Washing machines**: **49 of 100**. They weren't automatic, but they cut drudgery. Soap powders (1920s), the **bathroom** boom, and changes in food and cooking followed.

### What actually changed ⭐⭐⭐
- **Servants disappeared** (paid ones, plus unmarried daughters, maiden aunts, grandparents), and **the whole job fell on the housewife**. Household service workers fell from **1,851,000 (1910) to 1,411,000 (1920)** while households grew. Houses were built **without maid's rooms**. Before WWI, magazine illustrations showed **servants** doing housework; by the end of the 1920s, **housewives** (manicured and coiffed).
- **New tasks and higher standards**: infant formulas, sterilizing bottles, **daily weighing** of babies, balanced nutrition, **informed shopping**, driving. **Time on housework didn't fall** (post-WWII: farm housewives about **60.5 h/week**, small cities **78**, large cities **80.5**; Vanek's average was **~53 h/week** across 1920–1970).
- **Emotionalization**: housework became an expression of **love** (laundry protects the family from "tattletale gray"; diapering builds the baby's security). Such tasks couldn't be delegated, and failing at them meant **guilt**. Cowan's one-word summary of 1920s magazines: "**guilt**" (and embarrassment).
- **Divorce and employment data contradict** the functionalist model: divorce is higher **lower** on the socioeconomic scale; married women's employment correlates **negatively** with husband's income; the 1920s rise in women's work was mostly **single** women.

### Causality and advertisers ⭐⭐
- Fewer servants → demand for appliances, **and** appliances → less need for servants. **Cause and effect aren't separable**; it's a **dynamic interaction**.
- Connecting link: **advertisers** (manufacturer + agency + magazine), the "**ideologues** of the 1920s". **GE and Hotpoint** ads said appliances could replace the maid; **Ralston, Cream of Wheat, Ovaltine** played on guilt about infant weight. The changes that happened were exactly those that **fattened advertisers' purses**.

### Reversed expectations ⭐⭐⭐
- Industrialization normally makes a workforce **more differentiated, more specialized, more managerial, less emotional**. **In the home, all four reversed**:
  - **Less differentiated**: servants, relatives, laundries, delivery and milkmen were replaced by **one housewife**.
  - **Less specialized**: "**jane-of-all-trades**" (scrubbing floors to reading child psychology).
  - **Proletarianized**: from **manager** of subordinates to **manager + worker** ("**chauffeur, charwoman, and short-order cook**").
  - **More emotional**: self-worth tied to arranging fruit into a **clown face in a gelatin salad**. Betty Friedan's "**problem that has no name**."
- This may explain why women's liberation was strongest among **white, educated, middle-class** women.
- **HCI takeaway (2.9)**: technology's social effects are often **unintended and counterintuitive**, and **society (advertisers, ideology) shapes technology use** too.

---

## R2.9c — Friedman, Kahn & Borning, "Value Sensitive Design and Information Systems"

University of Washington · ⭐⭐⭐

### Definitions ⭐⭐⭐
- **VSD** = "a theoretically grounded approach to the design of technology that accounts for **human values** in a principled and comprehensive manner **throughout the design process**", using an **integrative, iterative tripartite methodology**: **conceptual, empirical, technical** investigations.
- **Value** = "**what a person or group of people consider important in life**" (lofty or mundane: children, friendship, morning tea, clean air).
- Values with ethical import they list: **human welfare, ownership and property, privacy, freedom from bias, universal usability, trust, autonomy, informed consent, accountability**, plus **courtesy, identity, calmness, environmental sustainability**. This is a heuristic, not a complete list.
- **Trust**: people trust when they're **vulnerable to harm** from others yet **believe those others won't harm them even though they could**. This differs from "trust" as machine reliability.

### The eight features ⭐⭐⭐
1. **Proactive**: influence design **early and throughout**.
2. **Enlarges the arena** beyond the workplace (CSCW's focus) to **education, home, commerce, online communities, public life**.
3. **Tripartite methodology** (conceptual, empirical, technical), iterative and integrative.
4. **Enlarges the scope of values** beyond cooperation (CSCW) and participation/democracy (participatory design) to **all values, especially moral ones**.
5. **Distinguishes usability from human values with ethical import**: a highly usable system can still violate values.
6. **Direct and indirect stakeholders**: **direct** = interact with the system or its output; **indirect** = everyone else affected (often ignored, e.g. **patients** in medical-records systems).
7. **Interactional theory**: values are **neither inscribed** into technology (**endogenous**) **nor simply transmitted** by social forces (**exogenous**). Designs **more readily support some values**, but actual use depends on people's goals (a detailed online calendar supports **accountability** but makes **privacy** hard).
8. Some values are **universal**, but **how they play out varies by culture**. More concrete conceptions show variation; more abstract ones show universals.

### The three investigations ⭐⭐⭐
- **Conceptual**: who are the direct and indirect stakeholders? How are they affected? Which values, and what trade-offs (autonomy vs. security)? Draw on philosophy to define values.
- **Empirical**: any observable, measurable human activity (surveys, interviews, experiments, observation…). How do stakeholders understand and prioritize values? Also covers organizational factors.
- **Technical**: technologies have **value suitabilities**, so analyze how existing tech supports or hinders values, **and/or** design systems to support them.

### Case study 1: cookies and informed consent ⭐⭐⭐
- **Conceptual**: drawing on the **Belmont Report**, **informed** = **disclosure** + **comprehension**; **consent** = **voluntariness** + **competence** + **agreement** (agreement should be **ongoing**, so you can withdraw).
- **Technical (retrospective)**: analyzed **Netscape Navigator and Internet Explorer** over **5 years from 1995**. Things improved, but by 1999 browsers still didn't disclose **harms and benefits**, IE made users decline third-party cookies **one at a time**, the **default was still "accept all"**, and neither said **what a cookie would be used for**.
- **Technical (redesign of Mozilla)**: **peripheral awareness** of cookies (a sidebar with **red = third-party**, green = others), **just-in-time information**, **just-in-time management**.
- **Empirical** (formative evaluations) added a new criterion: **minimal distraction**. Too many consent prompts **numb** users or make them accept or decline **by rote**. This fed back into the **conceptual** model, showing the methodology is **iterative**. It also shows **usability vs. values** interplay (early versions supported consent at usability's expense).

### Case study 2: Room with a View (plasma displays) ⭐⭐⭐
- An interior office gets a **large plasma display** showing the outdoor scene (a fountain plaza) **in real time**. Hypothesis: benefits to **physical health, emotional well-being, creativity**.
- Conditions: **real window**, **plasma display** of the same view, **blank covering**. Measures: **heart rate**, cognitive and creativity **performance**, **eye-gaze** video, **social-cognitive interviews**.
- People looked at the plasma as often as at the real window (more than the blank wall), but for gazes of **30 seconds or more** the **real window** gave **greater physiological recovery** from stress.
- **Indirect stakeholders**: people **walking through the plaza** whose images were displayed. Studies: a **survey of 750** passers-by and **30 in-depth interviews** about **privacy in public space**. The same questions went to "**The Watchers**" (office occupants) and "**The Watched**" (passers-by).
- Values conflict: well-being and creativity vs. **privacy, civil rights, trust, security** (especially for women). Aside: **Boeing** engineers might like windowless planes (cheaper, more fuel-efficient), but windows matter to the **human experience of flying**.

### Case study 3: UrbanSim ⭐⭐
- **Simulation of land use, transportation and environment** over **20+ years**, to support **public deliberation** (Eugene/Springfield OR, Honolulu, Salt Lake City, Houston; Puget Sound under way).
- Distinguishes **explicitly supported values** (**fairness / freedom from bias, accountability, support for the democratic process**) from **stakeholder values** (sustainability, walkable neighborhoods, business expansion, affordable housing, property rights, environmental justice…).
- **Indicators** grouped as **economic, environmental, social**, so stakeholders can pick the ones matching their values. Architecture and **agile (XP)** development let it evolve as new values emerge. Openness (bug reports and plans public) supports **credibility**.
- Shows that the system **isn't value-neutral** but **can't by itself guarantee** democracy (feature 7).

### Practical suggestions ⭐⭐
- **Start with a value, a technology, or a context of use** (cookies started with a value; UrbanSim with a **technology** (urban simulation) **and** a **context of use** (the urban planning process)).
- **Identify direct and indirect stakeholders** (one person can be both; power structures are orthogonal to the distinction).
- **Identify benefits and harms** for each group (prioritize indirect stakeholders who are **strongly affected**, or **large groups** somewhat affected; **personas** help).
- **Map benefits and harms onto values**.
- **Conceptual investigation of key values**.
- **Identify value conflicts**: treat them as **constraints on the design space**, not either/or (accountability vs. privacy, trust vs. security).
- **Integrate value considerations into your organizational structure**: ideally VSD works *with* organizational goals (revenue, customer loyalty, a government agency's mission). When values collide with economics or power, VSD can still help by **showing alternative designs** (e.g. a privacy-respecting alternative to a proposed protocol), which weakens the claim that the original is "the only reasonable choice".
- The paper also lists **human values with ethical import** often implicated in design (see Definitions above) as a heuristic.
- Interviews: keep asking "**Why?**". Technical: make explicit how a **design trade-off maps onto a value conflict**; expect **unanticipated** values after deployment.

---

## R2.10 — The Five CHI 2025 Papers

> These are recent CHI papers. **My framing** of how each links to Unit 2 is in *italics*; the facts come from the papers.

### R2.10a — Harvey, Koenecke & Kizilcec, "'Don't Forget the Teachers': Towards an Educator-Centered Understanding of Harms from LLMs in Education" (Cornell) ⭐⭐⭐
- **Question**: how are **edtech providers** and **educators** anticipating, observing and mitigating **harms from LLM-based edtech**?
- **Why education is special**: students are often **children**; **education isn't a prediction problem** (learning is neither automatable nor directly observable; *how* you reach an answer can matter more than the answer); higher-order skills (critical thinking, collaboration).
- **Method**: **semi-structured interviews** with **6 edtech providers** (K-12 leaders) and **23 educators**; **thematic analysis**. Built on domain-general LLM harm taxonomies (Bender et al.; Weidinger et al.).
- **Three harm categories**:
  - **Technical harms**: **toxic or biased** content, **privacy** violations, **hallucinations**.
  - **Human–LLM interaction harms**: **academic dishonesty**.
  - **Broader-impact harms**: **inhibiting student learning** and **social development**; **increasing educator workload** while **decreasing educator autonomy**; **exacerbating systemic inequalities**.
- **Key finding (the gap)**: providers focus on **technical harms** (measurable **from LLM outputs alone**), which are the ones **educators feel most able to handle** themselves (by mediating student use). Educators worry most about **broader impacts**, which need observing **interactions among students, educators, schools and edtech**, and which providers **can't currently measure**.
- **Recommendations**: (1) providers should **design tools that support educator mediation** (co-design; let educators control oversight); (2) **regulators** should provide **centralized, independent reviews** (e.g. the **What Works Clearinghouse**); (3) explore **entrusting tool-building to educators** (custom chatbots that "speak the language" of their school); (4) **educator-centered procurement** (ask educators; don't penalize opting out).
- **Limitation**: interviewees from the **US, UK and Canada** (**WEIRD**, English-speaking).
- *Link: VSD's **indirect stakeholders** and "know your users' values"; politics of who decides.*

### R2.10b — Ye, Li, Zou & Wang, "From Awareness to Action: The Effects of Experiential Learning on Educating Users about Dark Patterns" ⭐⭐⭐
- **Dark patterns (DPs)**: **unethical UI designs that deceive users into unintended decisions** (term coined by **Harry Brignull, 2010**). Examples: sneaking items into a cart; making cookie opt-out deliberately painful.
- **Gap**: research has focused on **taxonomies** and impacts; regulation and technical fixes are limited; **little work on educating users**.
- **DPTrek**: an **experiential learning (EL)** platform using **simulated real-world DP cases**. Each module follows **Kolb's EL cycle**: **Experience** (navigate a simulated DP; fall for it and suffer simulated consequences like ads or financial loss) → **Reflection** → **Learning** → **Experiment**.
- **Five DP categories** (Gray et al.): **Nagging** (repeated annoying redirection) · **Obstruction** (making a process harder than needed) · **Sneaking** (hiding or delaying important info) · **Interface Interference** (UI manipulation to favor certain actions) · **Forced Action** (requiring an action to get access).
- **Study**: **38 participants**, **19** in the DPTrek treatment group vs. **19** in a control group using **web-based static content** (like the "**Fact-and-Advice**" approach). Mann-Whitney U (between groups), Wilcoxon signed-rank (before/after).
- **Results**: DPTrek better improved **identifying and coping with DPs** and understanding their **consequences**; enjoyable and appealing; users valued the **real cases**.
- **Problems found**: the **taxonomy is user-unfriendly** (names aren't everyday words; categories overlap; built by experts for UX designers), and **coping strategies lack practicality** ("leave the website" or "report it" doesn't work when you need to buy something).
- **Broader lesson**: EL could improve **cybersecurity and privacy education** (e.g. phishing) beyond fact-and-advice, storytelling or games.
- *Link: **negative change by design** (designers wielding power over users); fighting back with education.*

### R2.10c — Li, Solyst, Scott, Howse, Nkrumah, Walker, Ogan & Stewart, "'I am a Technology Creator': Black Girls as Technosocial Change Agents in a Culturally-Responsive Robotics Camp" (Pitt, CMU) ⭐⭐⭐
- Much computing education positions Black girls as **workers executing others' tasks**. This work positions them as **technosocial change agents**.
- **Technosocial change agency (TSCA)** (Kimberly Scott et al.; from **COMPUGIRLS**): the ability to (1) **challenge dominant narratives**, (2) **construct more liberating identities**, (3) **construct more liberating social relations**, as they (4) **create new technologies**.
- **Culturally responsive computing (CRC)**: embeds **Black feminism** in computing education; centers **identity and power** alongside technical skills.
- **Study**: **7 Black girls, ages 9–12**, a **20-hour** CRC **robotics** camp (with a community partner), using the **Hummingbird** robotics kit (fun, open-ended, self-paced). **Thematic analysis** of interviews, artifacts and field notes.
- **Jada vignette**: Day 1 "Am I a technology creator?" → "**No**" (need expertise). Day 3 → "**No, I am?**" Last day → "**Yeah, because I created a robot.**"
- **Findings**:
  - The girls' definitions of a **technology creator** moved from dominant images (**rock-star programmer**, entrepreneur, solitary nerd) → teachers, facilitators, parents → **peers** → **themselves**, and from vague (phones, TVs) to **specific**.
  - **Open-ended creation** builds technical identity; they **decorated robots** and made robots "**like them**."
  - **Liberating social relations**: a two-way link between **individualism and communalism** (sharing strategies with peers, challenging narratives for others).
- *Link: **positive change by design**; supporting rather than prescribing values; who gets to be a "designer".*

### R2.10d — Deuber, Langer, Kraus et al., "Moving Beyond the Simulator: Interaction-Based Drunk Driving Detection in a Real Vehicle Using Driver Monitoring Cameras and Real-Time Vehicle Data" (ETH Zürich, Univ. of Bern et al.) ⭐⭐⭐
- **Motivation**: alcohol causes ~**5% of global deaths**; alcohol-related crashes cause **700+ deaths per day** (**22%** of fatal crashes). The **US Congress mandated** in-vehicle drunk-driving prevention; **NHTSA** (ANPRM, **Dec 2023**) wants systems that work **passively**. **Ignition-interlock breathalyzers** are **not passive** and cost **$70–200** to install plus **$60–100/month**.
- **Idea**: use sensors already in modern cars: **driver monitoring cameras (DMC)** (eyes, gaze, head; mandated in the EU) and **CAN bus** data (steering, pedals, speed).
- **Study**: an interventional **randomized controlled trial**, **54 participants** driving a **real car** on a **test track** at varying **blood alcohol concentration (BAC)**, with **two control groups** to address **placebo effects, compensatory behavior, training and drowsiness**.
- **Two classification tasks**: **Early Warning** (any alcohol vs. sober) and **Above Limit** (above the **WHO** limit of **0.05 g/dL**).
- **Model**: **logistic regression** (lasso), 60-second sliding windows, **leave-one-subject-out** cross-validation (generalizes to **unseen drivers**).
- **Results (AUROC)**: DMC + CAN = **0.84 ± 0.11** (Early Warning), **0.80 ± 0.10** (Above Limit). DMC only 0.79 / 0.75; CAN only 0.75 / 0.72. **Combining beats either alone.** Comparable to the earlier **simulator** study (30 participants: 0.88 / 0.79 DMC-only; 0.91 / 0.81 combined), so **simulator findings transfer** to real cars.
- **Interpretable features** match known effects of alcohol: **fewer, slower saccades** with smaller amplitude, **longer fixations**, more erratic **steering, braking and accelerating**. Better accuracy for BAC levels **further from the threshold**.
- Discusses **privacy and ethics** (lawful, transparent data processing).
- *Link: **change by design for a value (safety)**, like the seat-belt beep; DCog (the car monitors you); privacy vs. safety value conflict.*

### R2.10e — Pataranutaporn, Archiwaranguprok, Chan, Loftus & Maes, "Synthetic Human Memories: AI-Edited Images and Videos Can Implant False Memories and Distort Recollection" (MIT Media Lab) ⭐⭐⭐
- **False memories** = recollections of events that **didn't happen or are distorted**. Builds on **Elizabeth Loftus**'s landmark work (wording of questions and doctored photos can create false memories). False memories are insidious because people **genuinely believe** them.
- AI makes manipulation **scalable and easy** (phone editing tools; animating photos; TikTok trends animating deceased relatives; AI-edited protest images could reshape **collective memory**).
- **Study**: **pre-registered**, **200 participants**, **4 conditions × 50**: **unedited images** (control) · **AI-edited images** · **AI-generated videos** · **AI-generated videos of AI-edited images**. Procedure: view **original images** → **filler task** → see the condition's stimuli → memory questions.
- **Results**: AI-edited visuals significantly **increased false recollections**. Strongest: **AI-generated videos of AI-edited images**, **2.05×** false memories vs. control, and **highest confidence** in false memories (**1.19×**).
- **Edit types**: **people** details are harder to recall but **less susceptible** to extra distortion; **environment** edits (time of day, landscape) show the **largest relative increase**; **objects** fall in between.
- **Moderators**: **age** had a significant **negative** effect (**younger** people more susceptible; small effect). Familiarity with AI filters, gender, education and skepticism were not significant.
- **Implications**: risks for **eyewitness testimony, law, politics, misinformation**; possible **therapeutic memory reframing** (ethically, under professional supervision). Calls for **content labeling**, **public education**, regulation.
- *Link: human memory limits (2.4/2.6) meet **politics** (who controls the record of the past); a technology with large unintended social effects.*

---

## R3.7a — Chamberlain, Sharp & Maiden (2006), "Towards a Framework for Integrating Agile Development and User-Centred Design"

XP 2006 · ⭐⭐⭐

### Background ⭐⭐
- **UCD**: both a **philosophy** (user at the center via rigorous methods) and **techniques** (interviews, observation, questionnaires → paper prototypes → iterative testing). **Gould et al.** proposed **three UCD principles** in the mid-1980s.
- The **Agile Manifesto** stresses **customer involvement**, but in practice it's **rare for a real end-user** to act as the customer. Integrating UCD could help.
- Prior integration ideas: an **interaction designer on the XP team** (Beck & Andres); **personas** in agile; **discount usability** (Kane); **rapid contextual design** (Holtzblatt).

### Similarities and differences ⭐⭐⭐
- **3 similarities**: (1) **iterative** development building on empirical feedback (XP's value of feedback; UCD's iterative design); (2) **emphasis on the user** (Scrum sprint reviews, Product Owner; UCD's early and continual focus on users); (3) **team coherence** (the planning game "brings the team together"; the whole team keeps the user in mind).
- **2 differences**: (1) UCD wants **design documentation** to communicate with developers; agile seeks **minimal documentation**. (2) UCD wants to **understand users before the build**; agile resists an **up-front investigation period** at the expense of code.

### Fieldwork ⭐⭐
- A **large media company** with a UCD tradition and a split between **designers** (UCD) and **developers** (code). One observer, **2–4 hours/week for 6 months**, **ethnographic** (no prior hypotheses); **14 observation sessions**, **10 interviews**, documents, photos, video.
- **Three projects**:

| | **Project I** | **Project S** | **Project M** |
|---|---|---|---|
| App | Civic-life **website** + community | **Interactive TV quiz** (two video streams) | Internal **message-board** system |
| Method | UCD + **Scrum** | UCD + **XP** | UCD + **Scrum** |
| Approach | Up-front user research; designers join Scrum later; a prototyping stream | Tight **fixed transmission dates**; UCD sometimes skipped | Designers ran UCD **in parallel**, apart from Scrum |

- **Four themes**: **user involvement**, **collaboration and culture**, **prototyping**, **project lifecycle**.
- Observations: Project I used **personas and user journeys**. **Power struggles** between designers and developers ("based on **what** spec?"), and a defensive Scrum Master. Project S had the **least user involvement** and the shortest design period (user reps from inside the team; the broadcast assistant played the customer), and the designer was **disconnected**. **Prototyping timescales clash**: "design prototyping is faster than development prototyping… **You ask for a prototype and 6 weeks later you get it.**" Project M dedicated a whole sprint to requirements (a "**business analysis phase**").

### Five principles for integration ⭐⭐⭐
1. **User involvement**: involve users, supported by other roles (e.g. a **proxy user** on the team).
2. **Collaboration and culture**: designers and developers must work together **extremely closely, day to day**; the customer is an **active** member, not a bystander.
3. **Prototyping**: designers "**feed the developers**" with prototypes and user feedback on a cycle that works for everyone.
4. **Project lifecycle**: give UCD practitioners **time to discover basic user needs before code** is released into the shared environment.
5. **Project management**: a cohesive framework that **facilitates without being overly bureaucratic**.

### Conclusion ⭐⭐
- UCD and agile are **compatible**, but problems arise from **power struggles**, **time differences** (development takes longer), **communication gaps**, reluctance to understand others' needs, and how much users can contribute.
- Fixes: a **balancing mechanism** for equal power; resource and project management so people aren't left waiting; everyone involved at **key points**; users playing a real part.

---

## R3.7b — Wania, Atwood & McCain (2006), "How Do Design and Evaluation Interrelate in HCI Research?"

DIS 2006 (Drexel) · ⭐⭐⭐

### Question ⭐⭐
- ACM SIGCHI defines HCI as "a discipline concerned with the **design, evaluation, and implementation** of interactive computing systems for human use…" Design and evaluation are **closely related in theory but separated in practice** (taught separately; hired separately).
- **Goal**: find how the global HCI community sees design and evaluation as related, as a basis for an **overarching theory of HCI**.

### Background content ⭐⭐
- **Carroll's four threads** behind HCI: prototyping and iterative development (software engineering); software psychology and human factors; user interface software (graphics); models, theories and frameworks (cognitive science).
- **Design method generations**: 1st **product-oriented** (systems theory, software engineering); 2nd **process-oriented** (1970s; **user participation, communication, democracy**); 3rd **use-oriented** (actual use situations; participatory and evolutionary).
- **Participatory design**: from **1970s Europe (Scandinavia)**, focused on **workplace democracy**; North America in the late 1980s. **UCD** (Norman: "a philosophy based on the **needs and interests of the user**"); Carroll: UCD **can be non-participatory**, while PD requires **fuller participation**. **Interaction design** (Preece, Rogers & Sharp): four activities (identify needs, develop alternatives, build interactive versions, evaluate).
- **Nielsen's four evaluation ways**: **automatic, empirical, formal (model-based, e.g. GOMS), informal (inspection, e.g. heuristic evaluation, cognitive walkthrough)**. Usability testing is often called the gold standard, but not universally (artificial settings).

### Method: author cocitation analysis (ACA) ⭐⭐⭐
- **Bibliometrics**: when two authors are frequently **cited together**, their work is likely related.
- Started with **104 authors**, reduced to **64** (dropped low counts and an isolated software-engineering group). Data: ISI citation databases (via Dialog), **1990–2004**. Analyses: **hierarchical cluster analysis** and **multidimensional scaling (MDS)** (R² ≈ .89, stress ≈ .15; stress < 0.2 is acceptable).

### Results ⭐⭐⭐
- Expected: one **design** cluster and one **evaluation** cluster. Found: **seven clusters**, each with **both** design and evaluation methods:
  **Design Theory and Complexity · Design Rationale · Cognitive Theories and Models · Cognitive Engineering · CSCW · Participatory Design · User-Centered Design**.
- **Map axes**: **X = theory ↔ application** (building theory on the left, building usable systems on the right); **Y = group/collaboration (top) ↔ individual cognition (bottom)**.
- **Design Rationale** authors are **boundary spanners** (each sits near another cluster), so "design rationale" may mean different things to different clusters.
- **At the center**: **Fischer, Winograd, Suchman, Hutchins, Olson**, linked by a focus on **context of use** (situated action, cognition in the wild, seeding-evolution-reseeding).

### Conclusions ⭐⭐⭐
- HCI splits **by philosophy of how systems should be designed *and* evaluated**, not into design vs. evaluation.
- **Teaching**: instead of separate design and evaluation courses, teach **courses per design philosophy** (e.g. PD, UCD), each covering its **design and evaluation methods**.
- **Next hot topic** (their prediction): **design and evaluation in the context of use**.

---

## R3.8 — The Five Lesson 3.8 Papers

> Lesson 3.8 doesn't spotlight these. **My framing**: treat each as a worked example of HCI methods (*italic notes*).

### R3.8a — Hu, Chancellor & De Choudhury (2019), "Characterizing Homelessness Discourse on Social Media" (Georgia Tech; CHI 2019 Late-Breaking Work) ⭐⭐
- **Why**: phones and social media matter to homeless people (**61.5–76%** phone ownership; seen as being as important as food; 79% of surveyed Seattle homeless youth on social media weekly). Little is known about **how** they discuss homelessness.
- **Why Tumblr**: easy **pseudonymous** accounts (good for disclosing stigmatized information), **long narrative** posts, **younger** users.
- **Data**: **26,098** text posts via hashtags (#homeless, #homelessness, #homeless shelter, #homelessshelter, #poverty, #begging). Two researchers labeled **1,000** posts for **self-disclosure** of homelessness (Cohen's **κ = 0.78**) → **142 homeless** vs. **739 not-homeless** bloggers → expanded to **580 homeless** vs. **1,996 not-homeless** posts.
- **Methods**: **LIWC** (psycholinguistic categories), **hashtag log-likelihood ratios**, **Word2Vec** embeddings, **LDA** topic modeling.
- **Findings**:
  - Homeless bloggers used more **negative affect, anger, sadness, anxiety** (**12–54%** higher), more words about **work, social, money, friends, health, body** (16–44%), and **39% more first-person pronouns**. **Family** words were not prominent.
  - Their hashtags: **poverty, suicide, anxiety, jobless, tent_life, hunger**. Non-homeless: **charity, kindness, advocacy, generosity**.
  - "**Car**" appears near almost every key word for homeless bloggers (a **temporary shelter**, one of few possessions).
  - Homeless bloggers discuss **their own lives**; non-homeless discuss **news and abstractions** ("poverty").
- **Implications**: design social media to meet needs, **recommendation or intervention tools** (point to shelters, jobs), **streamline donations** (people already use GoFundMe, PayPal), follow-up **interviews or surveys**.
- *Method lens: **needfinding at scale** through computational analysis of naturally occurring data (no memory or response bias, but no direct questions).*

### R3.8b — Kidd et al. (1999), "The Aware Home: A Living Laboratory for Ubiquitous Computing Research" (Georgia Tech) ⭐⭐⭐
- **Idea**: research on home computing needs an **authentic yet experimental** setting, so they **built a house**, the **Aware Home**: a home that **knows about itself** and its inhabitants' **whereabouts and activities**.
- **Two identical, independent living spaces** (each with two bedrooms, two baths, office, kitchen, etc.) plus a shared basement control room. Why: **controlled experiments**, and people can **live on one floor while demos happen on the other**. First occupants: **students**; long-term goal: a **family or elderly** residents for realistic feedback. A **prototype room** was built in the lab meanwhile.
- **Prior living labs**: **Classroom 2000** (since **1995**; capturing lectures); **Domisilica** (home + virtual community).
- **Technology agenda**:
  - **Context awareness and ubiquitous sensing** (vision tracking; the **Context Toolkit**).
  - **Individual interaction**: wearables + home infrastructure cooperating.
  - **Smart Floor**: identifies people by **footsteps** (**ground reaction force** profiles from load-cell tiles; HMMs and feature vectors) with **>90%** accuracy for about 10 people.
  - **Finding Frequently Lost Objects (FLO)**: RF tags on keys, wallets, glasses; LCD touch panels; **spatialized audio** ("Your keys are in the bedroom").
- **Human-centered agenda**:
  - **Aging in place** (helping the elderly stay home instead of assisted living): (1) **social connection** with adult children (**peace of mind**), (2) supporting **everyday cognition** (memory, planning), (3) detecting **crises**.
  - **Privacy**: the home monitors constantly, so occupants need **knowledge and control** (e.g. store personal info on a **wearable**).
- **Future challenge**: homes are "**free choice**" environments, unlike offices (Tayloristic productivity), so **qualitative / ethnographic** studies of home life are needed (e.g. how people **lose and find** objects).
- *Method lens: a **living laboratory**, studying technology in **realistic everyday use over time** (ecological validity plus control).*

### R3.8c — Kozubaev, Rochaix, DiSalvo & Le Dantec (2019), "Spaces and Traces: Implications of Smart Technology in Public Housing" (Georgia Tech; CHI 2019) ⭐⭐⭐
- Smart-home research assumes the **middle-class, single-family** home. This paper looks at **multi-family public housing**.
- **Atlanta Housing** (largest public housing agency in the southeast US) asked for help in **Fall 2017** with a new mixed multi-family and **senior** facility (opening 2019). The team ran **participatory design workshops** (three events, spring–summer **2018**) with **residents, property managers, maintenance staff**.
- **Issues**: **privacy**, **data collection and ownership**, **autonomy**, **surveillance**, and monitoring consequences for **low-income residents in social services**.
- **Key tension**: residents **embraced** monitoring when **they** used the data (looking after family, each other); they **distrusted** it when **outsiders** (the housing authority, vendors) acted on it, e.g. to **cut services** or judge **eligibility**. An adult child monitoring a parent could feel like a **loss of independence**.
- **Discussion themes**: **accountabilities of tracking** (whose "smartness"? who benefits?); **self-determination in data and use** (smart tech makes walls **porous**; **Privacy by Design**; the housing authority may need to act as **system designer, not just a paying customer**); **from endpoint to infrastructure** (focus on enabling infrastructure and basic amenities, not just gadgets like locks and thermostats).
- **Conclusion**: dropping smart devices into an environment of **regulation and precarity** creates **more anxiety**; fear and distrust filled the knowledge gap. Risk of **widening the digital and participation divide**.
- *Method lens: **participatory design**; also 2.9: **values, power, indirect stakeholders**.*

### R3.8d — Liu, Nersessian & Stasko (2008), "Distributed Cognition as a Theoretical Framework for Information Visualization" (Georgia Tech; IEEE InfoVis / TVCG) ⭐⭐⭐
- InfoVis = "**the use of computer-supported, interactive, visual representations of abstract data to amplify cognition**" (Card, Mackinlay & Shneiderman). **Representation** and **interaction** get lots of attention; **cognition** little. Guidelines like Shneiderman's mantra ("overview first, zoom and filter, then details-on-demand") **lack theoretical rigor**.
- **Contributions**: (1) **cognition is an emergent property of interaction**, not just a property of the mind; (2) a **reductionist** study of isolated minds **may not help** InfoVis design; (3) make **cognition an explicit research agenda** (a "**science of interaction**"), with implications for **evaluation and theory building**.
- Traditional cognitive science: perception → cognition → action inside the head. DCog: unit = **cognitive system of individuals + artifacts**, so **ethnographic field study** is often the first step.
- **Scenario**: winners of the **VAST 2007** contest worked with a professional **intelligence analyst** using their tool **Jigsaw** (~**400 news stories**; plots about **endangered species** and threats). The analyst **directed**, a developer **operated** the tool (e.g. searching "butterfly").
- **Representations**: **external** (system level), **internal** (individual level), **distributed**. **Zhang & Norman's Tower of Hanoi "problem isomorphs"** (orange, donut, coffee versions) are the **same problem** with different internal/external splits and different difficulty.
- **Interaction = propagation of representations by coordination** (Kirsh: DCog is "the study of the variety and subtlety of **coordination**"). **Kirsh & Maglio, Tetris**: extra rotations are **epistemic actions** (they help you *think*) vs. **pragmatic actions** (moving toward the goal).
- **Social level**: the analyst said he'd "**pick up the phone and ask a financial expert**"; the developer suggested looking at money amounts. **Analysis is inherently social**, so the one-person-one-computer model is **over-simplified**.
- **Framework, not theory** (Tweney): DCog can't yet fully explain coordination and externalization.
- **Evaluation**: **usefulness before usability** for novel systems (Greenberg & Buxton); lab experiments often treat the human as a **black box** without analyzing how internal and external representations interact.
- *Link: DCog (2.8) applied to visualization; theory guiding methods (3.6).*

### R3.8e — Shahmiri et al. (2019), "Serpentine: A Reversibly Deformable Cord Sensor for Human Input" (Georgia Tech incl. Starner, Abowd; CHI 2019) ⭐⭐⭐
- **Serpentine** = a **self-powered** sensing **cord** that is **flexible, twistable, stretchable, squeezable**. Layers of **silicone rubber, coiled copper, conductive nylon thread**. **Cheap** and simple to make.
- **Principle**: **triboelectric nanogenerator (TENG)**. **Triboelectrification** (charge transfer between materials when they touch or slide) + **electrostatic induction** → current. Deforming the cord **generates its own signal**, so no external power is needed **to sense**.
- **Six interactions**: **Pluck, Twirl, Stretch, Pinch, Wiggle, Twist**, recognized through **one** physical interface.
- **User study**: **12 participants** (students and researchers), 40–60 minutes each, in three parts: free exploration (participants **suggested their own interactions**), interaction testing (**25 repetitions × 6 = 150 samples** for training, then testing), and reactions to application scenarios.
- **Accuracy**: **95.7%** (**user-dependent**, real-time) and **92.17%** (**user-independent**, offline).
- **Applications**: **hoodie strings** (wearable controls), an **expressive switch**, a **slingshot**.
- ⚠ The demos still needed **external power** for recognition and actuation; the self-generated energy could later relay data or power **low-power local computation**.
- Users found **pinch intensity** tricky ("how much squeezing is needed").
- *Method lens: **novel input technology** → prototype → **empirical evaluation** (accuracy) + **qualitative** feedback; ubiquitous computing.*

---

# Part 3 — Practice Questions (multi-correct)

> Answer each option as true/false *before* reading the answer. Like the real exam, questions have **1 to 4** correct options, so don't assume most options are true. For 2.6, 2.7 and 3.6 there are 16 more in [quiz3.md](../test1/quiz3.md) (Practice Questions, Q1–Q16).

<div class="warn" markdown="1">

**Scoring reminder:** each option is graded separately. If you're confident only one option is true, tick only that one. You gain the four "correct non-ticks". Ticking a doubtful extra option risks losing a point for nothing.

</div>

## 2.6 Mental Models (refresher)

**P1. A "Paste" button is grayed out when nothing has been copied. Which of Dix's learnability principles does this best support?**
A) Synthesizability B) Familiarity C) Generalizability D) Predictability E) Consistency
<p class="ans"><b>Answer:</b> D. It lets the user see the <i>future</i> (what will happen if they act). Synthesizability is about seeing the <i>past</i> (undo history).</p>

**P2. Which statements about learned helplessness and the expert blind spot are true?**
A) Learned helplessness can arise when users see no mapping between their input and the output B) The expert blind spot means experts forget basic facts of their own field C) "I am not my user" is the remedy for the expert blind spot D) Learned helplessness is a type of slip E) The expert blind spot mainly affects novice designers
<p class="ans"><b>Answer:</b> A, C. The expert blind spot is experts being unable to see what's hard for novices.</p>

**P3. Which statements about slips and mistakes (Lesson 2.6) are true?**
A) Experts tend to make more slips than novices B) A mistake is the right plan carried out wrongly C) Memory-lapse errors can be slips or mistakes D) Novices tend to make more mistakes than experts E) Slips come from an incorrect mental model
<p class="ans"><b>Answer:</b> A, C, D. B describes a slip. Slips happen with a correct model.</p>

## 2.7 Task Analysis (refresher)

**P4. Hierarchical task analysis gives the designer…**
A) Precise time predictions for each operator B) Abstraction C) Modularity (reusable subtasks such as "checkout") D) A replacement for involving users E) Organization of the task
<p class="ans"><b>Answer:</b> B, C, E. A is what KLM does.</p>

**P5. Which are steps of cognitive task analysis?**
A) Collect preliminary knowledge B) Identify knowledge representations C) Assign standard times to each operator D) Analyze and verify the data with users E) Format the results for their intended use
<p class="ans"><b>Answer:</b> A, B, D, E. C is KLM/GOMS. The full order: collect → identify → populate → analyze and verify → format.</p>

## 2.8 Distributed Cognition

**P6. Which are components of the distributed cognitive system when Morgan pays her bills by hand?**
A) The overhead lamp B) The two piles of bills C) The chair D) The table E) The pen
<p class="ans"><b>Answer:</b> B, E. The lamp, chair and table make the task possible but play no cognitive role.</p>

**P7. In the lecture's cockpit example…**
A) The speed-card booklet acts as short-term memory B) The selected card pinned up acts as short-term memory C) The speed bugs act as long-term memory D) The pilots alone remember the speeds E) No single component could land the plane alone
<p class="ans"><b>Answer:</b> B, E. Booklet = long-term, card = short-term, bugs = working memory.</p>

**P8. Per Hutchins (1995), which are true?**
A) The paper's unit of analysis is the individual pilot's memory B) Speed bugs turn a memory-and-reading task into a judgment of spatial proximity C) Speed bugs are best described as memory aids that improve pilot memory D) The pilot not flying converts visual speed information into spoken callouts E) Speed bugs let crews compute speeds during a low-workload phase and use them later
<p class="ans"><b>Answer:</b> B, D, E. The unit is the cockpit system, and Hutchins explicitly rejects C.</p>

**P9. Which is the central claim of Suchman's situated action?**
A) Plans generate actions B) The unit of analysis is the activity, including its motive C) Plans are interpretations of actions after the fact D) Artifacts are cognitive agents on a par with humans E) Analysis should focus on long-term, enduring structures
<p class="ans"><b>Answer:</b> C. B is activity theory; D is DCog; E is what situated action de-emphasizes.</p>

**P10. Which are contributions of activity theory highlighted in the lecture?**
A) Artifacts are equivalent to human agents B) Generalizing the unit of analysis from task to activity C) Higher-level actions are made of lower-level operations D) It came after HCI and borrowed from GOMS E) Actions can move up and down the hierarchy
<p class="ans"><b>Answer:</b> B, C, E. A is DCog's position; activity theory predates HCI.</p>

**P11. Per Nardi's comparison, which are true?**
A) Activity theory and DCog are both goal-driven B) Situated action treats goals as constructed retrospectively C) Persistent structures are central to activity theory and DCog D) DCog treats people and artifacts as fundamentally different E) Nardi favors activity theory as the backbone
<p class="ans"><b>Answer:</b> A, B, C, E. D is activity theory's view; DCog treats them symmetrically.</p>

## 2.9 Interfaces and Politics

**P12. Which are examples of positive change by design?**
A) Robert Moses's parkway bridges B) Facebook's Like button C) The bicycle and women's independence D) Adding "civil union" to relationship statuses E) A weather app that gets people walking each hour
<p class="ans"><b>Answer:</b> B, D, E. A is negative by design; C is positive by happenstance.</p>

**P13. Which does Winner give as examples of technical arrangements used as forms of order (rather than inherently political technologies)?**
A) Moses's low parkway overpasses B) The atom bomb C) McCormick's pneumatic molding machines D) Haussmann's broad Paris boulevards E) Ships at sea needing a single captain (Engels, Plato)
<p class="ans"><b>Answer:</b> A, C, D. B and E are Winner's inherently political examples.</p>

**P14. Which are among the "three goals of HCI" in Lesson 2.9?**
A) Maximize profit B) Understand how a user does a task C) Minimize development time D) Change how a user does a task based on a value E) Make the system run as fast as possible
<p class="ans"><b>Answer:</b> B, D. The third goal is helping a user do a task (usability).</p>

**P15. In value-sensitive design, which investigation examines whether a system supports a given value (and can include designing it to)?**
A) Conceptual B) Empirical C) Technical D) Political E) Statistical
<p class="ans"><b>Answer:</b> C. Conceptual = thought experiments about stakeholders and values; empirical = study real users.</p>

**P16. Which are among Joyner's 5 tips for value-sensitive design?**
A) Start early B) Consider only direct stakeholders C) Brainstorm how the interface *could* be used D) Choose carefully between supporting and prescribing values E) Know your users' values
<p class="ans"><b>Answer:</b> A, C, D, E. Consider both direct and indirect stakeholders.</p>

**P17. In the Room with a View study (VSD paper), which are true?**
A) Office workers were direct stakeholders B) Passers-by in the plaza were indirect stakeholders C) The plasma display gave the same stress recovery as a real window for long gazes D) Researchers surveyed people walking through the plaza E) Values such as privacy in public spaces were implicated
<p class="ans"><b>Answer:</b> A, B, D, E. For gazes of 30 s or more, the real window gave greater recovery.</p>

**P18. Per Cowan (1976), the "industrial revolution in the home"…**
A) Made the household workforce more specialized B) Coincided with the disappearance of servants C) Heightened the emotional weight of housework D) Turned the housewife from manager into manager-plus-worker E) Was reinforced by advertisers playing on guilt
<p class="ans"><b>Answer:</b> B, C, D, E. The workforce became <i>less</i> specialized ("jane-of-all-trades").</p>

## 2.10 Conclusion to Principles

**P19. Which belongs to the "processor" view of the user (Lesson 2.10)?**
A) GOMS B) Activity theory C) Gulfs of execution and evaluation D) Distributed cognition E) Social cognition
<p class="ans"><b>Answer:</b> A. C is the predictor view; B, D and E are the participant view.</p>

**P20. Which are among Joyner's 5 tips for on-screen UI design?**
A) Rely on color to distinguish states B) Use a grid C) Fill empty space with content so nothing is wasted D) Design in grayscale E) Vary layouts from page to page to keep things fresh
<p class="ans"><b>Answer:</b> B, D. The other three tips: use whitespace, know your Gestalt principles, reduce clutter.</p>

**P21. Per "Don't Forget the Teachers," which are true?**
A) Edtech providers focus mainly on technical harms B) Educators are most concerned about technical harms such as hallucinations C) Academic dishonesty is classed as a human–LLM interaction harm D) Providers can easily measure harms like increased educator workload E) The authors recommend designing tools that let educators mediate LLM use
<p class="ans"><b>Answer:</b> A, C, E. Educators worry most about <b>broader</b> impacts, which providers can't currently measure.</p>

**P22. Per "Synthetic Human Memories," which are true?**
A) AI-generated videos of AI-edited images produced the most false memories B) Edits to people's details showed the largest relative increase in false memories C) Older participants were more susceptible D) The study was pre-registered with 200 participants E) Familiarity with AI filters significantly reduced susceptibility
<p class="ans"><b>Answer:</b> A, D. Environment edits showed the largest relative increase; younger participants were more susceptible; familiarity with AI filters wasn't significant.</p>

**P23. Per "From Awareness to Action" (DPTrek), which are true?**
A) It uses Kolb's experiential learning cycle B) The control group learned from static web content C) Participants found the dark-pattern category names easy to memorize D) Participants questioned how practical "just leave the website" is E) It covers categories such as Nagging, Obstruction and Sneaking
<p class="ans"><b>Answer:</b> A, B, D, E. Participants found the taxonomy user-unfriendly.</p>

**P24. Per "Moving Beyond the Simulator," which is true?**
A) Data came only from a driving simulator B) Breathalyzer interlocks count as "passive" detection C) The classifier was a deep neural network D) The "Above Limit" task used a 0.08 g/dL threshold E) Combining driver-monitoring-camera and CAN bus data beat either source alone
<p class="ans"><b>Answer:</b> E. A real car on a test track; interlocks are not passive; lasso logistic regression; WHO limit 0.05 g/dL.</p>

**P25. Per "I am a Technology Creator," which are true?**
A) Participants were 7 Black girls aged 9–12 B) The camp used the Hummingbird robotics kit C) Jada answered "yes" to "Am I a technology creator?" on day 1 D) The girls' idea of a technology creator shifted toward peers and themselves E) The camp was a semester-long school course
<p class="ans"><b>Answer:</b> A, B, D. Jada went "No" → "No, I am?" → "Yeah"; the camp was 20 hours.</p>

## 3.6 Evaluation (refresher)

**P26. Which are true of qualitative evaluation (Lesson 3.6)?**
A) Think-aloud can make users more deliberate than real users would be B) Post-event protocols risk users forgetting early difficulties C) Joyner recommends asynchronous evaluation whenever possible D) Focus groups can be biased toward the most powerful personalities E) When comparing prototypes, always show them in the same order
<p class="ans"><b>Answer:</b> A, B, D. Joyner prefers <b>synchronous</b>; vary the prototype order.</p>

**P27. Which are true of when to evaluate?**
A) Formative and summative are purposes, not methods B) Summative evaluation aims to improve the interface going forward C) Empirical evaluation is typically used earlier than qualitative D) Predictive evaluation should replace qualitative evaluation when time is short E) Early evaluation tends to produce more qualitative data
<p class="ans"><b>Answer:</b> A, E. Formative = improve; empirical comes later; predictive only where you'd otherwise do no evaluation.</p>

**P28. Which are true of a within-subjects design?**
A) Each participant experiences only one treatment B) The order of treatments should be randomized C) It gets more data from a limited pool of participants D) It takes more of each participant's time E) It eliminates the need for random assignment of any kind
<p class="ans"><b>Answer:</b> B, C, D. A describes between-subjects; random order assignment is still needed.</p>

**P29. You want to know whether task success/failure rates differ between two interfaces. Which test fits?**
A) Student's t-test B) ANOVA C) Regression D) Two-sample binomial test E) Kolmogorov-Smirnov
<p class="ans"><b>Answer:</b> D. Success/fail data is binomial, so a t-test doesn't fit even if the percentages look continuous.</p>

**P30. Which are true of predictive evaluation (Lesson 3.6)?**
A) It needs no actual users B) Heuristic evaluators should start by working as a group C) Model-based evaluation can reuse GOMS models from needfinding D) Simulation-based evaluation suits big or high-stakes projects E) Cognitive walkthroughs are reliable because designers are typical novices
<p class="ans"><b>Answer:</b> A, C, D. Evaluators inspect alone; the walkthrough's weakness is that designers <i>aren't</i> novices.</p>

**P31. Which are among Joyner's 5 tips for empirical evaluation?**
A) Control what you can, document what you can't B) Vary as many variables as possible C) Work backwards from the question to the data D) Script your analyses in advance E) Pay attention to power
<p class="ans"><b>Answer:</b> A, C, D, E. The tip is to <b>limit</b> your variables.</p>

## 3.7 HCI and Agile

**P32. Per Boehm and Turner, agile development suits environments with…**
A) Low criticality B) Frequently changing requirements C) Large teams that thrive on order D) Small teams comfortable with change E) Hardware-dependent products
<p class="ans"><b>Answer:</b> A, B, D</p>

**P33. Which apps did Joyner consider good agile candidates?**
A) A smartwatch game for five-minute sessions B) A tool to visualize patient info during surgery C) A mobile news-feed aggregator D) A wearable keyboard device E) A navigation app for an electric car console
<p class="ans"><b>Answer:</b> A, C</p>

**P34. Which are true of A/B testing as described in Lesson 3.7?**
A) Statistically similar to a t-test B) Usually rolls out the new version to a small set of users first C) Requires recruiting lab participants D) Gives near-instant feedback from real usage E) Is usually used for small changes
<p class="ans"><b>Answer:</b> A, B, D, E</p>

**P35. Per Chamberlain, Sharp & Maiden, where do agile and UCD *differ*?**
A) Iterative development using feedback B) How much design documentation to produce C) Emphasis on the user's role D) Whether to have an up-front research period before coding E) Emphasis on team coherence
<p class="ans"><b>Answer:</b> B, D. A, C and E are the three similarities.</p>

**P36. Which are among Joyner's 5 tips for mitigating risk with HCI and agile?**
A) Start more traditional B) Focus on small changes C) Have HCI run one sprint ahead of developers D) Change the interface as often as possible for frequent users E) Nest design cycles
<p class="ans"><b>Answer:</b> A, B, C, E. Be careful with consistency: frequent users dislike constant change.</p>

**P37. Per Wania, Atwood & McCain, which are true?**
A) They used author cocitation analysis B) They found two main clusters, design and evaluation C) Each cluster contains both design and evaluation methods D) The map's horizontal axis runs from design to evaluation E) They found seven clusters
<p class="ans"><b>Answer:</b> A, C, E. The horizontal axis is theory ↔ application.</p>

## 3.8 Conclusion to Methods

**P38. In the audiobook-for-exercisers example (3.8), which are true?**
A) Iteration 1 used Wizard-of-Oz prototypes for voice and gesture B) Gesture was dropped partly because the technology wasn't ready on the go C) The final design was voice-only D) Post-launch data revealed people using it while driving E) Evaluation results fed the next needfinding phase
<p class="ans"><b>Answer:</b> A, B, D, E. The final design was a voice + touch hybrid.</p>

**P39. Which correctly match approach to description?**
A) Participatory design: users act only as test subjects B) Action research: carried out by the actual users while solving a real problem C) Design-based research: only the users themselves can run it D) Action research: never involves iteration E) Design-based research: common in the learning sciences
<p class="ans"><b>Answer:</b> B, E. In participatory design users join the design team; design-based research can be run by outsiders.</p>

**P40. Which describe the Aware Home (Kidd et al.)?**
A) A single shared living space for all occupants B) A Smart Floor identifying people by their footsteps C) A system for finding frequently lost objects D) Support for aging in place E) Built as a pure lab simulation with no real occupants planned
<p class="ans"><b>Answer:</b> B, C, D. It had two identical, independent floors and planned for real residents.</p>

**P41. Per Liu, Nersessian & Stasko, which are true?**
A) Cognition is treated as an emergent property of interaction B) A reductionist study of isolated minds is the best way to inform InfoVis C) DCog is presented as a complete, fully testable theory D) In their scenario the analyst operated Jigsaw alone E) Analysis tasks are seen as inherently social
<p class="ans"><b>Answer:</b> A, E. DCog is offered as a framework; the analyst directed while a developer operated Jigsaw.</p>

**P42. Per Kozubaev et al. (Spaces and Traces), which are true?**
A) Work was done with Atlanta Housing B) It used participatory design workshops C) Residents distrusted data being acted on by outsiders D) Adding smart devices reliably reduced residents' anxiety E) The housing authority may need to act as system designer, not just customer
<p class="ans"><b>Answer:</b> A, B, C, E. Smart devices amid regulation and precarity created <b>more</b> anxiety.</p>

**P43. Per Hu, Chancellor & De Choudhury (homelessness on Tumblr), which are true?**
A) Tumblr was chosen partly because pseudonymous accounts suit stigmatized disclosures B) Homeless bloggers used more first-person pronouns C) Family words were especially prominent for homeless bloggers D) "Car" appeared near many key terms for homeless bloggers E) The researchers interviewed homeless bloggers directly
<p class="ans"><b>Answer:</b> A, B, D. Family words were not prominent; interviews were suggested as future work.</p>

**P44. Per Shahmiri et al. (Serpentine), which is true?**
A) It needs a battery to sense deformation B) It works by capacitive touch sensing C) 95.7% accuracy was the user-independent result D) The study had 20 participants E) It recognizes six interactions through one cord
<p class="ans"><b>Answer:</b> E. It's self-powered (triboelectric); 95.7% was user-dependent (92.17% user-independent); 12 participants.</p>

---

*End of notes. For 2.6, 2.7 and 3.6 detail, continue in [../test1/quiz3.md](../test1/quiz3.md).*
