# Technology Stack

QCU Student Planner is a web application built with frontend web technologies and Supabase backend services.

## Frontend

| Technology | Role |
|---|---|
| HTML5 | Page structure and content |
| CSS3 | Layout, styling, and responsive presentation |
| JavaScript | Client-side behavior and application logic |
| Bootstrap | Responsive layout and interface components |
| Lucide Icons | Interface iconography |

## Backend and database

| Technology | Role |
|---|---|
| Supabase | Backend platform |
| Supabase Auth | Google authentication and user sessions |
| PostgreSQL | Relational database |
| Row Level Security (RLS) | Database-level access restrictions |
| Supabase Edge Functions | Server-side operations, including AI requests |

## AI integration

The application connects to Google's Gemini models through Supabase Edge Functions. This keeps provider-facing operations on the server side rather than exposing secret API credentials in frontend code.

The configured model may change based on availability, testing, and provider limits.

## Deployment and collaboration

| Technology | Role |
|---|---|
| Vercel | Web application deployment |
| Git | Version control |
| GitHub | Source hosting, issue tracking, and pull requests |
| Termux | One of the development environments used by contributors |

## High-level request flow

1. A user opens the web application.
2. The frontend presents the relevant interface.
3. Supabase Auth manages the user's authenticated session.
4. The frontend requests permitted data or operations.
5. Supabase applies database policies and server-side logic.
6. For AI features, an Edge Function communicates with the configured Gemini service.
7. The result is returned to the application interface.

## Configuration and secrets

Environment-specific values and secret keys must be configured outside the public source code.

Never commit `.env` files, service-role keys, Gemini API keys, access tokens, or other credentials to GitHub. Use the deployment platform's environment-variable settings and the appropriate Supabase secret configuration.

## Architecture changes

This page describes the current project direction. Update it when dependencies, deployment, backend services, or AI integration change.
