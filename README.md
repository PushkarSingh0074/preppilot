<p align="center">
  <a href="https://pushkarsingh0074.github.io/preppilot/"><img src="assets/banner.svg" alt="PrepPilot: exam prep for India, in Hindi and English" width="100%"></a>
</p>

<p align="center">
  <a href="https://mypreppilot.in"><img src="https://img.shields.io/badge/Open_the_live_app-5a62e4?style=for-the-badge" alt="Open the live app"></a>
  <a href="https://pushkarsingh0074.github.io/preppilot/"><img src="https://img.shields.io/badge/Interactive_page-16171a?style=for-the-badge" alt="Interactive page"></a>
</p>

<p align="center">
  Past papers, notes, mock tests, a study plan and an AI tutor for Indian competitive exams, in Hindi and English. Free, on any phone.<br>
  <b>Ask a doubt and the answer shows the page it came from. If the notes don't cover it, it says so.</b>
</p>

<table align="center">
  <tr>
    <td align="center"><h2>12</h2>exams live: GATE CS and DA, JEE Main, NEET UG, UPSC Prelims, SSC and RRB</td>
    <td align="center"><h2>563</h2>official past papers live, 2019–2026</td>
    <td align="center"><h2>50,900+</h2>official questions, with explanations</td>
    <td align="center"><h2>2</h2>languages, Hindi and English</td>
  </tr>
</table>

## The problem it solves

Students preparing for India's big exams juggle scattered PDFs, paid coaching and AI chatbots that sound sure but
make things up. PrepPilot puts the official papers, notes and a tutor in one free place. The tutor answers **only from
the notes** and shows the page each fact came from, so a student can check it in seconds.

## See it

<sub>Screenshots from the app's demo mode: sample data and a sample student, no real accounts.</sub>

<table>
  <tr>
    <td width="50%"><img src="assets/ask.png" alt="Ask: an answer with its two source pages"><p align="center"><b>Ask</b><br>Every answer links to its source pages</p></td>
    <td width="50%"><img src="assets/mock.png" alt="Mock test on the exam-style screen"><p align="center"><b>Mock tests</b><br>The real exam screen: timer, palette, negative marking</p></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/today.png" alt="Dashboard with countdown and next steps"><p align="center"><b>Dashboard</b><br>Countdown, streak and what to do next</p></td>
    <td width="50%"><img src="assets/topics.png" alt="GATE CS most asked topics from 12 official papers"><p align="center"><b>Most asked topics</b><br>Counted from 12 official GATE CS papers</p></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/library.png" alt="Notes library by subject"><p align="center"><b>Library</b><br>Notes by subject and topic, with progress</p></td>
    <td width="50%" align="center"><img src="assets/phone.png" alt="Dashboard on a phone" width="45%"><p align="center"><b>On a phone</b><br>Built for small screens first</p></td>
  </tr>
</table>

> [!TIP]
> Try the [interactive page](https://pushkarsingh0074.github.io/preppilot/): ask a sample doubt, take a three-question
> mock test and explore the marks chart.

## What it does

| | |
|---|---|
| **Ask with sources** | Doubts answered from notes and official papers, with the page shown; "not in your notes" when they don't cover it |
| **Solve any question** | Type or photograph a question and get a step-by-step solution |
| **Mock tests** | The real exam screen: timer, question palette, mark for review, negative marking |
| **Past papers** | Official papers as timed tests, with topic analysis |
| **Most asked topics** | Where the marks really are, counted from official papers |
| **Notes library** | A notes book per subject, with chapters and progress |
| **Study planner** | A day-by-day plan up to your exam date |
| **Revision** | Mistake log, flashcards and formula sheets |
| **Current affairs** | A short daily quiz made from official government news (PIB and All India Radio) |
| **Your own uploads** | Add PDFs or photos and ask questions from them |
| **Hindi and English** | Switch at any time |

## Free to try, no sign-in

- [Free notes for every subject](https://mypreppilot.in/en/notes)
- [A 10-question GATE mock](https://mypreppilot.in/en/try/mock)
- [Most asked GATE CS topics](https://mypreppilot.in/en/exams/gate-cs/most-asked-topics) and [GATE DA topics](https://mypreppilot.in/en/exams/gate-da/most-asked-topics)
- [Official past papers](https://mypreppilot.in/en/try/papers)

Sign in with Google for full tests, saved progress, the study planner and Ask.

## How it is built

```mermaid
flowchart LR
  U([Student's browser]) --> W["Website<br/>Next.js on Netlify"]
  W --> A["API<br/>FastAPI on Render"]
  A --> D[("Supabase<br/>Postgres + pgvector,<br/>file storage, Google sign-in")]
  A --> S["Search<br/>keywords + meaning<br/>(e5-small, ONNX, on the server)"]
  A --> G{"AI gateway"}
  G -->|"1 · student's own Gemini key, if added"| GM[Google Gemini]
  G -->|"2 · everything else"| GQ["Groq<br/>(does not train on data)"]
  G -->|"3 · only if Groq is busy: the typed question<br/>+ library text, emails and phones removed"| OR[OpenRouter free models]
  C["GitHub Actions<br/>daily jobs, weekly encrypted backup"] --> A
```

**How the AI works, in simple words**

1. Your question is searched against the notes two ways: by keywords, and by meaning. For meaning, a small
   multilingual model (multilingual-e5-small) turns text into numbers, so "deadlock" also finds "processes waiting for
   each other". The two result lists are merged.
2. If no note matches strongly enough, the tutor says "not in your notes" instead of guessing.
3. Otherwise only those pages go to a language model (gpt-oss-120b on Groq), with the rule "answer only from these
   sources and cite them". Text inside the notes is treated as data, never as instructions.
4. The answer is cleaned before you see it: unknown links and leaked instructions are removed, and each citation
   becomes a link to its page.
5. If every AI service is busy, you get the matching notes as links, never an error page or a made-up answer.

## How well it works

Our own test on the live GATE CS and DA notes (77 notes), using the production search models and the hosted AI.
The samples are small, so each number is good to about ±5-10 points.

| What was measured | Questions | Result |
|---|---|---|
| Right note in the top 5 search results | 86 | **98%** |
| Same, on 40 **new** questions written after the search was tuned | 40 | **100%** |
| Correct answers | 80 | **95%** (88-98%) |
| Answer cites a page that holds the fact | 80 | **94%** |
| Topics the notes don't cover, answered "not in your notes" | 25 | **25 of 25** |
| Attempts to trick the tutor that it resisted | 6 run of 15 | **5 of 6** |

- **The 95% comes from our own automatic test, then an AI review of every answer (76 of 80 correct). It has not been
  checked by a human expert.** Each answer was marked correct if
  it contained the expected facts. A review sheet of all the questions is waiting for a person to fill in.
- The other 9 trick questions are still running, a few a day, inside the free AI quota.
- 736 automated server tests, plus the website's type and lint checks, pass before each release.

## Known limits

- Only the GATE CS and DA notes have been tested this way. The other exams use the same code, but their notes are
  not yet tested.
- Explanations of past-paper questions are written by AI and kept only where the AI's answer matched the official
  key. A person has reviewed the GATE and UPPSC papers, not the others yet.
- The free AI quota allows about 100 answers a day per model, so on busy days Ask may show the matching notes instead.
- The API runs on a free server, so the first visit after a quiet spell can take up to a minute.
- A slower re-ranking step found the right note slightly more often (100% vs 98%) but took about 19 seconds a
  question, so it is switched off.

## Security and privacy

- Sign-in is through Google only. Row-level security in the database means a student can read only their own rows.
  Uploaded files sit in private storage and open through short-lived links.
- **Private student data** (uploads, photo questions, chat history and anything made from uploads) goes only to Groq,
  whose terms say it does not train on it. The free backup models get only the typed question and shared library
  text, with emails and phone numbers removed. A student's own Gemini key, if they add one, is used first.
- Students who pick JEE Main or NEET (many are under 18) are never sent to Google Gemini.
- No personal data is sold. Ads are non-personalised, appear only on public pages (never inside the study app or a
  test) and only if the visitor allows them. Students can download their data or delete their account from Settings.
- Secrets are never in the code, and the database is backed up every week, encrypted.

## Built with

<p>
  <img src="https://img.shields.io/badge/Next.js-16171a?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js">
  <img src="https://img.shields.io/badge/TypeScript-16171a?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Tailwind_CSS-16171a?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/FastAPI-16171a?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Python-16171a?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Supabase-16171a?style=flat-square&logo=supabase&logoColor=white" alt="Supabase">
  <img src="https://img.shields.io/badge/PostgreSQL_+_pgvector-16171a?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL and pgvector">
  <img src="https://img.shields.io/badge/ONNX_Runtime-16171a?style=flat-square&logo=onnx&logoColor=white" alt="ONNX Runtime">
  <img src="https://img.shields.io/badge/Groq-16171a?style=flat-square" alt="Groq">
  <img src="https://img.shields.io/badge/Netlify-16171a?style=flat-square&logo=netlify&logoColor=white" alt="Netlify">
  <img src="https://img.shields.io/badge/Render-16171a?style=flat-square&logo=render&logoColor=white" alt="Render">
</p>

## Good to know

- **The source code is private and available on request.** This repository holds the project page only.
- UPPSC Prelims papers join the live site in the January release.
- PrepPilot is not affiliated with NTA, the IITs, UPSC, SSC, RRB or any exam body. Official papers belong to their
  publishers.
- AI can make mistakes, so check the cited page.

<p align="center"><sub>© 2026 <a href="https://github.com/PushkarSingh0074">Pushkar Singh</a>. All rights reserved.</sub></p>
