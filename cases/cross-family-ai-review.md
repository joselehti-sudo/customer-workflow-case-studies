# AI-assisted delivery: keeping the writer and the reviewer apart

[Back to the portfolio](../README.md)

**A working practice, not a measured result.** Inspected on 22 December 2026: merge metadata and the current rule files in private repositories. The two observations below come from earlier delivery records, the descriptions and review records of two merged pull requests, which were not re-inspected. No new reviews or test runs were performed for this note.

## The problem

AI coding agents do much of the implementation in my projects. If the agent that reviews a change comes from the same model family as the agent that wrote it, the review may share the writer's blind spots: the same reading of an ambiguous requirement, the same assumption about a library, the same confidence in a passing test. The open question is whether a reviewer from a different model family catches issues that a same-family review would miss, before they reach the main branch.

There is a second problem. I use several coding tools. When each tool keeps its own instructions, scripts and habits, the rules drift apart, and old rules stay in place after newer ones replace them. The next person or agent then has to guess which rule applies.

## My role

I set these working rules and decide what work goes ahead. AI agents write the code, run the technical checks and perform the reviews described here. The two observations below come from AI-assisted work; I am not presenting them as code I wrote or reviewed line by line.

## Decisions and tradeoffs

| Decision | Reason | Cost or limit |
|---|---|---|
| The writer and the reviewer of a change come from different AI model families. | The aim is to reduce blind spots shared by the writer and the reviewer. | Whether it does has not been measured. Two families can still miss the same problem. |
| A written rule requires both families to be named on each pull request. | A reader can see which family wrote and which reviewed without reconstructing it from session logs. | Compliance with the rule has not been fully checked. Where it is followed, naming the families makes the division traceable; it does not show that the review was thorough. |
| One `AGENTS.md` instruction standard for several coding tools. | Every agent starts from the same project rules. | Tools interpret instructions differently; a shared file does not guarantee identical behaviour. |
| Deterministic hooks for rules that can be checked mechanically. | A check that runs the same way every time does not depend on an agent remembering an instruction. | Hooks only cover what can be checked mechanically. Judgement still needs review. |
| Shared skills synced across several coding tools. | A repeated procedure is written once rather than kept in several diverging copies. | The sync itself has to be maintained and checked. |
| One in, old out: a pull request that replaces a rule, script or document also removes the old one. | Two versions of a rule leave the next reader guessing which one applies. | Each removal needs a deliberate check of what the old piece still did. |

## Two observations

Both observations come from earlier delivery records: the descriptions of two merged pull requests, written when the work was merged. They were not re-inspected for this note and are listed under "Recorded earlier" in the [evidence index](../EVIDENCE.md). They are curated, high-level examples of the kind of work these rules govern, not evidence that cross-family review caused or found them.

**A shorter instruction file with a link check.** The shared `AGENTS.md` instructions were compressed. A documentation link checker was added alongside the change, so that a link to a moved or removed document is reported instead of being left broken. A shorter instruction file depends more on its links, so a broken link becomes a missing rule.

**Browser-test network handlers and test teardown.** Browser tests can intercept network requests with handlers. If a handler is still running when the test finishes and its page closes, the late call can fail for reasons unrelated to the behaviour under test. A fix guarded these handlers against that teardown race. This note does not establish how often the race occurred before the fix or that it cannot recur.

## What the evidence supports

On 22 December 2026, merge metadata and the current rule files in private repositories were inspected for this note. The rule files show that the rules described above are written down. The merge metadata shows that the two pull requests behind the observations were merged. Their descriptions and review records, the source of the two observations, are earlier delivery records; they were not re-inspected for this note, and the review sessions were not repeated.

Historical compliance was not fully checked. The note does not claim that every pull request followed these rules.

## What is not established

- **No quality, speed or defect claim.** I do not claim that cross-family review produces higher-quality code, faster delivery or fewer defects. None of these has been measured, and there is no comparison with same-family review or with no AI review.
- **A second AI review is not a human review.** It is a separate review session by an agent from a different model family. It is not a review by a human engineer and not an external certification.
- **A passing review is not proof of correctness.** Different model families can share blind spots, and a reviewer can accept a change that is wrong.

The underlying repositories and records remain private. This public note does not name or link them and is not enough to reproduce the work.

## What I would check next

For every merged pull request in a defined period, count reviewer findings that changed a pull request before merge, rejected findings, defects found after merge and reverted pull requests, each with its denominator. These counts alone cannot show the value of the second family; a comparison with changes reviewed within the same model family would also be needed. [The validation plan](../VALIDATION-PLAN.md) describes the measures; no results have been collected yet.
