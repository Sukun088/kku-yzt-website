# Contributing to KKÜYZT

First of all, thank you for your interest in contributing to KKÜYZT!

KKÜYZT is an open-source digital platform developed for the Artificial Intelligence Community at Kırıkkale University. We welcome contributions from developers, students, designers, and anyone interested in improving the project.

Whether you are fixing a bug, improving documentation, suggesting a feature, or contributing code, your help is appreciated.

## Getting Started

Before contributing, make sure you have:

- [Bun](https://bun.sh/) installed.
- A GitHub account.
- A Supabase project with the required configuration.
- Basic knowledge of React and TypeScript.

Read the main [README](README.md) for installation instructions and project information.

## Finding Something to Work On

You can explore the [Issues](../../issues) page to find tasks that need attention.

Look for these labels:

- `good first issue`: Beginner-friendly tasks.
- `help wanted`: Tasks where additional contributors are welcome.
- `bug`: Reported issues and bugs.
- `enhancement`: Feature requests and improvements.
- `documentation`: Documentation-related tasks.

If you would like to work on an issue, leave a comment expressing your interest before starting.

For larger changes, please open an issue first to discuss your proposed implementation.

## Development Workflow

### 1. Fork the Repository

Fork the repository to your own GitHub account.

### 2. Clone Your Fork

```bash
git clone https://github.com/YOUR_USERNAME/kku-yzt-website.git

cd kku-yzt-website
```

### 3. Install Dependencies

```bash
bun install
```

### 4. Configure Environment Variables

Create a `.env` file in the project root.

Configure the required Supabase environment variables according to the main README.

Never commit your `.env` file or expose privileged credentials.

### 5. Create a Feature Branch

Use a descriptive branch name.

```bash
git checkout -b feat/your-feature-name
```

Examples:

- `feat/improve-mobile-navigation`
- `fix/event-card-layout`
- `docs/update-installation-guide`

### 6. Make Your Changes

Please follow the existing project architecture, coding conventions, and design system.

Keep changes focused and avoid unrelated modifications.

### 7. Run Quality Checks

Before submitting your changes, run:

```bash
bun run lint
bun run build
```

If you introduce tests, make sure they pass using the project's configured testing tools.

### 8. Commit Your Changes

Write clear and descriptive commit messages.

```bash
git add .
git commit -m "feat: improve mobile navigation"
```

### 9. Push Your Branch

```bash
git push origin feat/your-feature-name
```

### 10. Open a Pull Request

Go to your fork on GitHub and create a Pull Request against the original repository's `main` branch.

Please include:

- A clear description of your changes.
- The issue number, if applicable.
- Screenshots for UI changes.
- Information about the checks you performed.

## Code Guidelines

- Use TypeScript wherever possible.
- Follow the existing React component patterns.
- Use the established design system.
- Keep components reusable and maintainable.
- Follow the existing formatting conventions.
- Avoid unnecessary dependencies.
- Do not introduce secrets, API keys, or private credentials.
- Ensure responsive behavior across desktop and mobile devices.

## Pull Request Guidelines

- Keep pull requests focused on a single improvement.
- Avoid submitting unrelated changes.
- Make sure your branch is up to date with the latest `main`.
- Do not include generated files or local environment files.
- Be open to feedback and requested changes.

All contributions are subject to review before being merged.

## Questions and Discussions

If you have questions or ideas, feel free to open a GitHub Discussion or an Issue.

We encourage respectful collaboration, constructive feedback, and knowledge sharing.

## Thank You!

Every contribution matters, regardless of its size.

Thank you for helping make KKÜYZT better.

**KKÜYZT — Built by students, for students.**
