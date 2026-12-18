# Personal Blog

Welcome to my personal blog repository! This is the source code for my website where I share technical articles, tutorials, and insights.

🌐 **Live Website**: [https://kepa.eu.org](https://kepa.eu.org/)

## Tech Stack

- **Static Site Generator**: [Hugo](https://gohugo.io/) - Lightning fast, flexible, and user-friendly
- **Theme**: [LoveIt](https://github.com/dillonzq/LoveIt) - Clean and modern SEO optimized
- **Hosting**: [GitHub Pages](https://pages.github.com/) - Fast and secure static site hosting
- **CI/CD**: [GitHub Actions](https://github.com/features/actions) - Automated workflows for build and deployment

## Project Status

| Component         | Status                                                                                                                                                                                                                                    |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **GitHub Pages**  | [![GitHub Pages](https://github.com/matikepa/matsonkepson.github.io/actions/workflows/hugo-deploy.yaml/badge.svg?branch=main)](https://github.com/matikepa/matsonkepson.github.io/actions/workflows/hugo-deploy.yaml)                     |
| **Pull Requests** | [![PR status](https://github.com/matikepa/matsonkepson.github.io/actions/workflows/create-pr.yaml/badge.svg?branch=develop)](https://github.com/matikepa/matsonkepson.github.io/actions/workflows/create-pr.yaml)                         |
| **Dependencies**  | [![Dependabot Updates](https://github.com/matikepa/matsonkepson.github.io/actions/workflows/dependabot/dependabot-updates/badge.svg)](https://github.com/matikepa/matsonkepson.github.io/actions/workflows/dependabot/dependabot-updates) |
| **Analytics**     | [![Page Analytics](https://github.com/matikepa/matsonkepson.github.io/actions/workflows/analytics.yml/badge.svg)](https://github.com/matikepa/matsonkepson.github.io/actions/workflows/analytics.yml)                                     |
| **Code Style**    | [![code style: prettier](https://img.shields.io/badge/code_style-prettier-ff69b4.svg?style=flat-square)](https://github.com/prettier/prettier)                                                                                            |

## Local Development

[Installing Hugo](https://gohugo.io/installation/) is optional — `make build` installs it from [requirements.txt](requirements.txt) (`hugo==…`) into the Python virtual environment. GitHub Actions reads that same pin so local and CI stay on one version.

To run this blog locally:

1. Make sure you have installed python3 locally
2. Clone this repository
3. Run `make all` to fresh start the development server
4. Visit [http://localhost:1313](http://localhost:1313)

## Content Management

- Run build with `make run` or `make` for possible options
- New posts can be created using `make new-post`
- All content is written in Markdown and stored in the `content/` directory
- Run `make format` to validate your new MD file
- Run `make gitleaks` to scan the full git history for leaked secrets

## Secret Scanning

[Gitleaks](https://github.com/gitleaks/gitleaks) is installed into the uv-managed
virtual environment via the [`nogoo9-gitleaks`](https://pypi.org/project/nogoo9-gitleaks/)
Python wrapper (see [requirements.txt](requirements.txt)) — no separate binary
install is needed.

- `make format` runs a **staged-only** gitleaks check via pre-commit, blocking
  any commit that introduces a new secret.
- `make gitleaks` runs a **full-history** scan, using
  [`.gitleaks.toml`](.gitleaks.toml) for rules/allowlists and a local
  `.gitleaks-baseline.json` (gitignored) to suppress already-known
  historical findings.
- After rotating or removing a known leak, regenerate the baseline with
  `make gitleaks-baseline`. The file is machine-local, so re-run this on
  each machine where you scan the history.

## License

This project is licensed under the terms specified in the [LICENSE](LICENSE) file.
