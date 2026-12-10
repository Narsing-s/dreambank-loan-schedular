# Anypoint CloudHub 2.0 deployment readiness

## Current status

The repository is prepared for build validation, but deployment is intentionally not automated yet. The Mule flow is scheduler-driven and reads/writes Snowflake data. It also contains email, SMS and WhatsApp notification routes. Do not deploy it into a live environment until the DEV database and notification destinations have been verified.

## Security actions required

Credentials were previously committed in application configuration. Treat every exposed value as compromised and rotate/revoke it at its provider:

- Snowflake password and any exposed account credentials
- Gmail/SMTP app password
- UltraMsg API token
- Any AWS access key/secret that was ever committed

The configuration file now uses placeholders for Snowflake, SMTP and UltraMsg credentials. Supply values through the Anypoint secure application properties or an approved secret manager. Never add real values to GitHub files, workflow YAML, issues, or chat.

## GitHub Actions build

The workflow at `.github/workflows/mule-build.yml` runs a Java 17 Maven package build. It does not deploy or create infrastructure.

## CloudHub 2.0 deployment prerequisites

Before enabling a deployment workflow, obtain and verify:

1. Anypoint Connected App client ID and client secret with the permissions required to deploy to the selected DEV environment.
2. Anypoint business group/organization ID and DEV environment ID.
3. Existing CloudHub 2.0 private-space/shared-space target and region, plus confirmation that the organization already has capacity.
4. A unique application name.
5. DEV-only Snowflake credentials and schema containing synthetic test records.
6. Rotated SMTP, AWS SNS and UltraMsg credentials if those channels are required.
7. Explicit approval of the CloudHub 2.0 capacity/cost and the scheduler's database write behavior.

Recommended GitHub Actions secret names:

- `ANYPOINT_CLIENT_ID`
- `ANYPOINT_CLIENT_SECRET`
- `ANYPOINT_ORG_ID`
- `ANYPOINT_ENV_ID`
- `SNOWFLAKE_PASSWORD`
- `SMTP_PASSWORD`
- `AWS_ACCESS_KEY`
- `AWS_SECRET_ACCESS_KEY`
- `ULTRAMSG_TOKEN`

Use GitHub Environment protection for `dev` and restrict deployment permissions. Do not put credentials in workflow inputs.

## Pre-deployment safety checks

- Confirm the target is DEV, not PROD.
- Confirm Snowflake points only to a DEV database/schema with synthetic records.
- Confirm the scheduler frequency and expected write volume.
- Confirm notification recipients are test addresses and test phone numbers.
- Confirm that customer-facing notification routes are disabled until separately approved.
- Confirm existing Anypoint capacity; do not provision a new paid target or replica without approval.
- Run MUnit tests and inspect the generated Mule artifact.
- After deployment, verify application state and logs before enabling scheduled processing.

## Why deployment is not dispatched by the build workflow

A successful Maven package is not proof that the application can safely run. The current flow has side effects (database inserts and external notifications), and the repository alone does not establish the DEV environment, target, capacity, or valid rotated credentials. The CI workflow therefore validates packaging only.
