# Anypoint CloudHub 2.0 deployment

## Current deployment workflow

The repository now contains two separate workflows:

- `.github/workflows/mule-build.yml` — build validation only.
- `.github/workflows/anypoint-dev-deploy.yml` — manual CloudHub 2.0 DEV deployment.

The deployment workflow is deliberately manual. It requires an explicit `yes` confirmation, the exact existing CloudHub 2.0 target name, and a replica size selected by the operator. It does not create a target or capacity.

## Scheduler safety

The loan scheduler is disabled by default in `src/main/resources/config/local-config.yaml`:

```yaml
scheduler:
  enabled: "false"
```

The Mule flow checks this property before reading or writing Snowflake records or sending email, SMS, or WhatsApp notifications. Do not set it to true until the DEV database contains synthetic test records and all notification destinations are test-only. A successful deployment does not mean the loan processing job has been activated.

## GitHub Actions secrets

Add these under **Settings → Secrets and variables → Actions → Repository secrets**:

- `ANYPOINT_CLIENT_ID`
- `ANYPOINT_CLIENT_SECRET`
- `ANYPOINT_ORG_ID` — the business group/organization ID used for deployment
- `ANYPOINT_ENV_ID` — the non-production DEV environment ID
- `SNOWFLAKE_PASSWORD` — DEV-only Snowflake credential
- `SMTP_PASSWORD` — test SMTP credential
- `AWS_ACCESS_KEY` — test AWS access key, if SNS connector configuration requires it
- `AWS_SECRET_ACCESS_KEY` — matching AWS secret
- `ULTRAMSG_TOKEN` — test UltraMsg token

The workflow authenticates with the Connected App, looks up the configured environment by ID, and stops if Anypoint reports it as a production environment. The Connected App needs the permissions required to read the environment and deploy applications through Runtime Manager. Use least privilege.

## Run the DEV deployment

1. Confirm that the target environment is non-production and that the Connected App can deploy there.
2. Confirm that the exact CloudHub 2.0 target already exists and that the selected replica size is covered by existing capacity. Do not create paid capacity.
3. Confirm that the Snowflake account/database/schema and notification credentials are DEV/test-only.
4. Open **Actions → Deploy MuleSoft App to Anypoint DEV → Run workflow**.
5. Select `yes`, enter the exact CloudHub 2.0 deployment target name, select a vCore size already covered by your capacity, and run.
6. Verify the application state and logs in Anypoint Runtime Manager. The scheduler should remain disabled.

## Important safety and security notes

- The workflow does not deploy to production; it rejects an environment whose `isProduction` flag is true.
- The workflow does not enable scheduler execution.
- The app still contains customer-facing email/SMS/WhatsApp routes. Keep the scheduler disabled until these are separately reviewed and test recipients are configured.
- The project configuration uses placeholders for Snowflake, SMTP, AWS, and UltraMsg secrets. The deployment workflow supplies them as secure application properties.
- Previously committed credentials may remain in Git history. Rotate/revoke every exposed password, token, and key at its provider; changing the latest files does not erase old Git history.
- CloudHub 2.0 usage may incur charges. The workflow does not create new infrastructure, but deployment consumes the selected target's capacity. Do not run unless existing capacity and costs have been confirmed.
