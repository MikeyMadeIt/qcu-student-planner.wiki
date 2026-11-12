# Contributing

Thank you for considering a contribution to QCU Student Planner.

The project is developed to support the academic organization and study needs of QCU students. Contributions should improve the application's usefulness, reliability, accessibility, security, or maintainability.

## Before starting

1. Read the project README and relevant Wiki pages.
2. Review open GitHub Issues.
3. Check whether someone is already working on the same change.
4. Discuss large changes with the project maintainers before implementation.
5. Work only on issues or areas assigned to you when the team workflow requires it.

## Branching strategy

The project uses the following branch structure:

| Branch | Purpose |
|---|---|
| `main` | Stable production branch |
| `develop` | Integration branch for reviewed development work |
| `dev/*` | Individual feature, fix, or task branches |

Examples:

- `dev/mikey`
- `dev/feature/task-filter`
- `dev/fix/notes-save`

Follow the branch assigned or agreed upon by the maintainers.

## Development workflow

1. Get the latest changes from `develop`.
2. Create or update your assigned `dev/*` branch.
3. Make a focused change.
4. Test the affected feature.
5. Review your changes for unused code, debugging output, and accidental secrets.
6. Commit with a clear message.
7. Push your branch to GitHub.
8. Open a Pull Request targeting `develop`.
9. Address review feedback.
10. Wait for an authorized maintainer to approve and merge the Pull Request.

The `main` branch is protected and should receive reviewed, stable changes through the project's release workflow.

## Commit message examples

Use a short type and a clear description:

- `feat: add task filtering`
- `fix: resolve semester data saving issue`
- `docs: update getting started guide`
- `refactor: simplify profile loading`
- `style: improve mobile navigation`
- `test: add task validation cases`

## Code expectations

- Follow the existing project structure and conventions.
- Keep changes focused and readable.
- Reuse existing components and utilities where practical.
- Avoid unnecessary dependencies.
- Remove unused code when appropriate.
- Test the affected workflow before opening a Pull Request.
- Do not introduce hardcoded secrets or private user data.
- Consider responsive behavior on both mobile and desktop.

## Pull Request expectations

A Pull Request should include:

- A clear title.
- A short explanation of the problem and solution.
- Related issue references, when applicable.
- Screenshots or a short recording for meaningful UI changes.
- A summary of tests performed.
- Notes about known limitations or follow-up work.

## Reporting bugs and requesting features

Use GitHub Issues:

https://github.com/MikeyMadeIt/qcu-student-planner/issues

Search existing issues before creating a duplicate. Include clear reproduction steps for bugs.

## Security-sensitive contributions

Do not commit API keys, service-role keys, passwords, tokens, `.env` files, or private user data. Report security concerns privately to the maintainers rather than publishing exploit details.

## Project and university distinction

Contributing to QCU Student Planner does not make the project an official QCU system. Contributors must not claim university approval, endorsement, or ownership unless the university has formally provided it.
