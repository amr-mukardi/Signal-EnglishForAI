![Signal — English for Artificial Intelligence](assets/og/github-cover.png)

# Signal · English for Artificial Intelligence

An interactive, bilingual (English / العربية) lesson that teaches English through AI. Level B1–B2.

تجربة تعليمية تفاعلية لتعلّم الإنجليزية من خلال الذكاء الاصطناعي.

**[▶ Live Demo · المعاينة الحية](https://signal-englishforai.vercel.app/)** · [Case study · دراسة الحالة](docs/case-study.md)

## Live Demo · المعاينة الحية

**[signal-englishforai.vercel.app](https://signal-englishforai.vercel.app/)**

[Read the case study](docs/case-study.md)

## Features · المزايا

- 6 stages: Vocabulary, Reading, Listening, Speaking, Writing, Crossword
- Tap any word in the passage: part of speech, IPA, definition, example
- Check-then-feedback quizzes, XP and saved progress
- Printable certificate with the student’s name
- Light/dark themes, RTL support, mobile first

## Screenshots

<p><img src="assets/screenshots/home.png" width="240" alt="Home"> <img src="assets/screenshots/vocabulary.png" width="240" alt="Vocabulary"> <img src="assets/screenshots/crossword.png" width="240" alt="Crossword"></p>

## Run · التشغيل

Open `index.html` in a modern browser. No build step, no dependencies.
Google Fonts need a connection (system fonts are used otherwise). Speech features depend on browser support; the microphone needs HTTPS or localhost.

## Publish with GitHub Pages · النشر

1. Create a repository and upload the contents of this folder (the GitHub social preview image is `assets/og/github-cover.png`).
2. Open **Settings → Pages**.
3. Choose **Deploy from a branch**, then `main` and `/ (root)`, and save.

## Project structure

```
signal-english-ai/
├── index.html            # the lesson (HTML, CSS and JS)
├── 404.html              # custom not-found page
├── site.webmanifest      # PWA / install metadata
├── robots.txt
├── sitemap.xml
├── vercel.json           # clean URLs, security and cache headers
├── favicon.ico
├── assets/
│   ├── icons/            # favicon, Apple touch and PWA icons
│   ├── og/               # social share image + GitHub cover
│   ├── logo/             # logo.svg
│   └── screenshots/      # README screenshots
├── docs/case-study.md
└── .github/              # issue templates
```

## Deploy on Vercel

Import the repository in Vercel, choose **Other** as the framework preset, leave the build command empty and the output directory as the root. `vercel.json` handles the headers.

## Author

Designed and developed by **Amr Al-Mukardi · عمرو المكردي**

## License

[MIT](LICENSE)
