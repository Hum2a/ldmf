# Contributing to LDMF

Thanks for helping improve the Liberal Democrats Muslim Forum website.

## Code of Conduct

Participation is covered by the [Code of Conduct](CODE_OF_CONDUCT.md).

## Ways to contribute

### Bugs

Open a bug report with the [bug template](.github/ISSUE_TEMPLATE/bug_report.yml). Include the page URL, what you did, what you expected, and the browser. A screenshot helps.

### Features

Open a feature request with the [feature template](.github/ISSUE_TEMPLATE/feature_request.yml). Describe the visitor problem and the change you have in mind.

### Pull requests

1. Fork [Hum2a/ldmf](https://github.com/Hum2a/ldmf) and branch from `master`.
2. Keep the change focused. Documentation-only edits do not need a production build.
3. Run `npm run lint` when you touch Vue or JavaScript.
4. Fill in the pull request template, including screenshots when the UI changes.
5. There is no test suite. Describe how you checked the change.

Humza Butt ([@Hum2a](https://github.com/Hum2a)) reviews changes. `.github/CODEOWNERS` requests that review on every path.

## Commit messages

- Present tense, imperative mood: “Add housing campaign link”.
- Subject line of 72 characters or fewer.
- Mention related issues in the body.

## Style

JavaScript and Vue files follow the ESLint setup in `package.json` (Vue 3 essential rules and ESLint recommended). Match the Options API style already used in `src/components`.

Do not commit `.env` files, NewsAPI keys, or other secrets. See [docs/development.md](docs/development.md).

## Security

Report vulnerabilities privately. See [SECURITY.md](SECURITY.md).
