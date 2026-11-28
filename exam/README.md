# Final Exam

- **By Thursday 3 December 2026 at 23:59**, submit your team's [pitch deck and prerecorded product demo](#pitch-deck-and-demo-submission) together in Moodle.
- **On Friday 4 December 2026**, present the submitted deck, show your product demo (prerecorded strongly preferred), and answer the panel's questions.

See [Week 11 in the syllabus](../course/syllabus.md#week-11-dec-4--dec-10-final-exam) for the full schedule.

## Exam Format

1. **Product pitch and demo (7 minutes, 17 points).**
   We strongly recommend playing your submitted prerecorded demo during the pitch.
   If you prefer, you can demonstrate the product live.
   Every team member must speak during the pitch.
   If your demo uses the university VM, follow the [shutdown rule](../requirements/repository-requirements.md#environments-and-deployment).
2. **Panel Q&A (5 minutes, 3 points).**
   The panel chooses its questions during the session.
   Your team decides who answers each one.

## Your Audience And Goal

Persuade the panel to take one specific step that would help your team run a pilot with more users.
A pilot is a limited trial in which people use the product in their usual setting.
The exam simulates the decision to run that trial, so pitch as if the panel could agree to your request.
If your work with the customer helps explain why you're asking for this pilot, briefly say what you learned.

Choose a role for the panel that can act on your pilot request.
At the start of your pitch, tell panel members whom they represent.

- A **library manager** could host a tool-lending kiosk trial at one branch.
- An **investor who knows independent coaches** could introduce the meeting booking team to coaches willing to try the app.
- A **grocery store manager** could approve a stock-counting app trial in one aisle.
- An **investor or internal sponsor** could fund a specific pilot expense.

## What To Cover In Your Pitch

Cover all the topics below within your seven minutes.
The order is suggested, and you can combine or reorder topics to suit your pitch.

1. **User problem and opportunity.**
   Start with one concrete situation that shows who has the problem and what it costs them.
   Explain what those users do today, why they would try your product, and how you could reach the first group.
   If you have a source, you can use it to estimate how many people you could reach that way.
2. **Product demo.**
   Show one realistic workflow that proposed pilot users would carry out and the outcome that makes it worth trying.
3. **Evidence and pilot readiness.**

   - **Quality requirement and architectural decision.**
     Describe one realistic pilot condition that could put the outcome of the demonstrated workflow at risk.
     In plain language, state one measurable quality requirement for that condition.
     Explain how one architectural decision your team made helps meet the requirement and what its tradeoff means for pilot users.
   - **Evidence.**
     Present a result that supports your case for the pilot.
     Say what you checked, under what conditions, what you found, and what remains uncertain.
     A result from testing your chosen quality requirement can serve as this evidence.
     You can present that result separately from the demo.

4. **Pilot plan and request.**
   What question does your current evidence leave open?
   Explain how observing people use the product in their usual setting would help answer it and what you would do with the result.
   Say who would take part, for how long, and what they would do.
   Explain who would run and support the pilot and how you would judge success.
   End by asking the panel for one specific action and explain how it would let pilot users try the workflow.

**Example pitch excerpt for the meeting booking app (illustrative figures).**

"Imagine you run a network of independent coaches.
We'd like your help recruiting five coaches for a four-week pilot.

An independent coach and a client can exchange several messages before they find a time that works.
Watch what happens when two clients open the coach's booking link and both choose the last Friday slot.
One sees a confirmation, the other is prompted to choose another time, and the coach's calendar shows one appointment.

The coach can only meet one of them, so exactly one client should get a confirmation every time.
The database lets us reserve the slot once, and we wait until it's reserved before we tell a client it's theirs.
If their connection drops, they may have to wait to find out whether they got it.
We tried this 20 times on staging, sending both requests at the same moment.
Each time, one client got a confirmation and one appointment appeared on the coach's calendar.

What we still don't know is what the other client does next.
Do they pick another time, or do they go back to messaging the coach?
We'll help the coaches set up their links.
If fewer than half the clients who miss a slot book another one on their own, we'll revise that step before inviting more coaches.
Could you introduce us to five independent coaches willing to share their booking links with clients for four weeks?"

## Rehearsal Tips

Rehearse the full pitch with demo playback or live steps and speaker handoffs.
Practice explaining your main points in your own words so you can speak directly to the panel.
Use slides and brief notes as cues, and avoid reading your pitch aloud from your phone or slides.
Use prepared accounts and sample data, and make the outcome readable from the back of the room.
See [Lecture 9, The Product Pitch Deck](../lectures/lecture-9.pdf) for examples of demos, evidence, and pilot requests.
[Lecture 10](../lectures/lecture-10.pdf) shows how to use a result from your project to explain what you still need to learn in a pilot.

## Preparing For Panel Q&A

Prepare for questions your panel might ask before agreeing to the pilot.

- Why did you choose this design?
- Which pilot conditions did your tests or observations cover?
- How would you support users if the tradeoff caused problems during the pilot?
- If the pilot succeeds, who might help keep the product running, and why would that be worthwhile for them?

You can prepare backup slides with details that would help you answer likely questions, such as a small diagram or a test result.

## Pitch Deck And Demo Submission

Submit a prerecorded product demo together with your pitch deck in Moodle, whichever demo format you choose for the pitch.
Include any slides you plan to use during panel Q&A in the deck you submit.
Present the exact deck you submitted.
Revisions after submission are prohibited.
Keep the deck out of the product repository.

## Grading

| Criterion                                      | Points | What the panel assesses                                                                                                                                                             |
| ---------------------------------------------- | -----: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| User problem and opportunity                   |      2 | A specific user group, its current workflow, and a credible reason to try the product.                                                                                              |
| Product demo                                   |      4 | A workflow proposed pilot users would carry out, with an outcome that makes it worth trying.                                                                                        |
| Quality requirement and architectural decision |      3 | A measurable requirement for the demonstrated workflow under a realistic pilot condition, the decision that helps meet it, and its tradeoff for pilot users.                        |
| Evidence                                       |      4 | A relevant result, how the team obtained it, and what the team can conclude from it.                                                                                                |
| Pilot plan and request                         |      4 | The question the pilot would answer, the decision it would inform, a plausible group, duration and success criterion, and a specific panel action that lets users try the workflow. |
| Panel Q&A                                      |      3 | Clear, direct answers that explain the team's reasoning, use evidence where relevant, and acknowledge uncertainty where it matters.                                                 |
| **Total**                                      | **20** |                                                                                                                                                                                     |

### Scoring Guide

Award each point below separately.
Naming a topic alone does not earn the point; the team must explain it concretely.

| Criterion                                      | Award One Point For Each                                                                                                                                                                                                                                          |
| ---------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| User problem and opportunity                   | A specific user group and a concrete problem in its current workflow; a credible reason those users would try the product.                                                                                                                                        |
| Product demo                                   | A realistic pilot task; a coherent demonstration of the workflow; a visible outcome; a clear connection between that outcome and the user's problem.                                                                                                              |
| Quality requirement and architectural decision | A measurable requirement under a realistic pilot condition; an explanation of how the architectural decision helps meet it; a tradeoff and its consequence for pilot users.                                                                                       |
| Evidence                                       | A result relevant to the pilot case; a method and conditions described clearly enough to interpret it; a conclusion supported by the result; an explanation of what remains uncertain.                                                                            |
| Pilot plan and request                         | An open question and the decision its answer would inform; a feasible plan identifying participants, duration, activities, and support; a success criterion that helps answer the question; a specific request the chosen panel could act on to enable the pilot. |
| Panel Q&A                                      | Direct answers to the questions asked; reasoning supported by relevant project details or evidence; recognition of limitations and uncertainty where relevant.                                                                                                    |

A result that reveals a problem can earn full evidence points.
Assess how well the team obtained and interpreted the result, rather than whether it was favourable.

The same example may support several criteria.
Under **Quality requirement and architectural decision**, assess the engineering reasoning.
Under **Evidence**, assess the method, result, and conclusion.
Assess Q&A across the answers as a whole.
