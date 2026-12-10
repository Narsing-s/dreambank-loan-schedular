# Anypoint CloudHub 2.0 deployment

## Available workflows

- `.github/workflows/mule-build.yml` — build validation only.
- `.github/workflows/anypoint-dev-deploy.yml` — manual deployment to the Anypoint environment selected at run time. The Actions display name is **Deploy MuleSoft App to Anypoint**.
- `.github/workflows/blank.yml` — the single GitHub Pages deployment workflow; the duplicate Jekyll deployment workflow has been removed to prevent competing deployments.

The deployment workflow supports any Anypoint environment that the Connected App can access, including Design, Sandbox/QA/UAT, and Production, subject to the platform's deployment support and permissions for that environment. Enter the environment ID at run time; it is no longer fixed to a repository secret. The workflow resolves the environment name through Anypoint before invoking the Mule Maven Plugin.

## Scheduler safety

The loan scheduler is disabled by default in `src/main/resources/config/local-config.yaml`:

```yaml
scheduler:
  enabled: "false"
```

The Mule flow checks this property before reading or writing Snowflake records or sending email, SMS, or WhatsApp notifications. Keep it disabled until the selected environment has synthetic/test data and test-only notification destinations. A successful deployment does not mean the loan processing job has been activated.

## GitHub Actions secrets

Add secrets under **Settings → Secrets and variables → Actions → Repository secrets**.

Required to authenticate and deploy:

- `ANYPOINT_CLIENT_ID`
- `ANYPOINT_CLIENT_SECRET`
- `ANYPOINT_ORG_ID` — the organization/business group ID used for deployment

Integration secrets are optional for deployment because the scheduler is disabled by default. Missing values are passed as the non-secret placeholder `NOT_CONFIGURED`:

- Snowflake: `SNOWFLAKE_ACCOUNT`, `SNOWFLAKE_WAREHOUSE`, `SNOWFLAKE_DATABASE`, `SNOWFLAKE_SCHEMA`, `SNOWFLAKE_USERNAME`, `SNOWFLAKE_ROLE`, `SNOWFLAKE_PASSWORD`
- Email: `SMTP_PASSWORD`
- Amazon SNS: `AWS_ACCESS_KEY`, `AWS_SECRET_ACCESS_KEY`
- WhatsApp: `ULTRAMSG_TOKEN`

Use the exact secret name `SNOWFLAKE_USERNAME` for the Snowflake login name. A Snowflake password by itself is not enough to connect to Snowflake. Configure the account, warehouse, database, schema, username, role, and password before enabling the scheduler. Configure SMTP and each notification provider before enabling its notification route.

The workflow always reads the latest configured values from GitHub Actions Secrets at deployment time and passes them as CloudHub 2.0 secure properties. It does not print secret values. Missing integration values do not block packaging/deployment, but the related integration is not ready to process real data.

The previous fixed `ANYPOINT_ENV_ID` repository secret is not used. Enter the environment ID at run time. The Connected App needs least-privilege permissions to read the selected environment and deploy applications through Runtime Manager.

**Environment-specific credentials:** Repository secrets are shared across environments. If Design, DEV, QA, UAT, and Production use different Snowflake accounts or notification credentials, configure GitHub Environments with environment-scoped secrets and approvals before using production. Do not reuse test credentials against production data or real customer notification destinations.

## Run a deployment

1. Open **Actions → Deploy MuleSoft App to Anypoint → Run workflow**.
2. Select `yes` for deployment confirmation.
3. Enter the exact Anypoint environment ID for Design, Sandbox/QA/UAT, or Production.
4. Enter the exact existing CloudHub 2.0 target name and choose a vCore size already covered by existing capacity.
5. For a Production environment only, enter exactly `DEPLOY_TO_PRODUCTION` in the production confirmation field. Leave that field blank for non-production.
6. Run the workflow and verify the deployed application and logs in Anypoint Runtime Manager.

The workflow checks the environment returned by Anypoint rather than trusting the label typed by the operator. It blocks Production unless the additional exact confirmation is supplied.

## Cost, runtime, and security safeguards

- The workflow does not create a target, worker, replica capacity, or other infrastructure. Deployment consumes the selected target's existing capacity and may incur charges under your Anypoint agreement. Confirm capacity and cost before running.
- The workflow does not enable scheduler execution. Keep it disabled until the selected environment's data sources and notification recipients are verified.
- The app contains customer-facing email/SMS/WhatsApp processing. Do not activate it against real customer data or recipients until separately reviewed.
- Previously committed credentials may remain in Git history. Rotate/revoke every exposed password, token, and key at its provider; changing the latest files does not erase old Git history.
