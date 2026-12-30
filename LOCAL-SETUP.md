# Local setup (demo / development)

Prereqs: Node.js 18+ (CI uses 22), Docker Desktop running.

```bash
npm install
cp .env.local.example .env.local   # then edit DB_PASSWORD to match docker-compose.local.yml
npm run db:local:start             # local PostgreSQL on :5432 (slugger_local)
# First time only, needs prod RDS creds in .env (ask the team):
./pull-rds-data.sh                 # clones prod schema+data into local DB
export $(cat .env.local | grep -v '^#' | xargs) && npm run dev
```

- Frontend: http://localhost:3000
- Backend API: http://localhost:3001

Notes / known blockers:
- Without `./pull-rds-data.sh` (needs production RDS credentials in `.env`)
  the local database is empty — there are no seed/init scripts in this repo,
  so pages that query data will be blank or error.
- Login requires AWS Cognito values (`COGNITO_USER_POOL_ID`,
  `COGNITO_APP_CLIENT_ID`, `NEXT_PUBLIC_COGNITO_APP_CLIENT_ID`) from the team.
- Never set `NODE_ENV=production` for `npm run dev`.
- WARNING: pushing to `main` triggers `.github/workflows/ecs-cicd.yml`,
  which builds images and deploys to production ECS. Do not push demo/doc
  changes to `main` without team confirmation.
