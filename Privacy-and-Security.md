# Privacy and Security

QCU Student Planner uses authentication and database access controls to protect application data. This page describes the project's intended safeguards and practical user responsibilities.

## Authentication

The application uses Google OAuth through Supabase Authentication. Users sign in with Google rather than creating a separate application password.

## Account approval and roles

Access is managed through account statuses and roles. The application distinguishes student accounts from administrator accounts. Administrative permissions are intended to be limited to authorized accounts with approved status.

A user must not attempt to bypass the approval process or access another user's account.

## Database and access control

The application uses Supabase PostgreSQL. Row Level Security (RLS) policies are used to restrict database operations according to the authenticated user and authorized role.

RLS policies and server-side checks are important parts of the security model. Client-side interface restrictions alone are not sufficient to protect data.

## AI requests

AI study features send prompts and supported learning materials to server-side functionality that connects to Google's Gemini service.

Before using an AI feature:

- Do not submit passwords or authentication codes.
- Do not submit confidential university or student records.
- Avoid including unnecessary personal information.
- Review the privacy terms of services involved when using the application.

## User responsibilities

- Keep your Google account secure.
- Sign out on shared devices.
- Do not share private notes or academic information publicly.
- Report suspected vulnerabilities responsibly.
- Use only accounts and data you are authorized to access.

## Reporting a security concern

Do not publish exploit instructions, credentials, tokens, or sensitive personal data in a public GitHub issue.

Contact the project maintainers privately using a contact channel explicitly provided by them. If no private channel is published, ask the maintainers for one without exposing vulnerability details publicly.

## Limitations

This page describes the intended security approach. It is not a security audit or a guarantee that the application is free from vulnerabilities. Security controls may change as the project develops.

## Institutional disclaimer

QCU Student Planner is not operated or secured by Quezon City University. The project's maintainers are responsible for the application they develop. Do not assume that university IT policies, support, or security guarantees apply to this independent project.
