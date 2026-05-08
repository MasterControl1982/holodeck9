# 6th Grade Reading Practice

A MAP-style adaptive reading practice site. 40 questions per session, difficulty rises with correct answers, falls with wrong ones. End screen shows RIT estimate, skill breakdown, and review of missed questions with explanations.

## Files

```
public/
  index.html        ← the entire app (single-file React, no build step)
  questions.json    ← the question bank (50 questions to start, scales to 1000)
```

That's it. No `package.json`, no build, no dependencies to install. The app loads React, Babel, and Google Fonts from CDNs, then reads `questions.json` at runtime.

## Deploy to Netlify

**Option A — drag & drop (fastest):**
1. Go to https://app.netlify.com/drop
2. Drag the `public/` folder onto the page
3. Done — Netlify gives you a URL

**Option B — GitHub-connected (best for weekly updates):**
1. Push this folder to a GitHub repo
2. In Netlify: "Add new site" → "Import from Git" → pick the repo
3. Build settings:
   - Build command: *(leave empty)*
   - Publish directory: `public`
4. Deploy. Every push to main auto-redeploys.

## Local testing

You can't open `index.html` directly with `file://` — `fetch('questions.json')` will fail due to CORS. Run a tiny local server:

```bash
cd public
python3 -m http.server 8000
# then open http://localhost:8000
```

## Weekly question refresh

Replace `public/questions.json` with a new file. The schema is:

```json
{
  "id": "r0001",
  "skill": "main_idea | vocabulary | inference | literary",
  "rit_band": 191 | 201 | 211 | 221 | 231 | 241,
  "passage_length": "short | mid | long",
  "passage": "...",
  "question": "...",
  "choices": ["A", "B", "C", "D"],
  "answer": 0,
  "explanation": "..."
}
```

**`answer` is the zero-indexed correct choice** (0 = A, 1 = B, 2 = C, 3 = D).

For a full 1000-question bank, aim for roughly even distribution: 4 skills × 6 RIT bands × ~42 questions each ≈ 1008.

To regenerate the bank, ask Claude: *"Generate next week's reading bank — 1000 questions, same schema as my current questions.json."*

## How the adaptive engine works

- **Start:** RIT 211 (6th-grade median per [NWEA norms](https://www.nwea.org/uploads/MAP-Growth-Normative-Data-Overview.pdf))
- **Early questions (1–10):** ±10 RIT per answer (big jumps to find the level fast)
- **Middle (11–25):** +5 correct, −10 wrong (asymmetric, to stay honest about the ceiling)
- **Late (26–40):** ±5 (small refinements)
- **RIT clamps** to the available band range (191–241)
- **Final RIT estimate:** average band of the last 10 correct answers, with a small penalty per recent wrong answer

## RIT band reference

| Band | What a 6th grader at this level can do |
|---|---|
| 191 | Identify main idea in a 2–3 sentence passage; basic vocab from context |
| 201 | Short paragraph comprehension; simple inferences from explicit clues |
| 211 | **On grade level** — paragraph main idea, character feelings, mid-vocab |
| 221 | Multi-paragraph passages; theme; vocab from less explicit context |
| 231 | Author's purpose; nuanced inference; abstract themes |
| 241 | Above grade level — symbolic interpretation, complex vocab, central argument |

6th grade fall median is ~211, spring median ~215, per NWEA norms.

## Customizing

All in `public/index.html`:
- Session length: change `SESSION_LENGTH = 40`
- Starting RIT: change `STARTING_RIT = 211`
- Step sizes: edit the `nextRit()` function
- Colors/fonts: top of the `<style>` block (CSS variables)
