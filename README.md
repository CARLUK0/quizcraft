# QuizCraft

**[▶ Try QuizCraft online / Открыть конструктор](https://carluk0.github.io/quizcraft/)** · [Report feedback / Обратная связь](https://github.com/CARLUK0/quizcraft/issues)

Бесплатно, без регистрации: создай тест с картинками, пройди его и отправь готовый HTML одногруппникам.

**An offline-first, dependency-free interactive quiz builder.**  |  **Автономный конструктор интерактивных тестов.**

QuizCraft lets students and teachers create small, shareable multiple-choice quizzes without accounts, paid services or a server. It is an early prototype (v0.1.0); feedback and contributions are welcome.

## Start / Как запустить

1. Download `index.html` and open it in a recent browser (Chrome, Firefox, Edge, Safari).
2. Edit the included example or click **Новый тест** to create your own.
3. Add questions, answer choices, mark a correct answer, and optionally upload an image and write an explanation.
4. **Пройти тест** opens practice mode with immediate feedback and an option to retry mistakes.
5. **Скачать JSON** saves your editable quiz; **Импорт JSON** restores it. **Скачать тест HTML** exports a self-contained practice quiz that can be shared and opened offline.

Everything is in one HTML file, with no build step. Static hosting (such as GitHub Pages) is optional. The current interface is Russian. The included sample consists of three original general-knowledge questions.

## Features

- 1–100 questions, 2–8 answer choices per question, one correct answer.
- Optional inline JPEG, PNG, GIF or WebP images (max 740 KB per uploaded file), alt text and explanations.
- Duplicate, reorder and remove questions; independently shuffle questions and choices.
- Practice feedback, grading, answer review and retry incorrect answers.
- Local browser saving, portable JSON and offline HTML exports.
- Responsive touch-friendly layout and keyboard access. In practice mode, keys 1–8 select an answer.

## Privacy and limitations

No telemetry, external services, sign-in or server storage. The current editable quiz is stored in browser localStorage when supported; download JSON for a reliable backup, especially when using private browsing or opening a local file on another device. Browser quota may limit image-heavy quizzes. JSON imports are capped at 5 MB; large quizzes should be split before exporting JSON. Only share content you have permission to publish. Shared HTML includes answer keys in its source; this is a learning tool, **not a secure graded-exam platform**. No learner tracking or remote data collection.

## Development

The app's core logic is in the `core` script in `index.html`; UI code is in the `app` script. No runtime library is required. Edit the HTML and refresh. Tests use Node's built-in test runner (Node 20+):

```sh
node --test tests/core.test.cjs
```

Optional end-to-end test (Node 20+, Playwright available on `NODE_PATH` or installed in project directory):

```sh
npm install --no-save playwright
npx playwright install chromium
node tests/browser.test.cjs
```

Set `CHROMIUM_PATH` to an existing compatible Chromium executable when needed. The browser test uses a temporary folder, exercises local/offline usage, and deletes its test data afterward.

## Contributing / Вклад в проект

Open an issue describing the problem or feature, with reproduction steps and browser/version. For pull requests, keep changes focused, add a test for changed behavior and check the editor and practice modes on mobile and desktop. Please avoid personal information, medical records, copyrighted images, or real learner answers in issue attachments.

Possible improvements: bilingual interface, multi-correct questions, accessible print layout, quiz library, import/export interoperability with education tools. These are ideas, not implemented features.

## License

MIT (see `LICENSE`). Third-party images added by users retain their original licenses; they are not covered by the project's code license.
