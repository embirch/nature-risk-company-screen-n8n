# Nature risk company screen (n8n)

An automation I built that screens a company for nature-related risk and tells an investor whether it needs further diligence. It takes a company name, website and headquarters, and returns scores, two written summaries, a recommendation and, where needed, a tailored diligence checklist.

It is the back end of an MVP screening tool for private equity investors. A web app sends companies in, this workflow does the research and scoring, and the results are written back to the app's database for the investor to read.

- **Built:** November 2025 to January 2026
- **Size:** 64 nodes, up to 13 AI calls per company, 29 code steps
- **Stack:** n8n, Perplexity (Sonar and Sonar Deep Research), OpenAI GPT-4o, Google Sheets, Supabase edge functions

## The problem

Screening one company for nature risk by hand means working out what the company does, mapping those activities to the ecosystem services they depend on, checking its exposure to regulation and reputational risk, and then writing it up for an investment committee. That is hours of analyst time per company, and investors want to screen a whole portfolio.

This workflow runs the same steps for every company in a batch, in the same order, against the same scoring rules, so the results are comparable across a portfolio.

## How it works

```mermaid
flowchart TD
    A[Web app sends a company<br/>name, website, HQ] --> B[Queue companies<br/>one at a time]
    B --> C[Classify<br/>sector, regulatory region,<br/>high-impact commodities]
    C --> D[Tag activities<br/>up to 5 direct, 5 indirect]
    D --> E[Physical risk score<br/>lookup table of<br/>ecosystem dependencies]
    E --> F[Regulation score<br/>10 yes/no questions]
    F --> G[Reputation score<br/>10 yes/no questions]
    G --> H[Transition and composite scores<br/>banded Low / Mid / High]
    H --> I[Research and write-up<br/>physical risk, then transition risk]
    I --> J{Either risk High?}
    J -- Yes --> K[Tailored diligence checklist]
    J -- No --> L[No further action]
    K --> M[Mark company complete,<br/>move to the next]
    L --> M
    M --> B
```

Each stage saves its results to the database as soon as it finishes, so the investor sees a record fill in as the run progresses and a failure late in the run does not lose earlier work.

1. **Intake.** A webhook receives the company from the web app. Companies are processed one at a time with a one-minute pause between them to stay inside API rate limits.
2. **Classify.** Three calls run side by side: one assigns the company to one of 21 sectors, one maps the headquarters to a regulatory region, and one checks whether any high-impact commodities (for example beef, palm oil or bauxite) appear in the supply chain.
3. **Tag activities.** The workflow fetches the list of activities for that sector from the database, then asks Perplexity to pick up to five direct and five indirect activities the company actually performs, using its website as evidence.
4. **Physical risk score.** Each activity is looked up in a dependency table held in Google Sheets. Code steps average the scores across nine ecosystem services (water supply, water purification, water flow regulation, soil quality regulation, soil and sediment retention, solid waste remediation, genetic material, biological control and pollination) and add them up.
5. **Regulation and reputation scores.** Two deep-research calls each answer ten yes/no questions with a short evidence-backed rationale, scored out of 25. A code step parses each answer, rationale and total into separate database fields, and copes with the different ways the model formats its reply.
6. **Combine and band.** Transition risk is regulation plus reputation. Composite risk is physical plus transition. Each score is banded Low, Mid or High against fixed thresholds.
7. **Research and write-up.** For physical and then transition risk, one model does the research and a second turns it into a three-paragraph summary written for a senior investor.
8. **Recommendation.** If either physical or transition risk is High, the recommendation is "Proceed with further diligence". Otherwise it is "No further action at this stage".
9. **Diligence checklist.** Only companies flagged for further diligence get a checklist, researched and formatted for an investment committee.

## Design choices

- **Models do the judgement, code does the maths.** The physical, transition and composite scores and the Low / Mid / High bands are all calculated in code steps. The models classify, research and write.
- **Two models per write-up.** A research model gathers the evidence and a separate model writes the summary, so each prompt has one job.
- **Defensive parsing.** Model output is messy. The code steps strip reasoning blocks, handle more than one response format and fall back to safe defaults instead of failing the run.
- **Save as you go.** Ten save points mean a run that fails at step 8 still leaves steps 1 to 7 in the database.
- **Spend only where needed.** The most expensive step, the diligence checklist, runs only for companies that are flagged.

## What I would change next

- Recalculate the regulation and reputation totals in code from the yes/no answers, instead of trusting the total the model reports.
- Move the back-end API key out of the HTTP nodes and into an n8n credential.
- Run the regulation and reputation assessments side by side instead of one after the other, to shorten each run.
- Replace the Google Sheets lookup with a database table so the whole workflow reads from one place.
- Add an error branch that records which step failed against the company record.

## Using this file

`workflow.json` is a cleaned export, published to show the structure and the code. Keys, project identifiers, credential IDs and test data have been removed and replaced with placeholders. The AI prompts have also been removed, because they contain the scoring method; each one is replaced with a short note, and the steps above describe what it does.

To look at it in n8n:

1. Create a new workflow and choose **Import from file**.
2. Open any node to see its settings, or any code step to read the JavaScript.

The workflow will not run as it stands: it needs the prompts, a database with matching edge functions and a dependency lookup table, none of which are included here.
