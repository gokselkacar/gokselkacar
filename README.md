<p>
<picture>
  <source media="(max-width: 720px)" srcset="./assets/readme/agent-loop-small.svg">
  <img src="./assets/readme/agent-loop.svg" width="100%" alt="I built and run a team of AI agents. One brief goes to several workers. Their changes come back for review and independent verification before they ship.">
</picture>
</p>

**[Try my AI projects](https://gokselkacar.github.io/how-i-work/)** · **[Compare models](https://gokselkacar.github.io/how-i-work/comparison/)** · **[See&nbsp;6&nbsp;case&nbsp;studies](#selected-work)**

I'm **Goksel Kacaroglu**, an **AI Solution Developer**. At StartNew Technologies we're developing [four products](#selected-work) across web, mobile and cloud, and I lead the day-to-day product and development work. I turn business needs into requirements, design the user journeys, direct the AI agents and check the results.

I work mainly with Claude Code and Codex. I built my workflow over months of daily use on real products and still change it as I learn. The agents do most of the hands-on work, from writing code and marketing copy to editing product films. I plan the work, check the agents' reviews and make sure each change meets the requirements.

<a href="https://www.linkedin.com/in/gokselkacaroglu/"><img src="./assets/readme/pill-linkedin.webp" height="30" alt="LinkedIn"></a>
<a href="mailto:goksel.kacar@hotmail.com"><img src="./assets/readme/pill-email.webp" height="30" alt="Email"></a>
<a href="https://github.com/gokselkacar/how-i-work"><img src="./assets/readme/pill-method.webp" height="30" alt="How I work"></a>

## What I do

<p>
<picture>
  <source media="(max-width: 720px)" srcset="./assets/readme/responsibilities-small.svg">
  <img src="./assets/readme/responsibilities.svg" width="100%" alt="Product strategy. I work out what to build and why, then turn needs into requirements, user journeys and acceptance criteria. Software delivery. I plan the work, split it between agents and check their reviews. A separate agent verifies each change before it merges. Marketing and content. I set the message and the voice. Agents draft site copy, product pages and case studies. I edit them. Video and images. Agents record product films from the real product and edit them as code. I direct them and review each cut. Documents and decisions. Agents research the options and write specs, policies and decision briefs. I review them and recommend what to do. Operations. Agents help with releases, monitoring, costs and trackers. I set their limits and check their work.">
</picture>
</p>

My background is in data analysis, business, marketing and e-commerce. I enjoy connecting the business and technical sides of a problem and explaining the trade-offs in plain language.

## AI projects

I use fictional cases to test where an agent needs help. Each demo lets you check the evidence yourself.

| Project | Try it |
| --- | --- |
| [AI Product Guide Checker](https://github.com/gokselkacar/ai-product-guide-checker) | [Find the wrong row in two identical-looking reports.](https://gokselkacar.github.io/how-i-work/guide-checker/) |
| [Bilingual AI Returns Desk](https://github.com/gokselkacar/bilingual-ai-returns-desk) | [Choose which English or Turkish request needs a person.](https://gokselkacar.github.io/how-i-work/returns-desk/) |
| [Private vs. Hosted AI](https://github.com/gokselkacar/private-vs-hosted-ai) | [Check why a model flagged a desk lamp listing.](https://gokselkacar.github.io/how-i-work/private-vs-hosted/) |
| [Recall](https://github.com/gokselkacar/how-i-work/tree/main/tools/recall-evaluation) | [Change an order date to see which rule applies.](https://gokselkacar.github.io/how-i-work/recall/) |

## Can an agent find the last decision?

My search tool once missed a decision that was still in the file. It had cut off a long table at 6,000 characters. In the public version, a new rule reads each dated row separately.

<p>
<a href="https://gokselkacar.github.io/how-i-work/decision-rows/">
<picture>
  <source media="(max-width: 720px)" srcset="./assets/readme/decision-rows-small.svg">
  <img src="./assets/readme/decision-rows.svg" width="100%" alt="Complete rows kept in an invented decision table. Without the row rule, 65 of 151. With it, 151 of 151.">
</picture>
</a>
</p>

In a local test of the public code with 151 invented decisions, the same search went from no match to finding the last decision on line 155. The public version now also updates the index when I change the rule, even if the file stays the same. My installed tool stayed unchanged during this test.

**[Explore the 151 rows](https://gokselkacar.github.io/how-i-work/decision-rows/)** · [Run the example](https://github.com/gokselkacar/how-i-work/tree/main/tools/decision-search#run-the-example) · [Read the fix](https://github.com/gokselkacar/how-i-work/tree/main/tools/decision-search#what-failed) · [See the test](https://github.com/gokselkacar/how-i-work/blob/main/tools/decision-search/tests/test_decision_search.py#L67-L81)

## How I work

I used to repeat the same approval in several chats. Now one coordinator records it. I built two search commands so the next agent can check my instructions before it acts. [`decisions`](https://gokselkacar.github.io/how-i-work/commands/#decisions) finds what I approved. [`recall`](https://gokselkacar.github.io/how-i-work/commands/#recall) also searches trackers, notes and earlier reports. A [local model](https://github.com/gokselkacar/how-i-work/tree/main/tools/decision-search#meaning-search-is-optional) helps when the wording changes.

I keep my instructions in plain text so I can reuse them with different coding agents. Review and approval rules vary by repository and environment.

<p>
<a href="https://github.com/gokselkacar/how-i-work">
<picture>
  <source media="(max-width: 720px)" srcset="./assets/readme/workflow-small.svg">
  <img src="./assets/readme/workflow.svg" width="100%" alt="One coordinator, many workers. One session hands out bounded tasks. Only it may merge or deploy. Review by risk. Each change gets a tier from its files. The top tier uses two models. Independent verification. An agent who didn&#x27;t write or fix the change tests the exact commit. Written authority. Agents get different permissions in each environment. High-risk steps need a person. Decisions on record. Agents search what I already decided before they recommend anything.">
</picture>
</a>
</p>

In November 2026, I used [12 worker profiles](https://github.com/gokselkacar/how-i-work/blob/main/docs/01-operating-model.md#how-i-assigned-the-work). Each set the model, reasoning effort and tools an agent could use. The coordinator picked a profile for each task.

The files an agent changed determined which of [three review tiers](https://github.com/gokselkacar/how-i-work/blob/main/docs/02-review-and-merge.md#review-by-risk) applied. A documentation edit needed automated checks and a separate agent to verify it. A database migration also needed reviews from two different models.

**[Try both changes](https://gokselkacar.github.io/how-i-work/review/)** · [Follow one change](https://github.com/gokselkacar/how-i-work/blob/main/docs/08-worked-example.md) · [Use the templates](https://github.com/gokselkacar/how-i-work#templates)

## Where I do this now

I have worked at StartNew Technologies as an AI Solution Developer since October 2025. I lead the day-to-day product and development work on the company's career-readiness platform, events platform, boat marketplace and website. I set up and run the AI agent workflow we use to build and operate them. I also directed the AI-assisted curation of assessment questions.

**These figures are from November 2026.**

<p>
<picture>
  <source media="(max-width: 720px)" srcset="./assets/readme/numbers-small.svg">
  <img src="./assets/readme/figures.svg" width="100%" alt="2,000+ merged pull requests since March 2026. 4 products across web, mobile and cloud. 10,000+ assessment questions curated with AI-assisted checks. 2 agent platforms, each reviewing the other’s work.">
</picture>
</p>

The pull request count covers work across the four products in private repositories. It doesn't measure revenue, productivity or how much code any one person wrote.

That day-to-day activity is under my work account, [START-Canada](https://github.com/START-Canada), in private repositories.

## Selected work

Work for StartNew Technologies and my own projects. StartNew Technologies owns the START products. The source is private, so each product card opens a public case study in [selected-products](https://github.com/gokselkacar/selected-products).

<p align="center">
<a href="https://github.com/gokselkacar/selected-products/blob/main/products/start-employability-score-application.md"><img src="./assets/readme/case-career-platform.svg" width="352" alt="Career-readiness platform. START Employability Score Platform. Role-based assessments, an employability score and AI career tools, with branded portals for colleges. Read case study."></a>
<a href="https://github.com/gokselkacar/selected-products/blob/main/products/start-jobs-career-readiness-events-platform.md"><img src="./assets/readme/case-events-platform.svg" width="352" alt="Events and workshops platform. START Jobs. Find a bootcamp or workshop, register and get a calendar invite. Read case study."></a>
<a href="https://github.com/gokselkacar/selected-products/blob/main/products/start-yachts-project.md"><img src="./assets/readme/case-marketplace.svg" width="352" alt="Boat and yacht marketplace. Start Yachts. Listing discovery, detail pages and contact workflows for boat buyers. Read case study."></a>
<a href="https://github.com/gokselkacar/selected-products/blob/main/products/start-canada-marketing-site.md"><img src="./assets/readme/case-marketing-site.svg" width="352" alt="Company and product website. START Canada. Pages for each audience, product films and contact routing. Read case study."></a>
<a href="https://github.com/gokselkacar/selected-products/blob/main/products/options-master.md"><img src="./assets/readme/case-research-tool.svg" width="352" alt="Options research journal. Options Master. Quote lookup, evidence capture, scenario review and a paper journal. It places no trades. Read case study."></a>
<a href="https://github.com/gokselkacar/selected-products/blob/main/products/seed-jewelry.md"><img src="./assets/readme/case-concept.svg" width="352" alt="Ring configurator. Seed Jewelry. A biodegradable jewelry concept with a ring configurator and a planting map. Read case study."></a>
<a href="https://startnew.ca/platform/start-coach"><img src="./assets/readme/case-films.svg" width="352" alt="Product films. START Coach and platform films. I directed the films. Agents recorded them from the real product on a demo account and edited each cut as code. Watch film."></a>
<a href="https://github.com/gokselkacar/how-i-work"><img src="./assets/readme/case-method.svg" width="352" alt="How I work. Public repository. The operating model, review rules and templates behind everything on this page. Read guide."></a>
</p>

[All six case studies](https://github.com/gokselkacar/selected-products) · [Product sites and technologies](https://github.com/gokselkacar/selected-products#technologies-by-product) · [Film notes](https://github.com/gokselkacar/selected-products/blob/main/products/start-canada-marketing-site.md#product-films) · [Data projects](https://github.com/gokselkacar/portfolio)

## What I learned setting this up

Most of this came from running agents every day on real products and fixing what broke.

- Agents need written limits. For each environment there is a short list of what they may do alone and what waits for me.
- The agent that writes a change should not be the one that says it works. A second check was my cheapest improvement.
- Review effort follows risk. Documentation changes get a light review, and risky parts of the code get more.
- Parallel agents multiply whatever process you already have, good or bad.
- The same habits carry over to copy, films and documents. A draft is still a draft until I have read it.

[The order I would set it up in again](https://github.com/gokselkacar/how-i-work/blob/main/docs/07-where-to-start.md)

## Tools and models I use

**Coding and review.** I split tasks between agents in Claude Code and Codex. A separate agent verifies each change. I’ve also used Cursor, Antigravity and OpenCode.

**Local agents and search.** I run Hermes with open-weight models on Linux. On my Mac, I use [Qwen3 Embedding through Ollama](https://github.com/gokselkacar/how-i-work/tree/main/tools/decision-search#meaning-search-is-optional) to find earlier decisions even when the wording changes.

**Workflow automation.** In Returns Desk, I use [n8n](https://github.com/gokselkacar/bilingual-ai-returns-desk/blob/main/docs/workflow.md) to route return requests, retry failed steps and pause for a person to review a reply.

**Browser testing and video.** I use Playwright to replay a product guide in the browser and FFmpeg to make [clips I can compare side by side](https://gokselkacar.github.io/how-i-work/guide-checker/).

**Model evaluation.** I tested [Qwen and Gemma on my Mac](https://gokselkacar.github.io/how-i-work/local-models/) and [DeepSeek and GLM through OpenRouter](https://gokselkacar.github.io/how-i-work/comparison/). I used the same fictional cases to check product claims and review customer replies.

<details>
<summary>Product, engineering, media and data tools</summary>

| Area | Tools and skills |
| --- | --- |
| Product and UX | Requirements analysis, stakeholder communication, user journeys, A/B testing, Jira |
| AI-assisted delivery | Agent instructions and skills, model selection, review and verification |
| Web, mobile and cloud | Next.js, React, React Native, Expo, TypeScript, AWS, PostgreSQL, REST and GraphQL |
| Content and media | Remotion, scripted browser recording, ffmpeg |
| Data and analytics | Python, SQL, R, Google BigQuery, Tableau, Power BI |

</details>

<details>
<summary>Earlier data work</summary>

My [portfolio](https://github.com/gokselkacar/portfolio) holds independent analyses and notebooks from before my product role.

- [MSU Library button-label analysis](https://github.com/gokselkacar/portfolio/tree/main/AB_Testing_Project_Chi_Square_Test): compared click-through data for five navigation labels with chi-square tests and made a follow-up UX recommendation.
- [K-means customer segmentation](https://github.com/gokselkacar/portfolio/tree/main/Customer%20Segmentation%20Using%20the%20K-means%20Algorithm%20for%20Targeted%20Marketing%20Strategies): explored the Mall Customers dataset, compared customer groups and proposed marketing hypotheses.
- [Bidding strategy A/B analysis](https://github.com/gokselkacar/portfolio/tree/main/AB_Testing_Project_Two_Sample_T_Test)
- [E-commerce ratings and review analysis](https://github.com/gokselkacar/portfolio/tree/main/Amazon_Rating_Products_Sorting_Reviews)
- [Customer segmentation analysis](https://github.com/gokselkacar/portfolio/tree/main/Customer_Segmentation_Process)
- [Customer lifetime value modeling](https://github.com/gokselkacar/portfolio/tree/main/Customer_Lifetime_Value_Prediction)
- [Relational music catalog](https://github.com/gokselkacar/portfolio/tree/main/Music_Library_Database)
- [QuickR package](https://github.com/gokselkacar/portfolio/tree/main/QuickR%20Package)
- [Stock price forecasting exploration](https://github.com/gokselkacar/portfolio/tree/main/Stock%20Price%20Prediction%20Tool)

</details>
