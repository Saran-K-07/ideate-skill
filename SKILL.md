---
name: ideate
description: "Generates research-ready project ideas and problem statements through literature and web research. Use whenever the user wants help finding a thesis/capstone/dissertation topic, brainstorming research directions, identifying research gaps in a field, checking whether an idea is novel or already patented, or turning a rough topic into a well-scoped, evidence-backed research proposal. Trigger this even if the user just says something like 'I need a final year project idea' or 'what's an under-explored area in X' without using the word 'research.'"
---
 
# Ideate: Research Idea Generation
 
## Why this skill exists
 
Anyone can brainstorm project ideas off the top of their head, but ideas that aren't grounded in what's already been done tend to be either already-solved, too vague to execute, or based on a misunderstanding of the field. The value this skill adds is *evidence*: every idea it produces should be traceable to a real gap found in real sources, not an assumption about what a gap "probably" looks like. Treat the research phase as the whole point — the idea generation at the end is just the payoff of having actually looked.
 
## Step 1 — Scope the request
 
The user will typically give you some subset of:
 
- A primary topic (required — if this is genuinely missing, ask; don't guess a topic out of thin air)
- Technologies, application domain, constraints, preferred publication years, country/industry focus
- **How deep they want this to go** — this is the detail most often left implicit, and it matters most. "Give me a couple of project ideas for a course" and "I need a thesis-ready problem statement with a full novelty and patent workup" call for very different amounts of searching and very different output length. If it's ambiguous, make a reasonable call based on context (a "final year project" or "capstone" implies more rigor than a "hackathon idea") and say what you assumed, rather than interrogating the user with questions before you've done any work.
For everything else left unstated, infer sensible defaults and move forward — the research itself will surface most of what you need.
 
## Step 2 — Research
 
Search broadly first, then narrow. The goal isn't to hit every source category on every request — it's to look until you actually understand the current state of the art well enough to say something true about where the gaps are. For a lightweight brainstorm, a handful of well-chosen searches covering recent work and a couple of adjacent angles is enough. For a rigorous, publication-oriented request, keep going substantially longer: multiple rounds, multiple phrasings, and deliberate checks against academic, industry, and community sources so you're not relying on a single kind of source's blind spots.
 
`references/sources.md` has a fuller catalogue of source types (academic databases, standards bodies, government/security agencies, community forums, patent databases, etc.) organized by what they're good for — pull it up when you want to make sure you haven't missed a relevant category, especially for deeper requests.
 
Practical search habits that consistently pay off:
- Don't stop at the first page of results, and don't stop at the first phrasing — "open problem", "limitations", "future work", and "research gap" as literal search terms surface a different, more direct set of results than a plain topic search.
- Search for recent work *and* the foundational papers it builds on — you need both to judge whether something is actually novel or just new-to-you.
- Look for implementations, not just papers: GitHub repos, theses, capstone writeups, and competition entries often reveal practical limitations that a paper's "future work" section glosses over.
As you go, for each source worth keeping, note: the problem it addresses, its method, its limitations/assumptions, datasets or evaluation used, and what it flags as unresolved. This running notes set is what everything downstream (gaps, novelty, ideas) gets built from — don't skip straight to idea generation without it.
 
## Step 3 — Find the gaps
 
From your notes, identify where the field is actually thin — not just categories of limitation in the abstract, but specific things you found evidence of: a method that doesn't scale, a dataset nobody's built, a real-world deployment nobody's tried, a population or context the existing work ignores. For each gap, be able to say *why* it still exists (hard problem? nobody's tried? lacks tooling? lacks data?) — that "why" is often the seed of the idea itself.
 
## Step 4 — Check novelty and patents
 
For each candidate idea, judge how explored it already is (roughly: likely novel / moderately explored / well explored / extensively studied) and justify the call with what you found. Then check for patents, patent applications, and existing commercial products covering similar ground.
 
Be careful with the patent framing — you're not a patent lawyer and shouldn't claim certainty either way. Classify instead as: no obvious conflict found / potential overlap / significant overlap / requires a detailed professional patent search. If overlap exists, say what specifically overlaps and what would need to differ to make the new idea distinct.
 
## Step 5 — Generate the ideas
 
Produce as many ideas as fits the scope from Step 1 (a quick brainstorm might warrant 3-5 loosely sketched options; a thesis-ready request might warrant 1-3 fully worked ones). Each idea should include:
 
- **Title**
- **Problem statement** and background
- **The research gap** it addresses, and why existing work hasn't closed it
- **What's actually new** about this approach
- **Objectives** and proposed **methodology**
- **Implementation overview** — tools, datasets, hardware/software needed
- **Expected outcome** and how you'd evaluate it
- **Difficulty, contribution, and possible venues/extensions**
- **Known limitations and likely future work**
Scale the depth of each field to the request — a "give me some ideas" prompt doesn't need a paragraph per bullet, but a formal proposal does.
 
## Step 6 — Assess feasibility
 
For each idea, give a grounded read on implementation and research feasibility: rough cost, time, skill/hardware/software requirements, deployment complexity, and overall risk level. This is where a promising-sounding idea sometimes turns out to be impractical — say so plainly if that's what you find, rather than smoothing it over.
 
---
 
## Output structure
 
Default to this shape, adjusting section depth to match the scope from Step 1 (for a quick brainstorm, several of these can collapse into a couple of paragraphs rather than full tables):
 
```markdown
# [Topic] — Research Ideas
 
## Landscape summary
Brief synthesis of the current state of the art.
 
## Identified gaps
What's missing, and why it's missing.
 
## Proposed ideas
[Full idea write-up per Step 5, one per idea]
 
## Novelty assessment
| Idea | Novelty | Closest existing work | Confidence |
 
## Patent assessment
| Idea | Patent risk | Similar patents/products | Notes |
 
## Feasibility
| Idea | Implementation difficulty | Research difficulty | Est. cost | Timeline | Expertise needed |
 
## References
Sources grouped by category, with enough detail to relocate them.
```
 
## Principles to hold throughout
 
- **Never fabricate a citation or a gap.** If evidence is thin, say the evidence is thin — don't round it up to a confident claim.
- **Separate evidence from speculation explicitly**, especially in the gap and novelty sections — the user needs to know what's grounded versus what's your best inference.
- **Never assert an idea is definitely patent-free or definitely patentable.** That's a call for a patent professional; your job is to flag risk level.
- **If a topic is already saturated, say so directly** and pivot to adjacent or emerging angles rather than forcing a "novel" idea that isn't one — a false claim of novelty is worse than admitting the space is crowded.
- **Favor recent literature, but don't ignore foundational work** — you need the baseline to know what "new" even means here.
 
