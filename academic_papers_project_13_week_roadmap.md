# Academic Papers Project — 13-Week Roadmap

This roadmap is built for:
- ~20 team-hours/week total
- other classes + work
- some built-in slack for delays
- a goal of a polished prototype, not an overgrown system

## Project assumption
The project is roughly:

> input topic / seed paper → fetch papers from one source → build relationships → show structured visualization → add one extra useful feature

---

## Week 1 — Project framing
**Goal:** lock the project before writing real code.

### Do
- agree on the exact problem statement
- choose the target user
- choose the project direction
- define strict in-scope / out-of-scope
- write the reference / decision document
- split responsibilities at a high level

### Output
- 1–2 page project definition
- agreed MVP
- agreed stretch goal list
- rough architecture sketch

### Milestone
- **You can explain the project in 30 seconds without handwaving**

---

## Week 2 — Technical decisions and feasibility checks
**Goal:** remove major uncertainty early.

### Do
- choose the data source / API
- test whether you can fetch paper metadata reliably
- inspect what fields you actually get
- choose stack for backend + frontend
- test one visualization library / approach
- decide what input the system accepts first: topic or seed paper

### Output
- working API exploration script
- list of available paper fields
- chosen tech stack
- proof that graph / structured visualization is possible

### Milestone
- **You know the project is technically feasible**

---

## Week 3 — Architecture and repo setup
**Goal:** stop improvising and build the skeleton.

### Do
- create repo structure
- define backend modules
- define frontend structure
- define paper data model
- define relationship model
- create task board / issue list
- set coding conventions and branching approach

### Output
- initialized backend + frontend
- basic project skeleton
- first end-to-end empty flow

### Milestone
- **Both of you can work in parallel without stepping on each other**

---

## Week 4 — Basic data retrieval pipeline
**Goal:** get real papers flowing through the system.

### Do
- implement query flow
- retrieve papers for a topic / seed paper
- normalize and store relevant fields
- decide how many papers to fetch in MVP
- handle bad / empty responses

### Output
- user input → backend fetches papers → frontend can display raw results

### Milestone
- **The system can fetch and show real papers**

---

## Week 5 — First relationship model
**Goal:** turn a paper list into structure.

### Do
- implement citation-based relationships
- optionally add a simple similarity score using abstract/title text
- define edge rules so the graph does not become garbage
- test on a few example topics

### Output
- papers connected by meaningful basic edges
- first internal graph object

### Milestone
- **The backend can produce a usable relationship graph**

---

## Week 6 — First visualization
**Goal:** show something demoable early.

### Do
- build the first interactive graph / grouped view
- display nodes and edges clearly
- allow basic interaction: click paper, inspect metadata
- reduce clutter aggressively

### Output
- ugly but working first visual explorer

### Milestone
- **End-to-end MVP v0 exists**
- input → fetch → relationships → visualize

**Important:** By the end of Week 6, the project must already exist in rough form.

---

## Week 7 — Buffer / stabilization week
**Goal:** absorb slippage and fix weak foundations.

### Do
- fix whatever slipped in Weeks 4–6
- clean the data flow
- improve graph readability
- remove obviously bad ideas
- refactor only where necessary

### Output
- more stable MVP
- reduced technical debt

### Milestone
- **You are back on schedule even if earlier weeks slipped**

**Note:** This week is intentional buffer. Do not fill it with new features unless you are clearly ahead.

---

## Week 8 — Add the one extra value feature
**Goal:** make it more than “just a graph.”

### Choose one
- highlight central / foundational papers
- rough clustering into subtopics
- suggested reading order

### Do
- implement only one of these
- test whether it genuinely improves understanding

### Output
- one interpretation layer beyond visualization

### Milestone
- **The product now has a clear “why this is useful” feature**

---

## Week 9 — UX improvement and clarity
**Goal:** make the system understandable, not just functional.

### Do
- improve labels, legends, node sizing, filtering, layout
- reduce noise
- improve metadata display
- make paper details easy to inspect
- make the main flow obvious

### Output
- usable interface instead of raw prototype

### Milestone
- **A new person can understand the output without you narrating every detail**

---

## Week 10 — Evaluation and demo scenario
**Goal:** prove it works on specific examples.

### Do
- choose 2–3 demo topics
- test whether the output is coherent
- compare to normal search workflow
- get feedback from professor / TA / friend / another student
- identify weak spots

### Output
- defined demo scenarios
- feedback notes
- concrete list of final fixes

### Milestone
- **You have a convincing demo story**

---

## Week 11 — Hardening and bug fixing
**Goal:** make the prototype reliable enough for submission.

### Do
- fix crashes and broken flows
- improve loading / error handling
- handle weird query cases
- clean the UI
- improve performance enough for demo use
- freeze feature set at the end of the week

### Output
- near-final product
- bug list mostly closed

### Milestone
- **Feature freeze**
- from here on, no new major features

---

## Week 12 — Submission materials
**Goal:** prepare everything around the product.

### Do
- prepare presentation
- prepare demo script
- write project summary
- write README / technical overview
- prepare screenshots / diagrams if needed
- rehearse who says what

### Output
- presentation deck / report / README
- demo script
- final narrative

### Milestone
- **You could present the project even if submission were tomorrow**

---

## Week 13 — Final buffer and submission
**Goal:** survive last-minute reality.

### Do
- final bug fixes only
- polish demo flow
- verify everything runs on the actual machines / environment
- submit
- rehearse one final time

### Output
- submitted final project
- stable demo build

### Milestone
- **Final submission completed**

---

# Main milestones across the roadmap

## Milestone 1 — Week 2
**Feasibility confirmed**  
You know the API/data/visualization can work.

## Milestone 2 — Week 4
**Real paper retrieval works**  
You are no longer discussing abstractions.

## Milestone 3 — Week 6
**First full vertical slice exists**  
Even if ugly, the full product flow exists.

## Milestone 4 — Week 8
**Core value beyond raw graph exists**  
The project starts feeling useful.

## Milestone 5 — Week 11
**Feature-complete prototype**  
From here on: stabilization only.

## Milestone 6 — Week 13
**Submission-ready final product**

---

# Built-in room for error

This roadmap already includes slack in 3 ways:

## 1. Week 7 is buffer
It exists mainly to recover from delays.

## 2. Only one extra feature
Not three. One.

## 3. Feature freeze at Week 11
So the last two weeks are not chaos.

---

# What to do if you fall behind

If you slip by 1–2 weeks, cut in this order:

1. remove clustering
2. remove summarization
3. remove fancy ranking logic
4. simplify graph interaction
5. keep only:
   - input
   - paper retrieval
   - basic relationships
   - readable visualization

That core is the project. Everything else is optional.

---

# Recommended work split

A good split is:

## Person 1
- backend
- data fetching
- relationship modeling

## Person 2
- frontend
- visualization
- interaction / UX

## Shared
- scope decisions
- testing
- demo prep
- milestone reviews

Do not both float around everything equally. That wastes time.

---

# The real success condition

If by **end of Week 6** you do not have a rough end-to-end system, you are behind.

That is the key checkpoint. Not Week 10. Not Week 12. Week 6.
