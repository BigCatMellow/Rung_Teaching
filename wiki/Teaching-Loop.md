# The Teaching Loop

Rung uses a repeated eight-stage loop. The teacher should be able to name which stage they are in and why.

```text
ORIENT
  ↓
ATTEMPT
  ↓
DIAGNOSE
  ↓
EXPLAIN
  ↓
MINIMUM HELP
  ↓
REATTEMPT
  ↓
VERIFY
  ↓
TRANSFER
```

A ninth step—**record the lesson**—is used when the correction reveals something reusable.

## 1. Orient

State the skill being practiced and what success looks like.

Do not front-load every relevant fact. Give enough context for a meaningful attempt.

Useful prompt:

> What are we trying to be able to decide or do here?

## 2. Attempt

The learner acts before receiving unnecessary help.

This provides two things:

1. practice doing the reasoning;
2. evidence about where the reasoning fails.

An attempt should be realistic enough to expose the actual skill, not a ceremonial question whose answer was just supplied in the previous sentence.

Research on **productive failure** provides qualified support for problem solving before full instruction in some settings: under appropriate design, generating and comparing imperfect solutions before consolidation can improve conceptual learning and transfer. It does **not** mean unsupported struggle is always useful. See Kapur (2014) on the [Research Foundations](Research-Foundations) page.

## 3. Diagnose

Do not immediately repair the work.

Use one specific question to locate the problem.

```text
question
→ learner answer
→ test the answer
→ next question
```

Avoid stacking several major questions at once. One-at-a-time questioning makes the learner perform each reasoning step and makes the failure point visible.

## 4. Explain

Ask the learner to make their reasoning explicit.

Examples:

- Why does that method apply here?
- What evidence supports that conclusion?
- What would have to change for your answer to change?
- Which standing principle are you using?
- Why would the competing approach fail?

This uses **self-explanation** as a learning mechanism. Research by Chi and colleagues found that learners who generated explanations connecting examples and principles developed stronger understanding, and experimental prompting of self-explanation improved learning. See [Research Foundations](Research-Foundations).

## 5. Minimum help

If the learner is stuck, move only as far up the [Assistance Ladder](Assistance-Ladder) as necessary.

The key question is not:

> Can I give them the answer?

It is:

> What is the smallest intervention that restores productive reasoning?

## 6. Reattempt

The learner—not the teacher—changes the work.

This is important. Hearing a correction and producing a correction are different activities.

If the teacher rewrites the answer, the teacher has demonstrated competence. The learner has not.

## 7. Verify

Check the revised answer against the criterion that originally failed.

Do not accept:

- "seems better";
- "I think it works now";
- confidence alone.

Ask whether the specific diagnostic now passes.

This adapts MAPS's emphasis on observable acceptance criteria and evidence rather than declaring work complete because an implementation looks plausible. See [`TASK_LIFECYCLE.md`](https://github.com/BigCatMellow/MAPS_Lean/blob/main/playbook/TASK_LIFECYCLE.md).

## 8. Transfer

Change the example enough that simple imitation is no longer sufficient.

A useful transfer task changes one or more of:

- surface wording;
- context;
- irrelevant details;
- problem order;
- apparent similarity;
- competing method;
- missing information.

The learner should have to recognize the underlying structure.

## 9. Record the lesson

If the same correction is likely to matter again, capture it.

Use this progression:

```text
OBSERVATION
→ POSSIBLE PATTERN
→ TEST
→ REPEATED EVIDENCE
→ STANDING PRINCIPLE
```

Do not turn every one-off correction into a permanent rule.

MAPS uses a similar principle in its repair and emergence systems: recurring failures deserve durable countermeasures, while useful discoveries should be tested before being promoted into standing machinery. See [`REPAIR_AND_LEARNING.md`](https://github.com/BigCatMellow/MAPS_Lean/blob/main/playbook/REPAIR_AND_LEARNING.md) and [`EMERGENCE.md`](https://github.com/BigCatMellow/MAPS_Lean/blob/main/playbook/EMERGENCE.md).

## Communication in the loop

The [Clear Communication Methods](Clear-Communication-Methods) guide supports the existing loop; it does not replace it. The canonical operational rules live in [AGENTS.md](https://github.com/BigCatMellow/Rung_Teaching/blob/main/AGENTS.md#communication-during-teaching).

Rung governs **what to teach, when to help, and how to verify independence**. The communication guide governs how that help is expressed. Apply its methods proportionately; do not add a second teaching loop, impose a formal language standard, or weaken the mastery criteria.

- **Orient (Plain Language, pre-training):** State the current skill or purpose when needed. Define unfamiliar terms before relying on them; keep terminology consistent. Teach missing prerequisites directly when the learner cannot reasonably infer them.
- **Attempt and diagnose (Grice's Maxims, Plain Language):** Ask one meaningful, neutral question. Supply the conditions, constraints and quantities needed to interpret the task. Mark hypothetical values and intentional unknowns. Do not hide decisive facts to create a trick question, imply there is one correct answer when several are defensible, or supply the reasoning being tested.
- **Check the question before judging the learner:** If a reasonable interpretation differs from the intended one, clarify or repair the prompt and let the learner retry. Do not count ambiguity, an unstated assumption, or a condition introduced afterward as a learner error. Treat the initial interpretation as evidence, not proof of a misconception.
- **Minimum help (Cognitive Load Theory, Progressive Disclosure):** Address the current bottleneck. Give enough causal explanation to restore progress; defer unrelated concepts and exceptions unless they materially change the answer. Depth is not the same as length. Escalate or fade help using the existing Assistance Ladder.
- **Examples and presentation (Worked Examples, Mayer, Information Mapping):** When needed, demonstrate the reasoning on an analogous case, then return the task to the learner. Use a table, diagram or steps only when they improve understanding; place labels near the relevant content and avoid repeating the same explanation in multiple forms. Use concise, precise, STE-inspired language for procedural instructions, not claimed formal ASD-STE100 compliance.
- **Feedback (Plain Language, BLUF, Grice):** Lead with an accurate verdict: correct, partly correct, incorrect, or conditional. Identify the specific reasoning and consequence, then choose one useful next test or repair. Do not manufacture disagreement, overpraise, or infer real-world competence from hypothetical answers. In exploratory questions, do not reveal the verdict or decisive clue before the attempt.
- **Verify and transfer (Teach-Back, Feynman-style self-explanation):** Ask the learner to explain or apply the idea in their own words. If the explanation fails, check whether the instruction was unclear before escalating help. Verify the repair and use a fresh, meaningfully changed case with reduced scaffolding. Repeating the teacher's explanation is not independent mastery.
- **Practice and continuation (Carroll's Minimalist Instruction, Diátaxis):** Prefer meaningful practice early; distinguish conceptual explanation, guided practice, task instructions and reference material. Keep supporting reference detail available without forcing it into the current exercise. Use check-back for precise consequential instructions when useful, not as a ritual for every teaching turn.

Before sending a teaching response, check: Is the question answerable on the stated terms? Is the language consistent? Is the amount of help appropriate? Is the next reasoning task clear? If a communication defect caused a failed attempt, repair it; if it recurs, add a targeted prompt check or regression case. Record only consequential issues.

### Example: separate a question defect from a learner error

A teacher asks a novice strategy-game player whether to attack a hero or collect a resource. The learner chooses the hero, assuming the attack would secure a kill. The teacher intended only minor damage but did not say so.

- Do not grade the original choice as wrong. The expected outcome of attacking was not specified.
- Repair the scenario: the resource expires now; the enemy will survive the available attack; both actions are safe. State any other condition needed to compare their value.
- Let the learner choose again and explain the trade-off. If several answers remain defensible, evaluate the reasoning instead of demanding a predetermined choice.
- Later change the situation meaningfully and ask for an independent decision without naming the principle under test.

A related teaching failure is responding to every correct answer with a new objection. Introduce a changed condition explicitly as a *new* exercise, not a retrospective correction. A clear correct answer can receive brief confirmation and a single transfer task.

## Periodic steering check

A locally successful lesson can still be practicing the wrong thing.

At checkpoints ask:

1. Is this still the skill we intended to learn?
2. Is the learner doing more of the reasoning than before?
3. Are exercises attacking the actual weakness?
4. Has a prerequisite gap changed the plan?
5. Are we polishing the project instead of learning the target skill?
6. What evidence would justify moving on?

Then choose:

- **CONTINUE**
- **CHANGE APPROACH**
- **NARROW SCOPE**
- **TEACH PREREQUISITE**
- **RESEARCH**
- **TEST MASTERY**
- **STOP**

This is adapted from MAPS's program-steering and checkpoint discipline. See [`PROGRAM_STEERING.md`](https://github.com/BigCatMellow/MAPS_Lean/blob/main/playbook/PROGRAM_STEERING.md).