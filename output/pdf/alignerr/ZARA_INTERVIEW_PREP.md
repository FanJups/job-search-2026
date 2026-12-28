# Alignerr Zara interview prep

[Software Engineer – Backend posting](https://www.alignerr.com/jobs/d4e72406-684b-452b-ab70-e98e2b2bafb5) · [Tailored CV](Fanon_Jupkwo_Alignerr_Backend.pdf)

**Interview:** Thursday, 31 December 2026 at 7:00 a.m. Lisbon time.

Focus on Java backend engineering and how you verify AI-generated code. Explain what you noticed, what you changed, and how you verified it.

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

## Where to resume

Rehearse the retry answer aloud in about 60 seconds, then continue with the next mock interview question.
