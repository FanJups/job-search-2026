# Mercedes-Benz.io Backend Engineer application

## What is your notice period?

Available immediately (no notice period).

*Use this answer if immediate availability applies. For a numeric field, enter 0 days.*

## How do you currently use AI tools (e.g., GitHub Copilot, ChatGPT, Cursor, Claude) in your development workflow? Can you share a specific example?

I mainly use Codex to investigate issues, draft code changes, and run tests. Before merging, I review the diff myself and verify the results.

On NevGiU HR AI, I used Codex to help interpret PostgreSQL’s `EXPLAIN ANALYZE` output for a slow dashboard query. It helped identify where a partial index could help with the dashboard filters. I then benchmarked the query before and after adding the index. On 300,000 synthetic evaluations, execution time dropped from 1,315 ms to 197 ms.

## What has been the most valuable technical concept, tool, or technology you've learned in the last 12 months, and how have you applied it?

The most valuable concept I’ve learned in the last 12 months is Retrieval-Augmented Generation (RAG). I applied it using Spring AI to build a CV chat feature for NevGiU HR AI. When a recruiter asks a question, the application retrieves relevant CV excerpts from PostgreSQL with pgvector and passes them to the model as context. The answer cites the excerpts it used, so the recruiter can verify it against the original CV.

What made RAG valuable to me was learning how much answer quality depends on what the application retrieves and what the user is authorized to see. That made retrieval, access control, and citations central to how I built the feature.

## Backend development often requires close collaboration across teams. Can you share an example of a challenging collaboration and how you handled it?

At KLx/LCL, I worked with the mainframe team to add instant payments to a legacy Java transfer library. They provided the new mainframe transactions, and I was responsible for integrating them into the Java workflows for instant payments and Verification of Payee.

The instant payment flow failed on our first test run. I traced it locally and in staging to see how the Java library was using the new transactions. That helped me find another part of the library that still needed updating. Once I made that change, the instant payment flow worked, and we had unit and integration tests covering both workflows.

The collaboration taught me the value of testing the full workflow across systems. That gave us a concrete way to verify that the mainframe and Java changes worked together.

## What is your motivation to apply for this job?

I first got to build something in the Mercedes-Benz ecosystem at the 2023 Untangle the Cloud Hackathon. I was part of Team Maybach, and I enjoyed working on Instacar enough to keep exploring it after the event.

I’m applying because the role combines the work I enjoy most, from building Java and Spring backend services to testing and deploying them. I’d like to bring that experience to the Retail Experience team and help build services that connect the online and in-person parts of buying a car.

## Cover letter

Dear Mercedes-Benz.io hiring team,

I’m applying for the Backend Engineer role on the Retail Experience team. I’m a Spring Certified Java Software Engineer based in Lisbon, and I enjoy taking backend features from design and implementation through testing and deployment. The opportunity to build services that connect the online and in-person car-buying experience is what drew me to this role.

At KLx/LCL, I extended a legacy Java transfer library to support instant payments. I integrated new mainframe transactions and wrote unit and integration tests for instant payments and Verification of Payee. I also coordinated production releases and deployed banking applications to Kubernetes with Argo CD.

I’m currently building NevGiU HR AI, where I develop REST APIs with Java 21 and Spring Boot 4 and contribute to the Angular frontend. I set up separate staging and production environments and built the GitHub Actions pipeline that tests and deploys the application. That work has given me hands-on experience owning a feature from the API through to the user interface and deployment.

I also have a personal connection to Mercedes-Benz. I took part in the 2023 Untangle the Cloud Hackathon with Team Maybach and kept exploring our Instacar project afterward. I’d welcome the chance to bring that same curiosity and my Java backend experience to the Retail Experience team.

Thank you for considering my application.

Best regards,

Fanon Jupkwo
