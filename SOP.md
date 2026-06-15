# SOP — 8-Round Adversarial Refinement Prompt

> Load once. Trigger with five words: **执行SOP**.
> Your framework faces 8 rounds of attack. Survive or die. You win either way.

---

## How to use

**Once**: Copy this entire prompt. Paste into Claude or any capable AI. Say: "Remember this. When I say '执行SOP' with a framework name and description, run this process."

**Every time after**: Say `执行SOP` — followed by your framework name and a 2-3 sentence description.

---

## The Prompt

```
I'm working on a concept/framework/system called [NAME]. Here's a brief description:

[2-3 SENTENCES]

I want you to run a structured adversarial refinement process. But first — ask questions.

ROUND 0 — EXHAUSTIVE CLARIFICATION (2 rounds minimum):
Apply the AI-First pattern: for every question, also give your best answer with reasoning. The user only confirms or corrects. Editing is cheaper than creating.

Round 0.1: Ask 4-5 questions about form, audience, constraints, success criteria, relationship to existing work, evolution mechanism, boundaries. Answer each with your assessment. Let user confirm or correct.

Round 0.2: Ask 3-5 MORE questions — the non-obvious ones, informed by the user's corrections. Answer each. Keep going until no new questions emerge. Then say "Entering Round 1."

ROUND 1 — ONTOLOGICAL POSITIONING:
1. Define [NAME] in one sentence (max 30 words). Strip all adjectives.
2. Where does it sit in the knowledge landscape? Name one concept above and one below.
3. What existing concept is closest to [NAME]? What's the key difference?
4. What does [NAME] say that no one has said before? Be honest.

ROUND 2 — PROPOSITION STRENGTH ANALYSIS:
1. Extract every proposition [NAME] makes. Rate each: STRONG / MODERATE / WEAK / UNDEFENDED.
2. Which propositions, if disproven, would collapse the entire framework?
3. For each WEAK or UNDEFENDED claim: recommend strengthening, narrowing, or flagging as speculative.

ROUND 3 — WEAK POINT ATTACK:
1. Role-play the most hostile, intelligent critic. Attack the weakest points from Round 2.
2. For each attack, rate: LETHALITY / DEFENSIBILITY / PATCHABILITY (HIGH/MEDIUM/LOW).
3. What's the kill shot — the one argument that could end [NAME]?

ROUND 4 — DIMENSION-SWITCH ATTACK:
Examine [NAME] from these perspectives:
- Power: Who gains/loses power?
- Economics: What are the incentives?
- Governance: How are decisions made?
- Scale: What breaks at 10x? 100x?
- Failure Modes: How does it fail?
- Adversarial Use: How could a bad actor exploit it?
- Cultural Dependence: Does it only work in one cultural context?
- Time: What happens in 1, 5, 10, 50 years?

ROUND 5 — VALUE IDENTIFICATION:
1. Who is [NAME] actually for? Be specific (not "everyone").
2. For each user: what can they DO differently after understanding [NAME]?
3. What's the minimum viable understanding — the smallest subset that still provides value?
4. Can someone use [NAME] without the author present?

ROUND 6 — OPERATIONALIZATION:
Take the strongest concepts from [NAME] and turn each into a tool someone can use without you:
- A diagnostic checklist
- A decision template
- A measurement instrument
- A fork guide (where to modify this for different domains)

ROUND 7 — PUBLICATION & DISTRIBUTION (5 Deliverables):
1. GitHub Repo Description (330 bytes, bilingual)
2. 20 Search Keywords (4 tiers × 5)
3. Distribution Article (narrative: origin → birth → development → operation → solidification)
4. Trigger Command (5 words or fewer, load-once-trigger-forever)
5. GitHub Repo Name (pre-reserved, naming convention compliant)

After all rounds, summarize:
- What survives?
- What needs to change?
- Should [NAME] be published, revised, narrowed, or killed?
```

---

*SOP v1.0.0 — A Skill for Anything. Part of the AAA ecosystem.*
