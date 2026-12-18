# Backend JS Notes

Study notes, an ordered build guide, and reusable AI prompts for the **"Chai aur Backend"** YouTube series (25 videos) by Hitesh Choudhary (Chai aur Code).

- Playlist: https://youtube.com/playlist?list=PLu71SKxNbfoBGh_8p_NS-ZAh6v7HhYqHW
- Reference repo used for code walkthroughs: https://github.com/hiteshchoudhary/chai-backend

## Repo structure

```
backend-js-notes/
├── README.md            <- this file
├── SETUP_STEPS.md       <- ordered build guide: empty folder -> finished project (videos 01-25)
├── ALL_NOTES.md         <- all 25 video notes merged into one file
├── notes/               <- one notes file per video (01-25)
├── prompts/             <- reusable AI prompts per topic (FULL / SHORT / NEUTRAL variants)
│   ├── INDEX.md         <- prompt inventory: what each prompt builds, order, dependencies
│   ├── http-routing/  project-setup/  database/  error-handling/
│   ├── user/  auth/  file-handle/  aggregation/  data-modelling/
└── docs/
    ├── REVIEW.md        <- problem log from all review passes (top-10 ranked at the top)
    ├── ANALYSIS.md      <- deliverables plan and design decisions
    └── REPO_MAP.md      <- map of the reference repo (routes, models, env vars, dependencies)
```

## How to use

1. **Build along:** open `SETUP_STEPS.md` and follow it in order. Every step has a check ("run this, expect that").
2. **Revise per video:** open the matching file in `notes/` — each starts with a 10-line revise card, then concepts, request flow, code walkthrough, common mistakes, and interview Q&A.
3. **Build with AI:** open `prompts/INDEX.md`, pick a prompt, copy everything below its `---` line into any AI assistant, and replace the `{{PLACEHOLDER}}` values (project name, secrets). Prompts are self-contained: each lists its algorithm, rules, and `depends_on` prompts.
4. **Single-file reading:** `ALL_NOTES.md` merges all 25 notes in video order.

## Notes on the content

- Secrets never appear in real form — only env var names and `{{PLACEHOLDER}}` tokens. Real values go in your local `.env` (already git-ignored).
- Labels are used consistently: `TEACHER:` (as taught), `UPGRADE:` (improvement added by the prompt), `DIFF:` (video vs. repo difference), `UNCLEAR:` (transcript could not be verified).
- The series' TODO assignment controllers (video/like/playlist/tweet/comment/subscription) are intentionally **not** implemented — they are the learner's practice work.
- One known gap carried from the reference repo: repo `main` has no central error-handling middleware in `src/app.js`; the error-handling prompt adds it as an `UPGRADE` (see `docs/REVIEW.md`, R-019).
