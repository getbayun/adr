# ADR-0100: What starts an early version

- Status: Proposed
- Date: 2026-12-30

## Context

ADR-0094 lets `getbayun/bayun-dev` look at `main` in `bayun` every hour. In the first 19 hours GitHub started it only twice, seven hours apart, although the workflow is active and works when someone starts it by hand. Other people [report the same](https://github.com/orgs/community/discussions/215180) in 2026.

## Decision

- When all checks of a change in `main` pass, a small workflow in `bayun` starts the release in `bayun-dev`. It runs no code from the repository.
- For that it has a fine-grained token of the owner. The token works only for `bayun-dev` and can only read and write Actions. It is in an environment of `bayun` that only `main` can use.
- The release workflow stays as it is. It still checks itself which state of `main` passed the checks and whether the app changed, so a signal can't choose what gets built. A change that doesn't touch the app, such as one in the server or in documents, gives no new version.
- When several changes come soon after each other, a signal does nothing while the checks of the newest one still run. The signal of the newest one releases all of them together. When its checks fail, nothing comes out until they pass or a later change passes them.
- The hourly schedule stays as a second way, in case a signal gets lost or the token expires.

This replaces the way of starting from ADR-0094. The rest of it stays.

## Options considered

- **Only the schedule:** no token, but early versions would come hours late or not at all.
- **Runs that start each other every hour:** `bayun-dev` could do it without a token, with a waiting time in an environment. But a run would always be waiting, and when one breaks, the chain ends until someone starts it again.
- **A clock outside GitHub, such as [cron-job.org](https://cron-job.org/en/):** it is free and can send a request every minute. But the same token would lie at one more service, and a version would wait for the clock instead of coming right after the checks.
- **A GitHub App instead of a token:** nothing expires, but its private key is a stronger secret and takes more to set up.

## Consequences

- An early version comes a few minutes after the checks, plus the time of the build.
- Someone with the token could start, cancel or turn off releases of Bayun Dev. They couldn't change its code, read its key or sign another version.
- The owner has to renew the token before it expires. Until then only the schedule works.
- Sources, read on 2026-12-29 and 2026-12-30: [events that start workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows), [permissions of fine-grained tokens](https://docs.github.com/en/rest/authentication/permissions-required-for-fine-grained-personal-access-tokens).
