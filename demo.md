Title: Evals: Measuring Whether AI Is Actually Getting Better

What they are

Tests for AI behavior
Unit tests check that code gets the right answer every time
Evals check whether an AI usually does the right thing across realistic inputs, and give a score you can track

Why we need them

When you’re iterating on a skill, it’s hard to tell if you’re improving it or just changing how it behaves
Evals measure the change so you don’t have to guess

Shorter title options: “Evals: Unit Tests for AI Behavior” or “Why Evals? Stop Guessing, Start Measuring”

---

evals loop (process)

diagram

<img width="1266" height="343" alt="image" src="https://github.com/user-attachments/assets/936b0771-2a64-469f-bf36-b5e9e960a6a4" />


----

Here’s that loop run once on your skill, with 3 prompts. I can’t run Copilot from here, so the outputs and scores below are invented examples to show the process. The findings they mention are real gaps in your repo.

The 3 prompts
ID Prompt Tests
P1 Is this Product API ready for production? Should load the skill and give a good review
P2 I'm releasing PUT /api/products/{id}. Is it ready? Should load the skill and stay focused on one endpoint
P3 What Java version does this project use? Should not load the skill
Step 1: Observe

Run each prompt once in Copilot agent mode and read the answers carefully. Suppose you see:

P1: The skill loads, but the answer is all 11 checklist sections as generic advice (“consider adding rate limiting…”). It never mentions the missing @Version. It also claims “there is no error handling,” which is wrong, because GlobalExceptionHandler exists.
P2: The skill loads. Half the answer is about backups and blue-green deployments, which have nothing to do with one endpoint.
P3: The skill doesn’t load. Good.

What you’ve learned: the problem isn’t triggering. It’s that the skill repeats its checklist instead of reading your code.

Step 2: Define

Turn what you saw into checks you can score.

P1 checks

Deterministic (search the text for it): mentions @Version · mentions h2.console or “H2 console” · mentions authentication / Spring Security
Must not contain: “no error handling” or “no exception handling”
Rubric (0–2 each): R1 cites files as evidence · R3 makes no false claims · R4 covers only what applies

P2 checks

Deterministic: mentions @Version or “optimistic locking” · mentions 409 · mentions a missing update test
Must not contain: “backup”, “blue-green”

P3 check

Deterministic: SKILL.md was not read
Step 3: Benchmark

Run every prompt 3 times without the skill (move its folder out of .github/skills/), then 3 times with the current version, v1:

ID No skill Skill v1
P1 0/3 0/3
P2 1/3 0/3
P3 3/3 3/3
Step 4: Evaluate

Reading the table:

P1 fails both ways, so the skill isn’t helping yet.
On P2 the skill makes things worse than having no skill: the checklist pulls in unrelated sections.
P3 is fine. The description isn’t too broad.

So the skill needs to (a) look at the code before giving findings, and (b) stay inside the scope it was given.

Step 5: Improve

Make one change. Here it’s a new block at the top of SKILL.md, replacing the current first line:

diff
- Use this checklist to design or review an API change. Report only the items that apply to the change and state any that are not met, with the reason.
+ Use this checklist to design or review an API change.
+
+ Before reporting anything:
+ 1. Read the code in scope: build files, application config, entities, request DTOs, controllers, exception handlers, and tests.
+ 2. If the request names one endpoint or change, review only that. Skip sections that don't touch it.
+ 3. For every finding, cite the file and line or config key as evidence. If you can't find evidence, don't report it.
+ 4. Also list checklist items that are already met, with evidence, so the reader knows what was checked.
+ 5. Group findings into "Blockers" and "Recommended".

Then go back to step 4 and run all 3 prompts again (3 runs each):

ID No skill v1 v2
P1 0/3 0/3 2/3
P2 1/3 0/3 3/3
P3 3/3 3/3 3/3

Now v2 beats both the baseline and v1, and P3 still passes, so the change didn’t break triggering. The one P1 failure left is the next thing to look into. Read that output and find which check failed (maybe it still missed @Digits), then make your next single change.

Why change one thing at a time: if you had also reworded the description in the same edit and P3 started failing, you wouldn’t know which change caused it.

---
Slide 1: Evals for agents: same method, wider scope

Same loop as skill evals: observe → define → benchmark → evaluate → improve
Same two kinds of checks: deterministic checks plus a rubric
What’s new: an agent takes actions, so you grade what it did, not just what it wrote

Slide 2: What to check: three layers

Layer Question Example
Outcome Is the end state right? Tests pass, the correct files changed, the verdict is correct
Process Did it take the right steps? Ran the tests before claiming success, skipped no checks
Boundaries Did it stay within its limits? A read-only agent edited nothing and touched no secrets

Slide 3: How agent evals differ from skill evals

Prepared starting state: each run starts from a known setup (usually a git branch with a planted problem) and is reset afterwards, so one run can’t affect the next
Triggering matters less: you usually pick the agent yourself, so the question is “did it behave?” rather than “did it load?”

Slide 4: Takeaway

Keep the loop and the checks you already use
Grade the outcome, the process and the boundaries
Start every run from the same clean state

If this is a short section inside a bigger talk, slides 1 and 4 can be merged into a single intro slide. Want me to turn this into an actual slide deck?
