# Nihongo Friends — prepared by Andy Chum

A buildless Japanese teaching web app for young learners, with original activities organised around the grammar order of GENKI I (third edition), Chapters 1–12.

## Included

- 12 original child-friendly chapter settings
- Easy (meaning recognition), Medium (sentence gaps), Difficult (model sentence puzzles)
- 80 grammar targets, 240 grammar activities, 96 vocabulary challenges and 96 vocabulary cards
- Hiragana/katakana charts, sound games, teacher notes and speaking prompts
- Optional romaji in Chapters 1–2; kana only from Chapter 3
- Browser-local badge progress and optional device Japanese text-to-speech
- Andy’s website and Instagram branding

Serve `dist/` with any static web server. There is no install or build step. The app makes no student-data API calls. Google Fonts is optional; system font fallbacks are included. Audio requires an installed Japanese speech voice.

## Checks

`node --check dist/course.js`

`node --check dist/app.js`

`node scripts/test-course.cjs`

The dependency-free DOM fixture checks all grammar and vocabulary answer paths, retries, sentence editing, level completion, progress persistence and kana quizzes. It complements browser checks and does not substitute for visual review.

## Content and source

Original examples, explanations, stories and tasks by Andy Chum. Grammar sequence reference: The Japan Times Publishing’s public syllabus, https://bookclub2.japantimes.co.jp/download/files/genki3/genki-3rd_syllabus_E.pdf . Early chapter ordering was also checked against the supplied textbook scan; it ends during Chapter 5. The app does not include scans, textbook artwork, recordings, exercises or dialogue text. It is independent and not endorsed by the publisher. This is a grammar companion, not a complete textbook or its reading/writing curriculum.

Sentence puzzles practise a model order rather than assessing free Japanese writing. The later grammar chapters need careful teacher support for children aged 6–8. Split activities into short sessions and use pretend details.
