# CS 6750 — Quiz 3 Study Notes

> **Emphasis:** Lessons **2.5** (Design Principles & Heuristics), **2.6** (Mental Models & Representations), **2.7** (Task Analysis), **3.6** (Evaluation), plus their readings.
> **Readings:** 2.5: Norman, *HCD Considered Harmful* · 2.6: Norman, *DOET Ch. 5*; MacKenzie *3.4* & *3.8* · 2.7: West, Wong & Vera, *GOMS, DCog & Organizations* · 3.6: MacKenzie *Ch. 5*; Nielsen & Molich, *Heuristic Evaluation*; Polson et al., *Cognitive Walkthroughs*.
> ⭐ = high-yield · ⚠ = trap. **Part 1** = easy-recall (study first). **Part 2** = detailed reference.

# Part 1 — Quiz 3 Easy-Recall Guide

<div class="howto" markdown="1">

**Quiz 3 emphasizes Lessons 2.5, 2.6, 2.7 and 3.6** (+ their readings).
Read the **Big Idea**, learn the **Memory Hook**, then **cover the right column** of each Recall Check and answer out loud. Treat every multiple-choice option as its own **true/false** statement.

</div>

<div class="bigidea" markdown="1">

**The story connecting all four lessons:**
**2.5** gives the **rules of good design** → **2.6** explains what happens **inside the user's head** (mental models and errors) → **2.7** gives **formal ways to describe tasks** (GOMS, cognitive task analysis) → **3.6** shows **how to check whether a design works** (qualitative, empirical, predictive evaluation).

</div>

---

## 2.5 Design Principles (quick refresher)

<div class="hook" markdown="1">

- **Norman 6 → "Don't Always Make Fancy Coffee Cups"**: Discoverability, Affordances, Mapping, Feedback, Constraints, Consistency.
- **Constantine & Lockwood 6 → "Six Silly Vets Feed Two Rabbits"**: Structure, Simplicity, Visibility, Feedback, Tolerance, Reuse.
- **Universal Design 7 → "Every Friendly Student Perceives Tolerance, Lowers Stress"**: Equitable, Flexible, Simple, Perceptible, Tolerance, Low effort, Size and space.
- **Nielsen 10**: "show your **status**, speak **my language**, give me an **exit**, be **consistent**, **prevent** errors, let me **recognize**, be **flexible**, look **minimal**, explain **errors**, offer **help**."
- **Door story**: affordance = what it **really** does; perceived affordance = what you **think** (can be wrong); **signifier** = the "PUSH" sign.
- **4 constraints → "Please Call Some Lawyers"**: Physical, Cultural, Semantic, Logical.

</div>

| Recall check | Answer |
|---|---|
| Norman-only principle? | Affordances |
| C&L-only? Nielsen-only? | Structure; Documentation |
| UD-only? | Equity, Ease, Comfort |
| Affordance vs. mapping? | How to use it vs. what will happen |
| Equity vs. flexibility? | Same experience for all vs. many ways (complementary) |
| AI violates which two most? | Consistency, perceptibility |

---

## 2.6 Mental Models & Representations

<div class="bigidea" markdown="1">

A **mental model** is the user's **inner simulation** of how a system works. The designer is a **teacher who can't talk**, so the interface's **representations** must do the teaching. When the model is wrong or attention slips, we get **errors** (slips vs. mistakes).

</div>

<div class="hook" markdown="1">

**Memory hooks**
- **Dix's learnability principles → "Please Stop Forgetting Good Concepts"**: **P**redictability, **S**ynthesizability, **F**amiliarity, **G**eneralizability, **C**onsistency.
  - **Predictability** = see the *future* (grayed-out button).
  - **Synthesizability** = see the *past* (undo history; command-line log).
  - **Generalizability** = *across* interfaces. **Consistency (Dix)** = *within one* interface (Ctrl+X shouldn't close the app).
- **Good representations → "Explicit, Together, Trim, Natural"**: make relationships **explicit** · bring objects and relationships **together** · **exclude extraneous** details · expose **natural constraints**. (Picture **wolves & sheep**: lined up, with "wolves eat sheep" as a natural rule, and no river or boat.)
- **Slip vs. mistake:** **Slip** = "**right plan, wrong hands**." **Mistake** = "**wrong plan**."
- **Norman's error tree:**
  - **Slips (2): "Act or Forget"**: **action-based** (did the wrong thing) · **memory-lapse** (forgot to do it).
  - **Mistakes (3): "Rule, Knowledge, Memory"**: **rule-based** (*read the situation right, chose wrong*) · **knowledge-based** (*read the situation wrong*) · **memory-lapse** (*forgot to finish the plan*).
- **Learning curve**: plot **expertise vs. experience**. "Steep" technically = *good* (fast learning), so call it a **rapid** learning curve.
- **The motto: "I AM NOT MY USER"** (expert blind spot). Joyner's grilled cheese with no cheese.

</div>

**Stories to remember**
- **1989 Volvo**: the blue slider doesn't cool; the A/C's **red** zone = max cold. **2015 Leaf**: pressing **Auto doesn't turn Auto off**.
- **Hiker problem**: picture two hikers on the same day, so they **must** meet.
- **Circuit breakers**: write labels on the breakers, add a floor-plan map.
- **Analogies**: Medium = WordPress + HuffPost + Facebook. ⚠ **Users don't know where the analogy ends** (where's the retweet button?).
- **Save dialog flipped / No as default** = a **slip**. "**Revert to original file?**" with no cancel = a **mistake**.
- **Morgan texting the wrong person** = a **slip** → put the **recipient's photo on the Send button**.
- **Learned helplessness** = no **mapping between input and output**, so the user stops trying (the crying-baby analogy).

| Recall check | Answer |
|---|---|
| Two ways to match a user's model? | Act as expected; teach through design |
| Dix principle about seeing past actions? | Synthesizability |
| Dix "consistency" differs from Norman's how? | Within one interface vs. across interfaces |
| 4 traits of good representations? | Explicit relationships; objects + relationships together; no extraneous detail; natural constraints |
| Analogy downside? | Users don't know where it ends; may lock into outdated constraints |
| Two ways to speed proficiency? | Start with expertise (conventions); a rapid climb (representations, affordances) |
| Rule-based vs. knowledge-based mistake? | Right assessment, wrong decision vs. wrong assessment |
| Memory-lapse slip vs. mistake? | Forget an action vs. forget to finish the plan |
| Prevent memory-lapse errors by? | Offloading working memory to the computer |

---

## 2.7 Task Analysis

<div class="bigidea" markdown="1">

Two families: **GOMS** (the user as an **input/output processor**; observable steps; **predicts time**) and **Cognitive Task Analysis** (the user as a **thinker**; memory, attention, load). **Both suit experts better than novices.**

</div>

<div class="hook" markdown="1">

**Memory hooks**
- **GOMS = "Goals, Operators, Methods, Selection rules"**: **Goal** = *where to* · **Methods** = *routes* · **Operators** = *steps* · **Selection rules** = *which route* ("hands full → keypad").
- **GOMS family → "Vanilla, Keys, Hierarchy, Natural, Parallel"**:
  - **KLM** = **sum operator times** (simplest; 6 operator types).
  - **CMN-GOMS** = a strict **goal hierarchy** with sub-methods.
  - **NGOMSL** = **natural language**.
  - **CPM-GOMS** = **parallel** tasks.
  - (Paper: **John & Kieras 1996**.)
- **5 GOMS tips → "Small Nests Describe Costly Waste"**: focus on **small** goals · **nest** goals, not operators (**operators are atoms**) · **descriptive vs. prescriptive** · assign **costs** · trim **waste**.
- **CTA steps → "Collect, Identify, Populate, Analyze, Format"** ("Can I Please Ask First?"): **collect** preliminary knowledge → **identify** knowledge *representations* (structures) → **populate** them → **analyze and verify** (check with users) → **format** for the application.
- **Hierarchical TA = "Lego blocks"**: sub-tasks are **reusable** (checkout → PayPal). Benefits: **abstract, modularize, organize**.

</div>

| | **GOMS** | **Cognitive Task Analysis** |
|---|---|---|
| View of user | **Processor** (behaviorism) | **Predictor** (cognitivism) |
| Focus | observable goals and operators | **memory, attention, cognitive load** |
| ✓ Strength | **formal predictions** (time, efficiency); trims waste | **mental processes**; how **experts** think |
| ✗ Weakness | ignores complexity (sub-methods); **assumes experts**; no **novices or errors** | **very time-consuming**; **de-emphasizes context**; not for **novices** |

- **Security system**: keypad **beeps until disarmed** (no need to remember to disarm, but you must remember the **code**); keychain can disarm **before entering** (but you must **remember** to). Improvement: **auto-detect the keychain**.
- **Driving**: the middle tasks (monitoring route, fuel) are **invisible** (kids in the back seat don't see them), so use **think-aloud**.
- **Other frameworks**: KLM, TLM, **MHP** (processor side). **CDM** (critical **decisions**), **TKS** (**knowledge**), **CFM** (**complexity**), **ACTA / Skill-Based CTA** (gathering info). **Production systems** (AI).

| Recall check | Answer |
|---|---|
| What does S in GOMS stand for? | Selection rules (choose among methods) |
| Smallest unit in GOMS? | Operators |
| Simplest GOMS variant? | KLM: sum operator times |
| GOMS variant for parallel tasks? | CPM-GOMS |
| GOMS variant in natural language? | NGOMSL |
| CTA step 2? | Identify knowledge representations (types/structures) |
| CTA step 4 includes? | Verify with users |
| HTA strengths? | Abstraction, modularity/transfer, organization |
| Who suits GOMS and CTA best? | Experts |

---

## 3.6 Evaluation

<div class="bigidea" markdown="1">

Evaluation = **putting designs in front of users**, the foundation of UCD. **Three types: Qualitative (the why), Empirical (the proof), Predictive (no users).** Match the type to the stage of design.

</div>

<div class="hook" markdown="1">

**Memory hooks**
- **3 types → "Q-E-P: Questions, Experiments, Predictions."**
- **Terminology with Amanda's clock:**
  - **Reliable** = says "2:30" every time (**consistent**).
  - **Valid** = it really *is* 2:30 (**accurate**).
  - **Generalizable** = true for people **not in the study**.
  - **Precise** = "1:31:27" (**specific**).
- **What to evaluate → "Every Accurate Learner Must Smile"**: **E**fficiency, **A**ccuracy, **L**earnability, **M**emorability, **S**atisfaction.
- **Formative = "form-ing" (improving).** **Summative = "sum it up" (final verdict).** These are **purposes**; qualitative and empirical are **ways** to fulfil them.
- **7 design steps → "Tiny Puppies Dance, Run, Do Acrobatics, Smile"**: define the **T**ask → define **P**erformance measures (avoids confirmation bias) → **D**evelop the experiment → **R**ecruit → **D**o it → **A**nalyze → **S**ummarize to inform design.
- **Capturing sessions:**
  - **Video** = "**sees everything, hurts to watch**".
  - **Notes** = "**cheap but slow**".
  - **Logs** = "**best of both, but blind beyond the screen**".
- **Statistics: "Name → Chi; Number → t; Three+ numbers → ANOVA; Yes/No → Binomial; Number predicts number → Regression."**
- **Type I error** = **false positive** (the lottery: play 20 times and "win" once).
- **Predictive types → "Heuristic, Model, Simulation"**, plus the **cognitive walkthrough** (the most common).

</div>

**Statistical test picker (very testable)**

| Data (dependent variable) | 2 conditions | 3+ conditions |
|---|---|---|
| **Nominal** | **Chi-squared** | Chi-squared |
| **Ordinal** | **Kolmogorov-Smirnov** (or χ²) | Chi-squared |
| **Interval / Ratio** | **Student's t-test** | **ANOVA** (then pairwise t-tests) |
| **Binomial** (success/fail) | **Binomial test** (one- or two-sample) | — |
| IV is interval/ratio | **Regression** | — |

**Between vs. within subjects**

| | **Between-subjects** | **Within-subjects** |
|---|---|---|
| Each participant gets | **one** treatment | **all** treatments |
| Randomize | **who** goes in which group | the **order** of treatments |
| ✓ | no interference or transfer | **2× data**, per-person comparison |
| ✗ | needs more people | more of each person's **time**; order effects |

**Evaluation pros/cons table (very testable)**

| Advantage | Qual | Emp | Pred |
|---|:-:|:-:|:-:|
| No users needed | | | ✓ |
| **Provable** advantages | | ✓ | |
| Informs ongoing design | ✓ | | ✓ |
| Investigates thought process | ✓ | | ✓ |
| **Generalizable** conclusions | | ✓ | |
| Uses **actual participants** | ✓ | ✓ | |

**Key rules**
- **Think-aloud** changes behavior (more deliberate). **Post-event** forgets early problems. Use **think-aloud early** and **post-event later**.
- **Synchronous** sessions are preferred. **Vary the order** of prototypes. **Focus groups** are biased toward **strong personalities**.
- **5 qualitative tips → "Pilot, Feedback, Questions, What-not-How, Satisfaction".**
- **5 empirical tips → "Control, Limit, Backwards, Script, Power"**. Coase: "**torture the data long enough and nature will confess**." **Power** = the **size of difference detectable**, which depends on the **number of participants**.
- ⚠ **Predictive evaluation only where you'd otherwise do no evaluation.**
- **Heuristic evaluation**: experts evaluate **alone**. **Cognitive walkthrough**: step through tasks as a **novice**, checking **both gulfs**. Weakness: **you're the designer**.

| Recall check | Answer |
|---|---|
| Reliable but not valid example? | Amanda always says 2:30 when it's 1:30 |
| Summative goal? | Conclusively show the difference at the end |
| Step 2 of evaluation design avoids? | Confirmation bias |
| Logging can't be used with? | Paper, card, Wizard-of-Oz prototypes |
| Test for 3+ interfaces with time data? | ANOVA |
| Why not repeated pairwise t-tests? | Raises Type I (false positive) error |
| Success-rate data uses? | Binomial test (no SD for t-test) |
| Null hypothesis says? | No difference |
| Significance threshold? | p < .05 |
| Only method giving provable, generalizable results? | Empirical |
| Simulation-based evaluation researchers? | Ivory & Hearst (2001) |

---

# THE QUIZ 3 READINGS — one hook each

| Reading | **One-liner** | **Signature hooks** |
|---|---|---|
| **Norman, HCD Considered Harmful** (2.5) | Maybe **Activity-Centered Design** is better | People **adapt to tools** (clocks, violins); "**the tool *is* the way**"; **Southwest/Apple** ignore users; HCD gives **good**, vision gives **great** |
| **Norman, DOET Ch. 5** (2.6) | **"Human error" is usually bad design** | 75–95% blamed on humans; **slips (action, memory) vs. mistakes (rule, knowledge, memory)**; capture / description-similarity / mode errors; **Five Whys**; **Swiss cheese**; **poka-yoke**; **Jidoka**; checklists (two people); **paradox of automation** |
| **MacKenzie 3.4** (2.6) | Few physical analogies in HCI, so **metaphors** help | Elevator buttons; **desktop metaphor** = the first mental model; **avoid implementation models** (fax); **tooltips (Apple 1991)**; **clock and compass** metaphors |
| **MacKenzie 3.8** (2.6) | **Big errors get fixed; small ones linger** | **Cost vs. frequency**: discard-changes → **Caps Lock** → drag-scroll → **focus uncertainty**; **design-induced errors**; microstrategies |
| **West, Wong & Vera** (2.7) | **GOMS can model organizations as distributed cognitive systems** | **Satellite maneuvers**: shallow goal stacks cued by the interface; forgotten printer; **3 levels of analysis** (room / people vs. computers / individuals); **Chinese dictionary** spin-off; "any process can be an operator" |
| **MacKenzie Ch. 5** (3.6) | How to design a factorial experiment | **Signal vs. noise**; **IV/DV/control/random/confounding**; **1, 3, 7, 14, 25 effects**; **within vs. between**; **Latin squares**; **asymmetric skill transfer** (scanning keyboards); **longitudinal crossover** (LetterWise) |
| **Nielsen & Molich** (3.6) | Single evaluators are bad; **aggregate 3–5** | Individuals find **20–51%**; **9 heuristics**; **5 evaluators ≈ ⅔ of problems**; diminishing returns at **~10**; work **independently**; voice UIs hardest (low **persistence**) |
| **Polson et al., Cognitive Walkthroughs** (3.6) | Hand-simulate the user's **learning by exploration** | **Label-following**; **and-then** goals + **supergoal kill-off** (forgot ENTER); **goal vs. action problems**; **call-forwarding** example (##7); found ~50% of errors, **~75% false alarms**; tedious |

<div class="hook" markdown="1">

**Reading mnemonics**
- **Norman's 3 action slips for design → "Capture, Describe, Mode"**: counting "8, 9, 10, **Jack, Queen, King**" · shirt into the **toilet** · **Airbus −3.3**.
- **Rasmussen → "Skill, Rule, Knowledge"** (autopilot → recipe → puzzle).
- **Swiss cheese fixes → "More slices, smaller holes, alert when aligned."**
- **Two Japanese ideas**: **Jidoka** = *stop the line* (andon cord). **Poka-yoke** = *error-proof fixtures* (Shigeo Shingo).
- **Nielsen–Molich numbers: "9 heuristics, 4 experiments, 3–5 evaluators, ⅔ found."**
- **Cognitive walkthrough inputs → "Design, Task, Users, Actions."**
- **Walkthrough per-step questions → "Goals → Choose action → Goals change"**.
- **Asymmetric skill transfer**: the easy-first group did better, so **use between-subjects**.

</div>

---

# QUIZ 3 TRAP LIST

<div class="warn" markdown="1">

| Trap | Truth |
|---|---|
| "Steep learning curve = bad" | Technically **steep = fast learning = good** (Joyner says "rapid") |
| Dix *consistency* = Norman's consistency | Dix = **within one interface**; Dix **generalizability** ≈ Norman's consistency |
| Slips happen mostly to novices | **Experts make more slips**; novices make more **mistakes** |
| Confirmation dialogs prevent mistakes | They help with **slips**; **ineffective against mistakes** |
| More checkers → fewer errors | Adding checkers can **increase** error; use **two-person** checklists (one reads, one does) |
| GOMS handles novices | **No**: GOMS and CTA both suit **experts** |
| Operators can be nested | **Goals** nest; **operators are atoms** |
| Formative/summative = qualitative/empirical | They're **purposes** vs. **methods** |
| Use predictive evaluation instead of user testing | **Only where you'd otherwise do no evaluation** |
| Test 3 groups with pairwise t-tests | Raises **Type I** error, so use **ANOVA** (or χ²) first |
| t-test on success percentages | Use a **binomial test** |
| Heuristic evaluators should work together | Work **independently**, then aggregate |
| More participants is always better | Can give **significant but meaningless** results |
| Counterbalancing always works | **Asymmetric skill transfer** breaks it, so use between-subjects |
| A Latin square balances order | Only a **balanced** Latin square (**even** n); odd n → all **n!** orders |
| Interval and ratio need different tests | They're **treated the same** |
| Usability testing needs many users | **~5** users expose **~80%** of problems (MacKenzie) |

</div>

---

# PRACTICE QUESTIONS (multi-correct)

**Q1. Which are learnability principles from Dix, Finlay, Abowd & Beale?**
A) Predictability B) Synthesizability C) Familiarity D) Perceptibility E) Generalizability
<p class="ans"><b>Answer:</b> A, B, C, E (perceptibility is from the 2.5 merged list, not Dix's learnability set)</p>

**Q2. Which characterize good representations (Lesson 2.6)?**
A) Make relationships explicit B) Bring objects and relationships together C) Include every detail for completeness D) Expose natural constraints E) Exclude extraneous details
<p class="ans"><b>Answer:</b> A, B, D, E</p>

**Q3. A user knows they want to save but clicks "No" because the button order was flipped. This is…**
A) A slip B) A mistake C) Action-based D) Knowledge-based E) Caused by a correct mental model
<p class="ans"><b>Answer:</b> A, C, E</p>

**Q4. Which are true of GOMS?**
A) Operators are the smallest units B) It assumes expert users C) It predicts efficiency by assigning costs to operators D) It focuses on memory and attention E) Selection rules choose between methods
<p class="ans"><b>Answer:</b> A, B, C, E (memory and attention are CTA's focus)</p>

**Q5. Which GOMS variants are correctly described?**
A) KLM sums operator times B) CMN-GOMS uses a strict goal hierarchy C) NGOMSL is a natural-language form D) CPM-GOMS models parallel tasks E) KLM is the most complex variant
<p class="ans"><b>Answer:</b> A, B, C, D</p>

**Q6. Weaknesses of cognitive task analysis include:**
A) Very time-consuming B) May de-emphasize context C) Not well suited to novices D) Can't examine mental processes E) Only works for desktop software
<p class="ans"><b>Answer:</b> A, B, C</p>

**Q7. Amanda says "2:30" every time, but it's 1:30. Her measure is…**
A) Reliable B) Valid C) Not valid D) Precise E) Not reliable
<p class="ans"><b>Answer:</b> A, C (precision isn't the issue here; the answer is consistently wrong)</p>

**Q8. Which advantages belong only to empirical evaluation?**
A) Identifies provable advantages B) Provides generalizable conclusions C) Requires no users D) Investigates thought process E) Uses actual participants
<p class="ans"><b>Answer:</b> A, B (actual participants: qualitative too; no users: predictive)</p>

**Q9. Comparing task times across four interface designs, you should…**
A) Use a chi-squared test B) Use ANOVA C) Follow up with pairwise t-tests if significant D) Run all six pairwise t-tests first E) Watch out for Type I errors
<p class="ans"><b>Answer:</b> B, C, E</p>

**Q10. Which are pros of software logging for capturing evaluations?**
A) Automatic B) Passive C) Easily analyzable D) Works with paper prototypes E) Captures the questions participants ask
<p class="ans"><b>Answer:</b> A, B, C</p>

**Q11. Per Nielsen & Molich (1990):**
A) Individual evaluators found 20–51% of problems B) Recommend 3–5 evaluators C) Evaluators should work together from the start D) Good evaluators find all the problems poor ones find E) Diminishing returns around 10 evaluators
<p class="ans"><b>Answer:</b> A, B, E</p>

**Q12. Per Polson et al., the cognitive walkthrough…**
A) Focuses on ease of learning B) Requires a working implementation C) Uses an executable simulation D) Checks for supergoal kill-off E) Suits walk-up-and-use systems
<p class="ans"><b>Answer:</b> A, D, E</p>

**Q13. Per Norman (DOET Ch. 5), which are types of mistakes?**
A) Rule-based B) Knowledge-based C) Memory-lapse D) Capture E) Mode
<p class="ans"><b>Answer:</b> A, B, C (capture and mode errors are slips)</p>

**Q14. Per MacKenzie Ch. 5, which are true?**
A) Control variables improve internal validity B) Random variables improve external validity C) A confounding variable changes systematically with the IV D) Gender can be a within-subjects factor E) Three IVs produce 7 effects
<p class="ans"><b>Answer:</b> A, B, C, E</p>

**Q15. Which reduce errors per Norman's Swiss cheese model?**
A) Add more slices B) Make holes smaller or fewer C) Alert operators when holes line up D) Find the single root cause and punish it E) Remove all safety layers to simplify
<p class="ans"><b>Answer:</b> A, B, C</p>

**Q16. Per West, Wong & Vera, which are true?**
A) GOMS's unit of analysis is flexible B) Organizations can be treated as distributed cognitive systems C) Low-level operators are usually directly changed by social goals D) Technicians were highly reactive to interface cues E) GOMS suits every social situation, including close relationships
<p class="ans"><b>Answer:</b> A, B, D</p>



# Part 2 — Quiz 3 Detailed Notes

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
## 2.6 Mental Models and Representations

### Mental models ⭐⭐
- **Mental model** = a person's **understanding of how something in the real world works** (processes, relationships, connections). We **simulate** it to make **predictions** (you know a basketball will bounce back before you see it).
- When reality doesn't match our model we feel **uncomfortable** (or curious). Repeated mismatch leads to **frustration** ("I'll never understand").
- **Two ways to make users' models match the system:**
  1. Design systems that **act the way people already expect** them to act.
  2. Design systems that, **by their very nature, teach people** how they'll act.
- **Mental models and education** ⭐: the designer plays the role of an **educator**. Your goal is to **teach users how the system works through the design of the interface**, but without being able to explain things directly (users don't read docs or watch tutorials). **Representations** do the teaching: good representations **show the user exactly how the system works**.
- **Car climate control example:**
  - **1989 Volvo**: sliding temperature to **blue doesn't cool** (it just disables heat); you must turn the A/C dial to its **red** area for **maximum cold**. Heat and A/C can both be on with no fan. Colors **don't correct** the mental model.
  - **2015 Nissan Leaf**: better (one fan dial, one temperature dial), but **pressing Auto doesn't turn Auto off**; the only way off is changing the circulation mode. It still allows A/C + heat at once, which should be **constrained**.

### 5 Tips: Learnability principles (Dix, Finlay, Abowd & Beale, *Human-Computer Interaction*) ⭐⭐
1. **Predictability**: can the user **predict what an action will do**? (A **grayed-out button** predicts that clicking does nothing.)
2. **Synthesizability**: can the user see **the sequence of actions that led to the current state**? (The **undo-menu history**; **command lines are good at this** because they show a log of commands.)
3. **Familiarity**: leverage actions familiar from **real-world experience**; **similar to Norman's affordances** (use **red/green** for bad/good, not blue/yellow).
4. **Generalizability**: knowledge of **one interface should generalize to others**; **similar to Norman's consistency** (save, copy, paste work the same as elsewhere).
5. **Consistency**: ⚠ **slightly different from Norman's consistency**: **similar tasks *within a single interface* should behave the same** (Ctrl+X shouldn't cut text when text is selected but **close the app** when nothing is selected).
- ⚠ Trap: **Generalizability = across interfaces** (≈ Norman's consistency). **Consistency (Dix) = within one interface.**

### Representations ⭐⭐
- **Representation** = **the most powerful tool** to give users effective mental models: **we choose how things are visualized**, so we shape the mental model.
- **Assembly instructions**:
  - The **cat tree**: a **poor** representation; it doesn't map to the physical pieces (a pillar shown in front, but its screw hole shown at the back).
  - The **office hutch**: **good**; a perfect mapping, and it even showed an **unused screw hole** so you understand the mapping. **Arrows** show the direction of movement.

**Representations for problem solving** ⭐⭐
- **A good representation makes the solution self-evident.**
- **Hiker problem**: up the mountain 7 AM–7 PM on day 1, down 7 AM–7 PM on day 2. Was he ever at the same point at the same time? Re-represent the **two days at the same time** (two hikers): they **must pass each other**, so **yes**.
- **Circles and squares problem** (≈ **missionaries and cannibals**): 3 circles + 3 squares; move 2 at a time; moves alternate (starting right); squares can't outnumber circles unless there are no circles. Improving the representation step by step:
  1. **Audio is a poor representation of complex problems** → **write it down** (rules no longer held in memory).
  2. **Visualize** the shapes and moves.
  3. **Line them up** for easy comparison.
  4. **Wolves and sheep** make the arbitrary rule **self-evident** (wolves eat sheep when they outnumber them; no sheep, nothing to eat).
  5. Show the **states and the transitions between them** (finite legal next states; notice **revisited states** and avoid going in circles).
  - "Guards and prisoners" is worse (you must remember that prisoners inexplicably won't flee). The original "**cannibals and missionaries**" is more logical but dark.

**Characteristics of good representations** ⭐⭐ (memorize all 4)
1. **Make relationships explicit** (lined up, so it's easy to see there are more sheep than wolves).
2. **Bring objects and relationships together** (wolves and sheep make "sheep must outnumber wolves" salient).
3. **Exclude extraneous details** (the river and boat are irrelevant, so leave them out).
4. **Expose natural constraints** (wolves eating sheep is a natural rule, rather than an arbitrary one).

- **Circuit-breaker design challenge**: a list on the left must be mapped to breakers on the right. Fixes: **write labels on the breakers themselves**; add a **floor plan with breaker numbers**; (extreme) lay out breakers **like the floor plan**, or put breakers **in the rooms**. Stick to what you can control without re-manufacturing the device.

**Representations in interfaces** ⭐
- Designing representations of the **current state of the system** is **one of the most common tasks** of an interface designer.
- **Google Calendar (week view)**: **space represents time** (you feel durations), and **conflicts** are easy to spot. A month view loses the structure and pace of the day.
- **PowerPoint animation pane**: numbers = concurrency, icons = trigger and type; the **PC version shows a timeline**.
- **Scroll bars** represent your relative position; **highlight rectangles** represent the selection.
- "All these representations help **your mental model match the real state of the system**." Good representations can make tasks **trivial or even invisible**.

### Metaphors & analogies ⭐⭐
- **Ground your interface in something users already know.** The **Wall Street Journal website** is analogous to the **print edition** (headlines, grids, text).
- Describing **Slack**: "it's a chat app" (barely an analogy). Describing **Medium**: like a blog (**WordPress**) + a publisher (newspapers, **Huffington Post**) + a news feed (**Facebook/Twitter**).
- ⚠ **Downside: users don't know where the analogy ends.** Medium compared to Facebook → "where's the share or retweet button?"; compared to WordPress → "where are the comments?" Watch for the **misconceptions** analogies introduce.
- **Exploring HCI**: the **phone on-screen keyboard** is an analogy to the physical keyboard, so it's **learnable but probably not optimal**. ⭐ **Analogies make interfaces more learnable, but may restrict them to outdated requirements or constraints.**

### Design principles revisited ⭐
- Reasoning **by analogy** to past interfaces or **metaphors** to the real world is why **consistency** matters.
- "The interface should **teach** how it works" echoes **affordances** (the way it looks tells you how it's used).
- Representations **map the interface to the task**. A good representation lets users **predict the outcomes of actions** (the **mapping** between actions and outcomes).

### New functionality meets old interfaces ⭐
- Why design technology if it offers nothing new? But **genuinely new** functionality has **no analogies, expectations or prior experience** to lean on (how do you tell someone used to controlling their own thermostat that they **don't need to anymore**?). Leverage analogies where possible, but eventually they **break down** and you must **teach the unique elements**.

### Learning curves ⭐⭐
- A **learning curve plots expertise (y) against experience (x)**. The goal is to get above the **proficiency line**.
- ⚠ **"Steep" technically means good** (expertise grows fast with little experience), but people use "steep" to mean *hard* (like climbing a mountain). So **"steep" is a poor representation**; Joyner says "**rapid learning curve**" instead. Harder interfaces have **slower** learning curves.
- **Two ways to reach proficiency faster:**
  1. **Start users with initial expertise** via **consistency with conventions and familiar analogies** (the **hamburger menu ☰** icon).
  2. Make the climb **rapid** via **representations and affordances** that are immediately understood.

### User error: slips & mistakes ⭐⭐⭐ (very testable)
- "**There's really no such thing as user error**": any user error is a **failure of the interface** to guide the user.
- **Slip** = the user has the **right mental model** but **does the wrong thing anyway**. (Save dialog with **Yes/No order flipped**, or **No selected by default** so pressing Enter discards.)
- **Mistake** = the user has the **wrong mental model** and does the wrong thing **as a result**. (A "**Revert to original file?**" prompt: backwards terminology, and **no Cancel button**.)
- **Types of slips (Norman)**:
  - **Action-based slip** = **performs the wrong action**, or the right action **on the wrong object** (click No meaning Yes; right-click vs. left-click).
  - **Memory-lapse slip** = **forgets to do something** they knew to do (forgetting to start the microwave timer). The **save-on-close dialog exists to prevent a memory-lapse slip**.
- **Types of mistakes (Norman)**:
  - **Rule-based mistake** = **correctly assesses the state** of the world but **makes the wrong decision** (knew they wanted to save, but didn't realize "No" saves).
  - **Knowledge-based mistake** = **incorrectly assesses the state** of the world in the first place (thought they'd made no changes).
  - **Memory-lapse mistake** = **forgets to fully execute a plan** (shuts down the computer and never answers the dialog).
- **Prevention**:
  - **Routine errors**: **consistent practices** (dialogs designed the way users expect).
  - **Memory-lapse errors**: **offload working-memory demands** to the computer.
  - **Rule- and knowledge-based errors**: **good representations** for correct mental models.
  - Always: the **tolerance principle**, so the repercussions are never too bad.
- **Morgan texts the wrong person** (the app opens the last conversation): a **slip** (action-based or memory-lapse). Fix: show **the recipient's picture on the Send button**. This is no more complex, but she must acknowledge who she's messaging.
- ⭐ **User errors are powerful places to start improving an interface**: they show weaknesses in the user's model or places where the system fails to capture a correct model.

### Learned helplessness ⭐⭐
- The feedback cycle relies on a **relationship between input and output**; users **learn from output what they should have input**.
- When that cycle **breaks** (acting over and over with **no helpful output**, or no sign the computer is even receiving input), **learned helplessness** sets in: the user learns there's **no mapping between input and output**, believes nothing they do will work, and **stops trying**.
- In **education**, students who never succeed become **resistant to being taught**. **Parenting** example: an inconsolable crying child. "Imagine you are the user and the interface is your screaming child." What feedback would you need?

### Expert blind spot ⭐⭐
- Designers are usually **experts** in the domain, so they do parts of the task **subconsciously** and **forget to explain things or assume they're obvious** (a pro basketball player's hand placement).
- Designing is **teaching without talking**, so don't assume users are experts.
- ⭐ "**I am not my user**": "the motto of all of HCI." (Joyner: write it on a Post-it, inside your glasses, make it your ringtone.)
- **Cooking reflection**: recipes written for experts. "Medium saucepan?", "a **splash** of water?", "pulse to combine", "cook until **golden brown**". Joyner forgot the cheese in a grilled cheese and made toast.

---
## 2.7 Task Analysis

- HCI looks at **the tasks users perform now** and restructures them to be more efficient. "**The task is at the heart of the exercise.**"
- **Two families of methods** for formally articulating tasks ⭐⭐:
  1. **Human information processor models** (especially **GOMS**): focus on **input to and output from** the user, similar to the **processor** view of the user.
  2. **Cognitive task analysis**: **get inside the user's head**, similar to the **predictor** view of the user.

### GOMS model ⭐⭐⭐
- A **human information processor model** (it builds on the processor view). Its name comes from **four sets of information** about a task:
  - **G = Goals**: what the user wants to accomplish in the system.
  - **O = Operators**: the actions the user can perform.
  - **M = Methods**: the ways (sequences of operators) to achieve goals.
  - **S = Selection rules**: how the user **chooses among competing methods**.
- Visualized: **initial situation** (+ goal) → **selection rules** choose a **method** → execute its **operators** → **goal achieved**.
- **Examples**:
  - **Communicating with a coworker**: methods = email, walk over, call, chat. Selection rules: **time-sensitive → in person or phone**; **complex and detailed → email**; **casual → chat or text**.
  - **Navigation**: methods = scenic route, highway, surface streets. Rules: **rush hour → surface streets**; **not time-sensitive → scenic**.
  - **Security system (Morgan)**: methods = **keypad** vs. **keychain**. Rule: **hands full → keypad** (get inside and put things down); hands free → keychain. There are **many valid GOMS models** of the same task depending on your focus.

### Strengths & weaknesses of GOMS ⭐⭐
- ✗ **Doesn't automatically address complexity**: many methods and **sub-methods** get left out (take public transport? work from home? which car?). Augmented versions handle this (**CMN-GOMS, NGOMSL**).
- ✗ **Assumes the user already has the methods in mind**, so **assumes an expert**. **Poor for novices and user errors** (driving somewhere unfamiliar, you don't even know the methods).
- ✓ **Formalizes interaction into steps that support predictions**: measure **how long each operator takes** → predict **efficiency**. (Add an operator "pull keys from pocket": the keychain may be faster for some users, but the **keypad wins if you're holding bags or a baby**.) This focuses improvements.

### Paper spotlight: John & Kieras (1996), "The GOMS Family of User Interface Analysis Techniques: Comparison and Contrast" ⭐⭐
- Four variants that share goals, operators, methods and selection rules but add different elements:
  1. **Vanilla GOMS** (as above).
  2. **KLM (Keystroke-Level Model)**: the **simplest**. Specify the **operators and their execution times and sum them** to estimate the complexity of an interaction. Proposes **six types of operators** (new ones are needed for touchscreens etc.).
  3. **CMN-GOMS**: an extension with **sub-methods and conditions in a strict goal hierarchy**; very **low-level** goals (move text, delete phrase). Used to find **complexity that can be cut** (modeling action time + number of interactions).
  4. **NGOMSL (Natural GOMS Language)**: a **natural-language form** of GOMS that **lends itself to human interpretation**. The example showed the model revealing where **working memory is overly taxed**.
- Key point: all these models help **focus on places where we ask too much of the user**.

### 5 Tips: Developing GOMS models ⭐⭐
1. **Focus on small goals** (moment-to-moment, like navigating to the end of a document), then abstract up.
2. **Nest goals, not operators.** Goals can nest (navigate → change lanes, plot route). ⭐ **Operators are the smallest atoms** and don't break down further; they're the actual actions performed.
3. **Differentiate descriptive vs. prescriptive**: a model of **what people do** vs. **what you want them to do**. Don't assume they'll actually do what the model prescribes.
4. **Assign costs to operators** (usually **time**, but it could be another cost) so you can **predict how long methods take**.
5. **Use GOMS to trim waste**: find where an **unnecessary number of operators** is required and simplify.

### GOMS → Cognitive Task Analysis ⭐
- GOMS assumes the human is an **input-output machine** and distills reasoning into explicit goals and methods. Joyner (and others) argue **human reasoning is too nuanced** for that, which motivates **cognitive task analysis**, with a much higher emphasis on **memory, attention and cognitive load** → the **predictor view**.
- **Reflection**: this mirrors the old **behaviorism (observable) vs. cognitivism (inside the mind)** debate. Joyner prefers cognition-focused methods, **but both have value**: GOMS forces us to **clearly identify user goals and the sequence of actions**, and "the user experience is born out of individual operators."

### Cognitive Task Analysis (CTA) ⭐⭐⭐
- **Not a single method** but a **type of method**. It's concerned with the **underlying thought processes**: "**not just what we can see but specifically what we can't see**."
- **Common sequence of steps** (memorize):
  1. **Collect preliminary knowledge**: gain familiarity, e.g. **observe** (watch someone drive with a GPS). You don't need to become an expert.
  2. **Identify knowledge representations**: the **types or structures** of knowledge needed (a **sequence of steps in order**? a **checklist in any order**? a **web of knowledge**?). Not yet the actual knowledge. Navigation = an ordered sequence of actions + things to monitor.
  3. **Populate the knowledge representations**: what the user **actually knows** (start the GPS, enter an address, obey turns, monitor traffic and speed): specific actions, knowledge needed, **interruptions**, **equipment**, **sensory experience**. Done with **focused knowledge elicitation methods** (including revealing things users aren't aware of).
  4. **Analyze and verify the data**: **confirm with the users** that your understanding is right (you might infer the wrong reason), then **formalize** it into structures comparable across data-gathering methods.
  5. **Format the results for the intended application**: models useful for interface design showing what the user was **thinking, feeling, remembering** at each point.
- Driving model: the **middle tasks are highly cognitive, not observable** (monitoring route progress, fuel). **Kids in the back seat** don't realize the driver's cognitive load. So use **think-aloud** to get at the cognitive elements.

### Hierarchical Task Analysis (HTA) ⭐⭐
- Large tasks are **composed of many smaller sub-tasks** (driving → checking cars around you, time to the next turn). Sub-tasks can be **reused in other contexts** (route monitoring when running, biking, as a passenger; traffic monitoring by **autonomous vehicles**).
- **Online shopping example**: many tasks are general to any website. **Cart and checkout are analogies** to physical stores. The **checkout sub-task** is so well-defined that we can reuse **existing tools** (payment widgets, **PayPal**), which lets designers focus on what makes their site **unique**.
- **Strengths of the hierarchy** ⭐:
  1. **Abstracts out unnecessary details** for a given level of abstraction.
  2. **Modularizes** designs and principles so they **transfer between tasks and contexts**.
  3. **Organizes** the CTA so it's easier to understand and reason over.
- Real models have **several levels of abstraction, states, and annotations** (what the user must keep in mind, how they feel).
- **Security system (CTA view)**: some steps can be done in **different orders**. **Keypad**: the alarm **beeps until disarmed** (no need to remember to disarm), but you **must remember the code**. **Keychain**: you can disarm **before entering**, but you must **remember** to. Improvement idea: why press anything? **Detect the keychain in your pocket automatically.**

### CTA strengths & weaknesses ⭐⭐
- ✓ **Emphasizes mental processes** (inside the user's head), so it's **better at understanding how experts think and work**.
- ✓ Information is **formal enough** for interface design and comparing alternatives.
- ✗ **Incredibly time-consuming** (many experts, long interviews, systematic analysis).
- ✗ **Risks de-emphasizing context**: physical capabilities, **interactions among people and artifacts** (→ distributed cognition).
- ✗ **Not well suited to novices** (like GOMS): it suits **experts** with strong models who understand their own thought processes.
- ⚠ **Both GOMS and CTA suit experts better than novices.**

### Other task analysis frameworks ⭐
- **Information processor side**: **KLM, TLM, MHP** (Model Human Processor), which capture even **finer-grained actions** for speed estimates. More GOMS extensions: **CPM-GOMS** = **parallel tasks**; **NGOMSL** = **natural language**.
- **Cognitive side**:
  - **CDM** = where **critical decisions** occur.
  - **TKS** = the **nature of humans' knowledge**.
  - **CFM** = **complexity**.
  - **ACTA** (Applied CTA) and **Skill-Based CTA** = ways to **gather information** for a cognitive model.
- **Production systems** (from **AI**) model cognitive systems too and can **prescribe rules** for users.
- Exploring HCI: ed tech tasks (learning a problem type) vs. technology tasks (VR sculpting). Do they suit GOMS or CTA/HTA?

---
## 3.6 Evaluation

- **Evaluation** = putting what we designed **in front of users to get feedback**: the **heart of user-centered design** ("evaluation is a **foundation** of UCD").
- The evaluation method should **match the stage of design**:
  - **early** = **qualitative** (likes and dislikes, readable, understandable);
  - **middle** = **usability** (workload, intuitive, learnable);
  - **end** = **quantitative** (did task time change? did sales increase?);
  - along the way, **predict** results to iterate faster.

### Three types of evaluation ⭐⭐⭐
| Type | What | Notes |
|---|---|---|
| **Qualitative** | qualitative feedback: likes, dislikes, easy, hard | methods are **similar or identical to needfinding** methods |
| **Empirical** | **controlled experiments**, **quantitative** results | needs **many more participants**; address the big qualitative issues **first** |
| **Predictive** | **evaluation without users** | not ideal in UCD, but **fast and cheap** for day-to-day evaluation |

### Evaluation terminology ⭐⭐⭐ (Amanda and the time)
- **Reliability** = whether an assessment is **consistent over time** (Amanda says "2:30" every time she's asked). Needed, or conclusions are random.
- **Validity** = how **accurately** an assessment **measures reality** (Amanda consistently says 2:30 but it's really 1:30, so **reliable but not valid**).
- **Generalizability** = the extent to which **lessons apply to broader audiences** (usability-study **volunteers may differ** from regular users). Closely connected to validity.
- **Precision** = how **specific** an assessment is ("1:30" vs. "1:31" vs. "1:31:27"). Saying 1:30 isn't *wrong*, just **less precise**.
- Cheat questions:
  - **Same results if repeated?** → reliability.
  - **Captures the real phenomenon?** → validity.
  - **Applies to people not in the study?** → generalizability.
  - **How specific?** → precision.

### 5 Tips: What to evaluate ⭐⭐ (Define what you're evaluating, or you bottom out in a vague "do users like it?")
1. **Efficiency**: **how long** tasks take (fewer actions or less time), via predictive models or timing users. A **narrow** picture of usability.
2. **Accuracy**: **how many errors** users commit (usually empirical, but can be qualitative). ⚠ Efficiency and accuracy both examine the narrow setting of an **expert user**.
3. **Learnability**: define a standard of expertise; **how long until the user reaches it**?
4. **Memorability**: the ability to **remember how to use it over time** (come back after a week). Ideally learn once.
5. **Satisfaction**: must be **operationalized** (enjoyment, cognitive load). To avoid **social desirability bias**, measure it creatively, e.g. **how many participants actually download the app afterwards**.
- ⭐ Clearly articulate **at the start**: **what you're evaluating**, **what data you'll gather**, and **what analysis you'll use**. These must match your research questions.

### Evaluation timeline ⭐⭐
- **Formative evaluation** = evaluation with the intention of **improving the interface going forward** (most of the design process).
- **Summative evaluation** = evaluation to **conclusively say at the end what the difference was** (demonstrate the new interface is better). "**Hopefully we never do summative**", since we always want to keep improving, but sometimes you must demonstrate a clear quantitative difference.
- ⚠ **Formative and summative are *purposes*; qualitative and empirical are *ways to fulfil* those purposes.**
  - Early → **qualitative** (interpretive, informal; improve or understand).
  - Late → **empirical** (controlled, formal; demonstrate or assess change).
  - **Predictive is like qualitative** in role (it informs revisions).
- Early = more **qualitative data**; late = more **quantitative data**. Qualitative data is **always** useful; quantitative data needs **rigorous** evaluations.
- **Where:** early, low-fidelity tests happen in a **lab** (explain the rationale, get feedback, **focus on the interface**); later, **field testing** with working prototypes in real life (**the interface in context**). ⚠ But think about context early too (a nav app that works in the lab but **needs too much cognitive load while driving**). These aren't hard rules.

### Evaluation design: 7 steps ⭐⭐⭐ (the same for all three types)
1. **Define the task** (small, like posting a status; or large; with context and constraints like taking notes while running).
2. **Define performance measures** (qualitative: spoken or written feedback; quantitative: efficiency, mistakes). ⭐ This **helps avoid confirmation bias**.
3. **Develop the experiment** (think-aloud or survey? what to measure, control, vary? Are the measures **reliable and valid**? Are the participants **generalizable**?).
4. **Recruit participants** (ethically; aware of their rights; willing).
5. **Do the experiment.**
6. **Analyze the data**: **stay close to what you outlined initially**; be impartial. For unexpected positive findings, run a **follow-up experiment**.
7. **Summarize the data in a way that informs the ongoing design process** (what worked, what to improve). The results feed back into the **design life cycle**.

### Qualitative evaluation ⭐⭐
- Questions: what did you like or dislike? What were you thinking? What was your goal for that action? Methods = **interviews, think-aloud, focus groups, surveys, post-event protocols** (the same as needfinding).
- **Design questions**:
  1. **Prior experience or live demonstration?** Asking about an interface users **already use** is really **needfinding**; evaluation usually means a **live demo** of a new prototype.
  2. **Synchronous or asynchronous?** Synchronous = you **watch live** (you see more and can interrupt to ask). Asynchronous = easier, scales to large populations. ⭐ **Joyner recommends synchronous whenever possible**; async is better than nothing.
  3. **How many prototypes?** If more than one, **vary the order** (otherwise familiarity with the problem domain biases comparisons; an old-first order makes the new one look better).
  4. **When to get feedback: think-aloud vs. post-event protocol** ⭐.
     - **Think-aloud**: users explain while using. ✗ It **changes how they use it** (more **deliberative**, thoughtful, less intuitive), so they figure things out that real users wouldn't.
     - **Post-event**: feedback **only at the end**. ✗ They **forget early difficulties**.
     - → Use a **mix**: Joyner suggests **think-aloud earlier** and **post-event more as summative** later. Users are **bad at explaining why** they like or did something, so take feedback with a **grain of salt**.
  5. **Individuals or groups?** **Focus groups** let people build on each other's ideas but are **biased toward the most powerful personalities**. **Individual** interviews and surveys avoid outside bias but have a single source.

### Capturing qualitative evaluation ⭐⭐⭐ (pros/cons table)
| Method | Pros | Cons |
|---|---|---|
| **Video recording** | **automated, comprehensive, passive** (you focus on running the session) | **intrusive** (people dislike being taped), **hard to analyze** (watch every minute, several times; Joyner's **200 hours** cost him an extra year), **screenless** (hard to capture on-screen actions) |
| **Note-taking** | **cheap, non-intrusive** (capture only what you choose), **analyzable** (read an hour's notes in minutes) | **slow** (can't keep up), **manual** (gets in the way of running the session, so **use two people**: one runs, one takes notes), **limited** (misses motions and hesitation) |
| **Software logging** | **automatic and passive** (like video) + **analyzable** (like notes): "the best of both worlds" | **very limited** (only what's expressed in the software; not the questions participants ask), **narrow** (only on-screen actions; hesitation is ambiguous), **tech-sensitive** (needs a **working prototype**, so **no paper, card or Wizard-of-Oz**) |
- ⭐ **Think about the analysis you want to do *before* deciding how to capture.** Novices tend to capture everything.

### 5 Tips: Qualitative evaluation ⭐⭐
1. **Run pilot studies** (with friends, family or co-workers; recruiting is hard, so iron out the kinks).
2. **Focus on feedback.** Don't spend time **teaching or defending** the design to the user; the goal is feedback for the next design.
3. **Use questions when users get stuck** (learn *why*; questions can also guide them without seeming instructional).
4. **Tell users *what* to do, but not *how*** (if they do it differently, that informs the next design).
5. **Capture satisfaction** (don't just check whether they *can* use it; ask whether they *like* it).

### Empirical evaluation ⭐⭐
- Evaluate something **formal, usually numeric** (which button layout leads to more purchases; which gestures are most efficient; counting errors; summarizing surveys). The goal is a **verifiable and conclusive** result.
- **Industry**: compare designs, demonstrate improvement. **Research**: build **theories** (e.g. gestures have a tougher learning curve than voice; audio is as usable as visual).
- **Most empirical evaluations are comparisons.** The biggest benefit is **objective comparison**: "how can we show there's a difference between these designs?"

### Designing empirical evaluations ⭐⭐⭐
- **Treatments** = the **conditions** being compared (interfaces, designs, colors).
- ⚠ **Only vary the thing you're testing.** Orange **circle** vs. teal **triangle** means you can't conclude anything about orange vs. teal. Subtle confounds: one layout **loads faster** or has **prettier images**.
- **Between-subjects design**: each participant experiences **only one treatment**; split participants **randomly** into groups and compare **group vs. group**.
- **Within-subjects design**: each participant experiences **all treatments**; **randomly assign the order** (order is a lurking variable).
  - ✓ **Twice as much data** with a limited pool (16 per interface instead of 8).
  - ✓ **Within-participant comparisons** (subtle effects, individual strengths).
  - ✗ **More of each subject's time** (a problem if treatments are long).
- **Random assignment** ⭐ **controls for other biases and lurking variables** (all the smartest or all the women in one group; running the first 8 on setup A and the next 8 on setup B means the punctual people cluster, or you got better at administering).

### Hypothesis testing ⭐⭐⭐
- Example: lane-departure alert color, **orange vs. green**, reaction times (between-subjects). Averages differ slightly, but the difference **could be random chance**.
- **Null hypothesis** = **no difference** (the treatments are equal); it's accepted unless the data support the alternative. **Alternative hypothesis** = there **is** a difference.
- **Accept the alternative if there's less than a 5% chance (p < .05)** that the difference arose by chance → **statistically significant**.
- "Assume things are the same and see if the data are sufficient to prove they're different."

### Which statistical test? ⭐⭐⭐ (know *when*, not *how*)
| Dependent variable (data type) | 2 treatments (categorical IV) | 3+ treatments |
|---|---|---|
| **Nominal** | **Chi-squared (χ²)**: is the **distribution across buckets** the same? (e.g. distribution of **majors** in online vs. traditional sections) | **Chi-squared** (then follow-up pairwise tests) |
| **Ordinal** | **Kolmogorov-Smirnov** (like χ² but **sensitive to the categories being ordered**); χ² also OK (it treats categories as independent); a **median test**; or (not ideal) average the 1–5 codes | **Chi-squared** |
| **Interval / Ratio** (treated the same) | **Student's t-test**: compares **averages** using **standard deviation** | **ANOVA** (one-way: 3+ groups; **two-way**: two IVs, e.g. class format × class standing) |
| **Binomial** (success/fail) | **Two-sample binomial test** | (not covered) |
| IV is **interval/ratio** (e.g. GPA → grade) | **Regression** (linear, logistic, polynomial): describe **how well** they fit | — |

- **χ² null**: distributions are equal. **t-test null**: outcomes are equal. **Regression null**: the variables are **unrelated**.
- **t-test detail**: example **10.2 vs. 9.9** probably isn't significant given large SDs. ⭐ "**The bigger the standard deviation, the bigger the difference needs to be.**" t-tests assume a **normal** (bell-curve) distribution; otherwise use **Mann-Whitney-Wilcoxon** or **Kruskal-Wallis**.
- **Interval and ratio data are never treated differently** in tests (the zero point doesn't matter).
- ⚠ **Repeated (pairwise) testing** of 3+ groups raises the chance of a **Type I error = false positive** (falsely rejecting the null: concluding a difference that isn't there). The **lottery analogy**: 1-in-20 odds played 20 times means you'll "win" once. ✓ Instead, run **one overall test** (χ² or ANOVA). These say **whether** a difference exists but **not where**, so **follow up with pairwise tests** (pairwise t-tests after ANOVA) only if the overall test is significant.
- **Binomial data** = **two possible outcomes** (coin flip; task success or failure). ⚠ It looks continuous ("94.9% vs. 92.1% success"), but **a t-test doesn't work** because each observation is 0/1 (no meaningful standard deviation), so use a **binomial test**.
  - **Two-sample binomial test**: compare two sets of trials' success ratios.
  - **One-sample binomial test**: compare one set to an **arbitrary number** (is a coin unbalanced? compare to 50%).
- "**A chi-squared test, a t-test, and the occasional ANOVA will probably last you your entire career.**"

### 5 Tips: Empirical evaluation ⭐⭐
1. **Control what you can, document what you can't** (make treatments as identical as possible; report systematic differences).
2. **Limit your variables** (vary only 1–2 things, monitor a handful; varying many leads to noisy data and **false conclusions**).
3. **Work backwards** in designing the experiment: **question → analysis → data to gather** (not "gather data, figure it out later").
4. **Script your analyses in advance.** **Ronald Coase**: "**If you torture the data long enough, nature will always confess.**" Don't reanalyze until you get the result you want.
5. **Pay attention to power.** **Power** = **the size of the difference a test can detect**; it depends mostly on **the number of participants** (small effects need many participants; big effects need fewer).

### Predictive evaluation ⭐⭐⭐
- **Evaluation without actual users.** Not ideal in UCD, but **efficient and accessible**, good for **rapid feedback**, and it **keeps the user in mind**.
- ⚠ "**Predictive evaluation shouldn't be used where we could be doing qualitative or empirical evaluation. It should only be used where we wouldn't otherwise be doing any evaluation.**" It's **better than nothing**.

**Types of predictive evaluation** ⭐⭐
1. **Heuristic evaluation**: hand the interface and **guidelines/heuristics** to **a few experts**. ⭐ **Each evaluator inspects the interface *alone*** and identifies **violations of heuristics** (you may sit with them, or they write a report).
2. **Model-based evaluation**: take the **models from needfinding** (e.g. **GOMS**) and **trace through them with the new interface**; compare side by side (**keypad vs. keychain** efficiency). Also use **user profiles**: does the design rely on **high motivation**? If it needs users to be driven or hold more in working memory, **low-motivation users** (e.g. doing purchases for work) will fail.
3. **Simulation-based evaluation**: the extreme of model-based. Build an **AI agent that interacts with the interface like a human**. **Melody Ivory & Marti Hearst (2001)**: "The State of the Art in Automating Usability Evaluation of User Interfaces." More human-like models from Germany's Human-Centered Design Group. Worth it for **big long-term projects (Facebook)** or **high stakes (air traffic control)**, where you can run it hundreds of thousands of times.

### Cognitive walkthroughs ⭐⭐⭐ (the most common predictive evaluation)
- **Step through the process of interacting with the interface**, mentally simulating at each stage what the user **sees, thinks and does**.
- Start by constructing **specific tasks** that can be completed within the prototype; take a goal; **imagine yourself as a novice user** ("will they know what to do?").
- At every step, check both **gulfs**:
  - **Execution**: is the right action **sufficiently obvious**? Is the **response the one the user would expect**?
  - **Evaluation**: does the feedback **show what happened**? Does it **confirm the user chose the right action**?
- ⚠ **Weakness: we're the designers**, so the design seems fine to us. It works only if you can **put yourself in the novice's shoes**.
- Example (audiobook card prototype, "leave a note while listening"): found **insufficient feedback when a note is finished** (playback just resumes), and the need for a **cancel option** with feedback on whether the note was **saved or canceled**.

### Evaluating prototypes (Morgan audiobook)
- At any stage you could run **qualitative** evaluation (how easy, enjoyment, thought process) **or quantitative** evaluation (with the card prototype, **time to decide** and **error counts**; with Wizard of Oz, **call out commands** and time them). Between sessions, use **predictive** evaluation to keep her in mind.
- Goal: **apply multiple evaluation techniques to constantly center designs around the user.**

### Evaluation pros & cons exercise ⭐⭐⭐ (very likely MCQ)
| Advantage | Qualitative | Empirical | Predictive |
|---|:-:|:-:|:-:|
| **Does not require any actual users** | | | ✓ (the only one; its biggest strength *and* weakness) |
| **Identifies provable advantages** | | ✓ (the only one: numeric) | |
| **Informs ongoing design decisions** | ✓ | (usually late; eventually could) | ✓ |
| **Investigates participants' thought process** | ✓ | ✗ (performance only) | ✓ (experts **simulate** it at lower cost) |
| **Provides generalizable conclusions** | | ✓ (the only one) | |
| **Draws conclusions from actual participants** | ✓ | ✓ | |

### Exploring HCI: evaluation
- **Healthcare/education**: start with experts **outside the real context** (doctors, nurses, patients). Education may test with real users early; **healthcare's stakes are high**, so only use real users when you're **certain of effectiveness and reliability**.
- **VR**: most users are new to VR. **Is the learning curve acceptable?** Do difficulties come from **your interface or the inherent VR learning curve**?

---
# Quiz 3 Readings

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

## R2.6a — Norman, *The Design of Everyday Things*, Ch. 5: "Human Error? No, Bad Design" ⭐⭐⭐

**Main idea:** **75–95% of industrial accidents** are blamed on "human error". When the number is that high, **it's a design problem**. Classify errors (**slips vs. mistakes**), find **root causes** (not culprits), and **design for error**.

### Why error happens ⭐
- If only 1–5% of accidents were human error, Norman might blame people. At 75–95%, **another underlying factor** must exist.
- We **redesign** bridges and circuits after failures, but for people we **blame and punish** ("blame and train"), and the same error recurs. "**Physical limitations are well understood by designers; mental limitations are greatly misunderstood.**"
- Causes:
  - tasks that require **unnatural behavior** (alert for hours, precise control, multitasking);
  - **interruptions** (designs assume full attention and make resuming hard);
  - and the worst culprit: **attitudes toward error**.
- **Root cause analysis** should continue **past the human error**: *why* did the person err? Two flaws in practice: (1) most accidents have **multiple causes** (the Swiss cheese model); (2) analysis usually **stops once a human is found**.
- **F-22 crash (2010)**: the Air Force blamed **pilot error**; the DoD **Inspector General** asked why **hypoxia / unconsciousness** wasn't considered. (Parody: "the pilot failed to recover." "Because he was unconscious." "So you agree the pilot failed to recover.")
- **Five Whys** ⭐ (**Sakichi Toyoda**, Toyota Production System): keep asking *why* even after finding a reason. It doesn't need to be exactly five. Weaknesses: "why" is **ambiguous**; people stop at the limit of their own understanding; it **emphasizes a single cause**.
- **Utility-company electrocutions**: committees blamed the workers; the "**we are supermen**" culture meant **no changes**, "and we are still injuring people."
- People **blame themselves** ("I knew better"), which is **not a valid analysis**. ⭐ "**If the system lets you make the error, it is badly designed. If the system *induces* you to make the error, it is *really* badly designed.**" Turning on the wrong stove burner = **poor mapping**; teaching won't fix it, **redesign** will.
- People are creative and exploratory, not precise. **Time stress** and pressure push people to bend procedures (and they're praised when it works, blamed when it fails).

### Deliberate violations ⭐
- Intentional deviations known to be risky. **Ignored in the error literature; important in the accident literature.**
- **Routine violations** (noncompliance so frequent it's ignored) and **situational violations** (special circumstances: "no cars, I was late", so through the red light).
- Often caused by **inappropriate rules** that **invite or even require** violation (rules written for **legal compliance**, not the real work). Success after violating **rewards noncompliance**.
- ⚠ They are **organizational/societal errors**, **not** considered errors in Norman's classification (errors are **unintentional**).

### Classification of error ⭐⭐⭐ (Norman & **James Reason**)
- **Error** = any **deviance from "appropriate" behavior**.
- **Slip** = you **intend one action and do another** (**the goal is correct, the execution is flawed**). Two classes:
  - **Action-based**: the **wrong action** is performed (milk into the coffee, then **the coffee cup into the fridge**: the right action on the wrong object).
  - **Memory-lapse**: memory fails, so the action isn't done or evaluated (**forgetting to turn off the gas burner**).
- **Mistake** = the **wrong goal or plan** (actions may match the plan perfectly; **the plan is wrong**). Three classes:
  - **Rule-based**: the situation is **correctly diagnosed**, but the **wrong rule or course of action** is chosen.
  - **Knowledge-based**: the problem is **misdiagnosed** because of erroneous or incomplete knowledge (**Gimli Glider**: fuel computed in **pounds instead of kilograms**).
  - **Memory-lapse**: forgetting at the stages of **goals, plans or evaluation** (Gimli Glider: a mechanic **didn't finish troubleshooting** because he was distracted).
- **Errors and the 7 stages of action** ⭐: **mistakes** come from the **top 3 stages** (goal, plan, compare: higher cognition). **Slips** come from the **bottom 4** (specify, perform, perceive, interpret). **Memory lapses** occur at the **8 transitions** between stages: at higher levels they produce mistakes, at lower levels slips.
- Slips = **subconscious** actions waylaid. Mistakes = **conscious** deliberation, often **over-generalizing** from small information.
- Colleague example: forgot his **briefcase** (memory-lapse slip), then went back and **unbuckled his wristwatch instead of his seatbelt** (action slip: description-similarity + capture).
- ⚠ **Paradox: slips occur more often in *experts*** (automatic, subconscious performance) than in novices. **Novices make more mistakes; experts more slips.**

**Types of action slips (most relevant to design)** ⭐⭐
| Slip | Definition | Example | Design fix |
|---|---|---|---|
| **Capture slip** | a **more frequent or recent** activity **captures** the intended one (the sequences share identical early steps) | counting copies "**8, 9, 10, Jack, Queen, King**" after playing cards | **make sequences differ from the very start** (experienced workers are more prone) |
| **Description-similarity slip** | acting on an **item similar to the target** (a vague internal description) | sweaty shirt thrown into the **toilet** instead of the laundry basket | make controls and displays **significantly different**; **shape-code** controls (cockpit throttle vs. flap vs. landing gear) |
| **Memory-lapse slip** | forgetting a step, repeating steps, forgetting an outcome or goal. **Immediate cause: interruptions** | leaving the **original in the copier**; **forgetting a child**; losing a **pen**; leaving the **ATM card** | **minimize steps**, **vivid reminders**, ⭐ **forcing functions** (the ATM returns the card **before** the money: people rarely forget the goal); chain pens to the counter |
| **Mode-error slip** | the **same controls mean different things in different modes** (inevitable when there are more actions than controls) | alarm clocks (time vs. alarm; **7 AM vs. 7 PM**); **Airbus**: **−3.3** meant as a −3.3° angle was read as **−3,300 ft/min** vertical speed → fatal crash (fix: vertical speed shown with **4 digits**, angle with **2**) | **avoid modes**; if necessary, make the **current mode very visible**. "**Mode error is really design error**" |

**Rasmussen's three behavior levels** (Jens Rasmussen) ⭐
- **Skill-based**: experts doing routine tasks with little conscious attention. Most common errors = **slips**.
- **Rule-based**: the routine no longer applies, but the situation is **known** and has a prescribed rule ("**if** the engine won't start, **then**…"). The wrong rule = a **mistake**; an error while executing the rule = a **slip**.
- **Knowledge-based**: **novel** situations; requires reasoning and problem solving; **conceptual models** are essential.
- The most serious mistakes come from **misdiagnosing the situation**.

**Rule-based mistakes** ⭐
- Occur when: the situation is misinterpreted (→ wrong rule); the right rule is faulty; or the outcome is misevaluated.
- **Kiss nightclub, Brazil (2013)**: >230 died. Outdoor flares used indoors (**knowledge-based**); people ran into **restrooms** thinking they were exits; **guards blocked exits** (a rule against leaving without paying didn't account for emergencies). Fix: **alarmed doors**.
- **Oven turned to max** to heat faster = a **false conceptual model** (forgetting to check it = memory-lapse slip).
- **Anti-lock brakes** vibrating, misread as a malfunction → foot lifted off the brake (a **misevaluation**).
- Hard to detect: lots of evidence supports the wrong classification; memory matching is biased by **recency, regularity, uniqueness**.
- **Hindsight**: **"Hindsight is always superior to foresight."** Investigators know what mattered; operators were drowning in irrelevant info. Design challenge: present system state **coherently (ideally graphically)** and provide **alternative interpretations**.

**Knowledge-based mistakes**: novel situations, controlled at the **reflective** level (slow, conscious). Best remedy: **good understanding + an appropriate conceptual model**; cooperative problem-solving tools, manuals, **intelligent systems**. ⚠ Automation is often assigned the **easy** parts and fails on the **complex** ones, exactly when humans need help.

**Memory-lapse mistakes**: forgetting the **goal or plan** (often from **interruptions**). Cure: keep **goals, plans and current evaluations continually visible**; assume people will be interrupted.

### Social & institutional pressures ⭐⭐
- A wrong diagnosis colors all later interpretation; fresh eyes (team turnover, breaks) help.
- **Tenerife (1977)**: a KLM 747 took off **without clearance** into a Pan Am 747 in fog; **583 died**, **the largest accident in aviation history**. Time and economic pressure, weather, and a **junior first officer** reluctant to challenge a **respected captain**.
- **Air Florida (1982)**: ice on the wings, delayed 1.5 hours; the **first officer warned four times**; the captain didn't reject the takeoff; it crashed into the **14th Street Bridge** (78 died). **NTSB** = the trustworthy, open investigator.
- **Scuba instructor**: publicly praise anyone who drops their weights for safety, and **replace the weights for free** (to counter self-induced social pressure).
- Good design alone isn't enough: we need **training** and to **reward safety above economics**.

### Checklists ⭐⭐
- Reduce errors, **especially slips and memory lapses**, in complex, interruption-prone tasks.
- ⭐ **Best done collaboratively by two people: one reads, the other executes.** Sequential checking (one does, another checks later) is **less robust** (each trusts the other).
- **Paradox of groups**: **adding more checkers can *increase* error** (everyone assumes others will catch it).
- Required in US commercial aviation; **resisted in medicine** (seen as an insult to competence; juniors checking seniors violates authority). **When senior people insist on checklists, it enhances their authority.**
- Designing checklists is hard and must be **iterative** (HCD). ⚠ **Paper checklists impose a sequential order** even when unnecessary, causing skipped items (fuel not loaded yet), so **electronic checklists** track skipped items.

### Reporting error ⭐
- Errors can only be reduced if they're **admitted and reported**. **Thank people who report**; don't stigmatize them.
- **Jidoka** (Toyota): "**automation with a human touch**". Any worker can **stop the assembly line** with the **andon** cord; experts converge and ask "**why?**" repeatedly; **failing to report is punished**.
- **Poka-yoke** ⭐ (**Shigeo Shingo**): "**error proofing**". Simple fixtures, jigs, devices that **constrain** operations (Norman's **green dots** beside keyholes showing which way to turn = adding **signifiers**; asymmetric screw holes; **covers over critical switches** = a forcing function). It combines affordances, signifiers, mapping, constraints, and above all **forcing functions**.
- **NASA's Aviation Safety Reporting System**: **semi-anonymous** reports (contact info detached and returned); a self-report **exempts the pilot from punishment** for minor infractions. It works because **NASA is neutral with no oversight authority**. Medicine has no equivalent.

### Detecting error ⭐⭐
- **Action slips** = **relatively easy** to detect (a discrepancy between intent and act), **if there's feedback**.
- **Memory-lapse slips** = **hard** (nothing to see when nothing was done).
- **Mistakes** = **hard**: nothing signals a wrong goal, and correctly executed actions can even **add confidence** to the wrong decision. **Misdiagnoses are reasonable**, not random.
- **Memory-lapse mistakes** = especially hard. (Slip vs. mistake lapse: one component skipped vs. the **entire plan** forgotten.)
- **Explaining away mistakes**: we find logical explanations for anomalies. Norman's family drove **two hours toward Las Vegas** instead of Mammoth (many Vegas billboards were explained away). Usually, ignoring anomalies is correct.
- **Hindsight bias**: **Baruch Fischhoff**: people predict outcomes at **chance level**, but once told the outcome, find it obvious. Wait for official reports (**NTSB**).

### Designing for error ⭐⭐⭐
- In **conversation**, errors aren't treated as errors: we **ask for clarification**. Machines blindly execute dangerous valid-format commands (infusion pumps, **X-ray overdoses**, huge financial transactions).
- **What to do:**
  1. **Understand the causes** and design to minimize them.
  2. **Do sensibility checks** (the "common sense" test).
  3. **Make actions reversible** (undo), or harder to do if irreversible.
  4. **Make errors easier to discover and correct.**
  5. **Don't treat the action as an error**: treat it as an **approximation** and help complete it.
- **Interruptions** are a major source of error: the cost includes **resuming** (remembering the goal, place, state). **Multitasking** degrades performance (two tasks take **longer than the sum**). Cell phones while walking → **missed the unicycling clown** (Hyman et al. 2010).
- **FAA "Sterile Cockpit"**: no non-essential talk during **takeoff and landing** (and Norman's rule of no talking when merging on highways).
- **Warning signals are usually not the answer**: uncoordinated beeps all sound at once in emergencies, and people **disable** annoying alarms (then forget to re-enable them). Alarms must attract attention **and** convey information; it needs **standards**. **Speech warnings** have pros and cons.

**Design lessons** ⭐⭐
- **Add constraints to block errors**: car fluids with **segregated fill points**, **different-sized openings**, **different colors** (constraints, forcing functions, poka-yoke). Electronically: **segregate** confusable controls; hide irrelevant controls in separate modules.
- **Undo**: "perhaps the **most powerful tool**"; ideally **multiple levels**.
- **Confirmation and error messages**: often **ill-timed** (people focus on the **action**, not the **object**). The "delete my most important file? Yes. Are you certain? Yes!" joke. Better: prominently show **both the action and the object**, with **cancel / do it**. ⚠ **Confirmations help with slips** (an unexpected dialog alerts you: Cmd+W instead of Shift+W) **but are ineffective against mistakes** (an expected dialog goes unread). Fixes: make the **object more prominent**; make the operation **reversible** (secretly save "Don't Save" content). The **Trash** folder.
- **Sensibility checks**: radiation **1,000× the normal dose**; **Korean won vs. dollars** ($1,000 ≈ ₩1,000,000 entered in the dollar field → a $1M transfer). Systems should query amounts far outside normal.
- **Minimizing slips**: ⚠ **don't** demand constant conscious attention (skilled behavior is subconscious, fast and accurate). Instead: **dissimilar or far-apart controls**, **eliminate modes or make them visible**, **perceptible feedback on the action and the new state + undo**. **Barcode medication scanning** (prescription → pharmacy → patient wristband).
  - Common practices that seem designed to cause slips:
    - **rows of identical controls** → description-similarity;
    - **hidden modes** → mode errors;
    - assuming undivided attention amid interruptions → memory lapses;
    - rare procedures similar to frequent ones → capture errors.

### Swiss Cheese Model (James Reason) ⭐⭐⭐
- Accidents happen only when **holes in multiple slices line up**: there are **multiple causes**; any one missing would have prevented the accident. So **don't look for "the" cause** ("if only…" statements).
- Ways to reduce accidents:
  1. **Add more slices** (more defenses, e.g. two-person checklists).
  2. **Reduce the number or size of the holes** (better equipment and procedures).
  3. **Alert operators when several holes line up.**
- **Deborah Hersman (NTSB)**: airline safety comes from "**design redundancy and layers of defense**", which is Swiss cheese.

### When good design isn't enough ⭐
- **Sometimes people really are at fault**: sleep deprivation, fatigue, drugs, drunk driving; lack of training or licensing. (Hospitals allow sleep deprivation airlines wouldn't.) But that **doesn't justify assuming they're always at fault**.
- A "**one in a million**" chance at scale = many incidents (the pilot who dismissed low oil pressure on **all three engines** as instrument failure "was the one").
- **Resilience engineering** (**Hollnagel, Woods & Leveson**): design systems, procedures, management and training to **respond to problems as they arise**; continually test, e.g. **deliberately cause failures in live systems**. "**Safety shows itself only by the events that do not happen.**" Treat safety as a **core value**, not a countable commodity.
- **Paradox of automation** ⭐: automation handles **dull tasks** but **fails on complex ones**, exactly when it's most needed, and often **without warning**, leaving the human "**out of the loop**". Planes give minutes to respond; **cars give fractions of a second**. **Royal Majesty (1997)**: the GPS cable disconnected, it silently switched to **dead reckoning** (a tiny "**dr**" indicator), and after **days** it ran aground off Cape Cod, a **huge mode error**. Prediction: self-driving cars mean **fewer but bigger** accidents.

### Design principles for dealing with error ⭐⭐
- People are flexible and creative; machines are rigid and precise. Treat them as **collaborative systems** (human + calculator), not "machines do what they can, humans do the rest" (which forces people into **machine-like** monitoring and precision).
- "**Eliminate the concept of error**": people need **assistance translating goals into the form technology requires**. Assume every mishap will happen; **make actions reversible and errors less costly**.
- Key principles:
  1. **Put the knowledge in the world** (don't require it all in the head; let experts work efficiently, and help novices and those doing **rare** tasks).
  2. **Use natural and artificial constraints** (physical, logical, semantic, cultural), **forcing functions**, **natural mappings**.
  3. **Bridge both gulfs**: **feedforward** for execution (make options available); **feedback** for evaluation (make results and status apparent, consistent with goals).
- "**Deal with error by embracing it… assist rather than punish or scold.**"

---
## R2.6b — MacKenzie, Ch. 3.4 "Mental Models and Metaphor" ⭐

**Main idea:** human-computer interfaces have **few natural physical analogies**, so users need help, and **metaphors / mental models** give them a **jump-start**. Avoid **implementation models**.

- **Physical (spatial) compatibility**: **elevator buttons** with **Up above Down** (correct) vs. reversed (incorrect: stimulus–response incompatibility). Would a **population stereotype** emerge if all panels were reversed? "Sort of": people would learn, but make **more errors**. **Fitts & Seeger (1953)**: people are **slower and make more errors** when displays and controls are **physically misaligned**.
- Physical analogies are **few and far between** in HCI ("mouse right → cursor right" exists, but what's the physical analogy for "**file save**"?). Users need **a lot of help**, and **metaphor** helps.
- Learning happens through **physical analogy (Norman)** or **metaphor (Carroll & Thomas)**. **Scroll pane**: "slider up → view up" or "slider up → content up". **Either works, as long as it's consistent** across apps and platforms. What matters is a **spatially congruent** physical understanding.
- **Mental models = conceptual models.** HCI's **first mental model** was perhaps the **office/desktop metaphor** (Xerox Star; Johnson et al. 1989), which gave users a **jump-start** on the strange GUI (documents, folders, filing cabinets, trash cans, drag and drop).
- ⭐ **Implementation models are to be avoided**: interactions that **follow the program's inner workings** rather than the user's model. **Cooper & Reimann's fax software** asks for info **when convenient for the program**, not when it makes sense to the user.
- **Icons** in toolbars trigger mental images (**Corel Paint Shop Pro's** 21 icons: magnifier, paintbrush; some unclear, like "**Picture Tube**"). **Apple (1991) introduced "balloons"** = **tooltips / screen tips**. **Cooper**: "Each user learns the **smallest set of features** needed to get work done and **abandons the rest**."
- **Compass and clock metaphors** for direction:
  - **Lindeman et al. (2005)**: a **vibro-tactile belt** with 8 compass actuators for **VR building navigation**.
  - Compass metaphors for **pie menus** and **marking menus**.
  - The **clock** gives **finer granularity (12 divisions)**: "obstacle at 2 o'clock".
  - **McQueen et al. (1995)**: **clock-based stylus numeric entry** (straight strokes toward clock positions; 12 = 0; 10 and 11 = commands) was **~24% faster** than handwritten digits (a longitudinal study).
  - **Sáenz & Sánchez (2009)**: a locator for the **blind** with audio like "door at 3 o'clock". ⚠ Evaluated **non-experimentally** (questionnaires only; **no IVs/DVs**).
  - **Rümelin et al. (2012) NaviRadar**: **tactile pulses** for direction, with a **formal experiment** (IVs: pulse intensity, duration, rhythm). MacKenzie contrasts the two to show the **value of empirical evaluation**.

---

## R2.6c — MacKenzie, Ch. 3.8 "Interaction Errors" ⭐

**Main idea:** **big errors get fixed; small errors linger.** There's a **trade-off between the cost and the frequency of errors**. Small, frequent "**design-induced errors**" deserve attention.

- **Human performance is the food; physical properties are the plates and bowls.**
- Task time enhances or hinders by degree, but **errors only hinder**. The **absence of errors is invisible**.
- Four examples, from **high cost / rare** to **low cost / frequent** ⭐:
  1. **"Discard changes?" dialog** (vs. the standard "Save changes?"): pressing Enter **loses work**. The point is that **a user expectation is broken** (even defaulting to No misses the point). "**Broken expectations sooner or later cause errors.**" Now **ancient history**: today's UIs consistently use "Save changes?".
  2. **CAPS LOCK during password entry**: repeated failed logins, maybe lockout. A **nuisance and easy to fix** (pop up a Caps Lock alert). **Improving.**
  3. **Drag-scrolling past the viewable region**: switches from **position-control** to **velocity-control**. Scrolling is either **too fast** (to the end of the document in less than **~200 ms** reaction time) or too slow. A **design-induced error**; the interaction "degrades to error recovery". **Much more controlled now.**
  4. **Focus uncertainty / focus advancement**: does a login field have focus? Does a 3-segment account number **auto-advance**? Users stay **"on guard"**, with **~50%** chance of error or a pause to check the display. Technically **no gulf of evaluation** (the insertion point shows it), but the **user's attention is on the keyboard**, so it needs an **attention shift**. **Still a mess**: low cost, high frequency.
- Each attention shift costs **two gaze shifts**; each saccade + fixation takes **70–700 ms** (Card et al.). These add up: **microstrategies** (Gray & Boehm-Davis). "**Details are everything**"; user experiences are **collections of microstrategies**. The user becomes "**a wood carver who sharpens tools rather than creates works of art**."
- Small errors linger because (1) programmers focus on **feature checklists** (feature bloat; "programmers' discretion rules the day", Cooper); (2) they're **deemed user errors**, when they're really **design-induced errors** (**Casey**: designers fail to account for human characteristics and the vagaries of behavior).
- **Figure 3.46**: **error cost vs. frequency**. High-cost errors are rare and get fixed; then attention shifts to less costly ones; implementations **converge** across the industry, and **user expectations take hold**.
- Suggestion: **observe your own small errors** (auditory "ready for input" signals? tactile feedback to avoid attention shifts?). These are opportunities for **empirical research**.

---
## R2.7 — West, Wong & Vera, "GOMS, Distributed Cognition, and the Knowledge Structures of Organizations" (University of Hong Kong) ⭐⭐

**Main idea:** **GOMS can model HCI tasks *within the organizational/social context* in which they occur**, by treating **organizations as distributed cognitive systems**. The example is **satellite operations**.

- It responds to **Mantovani (1996)**, who said HCI "**lacks an integrated model of social context**." The authors argue existing modeling systems (**GOMS**) **can** accommodate social context.
- **GOMS** (Card, Moran & Newell 1983) models how **experts execute well-learned, routine tasks** (word processing, satellite tracking):
  - **Goals** = what the user wants to achieve.
  - **Methods** = **combinations of sub-goals and operators** used to achieve goals.
  - **Selection rules** = rules for choosing between methods.
  - **Operators** = actions: **physical** (move the mouse), **perceptual** (search the screen), or **cognitive** (add two numbers).
- ⭐ **The unit of analysis is flexible**: a task done by a **room full of humans and computers** can be described at the level of individuals **or the whole room**. GOMS describes the **knowledge level** of a task, so it suits **individuals or distributed cognitive systems** (Hutchins, 1990).
- Original GOMS limitations (learning, errors, **working memory**, **parallel processing**) have since been **considerably improved** (Olson & Olson, 1990).
- **Why GOMS for organizations?** Organizations involve a lot of **routine, well-learned activity**, and social and cultural rules in organizations are **routine** too. (⚠ They don't claim GOMS suits **all** social situations, e.g. **close personal relationships**.)
- **Four advantages of GOMS:**
  1. **Well-established**, with many studies.
  2. **Easy to understand conceptually**, so a good **common modeling language** for cross-disciplinary work (cognitive science, social psychology, game theory, sociology, anthropology).
  3. **Compatible with existing GOMS models** of sub-tasks within organizations.
  4. Answers **specific questions**: **time estimates**, efficient resource use, **goal conflicts**, how far goals can be fulfilled, **robustness** to changing conditions. Also psychological and sociological ones (does it cause **stress**? does it **perpetuate racism**?), giving a **process model** of how conditions arise and feed back.

### Modeling social actions ⭐
- Two broad types (from the individual's view): actions relating to **other individuals** ("do I trust this person?") and to **groups** ("will the market go up?").
- Some judgments can be GOMS methods (gather economic and political info); others need **social operators** for **gut-level decisions** ("mood of the market"), e.g. **Damasio's Somatic-Marker Hypothesis**; **Fishbein & Ajzen's reasoned action theory**; or AI models **ACT-R** / **SOAR**.
- ⭐ **"Any process can be made into an operator"** (e.g. an architect's "**judge aesthetic quality**" operator, whose output feeds a **selection rule**: if aesthetic, continue; if not, throw it away). The key is finding **the most useful level of operator abstraction**.
- People may predict others' behavior by building **something like a GOMS model** of them and mentally simulating it (Kahneman & Tversky), like intelligent agents that use GOMS to predict users.

### The importance of goals ⭐
- People have **socially and culturally based goals**. Most GOMS models implicitly assume the highest goal is "**do the task as well as possible**". Ask **why** the employee does the task (pay? avoid being fired?).
- When employees choose among tasks, you need their **higher-level goals** to predict them, and how those goals **interact** with others' (via **game theory** or **social cognition**).
- **Organizations have goals** too (an environmental firm's "clean environment"), but individuals **needn't adopt them** (working just for money). Implicit goals in structure, e.g. **institutionalized racism**. GOMS gives a **specific process model** of why goals exist (a chain of higher goals and selection rules).

### Top-down effects of goals ⭐⭐
- GOMS is **modular**: the traditional cognitive-science assumption that simple problem spaces can be **abstracted and treated in isolation** (Vera & Simon).
- **Mantovani** disagrees: even **tying shoes** depends on cultural models (keeping fit by running in the park).
- **The authors' counter:** shoe-tying is **the same process** whether for a run, the opera, or **overthrowing a dictatorship**. Social context affects low-level operators **only through mediating cognitive variables** (**memory load, attention, speed–accuracy, time pressure, stress**, threats to self-esteem). So **low-level operators are generally unaffected by higher-level social goals**.
- Model the mediators by attaching an **index to each person** (tracking memory load, stress from time pressure), which is useful where **human error can be serious**. Stress can disrupt a social operator like "behave politely toward the customer."

### Spin-off effects ⭐
- Evaluating methods only by the **immediate goal** may not be optimal; methods have **spin-off effects** on other goals.
- **Chinese–English electronic dictionary** for non-readers of Chinese: the immediate goal of looking up a character's meaning suggested high-tech solutions (scan it, a **neural network**). But the **higher goal was *learning to read Chinese***, so the **traditional radical search method** is better: it makes users **parse characters into meaningful pictographic components**, which aids recognition (learning is situated in the lookup).
- A **detailed organizational model** helps find spin-offs (simulate different HCI structures).

### Reactivity to the environment ⭐
- Traditional GOMS assumes a **pristine task environment** (no interruptions). In organizations, people are **interrupted** and new information is injected.
- Two aspects:
  1. A **shallow goal stack** increases reactivity (checking the environment more often between goals).
  2. **Operator granularity**: coarse operators overlook interruption opportunities.
- Alternative: **CPM-GOMS** (parallel processing; a **schedule chart** with **critical path analysis**), e.g. an engineer working on a side task while **monitoring** for news that plans have arrived.

### Satellite maneuver study ⭐⭐
- **Unobtrusive observation** of satellite **attitude maneuvers** (technicians with ~**6 months'** experience; **two observers took notes**) + task manuals, checklists + **post-mission interviews**.
- **Seven tasks**: (1) configure system; (2) prepare phase check; (3) execute phase check; (4) prepare maneuver; (5) execute maneuver (**fully automated**; the printer must start **10 s before**); (6) finish maneuver; (7) **attend alarms** (any time).
- ⭐ The task **looks like a large serial plan in retrospect**, but technicians were **highly reactive to interface cues**: they constantly looked at monitors, **waited for external cues**, and when alarms interrupted, **finished the current sub-goal, handled the alarm, then resumed by looking for cues**.
- Modeled with **very shallow goal stacks prompted by system cues** (e.g. the cue "APE to manual" pushes the sub-goal "turn off antenna pointing" = just **two operators: enter command, verify command**).
- But that wasn't enough:
  - (1) **Some sub-goals weren't cued** by the interface (turn on and run the printer, collect data, select channels), and **technicians once forgot to run the printer** and had to repeat the phase check.
  - (2) Technicians would notice a **missed cue** because the next cue would seem out of sequence.
  - (3) They'd notice **system errors**.
  - So the model assumes technicians **know the sequence of sub-goals** and **verify cued sub-goals against it**; a conflict triggers **problem solving** (ACT-R or SOAR). The next sub-goal can be retrieved **in parallel**.

### Levels of analysis (distributed cognition) ⭐⭐
- A **distributed cognitive system** (the operations room) can be treated as possessing **expert knowledge like an individual**. Task knowledge was found to be **distributed across technicians and computers, with some redundancy**.
- The room has a **supervisor + two operators (one executes, one verifies commands)**. Knowledge came from **system cues, long-term memory, manuals, checklists, and other technicians**.
- **Three levels of analysis:**
  1. **The room itself** as a distributed cognitive system → a **functional description** of the task.
  2. **Computers** as one distributed system and **technicians + their non-computer reference material** as another → emphasizes **human–computer interaction**.
  3. **Individual technicians** interacting with manuals, checklists and the interface → highlights the **flow of information around the room**.
- **Social actions** were highly constrained by the task and policy (routine, so GOMS works). "Who executes vs. who verifies" is modeled as **one operator of the 3-person system**. Other departments (**control room, orbital engineers**) are modeled **at the department level**.

### Conclusion ⭐
- **GOMS can model large interactive systems (organizations) by treating them as distributed cognitive systems.** It gives a **specific, knowledge-level description** of how a particular task is done, which **complements** social psychology, sociology and anthropology (which seek **general** mechanisms and patterns). It's increasingly relevant as organizations use **networks** rather than isolated PCs.

---
## R3.6a — MacKenzie, *HCI: An Empirical Research Perspective*, Ch. 5 "Designing HCI Experiments" ⭐⭐⭐

**Main idea:** how to design a **factorial experiment** with human participants: variables (independent, dependent, control, random, confounding), task and procedure, participants, questionnaires, **within- vs. between-subjects**, **counterbalancing / Latin squares**, **asymmetric skill transfer**, **longitudinal studies**, and running the experiment.

- **Signal-and-noise metaphor** ⭐: **signal** = the variable of interest (device, feedback mode, technique); **noise** = everything else (temperature, lighting, background noise, a wobbly chair, glare, **participants' good or bad days**). **Experiment design = enhancing the signal while reducing the noise.**
- **Methodology** = how the experiment is designed and carried out (participants, apparatus, tasks, order, procedure, variables, data). **Allen Newell**: "**Science is method. Everything else is commentary.**" An **ad hoc** (made-up) methodology weakens research.
- The methodology comes from **experimental psychology**: the **APA Publication Manual** (first published **1929**; 6th edition; used by **1,000+ journals**, including ACM **TOCHI**); David Martin's *Doing Psychology Experiments*. A good sign in a CHI paper: a **Method** section whose first subsection is **Participants**.
- **Ethics approval** first (an **IRB** / Human Participant Review Committee). Participants' rights: to be informed of the **nature of the research**, the **methodology**, **risks and benefits**; the **right not to participate**, skip questions, or **withdraw at any time without prejudice**; **anonymity and confidentiality**. Special care for **vulnerable** groups (pregnant women, children, the elderly). The basis: **balance risks to participants vs. benefits to society**.

### Getting started ⭐
- The question that focuses the mind: "**What are the experimental variables?**" It forces the move from broad, untestable questions ("is my idea any good?") to **narrow, testable** ones ("can the task be done **more quickly** with my interface **than with** the existing one?"). A testable question **expresses the relationship between an IV and a DV**.

### Independent variables (IV) ⭐⭐⭐
- **IV** = a **circumstance or characteristic that is manipulated or systematically controlled to elicit a change in a human response**. Also called a **factor** (hence **factorial experiments**). It needs **≥2 levels**. It's "independent" because **participants can't influence it**. Typically **nominal**.
- Examples: **device** (mouse, trackball, stylus), **feedback modality** (auditory, visual, tactile), display size or type, cross-display technique, transfer function, tree visualization, navigation technique (PolyZoom).
- It can also be a **human characteristic** (age, **gender**, **handedness**, expertise, body position, OS preference, first language…). ⚠ These are **naturally occurring** and **can't be manipulated** like interface attributes. Or an **environmental circumstance** (noise, lighting, vibration in a car or train).
- **Two tips:** (1) **name both the variable and its levels** (the levels = **test conditions**), e.g. *interaction stance*: sitting, standing, walking; *feedback modality*: audio, tactile. (2) **Use those terms consistently** throughout the paper (don't switch to "upright" or "sound").
- ⭐ **Number of effects grows fast with IVs** (numbers as given in MacKenzie's Figure 5.2: **1, 3, 7, 14, 25**):

| IVs | Main effects | 2-way | 3-way | 4-way | 5-way | **Total** |
|---|---|---|---|---|---|---|
| 1 | 1 | – | – | – | – | **1** |
| 2 | 2 | 1 | – | – | – | **3** |
| 3 | 3 | 3 | 1 | – | – | **7** |
| 4 | 4 | 6 | 3 | 1 | – | **14** |
| 5 | 5 | 10 | 6 | 3 | 1 | **25** |

  - Each IV adds variability, and **3-way+ interactions are extremely hard to interpret**, so **limit IVs to 1–2, at most 3**. (Extra IVs are sometimes added just to cover a **representative range**, e.g. movement distance and target size in a Fitts' law study.)

### Dependent variables (DV) ⭐⭐⭐
- **DV** = a **measured human behavior** (it **depends on the participant**). The most common are **speed** (reported as **task completion time**) and **accuracy** (**% correct**, or **errors / error rate**).
- Others: preparation time, action time, **throughput** (bits/s), **gaze shifts**, mouse-to-keyboard hand transitions, Backspace presses, target re-entries, retries…
- ⭐ "**Any observable, measurable aspect of human behavior is a potential dependent variable**", **if it can differentiate** the test conditions. "**Roll your own**", but **define it clearly** for replication. (MacKenzie's joke DV: "**wobduls**".)
  - Novel examples: "**negative facial expressions**" (frowns, head shakes; Duh et al. 2008, mobile gaming, videotaped); "**read text events**" (RTE) and "**re-focus events**" (RFE) in **eye typing** (Majaranta et al. 2006).
- **Name the variable separately from its units** (text entry speed: words per minute; throughput: bits per second; task completion time: seconds or ms; counts have no unit).
- Data collection: best done by the **experiment software** (timestamps, key events) in analysis-friendly files (e.g. **sd1** raw keystrokes and timestamps; **sd2** one line per phrase, comma-delimited with a header). Encode **participant and condition codes** in columns or filenames (TextInputHuffman-**P01-D99-B06-S01**.sd1). ⭐ **Pilot test** the software **and the data analysis**. With commercial products, use manual timing, log sheets, photos or screenshots, video (time-consuming; e.g. Noldus).

### Other variables ⭐⭐⭐
- **Control variables** = factors that **might influence the DV but aren't under investigation**, so they're **fixed at a nominal setting** (lighting, temperature, noise, display size, mouse shape, cursor speed, chair height; or participant traits like right-handed only, 20/20 vision). More control → **less variability, less generalizable**.
- **Random variables** = factors **allowed to vary randomly** (usually participant traits: height, weight, hand size, grip strength, social disposition, gender, IQ). More variability, but **more generalizable**.

| Variable | Advantage | Disadvantage |
|---|---|---|
| **Random** | **improves external validity** (variety of situations and people) | **compromises internal validity** (more variability) |
| **Control** | **improves internal validity** (removes that variability) | **compromises external validity** (limited to specific situations and people) |

- **Confounding variable** ⭐⭐ = **any circumstance that changes *systematically* with an IV**. **Problematic**: is the effect due to the IV or the confound? You must eliminate it, adjust for it, or acknowledge it.
  - **Eye tracker camera distance**: near = camera A on glasses, far = camera B above the display, so the **camera** is a confound. Fix: use the **same camera**, or **rename the IV** "setup" (near setup / far setup).
  - **Fitts' law with A and ID as IVs**: to get each ID, **target width W must change**, so **W is a confound**. (ID = log₂(2A/W); Fitts used A = 0.25–2 in, W = 2–16… in his stylus-tapping study.)
  - **Practice**: testing everyone in the order A → B → C makes **practice** a confound, so **counterbalance**.
  - **Prior experience**: Google vs. a "new" search engine, or **Qwerty vs. a new layout**. These may be unavoidable: **acknowledge** them, or use a **longitudinal** design.

### Task and procedure ⭐⭐
- A good task must **represent** and **discriminate**:
  - **Represent** = similar to actual usage, which **improves external validity**.
  - **Discriminate** = attuned to the **points of differentiation** between conditions, so it exposes differences.
- ⚠ **Trade-off**: more representative tasks include **secondary behaviors** (thinking what to type, editing, deleting) that add variability and **reduce internal validity** (and may hide a real significant difference). **Best task = natural but focused on the core points of differentiation**. If two text entry methods capitalize the same way, **leave capitalization out**.
- Performance/skill-based tasks vs. **knowledge-based tasks** (searching: "find Einstein's birth date"). ⚠ Knowledge tasks **can't be repeated within-subjects** (the participant already knows the answer), so the second task must be **equivalent but different** (Shakespeare's birth date).
- **Procedure** = **everything the participant did or was exposed to**: instructions, demonstration, practice, questionnaires.

### Participants ⭐⭐
- To apply results to untested people: (1) participants must be **from the same population**; (2) there must be **enough participants** (a statistical issue).
- ⭐ **How many?** "**Use the same number of participants as in similar research**" (Martin). ⚠ **Too many** → **statistically significant but of no practical significance** (left- vs. right-handed mouse speed). **Too few** → a real effect may **fail to reach significance**. **A priori power analysis** is rarely done because it needs the **variance in advance** (and an agreed effect size).
- **Usability evaluations** (not factorial experiments): **~5 participants (often experts) expose ~80% of usability problems** (Lewis 1994; Nielsen 1994).
- Use "**participants**" when referring to the experiment (APA also allows "subjects"); "users" for general conclusions.
- Ideally a **random sample**, but usually a **convenience sample** (coworkers, students), which **compromises external validity**. Gather **demographics** (age, gender, experience) by questionnaire. State **selection criteria** (e.g. ≥15 hours per week of gaming) in the **Participants** section. **Consent forms**.

### Questionnaire design ⭐
- **Two purposes**: (1) **demographics and experience**; (2) **participants' opinions** of the devices or tasks. Shorter than survey-research questionnaires.
- **Closed-ended** (yes/no; browser choice + "**Other**") makes tallying easy. **Open-ended** is free text.
- **Age as ratio** (enter a number → **mean and SD**, and correlations, e.g. with texts per day) vs. **age as ordinal ranges** (<20, 20–29…) → counts only; ⚠ **ordinal data is lower quality** (no mean or SD).
- **Likert-scale** opinion items. **NASA-TLX**: **6 subscales**: mental demand, physical demand, temporal demand, performance, effort, frustration. **ISO 9241-9**: **12 items** on **comfort and fatigue** for **non-keyboard input devices** (mice, joysticks, eye trackers; e.g. "eye fatigue"). ⚠ **Keep items consistently constructed** (a preferred answer of 1 in one item vs. 7 in another breaks averaging).

### Within-subjects vs. between-subjects ⭐⭐⭐
- **Within-subjects** (= **repeated measures**): **each participant is tested on every level**. **Between-subjects**: **each participant is tested on only one level** (a separate group per condition).
- **Must be between-subjects**: **gender**, **handedness** (you can't switch). **Must be within-subjects**: **practice/block** (skill acquisition happens *within* people).
- **Advantages of within-subjects** (why HCI favors it):
  1. **Fewer participants** (easier recruiting and scheduling).
  2. **Variance from participants' predispositions is about the same across conditions** (a meticulous or sloppy person stays that way).
  3. **No need to balance groups** (there's only one group).
- **Advantage of between-subjects**: **avoids interference** between conditions (touch-typing on two keyboards: **you can't "unlearn"**). Drug trials use between-subjects. If interference is minimal or fixable with warm-ups, choose within-subjects.
- **Mixed design**: one factor within-subjects (**block**: 10 levels) and one between-subjects (**handedness**).

### Order effects, counterbalancing & Latin squares ⭐⭐⭐
- In within-subjects designs, the **order** of conditions matters:
  - **Practice/learning effect** = improvement on later conditions (practice becomes a **confound**).
  - **Fatigue effect** = worse performance later.
  - Both are **order (sequence) effects**.
- **Counterbalancing** = **administering conditions in different orders to different groups** to offset order effects. Two levels: Group 1 **A→B**, Group 2 **B→A** (the simplest **Latin square**).
- **Latin square** = an **n×n table of n symbols, each occurring exactly once in each row and each column** (named after **Euler's** use of Latin symbols). The first column is in order; rows are in order with wrap-around.
  - ⚠ **Deficiency (order ≥3)**: conditions don't precede and follow each other equally (in 4×4, **B follows A three times, A follows B once**).
  - **Balanced Latin square** (**even orders only**) fixes this: the top row runs **A, B, n, C, n−1, D…**.
  - **Odd number of conditions** → use **all n! orders** (3 conditions → **6 sequences**; MacKenzie & Isokoski used 18 participants, 3 per order).
  - ⚠ **The number of participants must be a multiple of the number of levels** (3 levels → 9, 12, 15…).
- **Editing-method example** (task from Card, Moran & Newell's **KLM validation**: replace a 5-letter word one line away): **A** = arrow keys + Backspace + type; **B** = search-and-replace dialog; **C** = mouse double-click + type. 12 participants in 3 groups (ABC, BCA, CAB). **Mouse (C) fastest at 13.0 s**; A 15.2 s (17.4% slower); B 15.5 s (19.3% slower). **Group means within 0.3 s → counterbalancing worked.**
- **Randomizing the order** of conditions is another option, best when (a) tasks are **very brief**, (b) there are **many repetitions**, (c) there are **many conditions** (e.g. movement direction, distance, target size in pointing studies: chosen **at random without replacement**).

### Group effects & asymmetric skill transfer ⭐⭐⭐
- If counterbalancing works, **group means are about equal**. A **group effect** (different group means) means counterbalancing **failed**, typically because of **asymmetric skill transfer**: **different improvement depending on the order of testing**.
- **Koester & Levine (1994)** scanning keyboards (single switch; rows then keys highlighted; for users with **physical disabilities**): **letters-only (LO)** vs. **letters + word prediction (L+WP)**; 6 participants; 20 phrases (10 + 10); counterbalanced.
  - **Overall**: LO **30.0 cpm** vs. L+WP **30.3 cpm** (just **1%** faster).
  - **Learning effect**: first half **26.4** → second half **33.8 cpm** (**+28%**).
  - **Group effect**: Group 1 (**LO first**) **31.4** vs. Group 2 (**L+WP first**) **28.8 cpm** (**8%** lower).
  - The lines **cross over** in the plot (not parallel). Why: **LO is excellent practice for the harder L+WP**, but not vice versa.
- **Fixes**: ⭐ **use a between-subjects design** (no transfer possible), or **practice trials** before data collection (but people can't "unlearn"). The keyboard question stayed **open** (the practice effect of 28% swamped the group effect of 8%): word prediction has a **benefit** (fewer letters) and a **cost** (attending to predictions), so a **longitudinal study** is needed.

### Longitudinal studies ⭐⭐
- When **learning itself** is of interest: test participants **over a prolonged period**; "**amount of practice**" is the IV (e.g. **Session** 1, 2, 3…). Instead of eliminating learning, **observe and measure it**.
- **Multi-tap vs. LetterWise** (MacKenzie et al. 2001), **between-subjects**: LetterWise needs **44% fewer keystrokes**. Both started at **~7.3 wpm** in session 1; by **session 20**, **LetterWise 21.0 wpm** vs. **multi-tap 15.5 wpm** (**36% faster**). Each session ≈ 30 minutes. Trends are fitted with the **power law of learning**.
- ⭐ **Crossover point**: a new technique starts **worse** than current practice (users are experienced with the old one) but may **eventually exceed** it with practice. **Cost before crossover, benefit after.**
- **Qwerty vs. Dvorak (DSK)**: Dvorak is faster in longitudinal studies, yet **Qwerty dominates** because of two costs: **manufacturing and retooling**, and **user attitudes** (people are **change-averse**, "unwilling… because of the retraining required"). **Soft keyboards** have **no retooling cost**, so optimized layouts (common letters at the center) have a better chance, but need longitudinal evaluation.

### Running the experiment ⭐
- Do **one more pilot test** (1–2 participants) to smooth the briefing protocol and **check timing** (everything must fit in the scheduled slot, e.g. one hour).
- Procedure: greet → **consent form** → **demographic questionnaire** → reveal the apparatus, **explain and demonstrate** the task → **practice trials** → testing.
- **Instructions**: usually "proceed **quickly and accurately**" at a comfortable rate. They must be **given identically to all participants**; be careful elaborating (don't motivate one participant differently).
- **The experimenter must appear neutral**: no pressure toward a specific outcome; not **overly attentive** (makes people nervous) nor **indifferent** (people stop caring about performance).

---
## R3.6b — Nielsen & Molich (CHI 1990), "Heuristic Evaluation of User Interfaces" ⭐⭐⭐

**Main idea:** **heuristic evaluation** is an **informal** usability method (evaluators look at an interface and comment). **Individual evaluators are quite bad** (they find only **20–51%** of problems), but **aggregating 3–5 independent evaluators** finds most problems cheaply.

- Authors: **Jakob Nielsen** (Technical University of Denmark) and **Rolf Molich** (Baltica A/S).
- **Four ways to evaluate a UI** ⭐:
  1. **Formally** (analysis techniques): not yet generally applicable in real projects.
  2. **Automatically** (computerized procedures): **completely infeasible** except for a few primitive checks.
  3. **Empirically** (experiments with test users): best, but often **not done** (lack of time, expertise, inclination or tradition). **Only 6% of Danish software companies** used think-aloud, and **none** used other empirical or formal methods.
  4. **Heuristically** (looking at the interface and judging by opinion): **what most real-life evaluations are**, yet barely studied because researchers saw it as inferior.
- Guideline collections (**Smith & Mosier 1986**) have **~1,000 rules**, which intimidates developers, so people rely on intuition. The authors cut complexity **by two orders of magnitude** to **9 heuristics** that can be taught in **one lecture**.

### The 9 usability heuristics (Molich & Nielsen 1990) ⭐⭐⭐
1. **Simple and natural dialogue**
2. **Speak the user's language**
3. **Minimize user memory load**
4. **Be consistent**
5. **Provide feedback**
6. **Provide clearly marked exits**
7. **Provide shortcuts**
8. **Good error messages**
9. **Prevent errors**
- ⚠ These **9 (1990)** are the predecessor of Nielsen's later **10 heuristics** (Lesson 2.5). They seem "obvious", but the results show they're **hard to apply**.

### Method: four experiments ⭐⭐
- **Non-experts** evaluated an interface and **wrote reports** of usability problems; reports were **scored against the authors' list** of known problems. ⚠ The authors had to **add problems their evaluators found** that they'd missed, so **even usability experts aren't perfect**. Scoring was **liberal**.

| Experiment | Interface | Evaluators | Known problems | Avg. found |
|---|---|---|---|---|
| 1 **Teledata** | Danish **videotex** system (10 **screen dumps**, incl. SAS airline subsystem): **specification only** | **37 CS students** (had the heuristics lecture) | 52 | **51%** |
| 2 **Mantel** | "**Manhattan Telephone**" phone-number lookup design: **one screen** on a **single written page** | **77 readers of Danish *Computerworld*** (mostly **industry professionals**; **no** lecture) | 30 | **38%** |
| 3 **Savings** | **Voice response** (touch-tone) system for a savings bank: **live** | **34 CS students** | 48 | **26%** |
| 4 **Transport** | Voice response for **Copenhagen bus** info: **live** | same 34 students | 34 | **20%** |

- **Consistency across systems**: the **square (pound) key** meant end-of-command in Savings but "**return to main menu**" in Transport, and even had **different names**. Four shared inconsistency problems.
- The same students' performance on Savings vs. Transport correlated only **weakly (R² = 0.33)**: **ability to find problems is not very consistent** across interfaces.
- Usability **experts** are probably better than average professionals (from observing real users over the years).
- Example problems:
  - **Mantel overwrites the typed phone number** (found by 95%).
  - Transport jumps to the main menu **without indication** (62%).
  - "**UNKNOWN IP**" error message (54%).
  - Savings' **online help is undiscoverable** without the printed guide (35%).
  - Transport organized by the company's **internal departments instead of bus numbers** (12%).
- **Validity** argument: (1) these are **obvious** problems by established knowledge; (2) **at least 34 people** worked through each system, so major problems would likely surface. The set of problems isn't fixed: a problem is something that would **bother some users during reasonable use**; fixing it needs a **trade-off analysis**.
- **Limitation**: they only looked at individual problems at the **polishing stage**, not **holistic** comparisons (choosing between products or design approaches).

### Results ⭐⭐⭐
- ⭐ **Heuristic evaluation is difficult**: individuals found **51%, 38%, 26%, 20%** (even the best case only half). Still, **finding some problems beats finding none**.
- Distributions are roughly **normal**: most evaluators are average, a few very good, a few bad. Individual-differences ratio (**Q3/Q1 ≈ 2**), similar to text editing (Egan).
- **The harder the interface, the larger the individual differences.** **Voice interfaces were hardest**: **extremely low persistence** (messages vanish as soon as they're spoken, so there's no time to ponder).
- **Few false positives**; a false positive is usually found by **only one** evaluator, so the group can talk them out of it (or an empirical test arbitrates).
- Recommend **not relying exclusively** on heuristic evaluation; supplement with **think-aloud**. Only tested on **small-scale** interfaces.

### Aggregated evaluations ⭐⭐⭐
- ⭐ **Good evaluators don't simply find a superset of poor evaluators' problems.** **Poor evaluators sometimes find hard problems**, and **good evaluators sometimes miss easy ones** (Figure 3). Problem-finding is **not a perfect cumulative (Guttman) scale**: reproducibility **0.85** vs. minimal marginal **0.80**, a coefficient of scalability of only **0.06**.
- So **aggregates** (pooling problems from several evaluators, combined by an authority or a group meeting) do **far better than the best individual**. People readily **agree a problem exists once pointed out**; the hard part is **finding** it.
- **Monte Carlo** random aggregates (thousands per size): the curve **rises steeply from 1 to ~5 evaluators**, flattens from **5–10**, with **diminishing returns at ~10**. **Five evaluators find about two-thirds** of problems (even for hard Transport, over half).
- ⭐ Evaluators should work **independently first**, then compare (working together would **bias** them toward the same approach and **reduce variety**, and variety is why aggregation works).

### Conclusions ⭐⭐⭐
- **Don't rely on a single evaluator.** Use **3–5 evaluators** working **independently**; spend additional resources on **other methods**.
- **Advantages of heuristic evaluation:**
  1. **Cheap.**
  2. **Intuitive**, easy to motivate people to do.
  3. **No advance planning** required.
  4. **Usable early** in development.
- **Disadvantages:** it identifies problems **without directly suggesting solutions**; it's **biased by the evaluators' current mindset**; it **normally doesn't generate breakthroughs**.

---
## R3.6c — Polson, Lewis, Rieman & Wharton (1992), "Cognitive Walkthroughs: A Method for Theory-Based Evaluation of User Interfaces" (*Int. J. Man-Machine Studies*; University of Colorado Boulder) ⭐⭐⭐

**Main idea:** the **cognitive walkthrough** is a **theory-based evaluation method used early in design**. It adapts **software-engineering design walkthroughs** (hand-simulating code) to **hand-simulate the user's cognitive activities**, checking whether users can **learn the task by exploration**. Its **focus is ease of learning**.

### Overview ⭐⭐
- Goal: assess usability **and assign causes to problems** early, **before an implementation or even a mock-up exists**, **without testing users**. It must be usable by **software developers** under real time and resource constraints. (**Bellotti 1990**: theory-based methods aren't applied in practice because they're **not usable in real design contexts**.)
- Same organization as other design walkthroughs (architecture, requirements, document, code): **the author presents the design to a group of peers**, who evaluate it against **explicit criteria**. Here the criteria are the **cognitive processes** needed to perform tasks.
- **Purpose:** evaluate **how easily users can perform a task with little or no formal instruction or coaching**.
- **Inputs** ⭐: (1) a **detailed design description** of the UI; (2) a **task scenario**; (3) **explicit assumptions about the user population and context of use**; (4) the **sequence of actions** a user could follow to complete the task successfully.
- Reviewers step through the actions, identifying those **hard for the average user to choose or execute**. ⭐ **Claims of "no difficulty" *and* claims of "problem" must both be supported by theory, empirical data, or relevant experience and common sense.** In essence: a **hand simulation of the cognitive processes needed to successfully *guess* the correct action sequence**.
- Especially suited to **walk-up-and-use systems** (**ATMs, telephone-based applications**) and **new functions in frequently used applications**, where users learn **by exploration**. General guidelines (Smith & Mosier) aren't specific enough, and empirical learnability tests usually come **too late**.

### Theory of learning by exploration ⭐⭐
- Based on **Polson & Lewis (1990)**'s exploration model, related to **Norman's theory of action** (goal → plan → execute → evaluate feedback → revise goals: the cyclic model).
- Built within **Kintsch's construction-integration model**: an initial **goal structure** (like **GOMS goal hierarchies**) is built from the task; goals are **propositions** linked to background knowledge, perceived objects and actions; **activation spreads** from the top goal; an action executes when **sufficiently activated**; the system response is interpreted, accomplished goals are deactivated, and new propositions are added.
- ⭐ **Label-following strategy** (naive users): choose an action whose **label shares terms with the current goal** (goal "turn system off" → press the button labeled "**off**"). The associative path = goal ↔ label ↔ button (location) ↔ press action. **Failure points**:
  - the label **doesn't share terms** with the goal;
  - the label **isn't clearly on the button**;
  - the user **doesn't know buttons can be pressed**;
  - **competing labels** also match the goal.
  - Unlabeled actions or symbolic labels ("**I/O**" instead of on/off) require **assumed knowledge**; the walkthrough makes these assumptions **explicit**.
- Users' initial goals are **incomplete** (this is **not routine skill** like GOMS assumes); **goal fragments are generated as they interact, driven mostly by prompts and feedback**.
- **Prompts, labels and menu items + background knowledge → specific action goals** ("press P to play messages" → goal "press P").
- An "**action**" = an **atomic** action (one key) **or a well-practiced sequence** the user group can do easily ("Select Print from the File menu" for an experienced Mac user).
- **Feedback** drives goal revision: deactivate accomplished goals; add new subtask goals; post error-recovery goals if there's no sign of progress.

**"And-then" goal structures & supergoal kill-off** ⭐⭐⭐
- Many goals come as an **ordered sequence of subgoals** ("**and-then**" structures). ATM example: "give the system my PIN" = **type the PIN *and then* press ENTER**.
- Each goal has a "**want-to**" node (the intention) and a "**done-it**" node (achievement). Activation reaches the second subgoal only if the original goal is still active **and** the first subgoal is done.
- ⭐ **Supergoal kill-off**: when the **first subgoal is very similar to the supergoal** ("type PIN" ≈ "give PIN"), completing it can **prematurely deactivate the supergoal**, so the **next subgoal (pressing ENTER) never happens**. Also called the "**omitting secondary subgoals**" problem (Young et al.) or the "**semicolon problem**" (forgetting a statement's terminating semicolon). It often shows up as a **missing delimiter**.

### The procedure ⭐⭐⭐
- Guided by **printed forms** (like an **income tax form**: lets analysts **without cognitive-psychology training** implicitly apply the model).
- **Phase 1: Preparation**
  1. **Choose a suite of representative tasks** (from the user's view). Include **sequences of basic tasks**: ⭐ **transitions between subtasks are frequent sources of problems** (bank-by-phone: check whether a check cleared → query balance → transfer funds).
  2. **Describe the task** from the **first-time user's** point of view (realistic terms, no system jargon; the task decomposition; needed background knowledge).
  3. **Determine the correct action sequence**: ⭐ use **the best sequence the interface offers** (fewest obstacles). If an inferior one shows problems, little is learned. Analyze **all** alternative acceptable sequences. **Granularity**: start **finely divided** and only collapse when no problem is hidden (collapsing "type PIN" + "press ENTER" would **hide supergoal kill-off**).
  4. **Identify the anticipated user population** (a fairly uniform group; their relevant background knowledge).
  5. **Describe the user's initial goals** (what they're **likely** to have, not what they *should* have; with **percentages** for alternative goal structures; mark and-then structures).
- **Phase 2: Evaluation of each action** (one form per action; many items ask for the **% of users who would fail**, to rank severity). Three sections:
  1. **Goal structure for this step**: what are the **correct goals**, and the **mismatch with likely goals** (missing goals, dropped goals, or unwanted goals carried over)? These are **goal problems**.
  2. **Choosing and executing the action** (assuming correct goals): these are **action problems**.
     - **2.1 Availability**: is it obvious the correct action is possible? (Hidden keyboard shortcuts.)
     - **2.2 Label**: what label is associated?
     - **2.3 Link of label to action**.
     - **2.4 Link of label to goal**.
     - **2.5 No label**: how will users relate the action to the goal?
     - **2.6 Wrong choices**: competing actions.
     - **2.7 Time-out**: enough time?
     - **2.8 Hard to do**: physically tricky (simultaneous keys, small touch targets)?
  3. **Modification of the goal structure** (after the system's response):
     - **3.1 Quit or back up**: do users see progress?
     - **3.2 Accomplished goals**: is it obvious they're done?
     - **3.3 Incomplete goals that look accomplished.**
     - **3.4 "And-then" structures**: check for **supergoal kill-off**.
     - **3.5 New goals in response to prompts.**
     - **3.6 Other new goals.**
- ⭐ **Goal problems vs. action problems**: a **goal problem** = the user is trying to **do the wrong thing**; an **action problem** = the user is trying to **do the right thing but can't figure out how**. How the designer specifies the "correct" goals decides which kind of problem appears: **natural goals → action problems** (fix with labels); **less natural goals → goal problems** (fix with prompts or training).

### Example: "Forward your calls" (phone system) ⭐⭐
- Task: forward all calls to **492-1234** when calls are already forwarded to 492-1111. Evaluated as **walk-up-and-use** (one author, **Clayton Lewis**, really struggled with it, having skipped the training).
- **Correct sequence**: (1) pick up the handset; (2) press **##7** (clear forwarding); (3) hang up; (4) pick up the handset; (5) press ****7** (start forwarding); (6) press **21234** (extension digits only); (7) hang up.
- Findings:
  - **~75% of users won't form the goal of *clearing* forwarding first** (the main goal problem).
  - **Competing template labels**: "TRANSFER ALL CALLS… CLEAR **##3**" vs. "CALL FORWARD ALL… CLEAR **##7**" → ~25% might press ##3.
  - **25%** might miss the label in all the text.
  - Feedback is just "**bip bip bip**" (uninformative).
  - Users won't know to **hang up** after clearing.
  - **No prompt** to dial the destination, which must be **only the extension**.
- **Three remedies**: (1) **training** (to bring the right goal structure); (2) **prompts** telling users to clear; (3) ⭐ **change the system so clearing isn't required**, "**obviously the best, if technically feasible**." After changes, **re-walk the entire task**, since a changed label could mismatch a goal anywhere.

### Experience with the method ⭐⭐
- **Lewis et al. (1990)**: four **answering-machine** interfaces. The walkthrough found **~50% of observed user errors**; the **false alarm rate was ~75%** (predicted but not observed). "Promising but not outstanding."
- **Student projects**: voicemail directory (**50%** of think-aloud errors found); text editor (~30% overlap, **>70% of the most serious** ones); document routing (**all problems, no false alarms**, but a single simple task).
- **Jeffries et al. (1991)**: compared 4 methods on a beta graphical workstation interface:

| Method | Applied by | Problems found |
|---|---|---|
| **Heuristic evaluation** | **UI professionals** | **105** (most successful, but needs several **experienced** evaluators) |
| **Usability testing** (6 subjects) | human-factors professional | **31** (rated high, but **costly**) |
| **Guidelines** | software engineers | **35** |
| **Cognitive walkthrough** | software engineers | **35** |

  - Walkthrough ✓: **usable by software developers**; helps **define users' goals and assumptions**. ✗: needs a **method to define tasks**; **time-consuming**; **misses "general and recurring problems"**.
- **Evolution**: newcomers can apply it, but **cognitive-science backgrounds help** (goal structures are new to many designers); the **developers themselves are best** at it; forms were revised for inexperienced analysts and became **more detailed**.
- **Differences between analysts**: poor procedural control (different paths, forgotten steps), different care in specifying goals, uncertain facts ("does the user know what a **pound sign** is?"), and differences in noticing. **Group analysis** integrates viewpoints better than individuals.
- ⚠ **It's tedious**: repetitive form-filling; they're exploring **automatic prompting**.
- **Current appraisal**: favorable. **In-depth analysis with much less effort than explicit modeling**; it can't find all problems but **identifies empirical questions** that focus later testing.

### Comparison with other methods ⭐⭐
- **GOMS / CCT (Cognitive Complexity Theory, Kieras & Polson)**: model **routine cognitive skills**; give **quantitative time** (and CCT **training-time**) predictions. ⚠ They **don't model exploration** or predict **errors** (slips, conceptual confusions), so they **supplement but don't replace** walkthroughs.
- **PUMs (Programmable User Models)** (Young et al.): based on **SOAR**; the analyst writes **executable "instructions"**; problems appear where instructions are hard to write. PUMs assume users **know a lot** (complex reasoning) and focus on **user knowledge**; walkthroughs assume users **know little** (guided by **superficial cues**) and focus on **the interface**. Walkthroughs ask "**where will problems occur?**"; PUMs ask "**what instructions suffice?**".
- **Problems with executable simulations**: (1) **writing them is an unacceptable burden** (special tools and skills; developers won't write a program as complex as the system just to evaluate usability); (2) hard to simulate sub-processes like **text comprehension**; (3) hard to **map simulation failures back to interface features**.
- **Other walkthroughs**: **Bias's (1988) usability walkthroughs** (a panel of users and designers step through tasks); **Nielsen & Molich**'s less structured heuristic approach (3–5 evaluators find most problems). These **don't systematically consider mental operations** (goal formation) and **aren't tied to a theory**, so they **can't easily incorporate new insights**. Nielsen & Molich's principles probably **wouldn't catch the call-forwarding goal problem** or **supergoal kill-off**. Comparative tests are needed.
- **Guidelines** (Smith & Mosier, Rubenstein & Hersh): some lack support, some are **outdated** (24×80 displays), some are **valid but hard to apply** ("**minimize working memory load**", but how?), and they **can't handle complex trade-offs**. ⚠ The walkthrough checks only **whether users can complete a task, not whether they enjoy it** ("avoid blaming the user" is out of scope). But analyzing a prompt in context beats "**use simple and natural dialog**."
- **Iterative design with user testing** (Gould & Lewis): ⭐ **user testing finds problems the walkthrough misses, so it is essential**. But a **walkthrough before testing** is worthwhile (fix likely problems first and **focus testing**), and the walkthrough **explains causes** (**goal vs. execution problems**), which raw observation often can't.
- **Claims extraction** (Carroll): the walkthrough can help extract claims from existing designs, not as a substitute for theory but as a way to apply it.
- **Distinguishing characteristics of the cognitive walkthrough** ⭐⭐:
  1. **No executable simulation** (a **partial hand simulation**).
  2. **Focus on users' mental operations**.
  3. **Uses task context** (problems only within specific tasks; no general good/bad judgments).
  4. **Links to the interface** (ties mental processes to specific prompts and cues).
  5. **Role of theory**: derived from a model of exploration and **updatable**.

### Other uses ⭐
- **Capturing design rationale** (tasks, goal structures, how prompts should guide goals).
- **Designers' self-criticism** very early (before calling in usability specialists). Carroll's suggestion: invert the form to **generate** designs (supply a label linked to the action and goal).
- **Non-walk-up-and-use systems** too (e.g. **Microsoft Word table features**).

---
