\# Cognifyz Technologies: Full Stack Development Internship



Submission by \*\*Mahima\*\*. All \*\*8 of 8 tasks\*\* are completed.



Repository: https://github.com/mahima-gif/cognifyz-fullstack-internship



\## Structure



| Folder | Contents |

|--------|----------|

| \[level 1-beginner](<level 1-beginner>) | Task 1: HTML structure and basic server (Express, EJS). Task 2: inline styles and server-side validation |

| \[level 2-intermediate](<level 2-intermediate>) | Task 3: advanced CSS and responsive design (Bootstrap). Task 4: complex form validation and dynamic DOM (vanilla JS SPA) |

| \[level 3-advanced](<level 3-advanced>) | Task 5: REST API and front end. Task 6: MongoDB and JWT authentication |

| \[level 4-expert](<level 4-expert>) | Task 7: GitHub OAuth, external APIs, rate limiting. Task 8: middleware, job queue and caching |

| \[screenshots](screenshots) | Output screenshots for each task |

| \[source code](<source code>) | All source files combined in one text file |



\## How to run any task



Requires Node.js 18 or newer.



```bash

cd "<task folder>"

npm install

npm start        # or: npm run dev

npm test         # tasks 4 to 8 include automated tests

```



Each task folder has its own README with setup steps and documentation.



\## Notes



\- No secrets are included. Real `.env` files are excluded. Tasks 6 and 7 include a `.env.example` to copy to `.env`.

\- \*\*Task 6:\*\* tests use an in-memory MongoDB. To run the app, set `MONGO\_URI` (local MongoDB or Atlas), then run `npm run seed` to create the admin.

\- \*\*Task 7:\*\* set `DEMO\_MODE=true` to try the dashboard without a GitHub OAuth app. Weather and country APIs need no key.

\- \*\*Task 8:\*\* runs in MEMORY mode with nothing to install. Redis mode uses `docker compose up -d` and `REDIS\_URL`.

