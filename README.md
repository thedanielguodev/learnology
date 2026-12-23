# Learnology

A prototype for learning health vocabulary in short lessons, in English, Spanish or Chinese.

**[Try the prototype](https://learnology-app.vercel.app)**

A learner picks a language, topic and level, then works through units of multiple-choice and matching questions with an explanation after each answer. Finishing a unit unlocks the next. There is also a set of MCAT-style practice questions and a guided breathing exercise.

> Educational use only. This is not medical advice, and the lesson content has not been reviewed by a clinician.

## Run it

One static HTML file, with no build step or dependencies.

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000`.

## Status

| Working | Not real yet |
|:--|:--|
| Onboarding, lessons, unit unlocking, streaks | Accounts: the sign-up form only creates a profile in this browser |
| Interface and lessons in three languages | Payments: the Plus plan is demo pricing and takes no money |
| Progress saved in the browser | Syncing progress between devices |

## How it is built

Plain JavaScript in `index.html`. Each question is stored with its English, Spanish and Chinese text side by side, so a lesson cannot exist in one language and be missing in another. Routing uses the URL hash and progress is kept in `localStorage`.

## Next

- Have a clinician and native speakers review the lessons
- Move lesson content out of `index.html` into data files
- Add a check that every question has all three languages and a valid answer
