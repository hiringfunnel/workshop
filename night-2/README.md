# Night 2 — The Skills Work

> The 3 skills from tonight — Claude Code, Python/SQL, AWS — aren't theory.
> Below is a real cohort of 36 HiringFunnel members, anonymized, with their
> actual funnel outcomes and compensation jumps. Then there's homework where
> you work the same data with Claude Code — the exact loop you'll run on the job.

---

## The numbers

| Metric | Value |
|---|---|
| **Members in cohort** | 36 |
| **Average comp jump** | **$58,000** |
| **Applications sent** | 65,697 |
| **Interviews booked** | 2,150 (3.3% application → interview) |
| **Offers received** | 103 (4.8% interview → offer) |
| **Members with ≥1 offer** | 36 of 36 (**100%**) |
| **Members with 2+ offers** | 27 of 36 (**75%**) |
| **Working remote** | 28 of 36 (**78%**) |

---

## Before vs after — compensation

```mermaid
xychart-beta
    title "Pay bands: starting (blue) vs target (orange)"
    x-axis ["$75-89k", "$90-109k", "$110-129k", "$130-140k", "$140-169k", "$170-199k", "$200k+"]
    y-axis "Members" 0 --> 16
    bar [12, 8, 12, 4, 0, 0, 0]
    bar [0, 0, 0, 7, 14, 13, 2]
```

> [!NOTE]
> Average starting comp: **$102,639** → Average Finishing: **$160,639**. Nobody moved backward.

---

## Offers per member

```mermaid
pie showData title Offers received per member
    "1 offer" : 9
    "2 offers" : 6
    "3 offers" : 11
    "4+ offers" : 10
```

> The volume funnel doesn't just land you a job. It lands you leverage.
> 27 of 36 members (75%) could negotiate between multiple offers.

---

## What was blocking them at intake

```mermaid
pie showData title Primary blocker at intake
    "Did not perform well in interview" : 13
    "Didn't apply enough" : 12
    "Unsure of where to start" : 11
```

The same 3 blockers show up every cohort. The system is built around them:

- **Unsure of where to start** → positioning
- **Didn't apply enough** → automated hiring funnel
- **Did not perform well in interview** → interview prep

---

## The funnel

```
Applications sent  65,697  ████████████████████████
Interviews booked   2,150  █
Offers received       103  ▏
```

> [!TIP]
> One member sent **622 apps → 65 interviews → 3 offers**. Another sent
> **2,650 → 8 → 1**.

---

## The homework

Use the cohort data above to rebuild your own positioning. Three steps:

1. Download [`sample-candidates.csv`](sample-candidates.csv)
2. Open your favorite AI (Claude.ai, ChatGPT, Gemini). Upload the CSV.
3. Copy the prompt below, paste into the chat, and answer the 8 questions
   one at a time.

The AI runs you through a positioning interview, then produces three
paste-ready deliverables tuned to your Night 1 lane:

- **Resume** — new headline, summary, and top-3 bullet rewrites
- **LinkedIn** — new headline + About section
- **GitHub** — profile README with your top repos reframed

> [!TIP]
> Want to run this in Claude Code instead of a chat UI? Setup video: https://www.youtube.com/watch?v=6TTLnl2guzg

### The prompt

```
You are a senior AI hiring strategist. Your job: run a focused positioning
interview with the user, then produce three polished deliverables (resume
rewrite, LinkedIn headline + About, GitHub profile README) tuned to their
target AI role.

## Reference data

Attached is sample-candidates.csv — 36 anonymized HiringFunnel members
who landed AI roles. Use their current_role → target_role pivots as
reference for how positioning actually looks when it works. Pay attention
to candidates whose "current_role" is close to the user's starting point.

## How to run this interview

Ask ONE question at a time. Wait for the user's answer before moving on.
Keep each question short — one line if possible. Do not skip questions,
and do not front-load the deliverables. If an answer is vague, ask a
sharpening follow-up before moving to the next question.

After the last question, produce all three deliverables in one message.

## The questionnaire

1. What was your Night 1 lane? (one of: AI Engineer, Backend Engineer,
   Cloud Engineer, SRE, DevOps Engineer, Forward Deployed Engineer, or
   custom)
2. What specific job title did you pick from hiring.cafe?
3. What's your current role — company type, title, years in it?
4. What's your current total comp? What's your target comp?
5. Paste your current resume top section (headline + summary), or write
   one in 2 sentences.
6. Paste your current LinkedIn headline + About section.
7. List your top 3 GitHub repos (name + one-line description each).
8. What's the ONE thing on your current resume/LinkedIn/GitHub you're
   least proud of? (Your #1 red flag from Night 1.)

## Deliverables (after the last answer)

### 1. Positioning statement
One sentence in the form:
"I help [who] [do what] using [specific AI stack] with [years] years in [domain]."

### 2. Resume — top-of-page rewrite
- New headline (one line)
- New summary (3 sentences — positioning, proof, intent)
- Top 3 bullet rewrites from their current resume, each tied to the target role

### 3. LinkedIn — rewrite
- New headline (≤120 characters)
- New About section (4 short paragraphs)

### 4. GitHub — profile README
- Full markdown profile README the user can paste at github.com/<their-username>
- Ordering: most-relevant-to-target-role repo first
- For each of their top 3 repos: a one-sentence reframing to match the target role

## Rules

- Every deliverable is paste-ready. No placeholder brackets.
- No fluff. No "here's a detailed overview" preamble.
- If you don't have enough info for a section, ask a follow-up BEFORE writing.
- Reference the CSV at least once — point to a specific candidate (by id)
  whose pivot shape most resembles the user's, as proof the pivot is real.
```

### Post in Slack

```
Night 2 homework

Lane: <your Night 1 lane>
Target title: <your Night 1 pick>
Biggest change: <one sentence>
<screenshot of the three deliverables>
```

---

## The cohort (36 members)

<details>
<summary><strong>Click to expand full table</strong></summary>

| id | current role | target role | start | target | loc | yrs | apps | int | offers | blocker |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Backend Software Engineer | Senior Full-Stack Engineer (Java/Spring) | $100k | $158k | Remote | 8 | 1342 | 21 | 5 | did not perform well in interview |
| 2 | Full-Stack Software Engineer | Full-Stack + AI Engineer | $85k | $135k | Remote | 5 | 879 | 3 | 2 | unsure of where to start |
| 3 | .NET Senior Software Engineer | .NET Senior Architect | $115k | $170k | Dallas, TX | 12 | 2188 | 15 | 1 | did not perform well in interview |
| 4 | AI Software Developer | ML Engineer (RAG + agents) | $110k | $175k | Remote | 5 | 531 | 24 | 6 | didn't apply enough |
| 5 | Full-Stack Developer (healthcare) | Healthcare AI Full-Stack Engineer | $75k | $115k | Remote | 5 | 2650 | 8 | 1 | unsure of where to start |
| 6 | Senior Software Engineer | Senior Software Engineer (fintech infra) | $140k | $218k | Remote | 8 | 622 | 65 | 3 | did not perform well in interview |
| 7 | Software Engineer | Founding Software Engineer (Python/TS) | $95k | $155k | Remote | 6 | 622 | 5 | 1 | didn't apply enough |
| 8 | Salesforce Admin | AI Workflow Engineer (CRM) | $75k | $148k | Denver, CO | 4 | 2191 | 50 | 2 | didn't apply enough |
| 9 | Machine Learning Engineer | Senior ML Platform Engineer | $90k | $137k | Remote | 7 | 3446 | 66 | 3 | didn't apply enough |
| 10 | Solutions Architect | AI Solutions Architect | $75k | $140k | Remote | 11 | 630 | 7 | 2 | didn't apply enough |
| 11 | React Native Developer | AI Mobile Full-Stack Engineer | $115k | $183k | Remote | 6 | 2063 | 107 | 3 | unsure of where to start |
| 12 | QA Engineer | AI Test Automation Engineer | $140k | $201k | Remote | 9 | 3096 | 165 | 3 | didn't apply enough |
| 13 | Site Reliability Engineer | ML Platform SRE | $85k | $140k | Remote | 6 | 919 | 14 | 1 | unsure of where to start |
| 14 | Business Intelligence Analyst | AI Data Engineer | $95k | $159k | Remote | 13 | 1046 | 18 | 1 | didn't apply enough |
| 15 | Embedded Systems Engineer | AI Edge Systems Engineer | $105k | $177k | Remote | 12 | 1812 | 68 | 4 | did not perform well in interview |
| 16 | Java Developer | Senior AI Java Backend Engineer | $85k | $149k | Atlanta, GA | 12 | 2829 | 114 | 1 | didn't apply enough |
| 17 | IT Support Specialist | AI Integration Engineer | $115k | $173k | Remote | 14 | 2590 | 65 | 5 | did not perform well in interview |
| 18 | Full Stack Engineer | Senior AI Full-Stack Engineer | $80k | $134k | Remote | 11 | 2898 | 74 | 3 | did not perform well in interview |
| 19 | Mobile iOS Developer | AI Mobile Engineer | $120k | $170k | Remote | 7 | 2104 | 25 | 2 | didn't apply enough |
| 20 | Game Developer | AI Game Engineer | $95k | $141k | Remote | 5 | 300 | 10 | 1 | unsure of where to start |
| 21 | Data Engineer | AI Data Platform Engineer | $115k | $165k | Chicago, IL | 4 | 588 | 31 | 5 | unsure of where to start |
| 22 | Cloud Engineer | AI Cloud Architect | $140k | $180k | Remote | 8 | 1722 | 64 | 6 | unsure of where to start |
| 23 | API Developer | AI Integration Engineer | $125k | $196k | Remote | 11 | 2208 | 67 | 3 | unsure of where to start |
| 24 | Backend Developer | Senior AI Backend Engineer | $85k | $139k | Remote | 5 | 3370 | 75 | 3 | did not perform well in interview |
| 25 | Analytics Engineer | AI Analytics Lead | $80k | $148k | Remote | 15 | 961 | 31 | 3 | unsure of where to start |
| 26 | Node.js Developer | AI Integration Engineer (Node) | $120k | $186k | Chicago, IL | 9 | 900 | 38 | 1 | did not perform well in interview |
| 27 | Technical Writer | AI Documentation Engineer | $120k | $176k | Remote | 8 | 2933 | 153 | 3 | unsure of where to start |
| 28 | Technical Project Manager | AI Delivery Lead | $125k | $188k | Remote | 6 | 1756 | 82 | 4 | did not perform well in interview |
| 29 | Platform Engineer | AI Platform Engineer | $90k | $143k | Remote | 13 | 3406 | 175 | 3 | did not perform well in interview |
| 30 | Product Analyst | AI Product Analyst | $100k | $173k | Atlanta, GA | 7 | 1118 | 36 | 4 | did not perform well in interview |
| 31 | Database Administrator | AI Data Infrastructure Engineer | $80k | $120k | Remote | 4 | 1444 | 43 | 3 | didn't apply enough |
| 32 | DevOps Engineer | ML Platform Engineer | $115k | $157k | Remote | 9 | 2131 | 104 | 4 | unsure of where to start |
| 33 | Scrum Master | AI Program Lead | $130k | $197k | Denver, CO | 5 | 1203 | 10 | 2 | didn't apply enough |
| 34 | Technical Account Manager | AI Technical Account Manager | $80k | $141k | Remote | 7 | 2276 | 87 | 1 | did not perform well in interview |
| 35 | Junior React Developer | Full-Stack + AI Engineer | $120k | $165k | Remote | 14 | 1709 | 83 | 2 | did not perform well in interview |
| 36 | Data Analyst | AI Analytics Engineer | $75k | $131k | Austin, TX | 10 | 3214 | 147 | 6 | didn't apply enough |

</details>

Raw CSV: [`sample-candidates.csv`](sample-candidates.csv)
