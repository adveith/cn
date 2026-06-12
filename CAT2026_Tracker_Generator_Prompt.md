# PROMPT: Generate CAT 2026 Daily Tracker Word Document

---

## CONTEXT FOR THE AI / DEVELOPER EXECUTING THIS PROMPT

You have access to a source file: `CAT2026_Preparation_Plan.md`

This file contains a complete 168-day CAT 2026 preparation plan for a working professional targeting 99+ percentile. The exam date is **November 29, 2026**. The plan starts **June 15, 2026** and covers:
- 6 preparation phases
- 168 individual days with topic-level detail
- 27 full mock tests
- 15+ sectional tests
- Daily deliverables, practice targets, vocabulary clusters, and faculty guidance
- Weekly faculty review notes

Your task is to generate a **Microsoft Word document (.docx)** that serves as the student's **single, complete, physical daily tracker** — a document they can print, annotate, and use every single day without needing to refer back to the source MD file.

Use **python-docx** (or equivalent Word-generation library) to produce this document. The document must be self-contained, print-ready, and visually organized. Every table, heading, color, spacing, and guidance block described below must be implemented exactly.

---

## DOCUMENT ARCHITECTURE OVERVIEW

The final Word document must contain the following **11 major sections**, in this exact order:

```
Section 1:  Cover Page
Section 2:  How to Use This Tracker (3 pages)
Section 3:  Master Progress Dashboard (2 pages)
Section 4:  Phase Overview Cards (1 page per phase = 6 pages)
Section 5:  Monthly Target Sheets (1 page per month = 6 pages)
Section 6:  Mock Test Master Log (3 pages)
Section 7:  Weekly Planner + Weekly Faculty Notes (1 double-page spread per week = 24 weeks = 48 pages)
Section 8:  Daily Log Pages (1 page per day = 168 pages)
Section 9:  Error Log Master Sheet (8 pages)
Section 10: Vocabulary Progress Tracker (4 pages)
Section 11: Exam Day Strategy Card (2 pages, designed to be cut out and carried)
```

**Estimated total pages:** 250–280 pages

---

## SECTION 1: COVER PAGE

**Full page. No page number. Centered vertically and horizontally.**

Design:
- Top: Thick horizontal rule (3pt, dark navy blue: #1B2A4A)
- Student Name field (large, bold, 28pt): `[YOUR NAME]`
- Below: `CAT 2026 PREPARATION TRACKER`  (36pt, bold, dark navy)
- Below: `99+ Percentile | Working Professional | June 15 – November 29, 2026` (14pt, italic, slate gray)
- Center: A large filled box (shaded, dark navy background, white text) containing:
  ```
  168 DAYS   |   27 MOCKS   |   3,000+ QUESTIONS
  100+ RC PASSAGES   |   750+ VOCABULARY WORDS
  ```
- Below box: `"Discipline is not a constraint. It is the only path to freedom."`  (12pt, italic, centered)
- Bottom rule matching top
- Bottom right: `Prepared By: CAT Faculty Mentor | Start Date: June 15, 2026 | Exam: November 29, 2026`

---

## SECTION 2: HOW TO USE THIS TRACKER

**3 pages. Page numbers begin here (Roman numerals: i, ii, iii).**

### Page i — The System Philosophy

**Heading:** HOW THIS TRACKER WORKS (16pt, bold, navy)

**Body text (12pt, normal):**

```
This tracker is not a planner. It is a mirror.

Every day you open this document and fill in the Accountability Table, you are
confronting the gap between the person you intend to be and the person you actually
became that day. The goal is to make that gap smaller, every single day, until it
disappears on November 29.

The tracker has three layers:

LAYER 1 — PLAN (Pre-filled from your faculty's plan)
Each day's page already contains your topics, targets, and deliverables. You do not
need to think about what to study — that decision was made for you months ago by your
plan. Your only job is to execute it.

LAYER 2 — TRACK (Fill-in sections)
Every evening before sleeping, you must complete four things:
  (1) The Daily Accountability Table (5 rows, fill in Completed and Accuracy columns)
  (2) The Mistake Log Entry (write every wrong answer's topic and the correct concept)
  (3) The Day's Honest Assessment: One sentence. "Today I was [discipline level]: ___"
  (4) Tomorrow's Preparation: Read tomorrow's page before sleeping (2 minutes)

LAYER 3 — REVIEW (Weekly Analysis)
Every Sunday evening, you must complete the Weekly Review page. This is non-negotiable.
The weekly review is where improvement happens — not during practice, but during reflection.

THE CARDINAL RULES OF THIS TRACKER:
  Rule 1: No blank days. If you missed a session, write "MISSED" and the reason.
  Rule 2: Never falsify accuracy. A falsified tracker is worthless.
  Rule 3: The Mistake Log is more valuable than the practice itself. Fill it religiously.
  Rule 4: Read the Faculty Guidance section every Sunday. Do not skip it.
  Rule 5: Your mock score trend is your real-time percentile. Watch it weekly.
```

### Page ii — Symbols, Color Codes, and Conventions

**Heading:** SYMBOLS AND COLOR CODING GUIDE

**Color Coding System (describe with colored squares in Word):**

| Color | Hex | Used For |
|-------|-----|----------|
| Dark Navy (#1B2A4A) | | Phase headers, section titles, cover |
| Teal (#006D77) | | Phase 1 (Concept Building) |
| Forest Green (#2D6A4F) | | Phase 2 (Advanced Solving) |
| Amber (#E9C46A) | | Phase 3 (Mixed Practice) |
| Orange (#F4A261) | | Phase 4 (Sectional Tests) |
| Coral (#E76F51) | | Phase 5 (Mock Test Phase) |
| Deep Burgundy (#6D2B3D) | | Phase 6 (Final Strategy) |
| Light Gray (#F5F5F5) | | Table background (alternate rows) |
| Green fill (#D4EDDA) | | Target achieved (accuracy ≥ target) |
| Amber fill (#FFF3CD) | | Near target (within 5% below) |
| Red fill (#F8D7DA) | | Below target (>5% below) |

**Symbols Used in Daily Log Pages:**

```
✓  = Task completed fully
◑  = Task partially completed (note what was left)
✗  = Task not attempted
★  = Excellent performance (accuracy ≥ 85%)
▲  = Improving vs. yesterday
▼  = Declining vs. yesterday
⚠  = Warning — review this concept
🔴 = Red Flag question (wrong twice — add to red flag list)
📖 = Add to formula book
```

**Accuracy Traffic Light:**

```
■ GREEN   = At or above target accuracy for this phase
■ AMBER   = Within 5% below target accuracy
■ RED     = More than 5% below target accuracy — action required tonight
```

**Section Label Key:**
- QA = Quantitative Aptitude
- VARC = Verbal Ability and Reading Comprehension
- DILR = Data Interpretation and Logical Reasoning
- RC = Reading Comprehension passage
- VA = Verbal Ability (Para Jumble / Para Summary / Odd Sentence Out)
- PJ = Para Jumble | PS = Para Summary | OS = Odd Sentence Out

### Page iii — Cumulative Tracking Reference Card

**Heading:** CUMULATIVE TRACKING TARGETS (REFERENCE)

**Print this page in color and paste on your study room wall.**

Large table showing cumulative targets month by month:

| Month | QA Questions | DILR Sets | RCs | VA Questions | Full Mocks | Sectional Tests |
|-------|-------------|-----------|-----|-------------|------------|-----------------|
| By June 30 | 250 | 10 | 20 | 40 | 1 (diagnostic) | 0 |
| By July 31 | 850 | 35 | 60 | 120 | 1 | 2 |
| By Aug 31 | 1,600 | 70 | 110 | 220 | 5 | 6 |
| By Sep 30 | 2,350 | 105 | 160 | 320 | 10 | 12 |
| By Oct 31 | 2,850 | 135 | 200 | 400 | 18 | 22 |
| By Nov 29 | 3,200 | 155 | 225 | 450 | 27 | 27 |

Below this table: **Running Total Boxes** (fill-in boxes for each metric, to be updated weekly):

```
DATE UPDATED: _____________

QA Questions Solved:    [        ]  / 3,200   ( ___% of target )
DILR Sets Solved:       [        ]  /   155   ( ___% of target )
RCs Completed:          [        ]  /   225   ( ___% of target )
VA Questions:           [        ]  /   450   ( ___% of target )
Full Mocks Taken:       [        ]  /    27   ( ___% of target )
Sectional Tests:        [        ]  /    27   ( ___% of target )
Vocabulary Words:       [        ]  /   750   ( ___% of target )
```

---

## SECTION 3: MASTER PROGRESS DASHBOARD

**2 pages. Updated by the student weekly (every Sunday).**

### Page 1 — Mock Score Trend Chart

**Heading:** MOCK SCORE MASTER LOG AND TREND

A large hand-drawn-style line graph template (printed grid with X and Y axes):
- X-axis: Mock numbers 1–27
- Y-axis: Score 0–198 (CAT max = 198), with horizontal reference lines at 100, 120, 140, 155, 170, 198
- Additional reference lines in dashed color:
  - 95th percentile line (approx. score 115) in amber
  - 98th percentile line (approx. score 140) in orange
  - 99th percentile line (approx. score 158) in red
  - 99.5th percentile line (approx. score 170) in dark red
- Student plots their mock scores manually using a marker

Below the graph: A compact table:

| Mock # | Date | Source | VARC | DILR | QA | Total | Percentile Est. | Improvement |
|--------|------|--------|------|------|----|-------|-----------------|-------------|
| 1 (Diagnostic) | Jun 15 | Self | | | | | Baseline | — |
| 2 | Aug 9 | SimCAT | | | | | | |
| ... (rows for all 27 mocks) |

### Page 2 — Accuracy Trend Tracker + Phase Completion Grid

**Top half:** Three side-by-side mini tables (one per section), each with 28 rows (one per week):

**QA Accuracy by Week:**
| Week | Date | Questions | Correct | Accuracy | Phase Target | Status |
|------|------|-----------|---------|----------|-------------|--------|
| 1 | Jun 15–21 | | | % | 65% | |
| 2 | Jun 22–28 | | | % | 67% | |
| ... (all 24 weeks) |

Identical tables for DILR Accuracy by Week and VARC Accuracy by Week.

**Bottom half:** Phase Completion Grid — Six large checkbox clusters:

```
PHASE 1 (Jun 15 – Jul 31)  [TEAL]
□ Number System Complete         □ Arithmetic Complete
□ Basic Algebra Complete         □ DILR Charts + Arrangements
□ RC Fundamentals Complete       □ VA Types Introduced
□ 700+ QA Questions Solved       □ 35+ DILR Sets Solved
□ 40+ RCs Completed              □ Phase 1 Mock Score: ___

PHASE 2 (Aug 1 – Sep 7)  [FOREST GREEN]
□ Advanced Algebra Complete      □ Advanced Geometry Complete
□ Counting + Probability         □ Advanced DILR (Tournaments, Networks)
□ Abstract RC Types              □ Complex Para Jumbles
□ 600+ Advanced QA Questions     □ 30+ CAT-Level DILR Sets
□ 40+ RCs Completed              □ Phase 2 Mock Score: ___

PHASE 3 (Sep 8 – Oct 5)  [AMBER]
□ Mixed QA Practice (no topics)  □ DILR Set Selection Mastered
□ RC Speed: 240 WPM achieved     □ VA Accuracy: 72%+ achieved
□ QA: 25Q in 40 min, 78%+ acc.  □ 5 Full Mocks Completed
□ Personal Strategy Finalized    □ Phase 3 Best Mock Score: ___

PHASE 4 (Oct 6 – Oct 26)  [ORANGE]
□ 5 QA Sectional Tests Done      □ 5 VARC Sectional Tests Done
□ 5 DILR Sectional Tests Done    □ QA: 82%+ accuracy achieved
□ DILR: 80%+ accuracy achieved   □ VARC: 78%+ accuracy achieved
□ All Red Flag questions resolved □ Phase 4 Best Mock Score: ___

PHASE 5 (Oct 27 – Nov 15)  [CORAL]
□ 12+ Full Mocks Completed       □ 155+ Score Achieved in Any Mock
□ Zero new conceptual errors     □ Stamina: No fatigue in 3rd hour
□ Strategy documented + tested   □ Phase 5 Best Mock Score: ___

PHASE 6 (Nov 16 – Nov 29)  [DARK BURGUNDY]
□ Formula Book: Final Review     □ Vocabulary: 750+ words tested
□ Strategy Document Final        □ Mock #27 Completed
□ Sleep normalization done       □ READY FOR NOVEMBER 29
```

---

## SECTION 4: PHASE OVERVIEW CARDS

**1 page per phase (6 pages total). Use the phase's assigned color as the page header background.**

Each Phase Overview Card contains:

**A. Phase Header (full-width colored band at top)**
- Phase number and name (large, white, bold)
- Date range and duration
- "PHASE COLOR" used as background

**B. Phase Mission Statement (1 paragraph, 12pt)**
Pull verbatim from the source plan's Phase description.

**C. Topic Coverage Table**
Three columns: QA Topics | VARC Topics | DILR Topics
List every sub-topic within each, with a small checkbox next to each item.

**D. Phase Targets Box (bordered, lightly shaded)**
```
QA Questions Target:        [___] / [target from plan]
DILR Sets Target:           [___] / [target from plan]
RCs Target:                 [___] / [target from plan]
VA Questions Target:        [___] / [target from plan]
Accuracy Targets:
  QA: ___% (target: __%)   DILR: ___% (target: __%)   VARC: ___% (target: __%)
Best Mock in Phase:         [___] / 198
```

**E. Phase Completion Declaration Box (to be signed)**
```
I completed Phase [X] on: _____________

My assessment:
□ Exceeded all targets   □ Met all targets   □ Met most targets   □ Fell short

My one biggest improvement from this phase:
______________________________________________

My one biggest gap entering the next phase:
______________________________________________

Signature: ________________________  Date: __________
```

---

## SECTION 5: MONTHLY TARGET SHEETS

**1 page per month (6 pages: June, July, August, September, October, November).**

Each Monthly Target Sheet layout:

**Top: Month Header**
- Month name in large bold, phase color for that month
- Dates active: "June 15–30" or "July 1–31" etc.
- Phase name

**A. Calendar Grid**
- A printed calendar grid for that month (standard 7-column weekly grid)
- Each cell contains: Date (large, bold) + Day abbreviation + a tiny 1-line preview of that day's QA topic
  - Example: Cell for June 15: `15 Mon | NS: Divisibility`
  - Example: Cell for June 22: `22 Mon | NS: Adv. Remainders`
- Color-code cell backgrounds: Mon–Sat cells = light phase color; Sunday cells = slightly darker
- Cells for non-plan days (June 1–14) should be gray/hatched
- Each cell has a tiny checkbox in the corner (tick when day's tasks are complete)

**B. Monthly Targets Box**
Pull from Part 4 (Month-wise Targets section) of the MD file:
- Chapters to finish: list
- Question targets: QA / DILR / RC / VA
- Mock targets
- Accuracy targets
- Percentile goal

**C. Monthly Tracking Table (fill-in weekly)**

| Week | QA Done | DILR Done | RC Done | VA Done | Mocks | Best Accuracy (QA/DILR/VARC) |
|------|---------|-----------|---------|---------|-------|------------------------------|
| Week 1 | | | | | | |
| Week 2 | | | | | | |
| Week 3 | | | | | | |
| Week 4 | | | | | | |
| **MONTH TOTAL** | | | | | | |
| **TARGET** | | | | | | |
| **Achieved?** | ✓/✗ | ✓/✗ | ✓/✗ | ✓/✗ | ✓/✗ | ✓/✗ |

**D. Monthly Reflection Box (fill at end of month)**
```
Month Completed: ____________

What I'm proud of this month:
_____________________________________________________

What I must fix next month:
_____________________________________________________

Topics to carry over (not fully mastered):
_____________________________________________________

Next month's single most important focus:
_____________________________________________________
```

---

## SECTION 6: MOCK TEST MASTER LOG

**3 pages.**

### Page 1 — Mock Schedule and Planning

**Heading:** MOCK TEST SCHEDULE (PRE-PLANNED)

A full table showing all 27 planned mocks:

| Mock # | Planned Date | Day | Source Recommended | Section | Planned Score Target |
|--------|-------------|-----|-------------------|---------|---------------------|
| M-01 | Jun 15 | Mon | Self (Diagnostic) | All 3 | Baseline |
| M-02 | Aug 9 | Sun | SimCAT / AIMCAT | All 3 | 100+ |
| M-03 | Aug 16 | Sun | IMS SimCAT | All 3 | 108+ |
| M-04 | Aug 23 | Sun | CL Mock | All 3 | 115+ |
| M-05 | Aug 30 | Sun | AIMCAT | All 3 | 120+ |
| M-06 | Sep 6 | Sun | SimCAT | All 3 | 125+ |
| M-07 | Sep 13 | Sun | CL Mock | All 3 | 128+ |
| M-08 | Sep 20 | Sun | AIMCAT | All 3 | 130+ |
| M-09 | Sep 27 | Sun | SimCAT | All 3 | 132+ |
| M-10 | Oct 4 | Sun | IMS SimCAT | All 3 | 135+ |
| M-11 | Oct 11 | Sun | CL Mock | All 3 | 138+ |
| M-12 | Oct 18 | Sun | AIMCAT | All 3 | 140+ |
| M-13 | Oct 20 | Tue | SimCAT (Weekday) | All 3 | 140+ |
| M-14 | Oct 22 | Thu | CL Mock (Weekday) | All 3 | 143+ |
| M-15 | Oct 24 | Sat | AIMCAT | All 3 | 145+ |
| M-16 | Oct 27 | Tue | SimCAT | All 3 | 148+ |
| M-17 | Oct 29 | Thu | IMS | All 3 | 150+ |
| M-18 | Oct 31 | Sat | CL Mock | All 3 | 152+ |
| M-19 | Nov 3 | Tue | AIMCAT | All 3 | 153+ |
| M-20 | Nov 5 | Thu | SimCAT | All 3 | 155+ |
| M-21 | Nov 7 | Sat | CL Mock | All 3 | 157+ |
| M-22 | Nov 10 | Tue | AIMCAT | All 3 | 158+ |
| M-23 | Nov 12 | Thu | IMS SimCAT | All 3 | 160+ |
| M-24 | Nov 14 | Sat | CL Mock | All 3 | 160+ |
| M-25 | Nov 17 | Tue | AIMCAT | All 3 | 155+ (reduce pressure) |
| M-26 | Nov 20 | Fri | SimCAT | All 3 | 158+ |
| M-27 | Nov 22 | Sun | CL Mock | All 3 | Confidence run |

### Page 2 — Mock Results Log

**Heading:** MOCK RESULTS LOG (FILL AFTER EVERY MOCK)

Large table — each mock gets its own row:

| Mock # | Actual Date | Source Used | VARC Att. | VARC Correct | VARC % | DILR Att. | DILR Correct | DILR % | QA Att. | QA Correct | QA % | Total | Est. %ile | ▲▼ vs prev | 6-Step Analysis Done? |
|--------|------------|-------------|-----------|-------------|--------|-----------|-------------|--------|---------|------------|------|-------|-----------|-----------|----------------------|

(27 rows, one per mock)

**Below table:** Running mock analysis checklist (for each mock, tick when done):

```
For each mock, confirm completion of all 6 analysis steps:
Mock 1:  □ Step 1  □ Step 2  □ Step 3  □ Step 4  □ Step 5  □ Step 6
Mock 2:  □ Step 1  □ Step 2  □ Step 3  □ Step 4  □ Step 5  □ Step 6
[... repeat for all 27 mocks ...]
```

### Page 3 — Mock Error Pattern Tracker

**Heading:** RECURRING ERROR PATTERN TRACKER (Update After Every Mock)

**QA Error Frequency Table** — List of all QA topics, one row each. Student tallies errors:

| QA Topic | M1 | M2 | M3 | M4 | M5 | M6 | M7 | M8 | M9 | M10 | M11–20 | M21–27 | Total Errors | Status |
|----------|----|----|----|----|----|----|----|----|----|-----|--------|--------|-------------|--------|
| Number System: Divisibility | | | | | | | | | | | | | | |
| Number System: HCF/LCM | | | | | | | | | | | | | | |
| Number System: Remainders | | | | | | | | | | | | | | |
| Number System: Cyclicity | | | | | | | | | | | | | | |
| Number System: Factors | | | | | | | | | | | | | | |
| Arithmetic: Percentages | | | | | | | | | | | | | | |
| Arithmetic: P&L | | | | | | | | | | | | | | |
| Arithmetic: SI/CI | | | | | | | | | | | | | | |
| Arithmetic: Ratio | | | | | | | | | | | | | | |
| Arithmetic: TSD | | | | | | | | | | | | | | |
| Arithmetic: T&W + Pipes | | | | | | | | | | | | | | |
| Arithmetic: Alligation | | | | | | | | | | | | | | |
| Algebra: Linear Equations | | | | | | | | | | | | | | |
| Algebra: Quadratic | | | | | | | | | | | | | | |
| Algebra: Inequalities | | | | | | | | | | | | | | |
| Algebra: Functions | | | | | | | | | | | | | | |
| Algebra: Progressions/Series | | | | | | | | | | | | | | |
| Algebra: Logarithms | | | | | | | | | | | | | | |
| Geometry: Lines/Triangles | | | | | | | | | | | | | | |
| Geometry: Circles | | | | | | | | | | | | | | |
| Geometry: Quadrilaterals | | | | | | | | | | | | | | |
| Geometry: Mensuration | | | | | | | | | | | | | | |
| Coordinate Geometry | | | | | | | | | | | | | | |
| Counting/Probability | | | | | | | | | | | | | | |
| Set Theory | | | | | | | | | | | | | | |

**DILR Error Frequency Table** — Same format for DILR set types.

**VARC Error Frequency Table** — Same format for RC question types + VA types.

---

## SECTION 7: WEEKLY PLANNER + FACULTY NOTES

**24 double-page spreads (48 pages). One spread = one week.**

### Left Page: Weekly Planner

**Header (phase color band):**
`WEEK [N] | [Date Range] | Phase [X]: [Phase Name]`

**A. Weekly Goals Box** (pre-filled from the plan)
Pull the "Weekly Goals" verbatim from the source plan for that week.

**B. Weekly Targets Table** (pre-filled targets, fill-in actuals):

| Metric | Weekly Target | Actual | Status |
|--------|--------------|--------|--------|
| QA Questions | [from plan] | | |
| DILR Sets | [from plan] | | |
| RC Passages | [from plan] | | |
| VA Questions | [from plan] | | |
| Full Mocks | [from plan] | | |
| Sectional Tests | [from plan] | | |
| Accuracy — QA | [from plan]% | % | |
| Accuracy — DILR | [from plan]% | % | |
| Accuracy — VARC | [from plan]% | % | |

**C. Week at a Glance** — a 7-row table showing each day's theme:

| Day | Date | Phase/Day# | QA Focus | VARC Focus | DILR Focus | Evening Hrs |
|-----|------|-----------|----------|------------|------------|-------------|
| Mon | | D[N] | [topic] | [topic] | [topic] | 2.5 |
| Tue | | D[N+1] | [topic] | [topic] | [topic] | 2.5 |
| Wed | | D[N+2] | [topic] | [topic] | [topic] | 2.5 |
| Thu | | D[N+3] | [topic] | [topic] | [topic] | 2.5 |
| Fri | | D[N+4] | [topic] | [topic] | [topic] | 2.5 |
| Sat | | D[N+5] | [topic] | [topic] | [topic] | 3.5 |
| Sun | | D[N+6] | [topic] | [topic] | [topic] | 9.0 |

**D. Week Completion Checkboxes** (fill on Sunday evening):

```
□ All 7 days' deliverables completed    □ Formula Book updated
□ Error Log updated for all days        □ Weekly vocabulary test done
□ Weekly analysis completed             □ Next week's plan reviewed
□ Accountability tables all filled      □ Mock/sectional test done (if scheduled)
```

**E. Week's Vocabulary Cluster** (pre-filled from the plan)
List the 70 vocabulary words for this week (7 days × 10 words), grouped by cluster name.

Checkboxes next to each word for: □ Learned □ Used in sentence □ Can recall without notes

### Right Page: Weekly Faculty Notes + Self-Reflection

**Header:** `FACULTY GUIDANCE — WEEK [N]`

**A. Faculty Notes Block** (pre-filled — pull verbatim from the source plan's Weekly Analysis section)
This is the most important section on this page. Pre-fill this exactly from the plan's "Weekly Faculty Review" content for that week. Use a slightly different font (e.g., Times New Roman 11pt italic) to signal that this is "voice of the mentor."

Format it as if the faculty member is speaking directly:
- Common mistakes to watch for this week
- Warning signs
- Priority topics
- Motivational message
- Recovery strategy if behind

**B. Self-Assessment Section** (fill-in on Sunday evening):

```
WEEK [N] SELF-ASSESSMENT  (Complete every Sunday before midnight)

Mock / Sectional Test taken this week: ____________________  Score: ______

My honest accuracy this week:
  QA: ___%  DILR: ___%  VARC: ___%

The single topic I understood BEST this week: _____________________________

The single topic I understand LEAST this week: ___________________________

Did I follow my study schedule every day?  □ Yes — every day  □ 5–6 days  □ 4 days  □ <4 days

If I missed days: The reason was ______________________________________
My recovery plan is ________________________________________________

The faculty note that resonated most with me: ___________________________
________________________________________________________________

My discipline score for this week (1–10): _______

One thing I will do differently next week: ________________________________
________________________________________________________________

Week [N] is complete. I am on track for 99+ percentile.  □ Strongly Agree  □ Agree  □ Not Yet
```

**C. Error Pattern This Week:**
A 3-row mini error log for the week:

| Section | Most Common Error This Week | Root Cause | Fix |
|---------|----------------------------|-----------|-----|
| QA | | | |
| DILR | | | |
| VARC | | | |

---

## SECTION 8: DAILY LOG PAGES

**168 pages — one per day. This is the core of the document.**
**Critical: Every single day must be pre-filled with data from the source plan. No day should be blank or generic.**

### Daily Page Template

**Page dimensions:** Each day occupies exactly ONE full A4 page (or Letter page). Use 1cm margins.

**HEADER BAR (full width, phase color background, white text):**
```
[DAY NAME, DATE]  |  Day [N] of 168  |  Phase [X]  |  Week [W]  |  [PHASE NAME]
```
Example: `MONDAY, JUNE 15, 2026  |  Day 1 of 168  |  Phase 1  |  Week 1  |  CONCEPT BUILDING`

---

**BLOCK A: MORNING SLOT** (small, 1 row, light background)
```
Morning Slot (6:15–8:00 AM)
Vocabulary: [10-word cluster name] — [list all 10 words]
Formula Review: [specific topic to revise, pulled from plan]
```

---

**BLOCK B: STUDY SESSION** (main block, white background)

Format as 3 parallel columns (one per section):

```
┌─────────────────────┬─────────────────────┬─────────────────────┐
│   QUANTITATIVE      │       VARC          │       DILR          │
│   APTITUDE          │                     │                     │
├─────────────────────┼─────────────────────┼─────────────────────┤
│ TOPIC:              │ TOPIC:              │ TOPIC:              │
│ [main topic]        │ [main topic]        │ [main topic]        │
│                     │                     │                     │
│ SUB-CONCEPTS:       │ SUB-CONCEPTS:       │ SUB-CONCEPTS:       │
│ • [sub-concept 1]   │ • [sub-concept 1]   │ • [sub-concept 1]   │
│ • [sub-concept 2]   │ • [sub-concept 2]   │ • [sub-concept 2]   │
│ • [sub-concept 3]   │ • [sub-concept 3]   │ • [sub-concept 3]   │
│ • [sub-concept 4]   │                     │                     │
│                     │                     │                     │
│ SESSION TIME:       │ SESSION TIME:       │ SESSION TIME:       │
│ [start–end]         │ [start–end]         │ [start–end]         │
│                     │                     │                     │
│ PRACTICE TARGET:    │ PRACTICE TARGET:    │ PRACTICE TARGET:    │
│ [N] questions       │ [N] RCs + [M] VA    │ [N] sets            │
│                     │                     │                     │
│ LEARNING GOAL:      │ LEARNING GOAL:      │ LEARNING GOAL:      │
│ [specific goal]     │ [specific goal]     │ [specific goal]     │
│                     │                     │                     │
│ FORMULA BOOK:       │ KEY TECHNIQUE:      │ SET TYPE:           │
│ [what to add]       │ [technique name]    │ [set type name]     │
└─────────────────────┴─────────────────────┴─────────────────────┘
```

All content in BLOCK B must be pre-filled from the source plan for that specific day.

---

**BLOCK C: REVISION** (small box, gray background)
```
REVISION (From Error Log / Previous Days):
Today revise: [specific topics to revise, pulled from plan]
```

---

**BLOCK D: TIMED TEST** (if applicable — only on days with scheduled tests)
If the day has a Sectional Test or Mock Test scheduled, this block appears:
```
TIMED TEST: [Test Name]
Source: [recommended source]  |  Questions: [N]  |  Time: [T] minutes
Target Score: ___/[N]  |  Actual Score: ___/[N]  |  Time Used: ___ min
```

---

**BLOCK E: ACCOUNTABILITY TABLE** (fill-in section — 2 rows per section for neatness)

| Section | Target | Completed | Accuracy | Time Spent | Status (■/■/■) |
|---------|--------|-----------|----------|------------|----------------|
| QA | [N] questions | | % | min | |
| DILR | [N] sets | | % | min | |
| VARC | [N] RC + [M] VA | | % | min | |
| Revision | [topics] | ✓/◑/✗ | — | min | |
| Morning Vocab | 10 words | ✓/◑/✗ | — | — | |
| Timed Test | [if applicable] | | % | min | |

Status column: Fill with colored pen — Green (✓), Amber (◑), Red (✗)

---

**BLOCK F: MISTAKE LOG ENTRY** (fill-in)
```
MISTAKE LOG — [Date]

QA Errors:
Question/Topic: ________________________  My answer: ___  Correct: ___
Root cause: □ Silly mistake  □ Concept gap  □ Misread question  □ Time pressure
Correct approach in 2 lines:
___________________________________________________________________

[Repeat 2 more rows for additional errors]

DILR Errors:
Set type: _________________  Question: _________________
Where I went wrong: ________________________________________
Correct deduction I missed: _________________________________

VARC Errors:
Passage type: _____________  Question type: ________________
My wrong answer trap type: □ Too strong □ Outside scope □ Reversed □ Too narrow □ True but not in passage
Correct reasoning: _________________________________________
```

---

**BLOCK G: DAILY DELIVERABLES CHECKLIST** (pre-filled from plan, fill checkboxes)

```
DELIVERABLES — Complete before sleeping:
□ [Deliverable 1 from plan for this day]
□ [Deliverable 2 from plan for this day]
□ [Deliverable 3 from plan for this day]
□ [Deliverable 4 from plan for this day]
□ Formula Book updated (if applicable)
□ Tomorrow's daily page read (2 minutes)
□ Accountability table filled
□ Mistake log entry made
```

---

**BLOCK H: DAILY CLOSING STATEMENT** (fill-in, bottom of page)

```
Today's discipline level (circle): ELITE  |  SOLID  |  AVERAGE  |  POOR

Today I am most proud of: ________________________________

Tomorrow I must remember: ________________________________

Hours studied tonight: _____  |  Sleep time: _____  |  Day [N]: COMPLETE  □
```

---

**SPECIAL DAILY PAGES (Modified format for certain days):**

For **Sunday** pages (full study day), the page layout expands to include:
- Three session blocks (Session 1, 2, and 3) instead of one
- A Weekly Analysis fill-in section at the bottom
- No "Evening Slot" header — replace with "FULL STUDY DAY"

For **Mock Test days** (27 designated days), the page layout prominently features:
- Large "MOCK TEST DAY" header in the phase color
- Pre-filled: Mock #, planned score target, recommended source
- Full 6-step analysis framework with fill-in boxes for each step
- Dedicated Score Recording Box:
  ```
  MOCK [N] RESULTS
  VARC: ___/24 (___%)  |  DILR: ___/20 (___%)  |  QA: ___/22 (___%)|
  TOTAL: ___/198  |  Est. Percentile: ___  |  vs. Last Mock: [▲/▼/=] ___
  ```

For **Sectional Test days**, same modification but only one section gets the test format.

For **Day 1 (June 15)**, add a special introductory box before Block A:
```
"Today you begin. The score you get in November will be determined by how seriously
you treat today. Not by some burst of effort in October. By the cumulative effect
of 168 days done right. Welcome to your most disciplined chapter."
                                              — Your CAT Faculty Mentor
```

For **Day 100 (September 22)**, add a mid-plan milestone box:
```
DAY 100 MILESTONE
You are exactly 100 days in. Today's question is simple:
Are you on track?
  □ Yes — I have completed ≥ 90% of daily targets
  □ Mostly — I have completed 70–90%
  □ No — I have been inconsistent
If "No": Tonight is your recovery inflection point. Tomorrow is Day 101.
```

For **Day 168 (November 29, CAT Day)**, the page transforms entirely:
```
NOVEMBER 29, 2026 | CAT DAY | Day 168 of 168

"You have taken 27 full mocks. You have solved 3,000+ questions.
You have done everything right. This is Mock #28. You know this exam.
Go execute what you've practiced."

EXAM DAY CHECKLIST:
□ Admit card + ID: Packed last night         □ Route to center: Known
□ Wake-up time: ___  |  Leave time: ___      □ Arrive 45 min early: ___
□ Strategy document: Read this morning       □ Light breakfast: Done
□ Phone silent: Confirmed                    □ Mindset: Calm + Ready

TODAY'S STRATEGY:
VARC: _________________________ (your finalized sequence)
DILR: _________________________ (your finalized selection rule)
QA:   _________________________ (your finalized attempt order)

Golden Rule: One bad question does not define the paper. RESET after every 3 questions.

[Large space for post-exam reflection:]
CAT 2026 COMPLETE.
Overall feel: ________________________________
Estimated score: ____________________________
"On November 29, 2026, I gave everything I had."  □ Yes, I did.
```

---

## SECTION 9: ERROR LOG MASTER SHEET

**8 pages. This is a dedicated error logging section separate from the daily mistake logs.**

**Purpose:** The daily mistake logs capture errors day-by-day. This master sheet aggregates and categorizes ALL errors across the full 168 days. Students should update this weekly.

### Page 1–2: QA Error Master Log

A table with the following columns:
| Date | Mock/Test/Day | Topic | Sub-Topic | Question Description (brief) | My Error | Error Type | Correct Method | Mastered? |
|------|--------------|-------|----------|------------------------------|----------|-----------|----------------|-----------|

Error Type codes: S = Silly | C = Concept | T = Time Pressure | M = Misread | F = Formula forgotten

Leave 40+ rows for QA errors.

Organize by Phase — Phase 1 errors, Phase 2 errors, etc.

### Page 3–4: DILR Error Master Log
Same format but adapted for DILR:
| Date | Set Type | Set Description | My Mistake | Where in Set | What I Should Have Done | Time Lost |

### Page 5–6: VARC Error Master Log
Organized by question type:
| Date | Passage Type | Question Type | My Wrong Choice | Trap Type | Correct Answer Reasoning |

### Page 7: Red Flag Question Register
A specific register for questions wrong twice or more:

| Date First Wrong | Date Second Wrong | Section | Topic | Specific Issue | Mastery Date |
|-----------------|------------------|---------|-------|----------------|-------------|

Target: This register should be EMPTY by October 31. Every red flag question must be resolved.

### Page 8: Error Pattern Summary
Student fills this in monthly:

```
MOST RECURRING ERROR — JUNE: _______________________
MOST RECURRING ERROR — JULY: _______________________
MOST RECURRING ERROR — AUGUST: _____________________
MOST RECURRING ERROR — SEPTEMBER: __________________
MOST RECURRING ERROR — OCTOBER: ____________________
MOST RECURRING ERROR — NOVEMBER: ___________________

TOPICS I NEVER GOT WRONG (STRENGTHS):
_________________________________________________

TOPICS I GOT WRONG ≥ 5 TIMES (WEAK AREAS, PRIORITY):
_________________________________________________

MY THREE BIGGEST CONCEPTUAL GAPS RESOLVED:
1. ______________ Resolved on: __________
2. ______________ Resolved on: __________
3. ______________ Resolved on: __________
```

---

## SECTION 10: VOCABULARY PROGRESS TRACKER

**4 pages.**

### Page 1: Vocabulary System Guide

**Heading:** HOW TO BUILD VOCABULARY FOR CAT VARC

```
CAT VARC does not directly test vocabulary in a vocabulary MCQ format. However, a
rich vocabulary impacts your performance in three critical ways:

1. RC SPEED: When you know every word in a passage, you read faster and comprehend
   better. Every unfamiliar word forces a micro-pause that costs you 5–10 seconds.
   Across a 600-word passage, 10 unfamiliar words = ~60 seconds lost.

2. PARA JUMBLES: Transition words and connector vocabulary are the architecture of
   paragraphs. Knowing words like "albeit", "notwithstanding", "hitherto" instantly
   tells you how sentences relate to each other.

3. ANSWER OPTION ELIMINATION: Wrong answer options in RC often use extreme vocabulary
   ("invariably", "never", "unequivocally") or softened vocabulary ("might", "could",
   "possibly"). Knowing these nuances lets you eliminate with precision.

THE SYSTEM:
- Add 10 new words daily (pre-listed in the plan — see daily pages)
- Group by semantic cluster (words that share emotional/conceptual territory)
- Use each word in 1 original sentence on Day 1
- Review on Day 3 (spaced repetition)
- Full self-test on each Sunday
- Target: 750 words by November 14

WHAT "KNOWING" A WORD MEANS:
  Level 1: Can recognize and define it when seen
  Level 2: Can use it accurately in a sentence
  Level 3: Automatically understand it when reading fast
  Target for CAT: ALL 750 words at Level 3 by November 1
```

### Page 2: Weekly Vocabulary Log (all 24 weeks)

A compact master log:

| Week | Dates | Cluster Names (from plan) | Words Added | Cumulative | Sunday Test Score | Level 3 Words |
|------|-------|--------------------------|-------------|------------|------------------|---------------|
| 1 | Jun 15–21 | Coming to Life, Destruction, Praise, Criticize, Movement, Deception | 60 | 60 | /30 | |
| 2 | Jun 22–28 | Abundance, Scarcity, Memory, Opinion, Change, Difficulty | 60 | 120 | /30 | |
| [... all 24 weeks] |

### Page 3–4: Master Word List (organized by cluster)

A condensed list of all 750 vocabulary words from the plan, organized by cluster, with a tiny checkbox next to each word for: □ Learned □ Used □ Level 3

Clusters listed in order they appear in the plan:
(Coming to Life / Destruction / Praise / Criticize / Movement / Deception / Abundance / Scarcity / Memory / Opinion / Change / Difficulty / Bold/Brave / Weak / Generous / Calm / Concise / Foolish / Increase / Decrease / Confusion / Memory / etc.)

---

## SECTION 11: EXAM DAY STRATEGY CARD

**2 pages. Designed to be printed, laminated, and carried to the exam center.**

### Page 1: Front of Card

**Heading (large, bold, navy):** CAT 2026 — NOVEMBER 29 STRATEGY CARD

**Student Name:** _________________

**Section 1: VARC Strategy (My Personal Plan)**
```
SECTION ORDER:
□ Start with RC (passage with most questions first)
□ Start with easiest passage first
□ Start with VA first

MY RC SEQUENCE: [pre-fill with student's tested preference]
TIME BUDGET: RC 1 → ___ min | RC 2 → ___ min | RC 3 → ___ min | RC 4 → ___ min
VA BUDGET: ___ questions × 60 sec = ___ min

IF BEHIND PACE:
- At 15 min mark, I should have finished: _______________
- If I haven't: Skip to the next RC immediately

NEVER:
□ Re-read a passage from the top
□ Spend >2 minutes on any single VA question
□ Leave a VA question completely blank (VA = no negative marking)
```

**Section 2: DILR Strategy (My Personal Plan)**
```
SET SELECTION RULE:
- Scan all 4 sets in first: ___ seconds
- Criteria for selecting a set: ________________________________
- Criteria for rejecting a set: ________________________________

MY FIRST 2 SETS ARE ALWAYS: [type 1] and [type 2]

TIME BUDGET: Set 1 → ___ min | Set 2 → ___ min | Set 3 (if time) → ___ min

IF STUCK IN A SET:
- Max time before abandoning: ___ minutes
- When abandoning: Mark remaining questions [attempt/blank], move on
```

**Section 3: QA Strategy (My Personal Plan)**
```
SCAN ALL QUESTIONS FIRST: ___ minutes (scan time)

MY TOPIC ORDER (best accuracy first):
1. ________________  2. ________________  3. ________________
4. ________________  5. ________________

SKIP RULE: Any question taking more than ___ minutes → skip and return
RETURN: After first pass, spend remaining time on skipped questions

TOPICS I NEVER ATTEMPT IN EXAM:
□ [Topic 1 identified from mock analysis]
□ [Topic 2]

TARGET ATTEMPTS: ___ questions  TARGET ACCURACY: ___% → Target score: ___+
```

### Page 2: Back of Card

**Heading:** PSYCHOLOGICAL GAME PLAN + EMERGENCY PROTOCOLS

```
BEFORE THE EXAM:
□ Arrive 45 minutes early
□ Don't discuss exam with other candidates — their nervousness is contagious
□ Last 10 minutes before exam: Read the strategy card (this card) once
□ Close your eyes for 2 minutes: Visualize opening the paper calmly

DURING THE EXAM — IF I FEEL PANIC:
STOP. Breathe in for 4 counts. Hold for 4. Out for 4.
Say internally: "I have taken this exam 27 times. I know what I'm doing."
Then continue.

IF THE PAPER SEEMS HARD:
GOOD. It means everyone else is struggling too. Relative scoring. Stay calm, keep accuracy high.

IF I MAKE A SILLY MISTAKE:
Note it. Move on. Do NOT spend mental energy on it during the exam.

IF TIME IS RUNNING OUT (2 min remaining):
- Mark any confident unattempted questions
- Don't change answers unless you're certain you made a data error

AFTER THE EXAM:
- Don't discuss answers outside the exam hall
- Go home, eat, rest
- Results come later. Your preparation was complete.

WHAT I KNOW FOR CERTAIN:
□ I solved [___] practice questions over 168 days
□ I took [___] full mocks
□ I know my strategy cold
□ I am prepared for this

"This is not the hardest thing I've done this year.
Getting up at 6 AM every morning while working 11-hour days and still studying was harder.
This is just another day. My day."
```

---

## IMPLEMENTATION REQUIREMENTS FOR THE DEVELOPER

### Python-docx Specifications:

1. **Page size:** A4 (210mm × 297mm), margins: top/bottom 1.5cm, left/right 1.5cm
2. **Primary font:** Calibri (body), Calibri Light (headings)
3. **Phase colors:** Implement as HEX values using RGBColor in python-docx
4. **Tables:** Use docx.oxml for complex table cell merges and colored headers
5. **Headers/Footers:** Each page should have a header with `[Section Name]` and a footer with `CAT 2026 Tracker | Page [N]`
6. **Page numbers:** Continuous from Section 2 onward (Roman i–iii for Section 2, Arabic from Section 3)
7. **Section breaks:** Use `WD_BREAK.PAGE` for page breaks between daily log pages
8. **Checkboxes:** Use Unicode character ☐ (U+2610) for empty checkbox, ☑ for checked — student fills with pen
9. **Color-coded rows:** Alternate table row shading using light gray (#F5F5F5) for even rows
10. **Bold phase color headers:** Every section header bar must have full-width cell with phase color background and white bold text

### Data Pipeline:
- Parse `CAT2026_Preparation_Plan.md` line by line
- For each day (marked with `### DAY [N]`), extract:
  - QA Topics + Sub-concepts + Practice target + Learning goal
  - VARC Topics + Sub-concepts + Practice target + Learning goal
  - DILR Topics + Sub-concepts + Practice target + Learning goal
  - Morning Slot vocabulary cluster + formula review
  - Session time allocations
  - Practice questions (QA/DILR/VARC)
  - Revision tasks
  - Deliverables list
  - Any special events (Mock, Sectional Test, Phase milestone)
- Pre-fill ALL daily log pages with this extracted data
- For weeks with Faculty Review sections, extract verbatim and pre-fill the Weekly Faculty Notes right-page

### Quality Check Before Generating:
- [ ] All 168 daily pages have non-empty Block B (topics pre-filled)
- [ ] All 24 weekly planner pages have weekly goals pre-filled
- [ ] All 6 monthly sheets have calendar grids with topic previews
- [ ] All 27 mock pages have expanded mock format
- [ ] All 6 phase overview cards have complete topic checklists
- [ ] Cover page has correct dates and statistics
- [ ] Exam Day card (Section 11) has all strategy sections
- [ ] Section page numbers are sequential and correct
- [ ] Table of contents generated automatically

### Output:
- Single `.docx` file: `CAT2026_Daily_Tracker.docx`
- Also export as `.pdf`: `CAT2026_Daily_Tracker.pdf`
- Approximate file size: 5–15 MB
- Print-ready: Set all margins for inkjet/laser printing at home

---

## OPTIONAL ENHANCEMENTS (If Time Permits)

1. **QR Codes:** On each week's planner page, include a QR code linking to that week's recommended YouTube playlist for CAT preparation (TathaGat, BYJU's, etc.)

2. **Formula Quick-Reference Sidebar:** On every QA daily page, add a narrow right-side column (1.5cm wide) with the 3 most-used formulas for that day's topic in tiny 8pt text — this acts as a built-in cheat sheet.

3. **"Faculty Insight" Pull Quotes:** On 20 random daily pages across the plan, add a bordered pull-quote box at the bottom with a specific piece of CAT-specific wisdom. These should rotate through different advice themes: Time management, Mental resilience, Topic-specific insights, Mock analysis, Exam strategy.

Examples:
> *"The student who solves 15 questions with 87% accuracy consistently outscores the student who solves 22 questions with 68% accuracy. CAT rewards quality."*

> *"Every time you skip a question you can't solve in 2 minutes, you are not failing — you are executing strategy. Skipping is a skill."*

> *"RC is not a test of reading comprehension. It is a test of reading ONLY what the passage says — nothing you knew before."*

4. **Progress Thermometer:** On every monthly sheet, include a vertical "thermometer" graphic showing cumulative question count from bottom (0) to top (3200) with the student filling in their current level each week with a colored pen.

5. **Habit Tracker Grid:** On the inside back cover, a 168-day habit grid (12 columns × 14 rows) where the student marks each day's completion with a colored dot. Over time, this becomes a visual "chain" that makes missing a day psychologically difficult (the "don't break the chain" effect).

---

*End of Prompt for CAT 2026 Daily Tracker Word Document*
