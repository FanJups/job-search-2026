# Ashby — Senior Software Engineer, Product Engineering

## Project that brought out my best work

**Describe a role you were in or a project you led that brought out your absolute best work? What setup or attributes of the role/project enabled that?**

*Up to three paragraphs.*

NevGiU HR AI brought out my best work. It started at the 2025 KLx Hackathon, and I kept building it into a recruitment platform with Java, Spring Boot, and Angular. One feature I took from design through deployment was CV chat. I wanted recruiters to be able to check an answer against the CV, so I designed the feature to retrieve relevant excerpts within their access permissions and cite those excerpts in its answers.

What helped me do my best work was the freedom to make those decisions and the responsibility to see them through. I could work across the UI and backend, test how the feature behaved in staging, and improve it before release. I also set up separate staging and production environments and built the GitHub Actions pipeline, so I could carry changes through to deployment.

I do my best work when I understand the user’s problem, have room to decide how to solve it, and can stay with the feature long enough to see whether it works as intended.

## Optional section — question 3 of 3

**What’s something, in a professional context, that you’ve gone deep on purely because you couldn’t let it go?**

*Answer one question from this section in up to four paragraphs.*

On NevGiU HR AI, a dashboard query took more than a second in a benchmark. I wanted to understand why a query that returned a filtered set of evaluations was taking that long, so I dug into the PostgreSQL execution plan with `EXPLAIN ANALYZE`.

The dashboard only needed rows that matched a specific filter. That gave me an idea to test: a partial index covering just those rows. I ran the same query before and after the change on 300,000 synthetic evaluations. Execution time dropped from 1,315 ms to 197 ms.

I shipped the index through Flyway so it would be applied consistently across environments. What stuck with me was how much the dashboard’s actual usage mattered. Understanding which rows it needed gave me a more focused change to test.
