# INSCALE interview with Alla — JYSK Senior Java Software Developer

## One-minute introduction

> Hi Alla, thanks for reaching out. I’m Fanon, a Spring Certified Senior Java Software Engineer based in Lisbon. At KLx, I worked on business banking applications for LCL. I extended a Java transfer library to support instant payments and wrote unit and integration tests for the payment and payee verification workflows. I also helped coordinate production releases across services owned by different teams.
>
> I’m also building HR AI with Java 21 and Spring Boot 4. One example of my SQL work was improving a PostgreSQL dashboard query from about 1.3 seconds to under 200 milliseconds in a benchmark.
>
> What caught my attention about JYSK is that the Java team builds and owns in-house applications across different business areas. I’d like to hear what the Lisbon team is working on and where I could contribute.

## Key answers

### Java and Spring Boot experience

> I have more than seven years of hands-on Java experience. I started using Java 8 in 2019 through open-source contributions and went on to author a test display-name feature released in JUnit Pioneer 2.3.0. I used Java 11 extensively at Capgemini and Java 17 at KLx. I now use Java 21 with Spring Boot 4 to build backend services for NevGiU HR AI.

If Alla asks how long you’ve used **Spring Boot**, give that timeline separately. JYSK asks for five or more years with Spring Boot.

### Distributed systems and testing at LCL

> Two independently deployed Java web apps called separate microservices to validate transfers and retain transfer records. My part was to update the legacy transfer library’s calls to the mainframe and write unit and integration tests for instant payments and Verification of Payee.
>
> When the payment flow failed on our first test run, I traced it locally and in staging, found the missing change, and verified the fix. Before releasing our changes, we confirmed that the APIs we depended on were already live in production.

### SQL and performance on HR AI

> I used `EXPLAIN ANALYZE` to investigate a slow PostgreSQL dashboard query. I added a partial index covering the rows the dashboard filtered for. I ran the same query before and after the change on 300,000 synthetic evaluations, and execution time dropped from 1,315 ms to 197 ms.

## Questions for Alla

1. What is the Lisbon Java team working on, and what would you expect me to take ownership of in the first few months?
2. Could you share an example of a distributed systems or concurrency challenge the team is working on?
3. How do the Lisbon and Denmark teams collaborate on design decisions and releases?
4. What does the next stage look like, and what should I prepare for the technical interview?

## Conclusion

> Thanks, Alla. It was a pleasure speaking with you and learning more about the JYSK team in Lisbon. I’d be excited to bring my Java and Spring Boot experience to the team. I’d be happy to move forward, and I look forward to hearing about the next steps.
