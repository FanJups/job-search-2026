# Interview practice and January contract plan

**Tuesday 29 December and Wednesday 30 December 2026** · Times are Lisbon local time.

**Alignerr Zara interview** · Monday 4 January 2027 at **08:00** for Software Engineer – Backend.

**January goal** · Sign a contract by **31 January 2027**. Prioritize direct-hire senior Java and Spring Boot roles you can do from Lisbon. Run the Alignerr freelance process in parallel and confirm Portugal eligibility, availability for the advertised 15-hour weekly minimum, and the actual project start date before counting on it.

## Start here for every interview

1. Paste the full job description into [Aced](https://www.aced.io/home) chat and ask for a detailed prep plan. Include the interview stage, date, and time available to prepare.
2. Compare the plan with your tailored CV. Pick examples you can explain from experience and turn any gaps into practice questions.
3. Use [Yoodli](https://app.yoodli.ai/home) to rehearse your introduction, project stories, and follow-up answers aloud. Use Aced for a mock that matches the interview stage.

For Alignerr, start today by pasting the Software Engineer – Backend description into Aced. Ask it to prioritize Java backend engineering, testing, and evaluating AI-generated code ahead of the Zara interview on Monday at 08:00 Lisbon time.

## What to improve after the first interviews

Accenture gave specific feedback about clarity and fluency in day-to-day communication. INSCALE said it chose other candidates and gave no individual reason. Practice answering the question in your first sentence, explaining your own contribution in plain English, and ending with a concrete result. Use your natural voice and review whether a listener could repeat the main point.

- Use [Yoodli](https://app.yoodli.ai/home) for short spoken answers, dynamic follow-ups, and playback. Select an interview practice scenario or personalize one. [Yoodli practice guide](https://support.yoodli.ai/en/articles/9550465-practice-with-yoodli)
- Use [Aced](https://www.aced.io/home) for a behavioral mock and a technical mock. Choose audio behavioral practice and software engineering system design. Use a peer if one is available in your window, or run the AI version. [Aced AI mock interviews](https://www.aced.io/practice/ai-mock-interviews)

## Tuesday 29 December · Build and test your answers

| Time | Practice | What to keep |
| --- | --- | --- |
| 09:00–09:25 | Read the [Alignerr role](https://www.alignerr.com/jobs/d4e72406-684b-452b-ab70-e98e2b2bafb5), your [tailored CV](../alignerr/Fanon_Jupkwo_Alignerr_Backend.pdf), and the [Zara prep notes](../alignerr/ZARA_INTERVIEW_PREP.md). | Three examples that show backend engineering, code evaluation, and verification. |
| 09:25–10:10 | Record your intro and the HR AI benchmark in Yoodli. Take one unexpected follow-up per answer. Listen once and re-record each answer once. | One delivery habit to fix and one sentence to simplify. |
| 10:25–11:15 | Practice the retry scenario and a test-review scenario. Explain the failure, the fix, and how you would verify it. | A 60-second retry answer and a 30-second test-review answer. |
| 14:00–14:50 | Run an Aced behavioral mock. Use LCL instant payments and JUnit Pioneer. Ask for feedback on clarity, individual contribution, and results. | Two specific changes to make tomorrow. |
| 14:50–15:15 | Retell each story from four STAR bullets. End with the result, then let the interviewer follow up. | One page of prompts you can speak from. |

## Wednesday 30 December · Rehearse the full interview

| Time | Practice | What to keep |
| --- | --- | --- |
| 08:00–08:35 | Run an early Yoodli mock. Give the Alignerr intro, answer four consecutive questions with follow-ups, and close. Avoid restarting mid-answer. | A recording to compare with Tuesday. |
| 09:30–10:15 | Run an Aced system design mock. Practice clarifying requirements and explaining a trade-off aloud. After the mock, explain how you’d make a Spring Boot create endpoint safe to retry. | A clear explanation of the database constraint, transaction boundary, and concurrent retry test. |
| 10:30–11:00 | Replay your weakest two answers. Redo each once. Practice the default intro and closing with a human recruiter in mind. | Short, reusable versions for January interviews. |
| 14:00–14:30 | Review the [application tracker](../../../APPLICATIONS.md). Pick your first five January applications and two follow-ups. | Named next actions and dates. |
| 18:00–18:20 | Check the invite, microphone, browser permissions, and connection. Set your alarm. Finish practice for the day. | Everything ready to join at 08:00. |

**Interview day (Monday)** · At 07:40, warm up with the intro once and recall the benchmark numbers. Join a few minutes early. Afterward, write down the questions you remember and log the next step.

## Reusable spoken scripts

### Default introduction · 45–60 seconds

Hi, I’m Fanon, a Spring Certified Senior Java Software Engineer based in Lisbon. I have more than seven years of hands-on Java experience, starting with open-source contributions in 2019. At LCL, I worked on business banking applications, where I helped deliver instant payments, wrote unit and integration tests, and coordinated production releases. I’m now building NevGiU HR AI with Java 21 and Spring Boot 4. That’s given me the chance to own features from design through deployment. I also authored a feature in JUnit Pioneer, a JUnit extension pack. **[Add one sentence about why this role interests you.]**

**Alignerr ending** · On HR AI, I use Codex to investigate issues and draft changes, then review the diff and verify the behavior myself. I’m interested in Alignerr because I’d like to apply that same judgment to evaluating AI-generated backend code.

### Default conclusion · 15–20 seconds

Thanks for your time. I enjoyed learning about the role and how the team works. I’m interested in bringing my Java backend and production delivery experience to the team. What are the next steps?

**Alignerr conclusion** · Thanks for the conversation. I enjoyed explaining how I evaluate backend changes and verify that they behave correctly. I’d be interested in contributing that experience to Alignerr’s backend evaluations.

**Questions for human interviewers** · What would you like the person in this role to deliver in the first three months? What does the next stage assess? For a freelance project, ask about typical assignments, review turnaround, and when paid work can start.

## Project stories using STAR

### HR AI · Evaluating a Codex suggestion

- **Situation.** A PostgreSQL dashboard query on NevGiU HR AI was slow with a large dataset.
- **Task.** Find the bottleneck and verify that a targeted change improved the query.
- **Action.** I gave Codex the EXPLAIN ANALYZE output. It helped identify where a partial index could help with the dashboard filters. I benchmarked the query before and after the index change using the same data.
- **Result.** Query time dropped from **1,315 ms to 197 ms** on **300,000 synthetic evaluations** on a single PostgreSQL instance.
- **Follow-up.** A partial index covers rows that match its predicate. Explain why the query’s filter made the index relevant, and keep the result tied to the benchmark.

### LCL · Instant payments and release coordination

- **Situation.** LCL needed to support instant payments and Verification of Payee in its business banking applications.
- **Task.** Update the Java transfer validation microservice’s calls to mainframe transactions and verify both workflows.
- **Action.** I integrated the new transactions and wrote unit and integration tests. When the first test run failed, I traced the flow locally and in staging and found another part of the code that needed updating. Before release, we checked that the teams owning the upstream APIs had deployed them to production.
- **Result.** The instant payment flow worked after the change, and both workflows had automated test coverage.
- **Follow-up.** Explain how independently deployed applications and services interacted and which pieces you personally changed.

### JUnit Pioneer · Authoring and testing a public feature

- **Situation.** Mixed camel case, underscores, and numbers could make generated JUnit test display names harder to read.
- **Task.** Add a display-name generator that handles those naming styles together.
- **Action.** I authored ReplaceCamelCaseAndUnderscoreAndNumber and tested cases such as preserving the identifier maxResults in a readable display name.
- **Result.** The feature shipped in **JUnit Pioneer 2.3.0**. [Pull Request #819](https://github.com/junit-pioneer/junit-pioneer/pull/819/changes) · [Feature documentation](https://junit-pioneer.org/docs/replace-camelcase-and-underscore-and-number/)

### HR AI · Owning a feature through deployment

- **Situation.** Recruiters needed a way to ask questions about CVs and see which extracts supported the answer.
- **Task.** Build CV chat and make it deployable across environments.
- **Action.** I built RAG with Spring AI, OpenAI, and pgvector. I set up staging and production servers and built the GitHub Actions pipeline for automated tests and deployments.
- **Result.** CV chat retrieves relevant CV extracts and cites them in its answers. The application has a repeatable deployment process. [Live project](https://hr.nevgiuai.com/) · [GitHub](https://github.com/NevGiU-AI/hr-ai)

## Alignerr technical drill

**Retry-safe endpoint.** A timeout can hide a successful write. Use a client-scoped idempotency key and a database uniqueness constraint. Store the key and result with the record in one transaction. Return the original result for the same key and payload, and a conflict if the payload changes. Test a retry after a lost response and two concurrent requests with PostgreSQL and Testcontainers. Both same-payload requests should resolve to the same record ID.

**Review an AI-generated fix.** State the expected behavior, inspect the diff for scope and maintainability, and run a test that would fail without the fix. Report which tests actually ran. If the code passes but the explanation is wrong, report the discrepancy separately.

**Compare two models.** Give both the same repository context, task, and constraints. Run the same tests or benchmark and compare correctness, scope, maintainability, and the accuracy of their explanations.

**Yoodli prompt to paste** · Act as a voice interviewer for an AI backend code evaluation role. Ask one question at a time about Java, Spring Boot, and how I verify AI-generated changes. Ask what I personally did, what evidence supports the result, and how I’d test an edge case. Give feedback after the final answer on clarity, length, and technical precision.

## January · Turn practice into a contract pipeline

| Window | Actions and checkpoints |
| --- | --- |
| **4–8 Jan** | Submit **5–8 strong-fit applications**. Start with fresh or verified in-house Java and Spring Boot roles. Recheck Elastic and DSV, and confirm any location or compensation questions early. Send **3 targeted recruiter follow-ups**. Do one Yoodli mock and one Aced mock. |
| **11–15 Jan** | Aim for **5–8 more applications** and **3 follow-ups**. Ask active recruiters about interview stages, budget, work setup, and decision dates. Run a Java technical mock on transactions, REST, SQL, and integration tests. |
| **18–22 Jan** | Prioritize technical interviews and processes with a credible January decision date. If screens are scarce, broaden the search to Java full-stack and shorter Java contracts. If screens happen without progression, review your spoken answers with a peer and revise the stories. |
| **25–31 Jan** | Ask active processes for a clear decision timeline. Review any written terms, start date, work arrangement, and compensation. Keep applying until you have a signed agreement. |

**Weekly review** · Track strong-fit applications, replies, first interviews, next-stage invitations, and credible decision dates in APPLICATIONS.md. For each interview, save one question that was hard to answer and rehearse it in the next mock.
