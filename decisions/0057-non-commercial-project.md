# ADR-0057: A non-commercial, self-hosted-only project

- Status: Accepted
- Date: 2026-12-26

## Context

The owner decided that the project won't be commercial, no feature will be behind a paywall, and users host everything themselves.

## Decision

- All features are available to everyone. There is no premium version, no license keys and no features that need an account with us.
- We run no central service. The server and app work without one, also without internet access.
- There is no telemetry. Checking for updates is optional and sends no data about the installation.
- Trackers and metadata sources connect directly from the user's installation, with the user's token.
- We don't include data under a non-commercial license (such as MangaBaka's) in the repository or the Docker image. The installation fetches it itself.

## Options considered

- Paid hosting or a premium add-on: funds development, but contradicts the goal.

## Consequences

- The closed-source option in ADR-0018 is ruled out.
- The owner covers the cost of the domain and store accounts.
- Push notifications need Google and Apple services, so we don't plan them. The app checks for changes itself.
- The project being non-commercial doesn't forbid others from using the code commercially. The license decides that (ADR-0018).
- Accepting voluntary donations is undecided.
