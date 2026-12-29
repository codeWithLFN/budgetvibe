# BudgetVibe

A React personal finance application prototype for expense tracking, budgeting and savings goals, with user and administration screens.

## Current implementation

- React Router navigation and login, signup, profile and protected-route components.
- Expense and budget tracking components, savings-goal screens and admin management/analytics pages.
- Experimental Appwrite-based budget code alongside Mongoose user models, a MongoDB service and JWT authentication helpers.

This repository is a work in progress: some dashboard and budget views are placeholders. The Appwrite integration is incomplete (the budget tracker imports a service and package not present in this checkout), and MongoDB/authentication need a dedicated server-side implementation. Password reset is not implemented. AI-generated insights were an original project goal and are not verified in the current source.

## Technology

React 18, Vite 6, React Router, Tailwind CSS, Chart.js, Mongoose and JWT helpers.

## Local development

Install Node.js and npm, then:

```sh
npm ci
npm run dev
```

Open the URL printed by Vite. The repository includes `.env.example` with the former Appwrite client settings; the environment and missing services need to be reconciled before every screen can work. Do not put database passwords, signing secrets or AI service credentials in browser-exposed Vite variables.

```sh
npm run lint
npm run build
```

These are the available project scripts; the incomplete service integration may prevent a full build.

## Structure

- `src/pages/` — application and admin routes
- `src/components/` — forms, budget, savings, layout and route guards
- `src/context/`, `src/hooks/` — authentication state
- `src/services/`, `src/models/` — experimental data and account logic

Contributions and issue reports are welcome. Next steps are a consistent backend, authenticated persistence, and validation of the dashboard and finance workflows.
