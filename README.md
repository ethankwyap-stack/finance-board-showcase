# Finance Board

**A private research website I built for my AI × finance internship. It gives a cohort of 24 interns one place to post research on how AI is changing different industries, build on each other's ideas, and connect them back to finance.**

![Node](https://img.shields.io/badge/Node-24-5FA04E?logo=nodedotjs&logoColor=white)
![JavaScript](https://img.shields.io/badge/vanilla-JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Redis](https://img.shields.io/badge/Upstash-Redis-DC382D?logo=redis&logoColor=white)
![Tests](https://img.shields.io/badge/tests-92%20passing-brightgreen)
![Cost](https://img.shields.io/badge/hosting-%240-success)

> **This is a showcase.** The board is a private team tool, so its code and real content stay private. Every idea, name and number in these screenshots is made up.

![The Ideas page: a wall of research cards, each with a focus area, status, evidence and votes](docs/ideas.png)

## Why I built it

Our cohort writes a monthly research issue for people in hedge funds (HF), private equity (PE), venture capital (VC) and commercial real estate (CRE). Ideas were easy to lose and easy to repeat. I surveyed the team on what they needed, combined the answers with feedback from the company's founder, and turned it into a 12-feature plan. Then I built it.

## What it does

| | |
|---|---|
| **Post an idea** | A research question plus a real source link. Similar ideas show up before you post, so work isn't repeated. |
| **Claim or join** | One owner per idea. Others join as helpers. |
| **Add evidence** | Sources, notes, data, numbers and charts. Every chart must carry a source link. |
| **Ask for help** | Questions and replies on each idea, and a "Needs help" mark. |
| **Vote and pick** | 3 votes per person per issue. Editors pick what gets published. |
| **Track outreach** | Who contacted which organization, so the same place isn't added twice. No contact details are stored. |
| **Ideas from another field** | A template for bringing research from outside finance in. |
| **Admin** | Approved emails, four roles, and a stats page that shows time for the whole team, not per person. |

<p align="center">
  <img src="docs/idea.png" alt="An idea page: the original research first, then how it could apply to finance" width="49%">
  <img src="docs/evidence.png" alt="Evidence on an idea, with a sourced chart" width="49%">
  <img src="docs/issue.png" alt="This Issue: the deadline, votes and the picked ideas" width="49%">
  <img src="docs/ideas-dark.png" alt="Dark mode" width="49%">
</p>

## What I learned

- **Simpler won.** My first version had too many screens. I cut it to 3 tabs (Ideas, This Issue, Outreach) and replaced clever names with plain ones.
- **Listen, then change it.** When the founder reviewed it, the ask was to put the original research first on every idea. I rebuilt the cards and the idea page around that.
- **Two people will click at the same second.** Claiming an idea has to be one locked step (a transaction), or two people both think they own it. There is a test that forces this race.
- **Free tools have edges.** Emailed login links need a verified domain, and free file storage stops accepting saves after a monthly limit. So I chose Google sign-in and Redis.

## Security

I reviewed the board against a written threat model (a list of what could go wrong) and fixed four problems:

| Problem | Fix |
|---|---|
| The data could grow without limit | Capped at 3 MB, checked inside the save. Deleting always works. |
| A copied login cookie still worked after log out | Log out ends the session on the server, on every device. |
| A main admin could be removed by mistake | Protected on the server. |
| No limit on requests | 100 a minute per member, shared across servers. |

Also: every route checks your role on the server, text is never run as code, and a closed database means a closed board, never an unsafe fallback.

## How it works

```mermaid
flowchart LR
    A[Browser<br>plain JavaScript] -- Google sign-in --> B[One serverless function<br>on Vercel]
    B --> C{Approved email?<br>Right role?}
    C -- no --> X[Refused]
    C -- yes --> D[Check every field]
    D --> E[(Upstash Redis<br>one transaction per save)]
```

| Part | Choice |
|---|---|
| Front end | Plain JavaScript modules, no framework. Chart.js for charts, with a table fallback. |
| Back end | One Node 24 function on Vercel, one npm package (Google's sign-in checker) |
| Data | Upstash Redis |
| Tests | 92 Node tests, plus a script that drives every screen in real Chrome for each role, in light and dark, wide and phone |
| Cost | $0. No paid AI and no paid feeds. |

## How I built it

I ran the survey, wrote the plan, made the product and design calls, and handled the feedback rounds. I wrote the code with [Claude Code](https://claude.com/claude-code) and OpenAI Codex as my pair programmers: one built, the other reviewed.

---

Built by **Ethan Yap** · UC Davis · [LinkedIn](https://www.linkedin.com/in/ethan-yap-827a45346/)
