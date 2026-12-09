# Lead Management

Lead Management is a React-based admin/dashboard prototype for organizing customer or prospect workflows. It uses a prebuilt UI kit foundation and extends it into a business-facing interface for managing lead-style data and sales/support operations.

## Overview

This project explores a common internal-tool pattern: giving a team a structured interface for viewing, organizing, and acting on customer or lead information.

The app is built as a React frontend with routing and UI components suitable for dashboards, forms, and administrative pages.

## Product problem

Sales, support, and service teams often need lightweight tools to track inbound interest, customer context, and follow-up workflows. Generic spreadsheets can work early, but they quickly become difficult to maintain as volume grows.

This project represents an early prototype of a more structured lead-management experience.

## Key features

- React frontend
- Dashboard/admin UI foundation
- Routing support
- Form and page structure for business workflows
- Deployment-oriented scripts, including Heroku build support
- Axios dependency for API integration

## Tech stack

- React 16
- Create React App
- React Router
- Reactstrap
- Axios
- Moment
- Node Sass
- Paper Kit React-style UI foundation
- Heroku deployment scripts

## Portfolio positioning

This is best used as a smaller project card rather than a flagship case study. It demonstrates familiarity with dashboard-style frontend development and the ability to turn business workflows into internal tools.

## Running locally

Copy `.env.example` to `.env` and fill in the Zenoti values before running or building.

```bash
cp .env.example .env
npm install
npm run dev
```

Build for production:

```bash
npm run build
```

Run built app:

```bash
npm start
```

## Future improvements

- Add a fuller product README with screenshots
- Clarify the lead lifecycle and data model
- Connect to a backend API
- Add authentication
- Add filtering, sorting, and workflow states
- Modernize dependencies

## Status

Early admin/dashboard prototype. Useful as a portfolio support project after screenshots and workflow details are added.