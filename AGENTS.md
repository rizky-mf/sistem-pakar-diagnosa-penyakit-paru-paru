# Repository Guidelines

## Project Structure and Module Organization

- `app.js` starts the Express app. `routes/` and `controllers/` organize shared, patient, admin, and doctor workflows. Access control lives in `middleware/auth.js`.
- `services/` contains Forward Chaining, Certainty Factor, and account and knowledge-base logic. Sequelize models and database constraints live in `models/`, connection settings in `config/`, and seed data in `seeders/data.js`.
- EJS templates and partials live in `views/`. Browser JavaScript and CSS are in `public/`. Unit tests live in `tests/`, and inference examples are in `docs/`.

## Local Development Commands

Use Node.js 20 or newer and a local MySQL or MariaDB instance. Configure `DB_NAME`, `DB_USER`, `DB_PASS`, and `SESSION_SECRET` in an untracked `.env`. Set `DB_HOST`, `DB_PORT`, or `PORT` to override local defaults.

- `npm ci` installs dependencies from the lockfile.
- `npm run db:setup` recreates tables and loads seed data. Run it only against a disposable database because it deletes existing data.
- `npm run db:migrate` applies schema updates to an existing database while preserving records.
- `npm run dev` starts the server in watch mode. `npm start` runs it normally. Neither requires a build step.
- `npm test` runs the unit suite.

## Coding Style and Naming

Use CommonJS (`require` and `module.exports`), two-space indentation, single quotes, and semicolons to match existing JavaScript. Use camelCase for functions and variables, PascalCase for models, and the existing Indonesian domain terms, such as `muatRules` and `RiwayatGejala`. No formatter or linter is configured.

## Testing

Use Node’s built-in `node:test` and `node:assert`. Name files after the module, such as `tests/certaintyFactor.test.js`. The suite has no configured coverage threshold. For inference changes, verify ranking, partial matches, and saved calculation steps. For database or template changes, verify the affected workflow locally.

## Commits and Pull Requests

Git history uses short subjects, including `update controller` and `update metode`. Keep subjects brief and name the behavior changed. In pull requests, summarize the change and verification, link related issues when available, and include screenshots for visible UI changes. Note any migration or seed-data changes.
