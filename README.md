# hk-transit-push-cron

Scheduled wake-up workflow for **港交實時** (`https://hk-transit-live.cloud.run`).

- Runs every **15 minutes** (`*/15 * * * *`) via GitHub Actions.
- Sends an authenticated `POST` request to `/api/push/check` using the encrypted GitHub Actions secret `PUSH_CHECK_SECRET`.
- Each subscriber's preferred check interval (`15 / 30 / 60 / 120` min), region, category, and quiet hours are respected server-side.
- Contains **no app source code, no user data, and no secrets**.

> Note: GitHub Actions free scheduled workflows may occasionally be delayed by a few minutes under high load. You can also trigger a run manually under the **Actions** tab (`workflow_dispatch`).
