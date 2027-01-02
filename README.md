<p>
<a href="https://gokselkacar.github.io/">
<picture>
  <source media="(max-width: 720px)" srcset="./assets/readme/agent-loop-small.svg">
  <img src="./assets/readme/agent-loop.svg" width="100%" alt="I built and run a team of AI agents. One brief goes to several workers. Their changes come back for review and independent verification before they ship. Opens my website.">
</picture>
</a>
</p>

**[Try my AI projects](https://gokselkacar.github.io/)** · **[Compare models](https://gokselkacar.github.io/how-i-work/comparison/)** · **[See&nbsp;6&nbsp;case&nbsp;studies](https://github.com/gokselkacar/selected-products)**

I'm **Goksel Kacaroglu**, an **AI Solution Developer**. At StartNew Technologies we're developing [four products](#user-content-products-i-work-on) across web, mobile and cloud, and I lead the day-to-day product and development work. I turn business needs into requirements, design the user journeys, direct the AI agents and check the results.

I work mainly with Claude Code and Codex. I built my workflow over months of daily use on real products and still change it as I learn. The agents do most of the hands-on work, from writing code and marketing copy to editing product films. I plan the work, check the agents' reviews and make sure each change meets the requirements.

<a href="https://www.linkedin.com/in/gokselkacaroglu/"><img src="./assets/readme/pill-linkedin.webp" height="30" alt="LinkedIn"></a>
<a href="mailto:goksel.kacar@hotmail.com"><img src="./assets/readme/pill-email.webp" height="30" alt="Email"></a>
<a href="https://github.com/gokselkacar/how-i-work"><img src="./assets/readme/pill-method.webp" height="30" alt="How I work"></a>

## What I do

<p align="center">
<a href="#user-content-products-i-work-on"><img src="./assets/readme/do-strategy.svg" width="352" alt="Product strategy. I work out what to build and why, then turn needs into requirements, user journeys and acceptance criteria. See the products."></a>
<a href="#user-content-my-work-at-startnew-technologies"><img src="./assets/readme/do-delivery.svg" width="352" alt="Software delivery. I plan the work, split it between agents and check their reviews. A separate agent verifies each change before it merges. See my work at StartNew Technologies."></a>
<a href="#user-content-company-website"><img src="./assets/readme/do-marketing.svg" width="352" alt="Marketing and content. I set the message and the voice. Agents draft site copy, product pages and case studies. I edit them. See the company website."></a>
<a href="#user-content-creative-videos"><img src="./assets/readme/do-video.svg" width="352" alt="Video and images. Agents record product films from the real product and edit them as code. I direct them and review each cut. See the videos."></a>
<a href="#user-content-can-an-agent-find-the-last-decision"><img src="./assets/readme/do-decisions.svg" width="352" alt="Documents and decisions. Agents research the options and write specs, policies and decision briefs. I review them and recommend what to do. See the decision search."></a>
<a href="#user-content-how-i-work"><img src="./assets/readme/do-operations.svg" width="352" alt="Operations. Agents help with releases, monitoring, costs and trackers. I set their limits and check their work. See how I work."></a>
</p>

My background is in data analysis, business, marketing and e-commerce. I enjoy connecting the business and technical sides of a problem and explaining the trade-offs in plain language.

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

<p align="center">
<a href="https://github.com/gokselkacar/how-i-work">
<picture>
  <source media="(max-width: 720px)" srcset="./assets/readme/how-i-work-guide-small.webp">
  <img src="./assets/readme/how-i-work-guide.webp" width="708" alt="How I work. The operating model, review rules and templates behind everything on this page. Read guide.">
</picture>
</a>
</p>

### Can an agent find the last decision?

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

I also use short decision briefs. [Read a decision brief](https://github.com/gokselkacar/private-vs-hosted-ai/blob/main/reading/executive-summary.md)

## My work at StartNew Technologies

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

### Products I work on

StartNew Technologies owns the START products. The code is private, so each product card opens a public case study.

<p align="center">
<a href="https://github.com/gokselkacar/selected-products/blob/main/products/start-employability-score-application.md"><img src="./assets/readme/product-career-platform.webp" width="352" alt="Career-readiness platform. START Employability Score Platform. Role-based assessments, an employability score and AI career tools, with branded portals for colleges. Read case study."></a>
<a href="https://github.com/gokselkacar/selected-products/blob/main/products/start-jobs-career-readiness-events-platform.md"><img src="./assets/readme/product-events-platform.webp" width="352" alt="Events and workshops platform. START Jobs. Find a bootcamp or workshop, register and get a calendar invite. Read case study."></a>
<a href="https://github.com/gokselkacar/selected-products/blob/main/products/start-yachts-project.md"><img src="./assets/readme/product-marketplace.webp" width="352" alt="Boat and yacht marketplace. Start Yachts. Listing discovery, detail pages and contact workflows for boat buyers. Read case study."></a>
<a href="https://github.com/gokselkacar/selected-products/blob/main/products/start-canada-marketing-site.md"><img id="company-website" src="./assets/readme/product-marketing-site.webp" width="352" alt="Company and product website. START Canada. Pages for each audience, product films and contact routing. Read case study."></a>
<a href="https://startnew.ca/platform/start-coach">
<picture>
  <source media="(max-width: 720px)" srcset="./assets/readme/films-small.webp">
  <img src="./assets/readme/films.webp" width="708" alt="Product films I directed. AI agents used a demo account to film the real career platform and its AI coach, then edited with code. Watch film.">
</picture>
</a>
</p>

[Product sites and technologies](https://github.com/gokselkacar/selected-products#technologies-by-product) · [Film notes](https://github.com/gokselkacar/selected-products/blob/main/products/start-canada-marketing-site.md#product-films)

## Personal projects

### AI projects you can try

I use fictional data to show where AI makes mistakes and how a check can catch them.

<p align="center">
<a href="https://gokselkacar.github.io/how-i-work/guide-checker/"><img src="./assets/readme/project-guide-checker.svg" width="352" alt="AI Product Guide Checker. Find the wrong row in two identical-looking reports. Try the demo."></a>
<a href="https://gokselkacar.github.io/how-i-work/returns-desk/"><img src="./assets/readme/project-returns-desk.svg" width="352" alt="Bilingual AI Returns Desk. Choose which English or Turkish request needs a person. Try the demo."></a>
<a href="https://gokselkacar.github.io/how-i-work/listings/"><img src="./assets/readme/project-private-hosted.svg" width="352" alt="Private vs. Hosted AI. Compare two listings to see which AI models spotted the change. Try the demo."></a>
<a href="https://gokselkacar.github.io/how-i-work/counted-three-times/"><img src="./assets/readme/project-counted.svg" width="352" alt="Counted Three Times. Pick different orders to see when the AI gets the total wrong. Try the demo."></a>
<a href="https://gokselkacar.github.io/">
<picture>
  <source media="(max-width: 720px)" srcset="./assets/readme/more-projects-small.webp">
  <img src="./assets/readme/more-projects.webp" width="708" alt="All my AI projects. Each project has a demo you can try and a short note on what I found. See all projects.">
</picture>
</a>
</p>

**Code:** [Private vs. Hosted AI](https://github.com/gokselkacar/private-vs-hosted-ai) · [Counted Three Times](https://github.com/gokselkacar/counted-three-times)

### Creative videos

I direct the AI agents that create my videos. I set the goal, watch every cut and push them to meet my standards. In Twelve, below, my invoice test becomes a one-minute story.

<p align="center">
<a href="https://gokselkacar.github.io/films/twelve/">
<picture>
  <source media="(max-width: 720px)" srcset="./assets/readme/film-twelve-small.webp">
  <img src="./assets/readme/film-twelve.webp" width="708" alt="Twelve, a short film made with code. Can you spot the $151.01 mistake that ten automatic checks missed? Watch film.">
</picture>
</a>
<a href="https://gokselkacar.github.io/#videos">
<picture>
  <source media="(max-width: 720px)" srcset="./assets/readme/more-films-small.webp">
  <img src="./assets/readme/more-films.webp" width="708" alt="All my creative videos. Each video has a note on how I made it. See all videos.">
</picture>
</a>
</p>

### Options journal and ring configurator

I built both with AI coding agents. The journal is for my own research, and the ring website is a demo of an idea.

<p align="center">
<a href="https://github.com/gokselkacar/selected-products/blob/main/products/options-master.md"><img src="./assets/readme/own-options.webp" width="352" alt="Options simulator and journal. Options Master. Why did a call lose value when the stock rose? Change volatility and time, then record a paper decision. Read case study."></a>
<a href="https://github.com/gokselkacar/selected-products/blob/main/products/seedring.md"><img src="./assets/readme/own-ring.webp" width="352" alt="Ring configurator. SeedRing. A concept for a ring with flower seeds inside. Design one, then bury it on a city map. Read case study."></a>
</p>

[See how the ring site was checked](https://github.com/gokselkacar/selected-products/blob/main/products/seedring.md#user-content-how-it-was-checked) · [All six case studies](https://github.com/gokselkacar/selected-products) · [Data projects](https://github.com/gokselkacar/portfolio)

## What I learned from working with agents

Most of this came from running agents every day on real products and fixing what broke.

- Agents need written limits. For each environment there is a short list of what they may do alone and what waits for me.
- The agent that writes a change should not be the one that says it works. A second check was my cheapest improvement.
- Review effort follows risk. Documentation changes get a light review, and risky parts of the code get more.
- Parallel agents multiply whatever process you already have, good or bad.
- The same habits carry over to copy, films and documents. A draft is still a draft until I have read it.

[The order I would set it up in again](https://github.com/gokselkacar/how-i-work/blob/main/docs/07-where-to-start.md)

## Tools and models I use

**One agent leads. I choose the models for each task.** Instead of opening several coding tools, I work with one lead agent, mainly in Claude Code or Codex. It starts workers on other models, follows their progress and checks their results. Models miss different things, so a different model reviews risky changes. A separate agent checks each change, and I approve each release.

<p>
<picture>
  <source media="(max-width: 720px)" srcset="./assets/readme/lead-agent-small.svg">
  <img src="./assets/readme/lead-agent.svg" width="100%" alt="Me: I set the goal and approve each release. Lead agent: Starts workers on other models, follows their progress and checks their results. It hands out three kinds of work. Build: Agents write code and run tests. Review: A different model reviews risky changes. Create: Agents create images, text and videos. I choose the model for each task: closed, hosted open-weight or local.">
</picture>
</p>

**Choosing a model.** I choose by the task and by each model's strengths and weaknesses. It can be a closed model, a hosted open-weight model or a local one on my own computer. Models change quickly, so I test them and revisit my choices. I've also used Cursor, Antigravity and OpenCode.

**Connecting tools.** MCP gives AI agents a standard way to use other tools. I use it to connect agents to a browser and to Figma, a design tool. I used to work in Figma directly. Now I mostly use it through agents.

**Local agents and search.** I run Hermes, an AI agent, on my own Linux server with open-weight and other models. On my Mac, I use [Qwen3 Embedding through Ollama](https://github.com/gokselkacar/how-i-work/tree/main/tools/decision-search#meaning-search-is-optional) to find earlier decisions even when the wording changes.

**Workflow automation.** In Returns Desk, I use n8n to route return requests, retry failed steps and pause for a person to review a reply.

**Browser testing and video.** I use Playwright to replay a product guide in the browser and FFmpeg to make [clips I can compare side by side](https://gokselkacar.github.io/how-i-work/guide-checker/).

**Model evaluation.** I tested [Qwen and Gemma on my Mac](https://gokselkacar.github.io/how-i-work/local-models/) and [DeepSeek and GLM through OpenRouter](https://gokselkacar.github.io/how-i-work/comparison/). I used the same fictional cases to check product claims and review customer replies.

<details>
<summary>Product, AI, engineering, data and marketing tools</summary>

| Area | Tools and skills |
| --- | --- |
| Product and UX | Requirements analysis, stakeholder communication, user journeys, acceptance criteria, Figma, Jira |
| AI agents and automation | Agent orchestration, reusable skills, MCP, model testing, local models, n8n |
| Web, mobile and cloud | Next.js, React, React Native, Expo, TypeScript, AWS, PostgreSQL, REST and GraphQL, Playwright |
| Data and analytics | Python, SQL, R, BigQuery, Tableau, Power BI, A/B testing |
| Marketing and e-commerce | Google Ads, Amazon PPC, Google Analytics, conversion optimization |
| Content and media | Remotion, scripted browser recording, FFmpeg |

</details>

<details>
<summary>Earlier data work</summary>

My [portfolio](https://github.com/gokselkacar/portfolio) holds independent analyses and notebooks from before my product role.

- [MSU Library button-label analysis](https://github.com/gokselkacar/portfolio/tree/main/AB_Testing_Project_Chi_Square_Test): compared click-through data for five navigation labels with chi-square tests and made a follow-up UX recommendation.
- [K-means customer segmentation](https://github.com/gokselkacar/portfolio/tree/main/Customer%20Segmentation%20Using%20the%20K-means%20Algorithm%20for%20Targeted%20Marketing%20Strategies): explored the Mall Customers dataset, compared customer groups and proposed marketing hypotheses.
- [Bidding strategy A/B analysis](https://github.com/gokselkacar/portfolio/tree/main/AB_Testing_Project_Two_Sample_T_Test): compared purchases under two ad bidding methods and found no clear evidence of a difference (p = 0.35).
- [E-commerce ratings and review analysis](https://github.com/gokselkacar/portfolio/tree/main/Amazon_Rating_Products_Sorting_Reviews): weighted product ratings by date and used the Wilson method to rank reviews by a cautious estimate of helpfulness.
- [Customer segmentation analysis](https://github.com/gokselkacar/portfolio/tree/main/Customer_Segmentation_Process): grouped a game company's customers by country, device, gender and age, then estimated average revenue for each group.
- [Customer lifetime value modeling](https://github.com/gokselkacar/portfolio/tree/main/Customer_Lifetime_Value_Prediction): used a shoe retailer's data to estimate each customer's value over six months and divided customers into four groups.
- [Relational music catalog](https://github.com/gokselkacar/portfolio/tree/main/Music_Library_Database): designed a SQLite database for songs, artists, albums and playlists and wrote sample searches.
- [QuickR package](https://github.com/gokselkacar/portfolio/tree/main/QuickR%20Package): built an R package to clean up column names, flag unusual values and draw charts.
- [Stock price forecasting exploration](https://github.com/gokselkacar/portfolio/tree/main/Stock%20Price%20Prediction%20Tool): used Python to test a random forest model, which combines decision trees, on past stock prices for practice only.

</details>
