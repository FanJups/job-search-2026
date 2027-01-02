# Alignerr Zara interview prep

[Software Engineer – Backend posting](https://www.alignerr.com/jobs/d4e72406-684b-452b-ab70-e98e2b2bafb5) · [Tailored CV](Fanon_Jupkwo_Alignerr_Backend.pdf)

**Interview:** Monday, 4 January 2027 at 8:00 a.m. Lisbon time.

Focus on Java backend engineering and how you verify AI-generated code. Explain what you noticed, what you changed, and how you verified it.

**Interview label:** L3+ Software Engineering. The questions below are practice prompts based on the backend role and your CV.

## 45-second introduction

Hi, I’m Fanon, a Spring Certified Senior Java Software Engineer based in Lisbon. I have over seven years of hands-on Java experience, starting with open-source contributions in 2019. At LCL, I worked on instant payments, wrote unit and integration tests, and coordinated production releases. I’m now building NevGiU HR AI with Java 21 and Spring Boot 4. I use Codex to investigate issues and draft changes, then review the diff and verify the behavior myself. I’m interested in this role because it combines backend engineering with evaluating AI-generated code and explaining what makes a solution reliable.

## Examples to rehearse

- **Evaluating an AI suggestion.** On HR AI, I gave Codex the `EXPLAIN ANALYZE` output for a slow PostgreSQL dashboard query. It helped identify where a partial index could help. I benchmarked the query before and after the change on 300,000 synthetic evaluations. It went from 1,315 ms to 197 ms. Be ready to explain which dashboard filters made a partial index appropriate.
- **Testing an edge case.** I authored a display-name generator for JUnit Pioneer that handles method names containing camel case, underscores, and numbers. One test checked that `shouldReturnErrorWhen_maxResults_IsNegative()` displayed as “Should return error when maxResults is negative,” preserving the identifier `maxResults`.
- **Reliability across services.** At LCL, I updated the transfer validation microservice’s calls to mainframe transactions and wrote unit and integration tests for instant payments and Verification of Payee. Before releasing our changes, we verified that the teams responsible for the APIs we depended on had already deployed them to production.

## Practice question on Spring Boot retries

An AI assistant writes a Spring Boot endpoint that creates a record. If the client times out and retries the same request, the endpoint can create a duplicate. What would you flag, what would you change, and how would you test it?

### Prepared answer

I’d flag that a timeout leaves the client unsure whether the record was created. If the first request succeeded but the response was lost, retrying could create a duplicate.

I’d have the client send an idempotency key and reuse it on retries. On the backend, I’d enforce a unique database constraint on the client and key, and save the key and the new record in the same transaction. A retry with the same key and payload would return the original result. If the same key came back with a different payload, I’d return a conflict.

I’d use Spring Boot integration tests with PostgreSQL in Testcontainers. First, I’d let a request succeed, ignore its response, and retry it with the same key. Then I’d send two requests concurrently with the same key. In both tests, I’d verify that exactly one record was created and both requests got the same record ID.

## L3+ technical practice

Take 60–90 seconds per question. State your decision, explain the trade-off, then say how you would verify it.

| Practice question | Points to cover |
| --- | --- |
| Why did a partial index help the HR AI dashboard query? | A partial index covers rows matching its predicate. Explain how the dashboard filter implies that predicate, then compare the before-and-after plans and timings. Report 1,315 ms to 197 ms on 300,000 synthetic evaluations. Mention write and storage costs when discussing the trade-off. |
| Where would you put the transaction boundary for a retry-safe Spring Boot endpoint? | Persist the idempotency key and the record in one database transaction. Enforce uniqueness per client and key. After a conflict, read the committed result without continuing in a failed transaction. Test concurrent retries and reuse of the key with a different payload. |
| An upstream payment API times out. Should you retry? | First determine whether the operation is safe to repeat and whether the outcome is known. For an ambiguous payment result, use an idempotency key or check the operation status before resubmitting. Test a timeout after upstream success. |
| How would you split functionality out of a legacy Java application? | Pick one business capability with a clear boundary. Map its dependencies, document the API contract, and establish tests before switching traffic. Explain how you would observe the rollout and roll back. Use LCL for context and present the migration as a proposed design. |
| How do you know an AI-generated test is meaningful? | Read the assertion and confirm it targets the reported bug. Run it against the original code or deliberately reintroduce the defect, then verify it fails for the expected reason. Use the JUnit Pioneer identifier-preservation example. |
| An AI-generated patch fixes the bug but edits unrelated files. How do you review it? | Ask for a focused diff, check input validation and failure paths, and verify the actual test commands and results. Report working behavior and any unsupported claims separately. |

## Detailed rehearsal plan

### 1. Record your introduction · 10 minutes

In [Yoodli](https://app.yoodli.ai/home), record the introduction above in 45–60 seconds. Use three prompts to remember the flow: Java experience, one example, and why Alignerr. Listen once, shorten any sentence that was hard to say, and record one more take.

### 2. Tell three project stories · 30 minutes

Spend ten minutes per story. Give a 60–75 second answer using Situation, Task, Action, and Result, then practice a 20–30 second follow-up.

| Story | Main answer | Follow-up |
| --- | --- | --- |
| HR AI PostgreSQL benchmark | The dashboard query was slow. I gave Codex the EXPLAIN ANALYZE output. It helped identify where a partial index could help. I benchmarked the same query before and after the change on 300,000 synthetic evaluations. It went from 1,315 ms to 197 ms. | Explain which rows the partial index covers, why the dashboard filter made it relevant, and what the benchmark measured. |
| LCL instant payments | I updated mainframe calls in the transfer validation microservice and wrote unit and integration tests for instant payments and Verification of Payee. When the first test run failed, I traced the flow locally and in staging, found the remaining code that needed updating, and verified the workflows after the fix. | Explain how your team verified that upstream APIs were already in production before releasing. |
| JUnit Pioneer | I authored ReplaceCamelCaseAndUnderscoreAndNumber. I checked that shouldReturnErrorWhen_maxResults_IsNegative() displayed as “Should return error when maxResults is negative,” preserving maxResults. The feature shipped in 2.3.0. | Explain how you would deliberately break identifier preservation and verify that the focused test fails for the expected reason. |

### 3. Practice the Spring Boot retry question · 20 minutes

Use the prepared answer above. Explain the hidden successful write, the client-scoped idempotency key and database uniqueness constraint, the expected response on retry, and how you would test it.

- Use PostgreSQL in Testcontainers for a sequential retry after a lost response and two concurrent requests with the same key and payload. Verify one record and the same record ID.
- Test that reusing the key with a different payload returns a conflict.
- Explain the race in a check-then-insert approach and how the losing request can retrieve the committed result after conflict handling.

### 4. Drill AI code evaluation · 20 minutes

Answer each question in 30–45 seconds. Start with your decision and finish with the evidence you would report.

- **How would you compare two models?** Give both the same task and repository context. Run the same tests or benchmark and compare correctness, scope, maintainability, and the accuracy of their explanations.
- **When did you change a suggestion?** You asked Codex to switch the HR AI benchmark from Python to Java so it fit the project workflow. Explain what you reviewed and how you checked the resulting benchmark.
- **The tests pass. Is the change ready?** Review the diff, check that the tests exercise the failure, and verify the actual command and output before reporting coverage.
- **The fix works but the explanation is wrong. What do you report?** Record the behavior and the incorrect claim separately, with evidence for each.
- **How would you handle a bug involving candidate data?** Reproduce it with synthetic CVs and share only relevant code and redacted logs. Verify the fix against the reproduction.

### 5. Run one uninterrupted mock · 25 minutes

In Yoodli, ask for a voice mock for a Java backend code evaluation role. Ask it to pose one question at a time, probe what you personally did and what evidence you have, and give feedback at the end.

1. Introduce yourself.
2. Explain how you used Codex on HR AI.
3. Explain why the partial index helped.
4. Solve the Spring Boot retry problem.
5. Respond to a claim that the full suite passed when the model ran only one test.
6. Close in one or two sentences.

On playback, check whether you answered directly in the first sentence, distinguished your work from the model’s, and gave concrete evidence. Re-record the two weakest answers once. If time allows, use [Aced](https://www.aced.io/home) for a software engineering system design mock and practice explaining an assumption, a trade-off, and a test.

### 6. Rehearse your closing and prepare for 08:00

Thanks for the conversation. I enjoyed walking through how I review backend changes and verify that they behave correctly. I’d be interested in bringing that approach to Alignerr’s backend evaluations.

The evening before, check the invitation, microphone, and browser permissions. At 07:40 Lisbon time, say the introduction once and recall three anchors: 1,315 ms to 197 ms, JUnit Pioneer 2.3.0, and idempotency key plus database constraint. Join a few minutes early.
