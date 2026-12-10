# Anypoint CloudHub 2.0 deployment

## Available workflows

- `.github/workflows/mule-build.yml` — build validation only.
- `.github/workflows/anypoint-dev-deploy.yml` — manual deployment to the Anypoint environment selected at run time. The Actions display name is **Deploy MuleSoft App to Anypoint**.

The deployment workflow supports any Anypoint environment that the Connected App can access, including Design, Sandbox/QA/UAT, and Production, subject to the platform's deployment support and permissions for that environment. Enter the environment ID at run time; it is no longer fixed to a repository secret. The workflow resolves the environment name through Anypoint before invoking the Mule Maven Plugin.

## Scheduler safety

The loan scheduler is disabled by default in `src/main/resources/config/local-config.yaml`:

```yaml
scheduler:
  enabled: "false"
```

The Mule flow checks this property before reading or writing Snowflake records or sending email, SMS, or WhatsApp notifications. Keep it disabled until the selected environment has synthetic/test data and test-only notification destinations. A successful deployment does not mean the loan processing job has been activated.

## GitHub Actions secrets

Required for deployment (add under **Settings → Secrets and variables → Actions → Repository secrets**):

- `ANYPOINT_CLIENT_ID`
- `ANYPOINT_CLIENT_SECRET`
- `ANYPOINT_ORG_ID` — the organization/business group ID used for deployment

Optional integration secrets (only needed before enabling the related processing):

- `SNOWFLAKE_PASSWORD`
- `SMTP_PASSWORD`
- `AWS_ACCESS_KEY`
- `AWS_SECRET_ACCESS_KEY`
- `ULTRAMSG_TOKEN`

If an optional integration secret is missing, the workflow supplies the non-secret placeholder `NOT_CONFIGURED` so the app can be packaged/deployed without pretending that the integration is configured. Those integrations will not authenticate or work until real credentials are added. The scheduler remains disabled, so loan processing and customer notifications must not be enabled until all required environment-specific credentials and test recipients are configured.

The previous fixed `ANYPOINT_ENV_ID` repository secret is no longer used. The workflow asks for an environment ID each time. The Connected App needs least-privilege permissions to read the chosen environment and deploy applications through Runtime Manager.

**Important:** These integration secrets are repository-wide. If Design, QA, and Production use different Snowflake accounts, mailboxes, AWS accounts, or messaging tokens, do not deploy with one shared set of credentials. Use environment-specific GitHub Environments/secrets or extend the workflow to select a matching secret set before deploying. Never use test credentials against production data or production customer-notification destinations by accident.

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
