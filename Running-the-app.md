# Running the app 

1. [Locally](#locally)
2. [Deployment to cloud](#deployment-to-cloud)

## Locally 

1. Clone the repository and navigate to the project root directory.
2. Create .env file in the root directory.

### Supabase local setup (Database and Auth)

1. Install [Supabase CLI](https://supabase.com/docs/guides/cli/getting-started?queryGroups=platform&platform=macos)
2. Navigate to project root directory
3. Run `supabase start` to start the Supabase instance.

#### Database & Supabase Auth API

Go application connects to Postgres database provided by Supabase and uses Supabase Auth API.

1. Run `supabase db reset` (this will reset the database and apply migrations) or `supabase db migrate` (this will apply migrations only)
2. Run `supabase status` to see status of Supabase instance and information you need for env variables.
3. Add following variables to .env file:

| Env variable              | Where do I find this value?                                                         |
|---------------------------|-------------------------------------------------------------------------------------|
| `SUPABASE_API_URL`        | run `supabase status` -> `API URL`                                                  |
| `SUPABASE_API_SECRET_KEY` | run `service_role key` -> `service_role key`                                        |
| `SUPABASE_DATABASE_URL`   | for local development use `postgresql://postgres:postgres@localhost:54322/postgres` |

> Database migrations are located in `<project root>/supabase` folder.

#### Google SSO 

- Use Google OAuth for authentication.
- How to create a Google OAuth client? See [official docs](https://support.google.com/cloud/answer/6158849?hl=en) or watch [Supabase tutorial](https://support.google.com/cloud/answer/6158849?hl=en).
- Add following variables to .env file: 

| Env variable                                 | Where do I find this value?                                                                                                            |
|----------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------|
| `SUPABASE_AUTH_EXTERNAL_GOOGLE_CLIENT_ID`    | [GCC](https://console.cloud.google.com/) > APIs & Services > Credentials > Choose your client > Additional information > Client ID     |
| `SUPABASE_AUTH_EXTERNAL_GOOGLE_SECRECT`      | [GCC](https://console.cloud.google.com/) > APIs & Services > Credentials > Choose your client > Additional information > Client secret |
| `SUPABASE_AUTH_EXTERNAL_GOOGLE_REDIRECT_URI` | [GCC](https://console.cloud.google.com/) > APIs & Services > Credentials > Choose your client > Authorized redirect URIs               |

> For local development Supabase config.toml is configured to read config values for Google Oauth from .env file.
> Config is located in `<project root>/supabase/config.toml`, search for `[auth.external.google]` to see Google Oauth configuration.
> See [Supabase docs](https://supabase.com/docs/guides/cli/managing-config#using-secrets-inside-configtoml) for more details.

- To test if Google OAuth was set up correctly, open your browser and navigate to `<SUPABASE_API_URL>/auth/v1/authorize?provider=google`, you should be able to log in via Google SSO.
- Shouldn't be necessary but if you are encountering issues, run `supabase reset` first to restart the Supabase instance.

Supabase local setup is done!

### Resend 

[Resend](https://resend.com) is used for sending emails.

1. Create an account on Resend.
2. Create API key.
3. Add following variables to your .env file:

| Env variable                     | Where do I find this value?                                                                                                                   |
|----------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| `RESEND_API_KEY`                 | Resend admin.                                                                                                                                 |
| `RESEND_TEST_RECIPIENT`          | Your Resend account email or there are several `*@resend.dev` options, see [docs](https://resend.com/docs/dashboard/emails/send-test-emails). |
| `RESEND_SENDER`                  | Sender email address. You have to verify your domain in order to be able to provide your email, for testing use `onboarding@resend.dev`.      |
| `RESEND_SEND_TO_REAL_RECIPIENTS` | The bool value determines whether you want to send emails to real users or forward all emails to the Resend test recipient.                   |

Resend setup is done!

### Add remaining variables to your .env file

| Env variable                             | Description                                                                                                                                           | Default |
|------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|---------|
| `PORT`                                   | Port for running HTTP server.                                                                                                                         | `8080`  |
| `LOG_LEVEL`                              | Allowed values `DEBUG`, `INFO`, `WARN`, `ERROR`.                                                                                                      | `INFO`  |
| `CLIENT_SERVICE_URL`                     | The URL where the client app is running.                                                                                                              | -       |
| `CLIENT_SERVICE_SIGN_UP_ROUTE`           | The route where the client app sign-up page is located. The route should be entered without `/` at the beginning. Applies for all routes variables. 	 | -       |
| `CLIENT_SERVICE_ACCEPT_INVITATION_ROUTE` | The route where the client app accept invitation page is located.	                                                                                    | -       |
| `CLIENT_SERVICE_REJECT_INVITATION_ROUTE` | The route where the client app reject invitation page is located.	                                                                                    | -       |

### Run the app

- `make run_local` to run the app locally.

## Deployment to cloud

- The app is dockerized and can be deployed to any cloud provider.

### Supabase production setup

1. Create a new project on [Supabase](https://supabase.com/).
2. When creating a project, save database password, you will need it later. 

#### Database & Supabase auth API

Get values for database/Supabase API env variables. 

| Env variable              | Where do I find this value?                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
|---------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `SUPABASE_API_URL`        | `Supabase > Your project > Project settings > API > Project URL`                                                                                                                                                                                                                                                                                                                                                                                                               |
| `SUPABASE_API_SECRET_KEY` | `Supabase > Your project > Project settings > API > Project API keys`                                                                                                                                                                                                                                                                                                                                                                                                          |
| `SUPABASE_DATABASE_URL`   | `Supabase > Your project > Project settings > Database > Connection string.`<br/><br /> There are two modes available [Transaction or Session mode](https://supabase.com/docs/guides/database/connecting-to-postgres).<br /><br />**IMPORTANT** If you would use a transaction mode, you will probably into a bug described in [this issue](https://github.com/jackc/pgx/issues/1847) ([possible solution](https://github.com/jackc/pgx/issues/1847#issuecomment-2219737645)). |

#### Running migrations

- There are two options how to run migration on Supabase instance.
  - Run the migrations manually from Supabase CLI.
  - Run the migrations in the pipeline (e.g. GitHub Actions). Preferred way.

**Running manually from CLI**
1. Navigate to the project root directory.
2. Run `supabase login`
3. Run `supabase db push` to apply migrations.

If you want to reset the database and apply migrations, run `supabase db reset --linked` (only `supabase db reset` would reset a local database).

**Running in the pipeline**

- I have only tested running migrations as part of my deployment pipeline in GitHub actions.
- See [Supabase docs](https://supabase.com/docs/guides/cli/managing-environments#configure-github-actions).

```yaml
name: deploy

on:
  workflow_dispatch:

env:
  SUPABASE_ACCESS_TOKEN: ${{ secrets.SUPABASE_ACCESS_TOKEN }}
  SUPABASE_DB_PASSWORD: ${{ secrets.SUPABASE_DB_PASSWORD }}
  SUPABASE_PROJECT_ID: ${{ secrets.SUPABASE_PROJECT_ID }}

jobs:
  supabase-migrate:
    runs-on: ubuntu-latest
    needs: build

    steps:
      - uses: actions/checkout@v4
      - uses: supabase/setup-cli@v1
        with:
          version: latest

      - run: supabase link --project-ref $SUPABASE_PROJECT_ID
      - run: supabase db push
```
**How to get the values?**

| Value                       |                                                                                                                                  |
|-----------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| `Supabase access token`     | `Supabase > Dashboard > Access tokens > Create a new token`                                                                      |
| `Supabase project ID`       | `Supabase > Your project > Project settings > General > Reference ID`                                                            |
| `Supabae database password` | If you don't remember password, you can reset it in `Supabase > Your project > Project settings > Database >  Database password` |

#### Google SSO 

- Prepare Google OAuth client as described in the local setup.
- Navigate to `Supabase > Your project > Authentication > Providers > Google` and configure Google Oauth there.

#### Disable Supabase Data API
- Supabase provides RESTful endpoints for all database entities using [PostgREST](https://docs.postgrest.org/en/v12/).
- We are connecting to the database directly from the Go application, we don't need PostgREST.
- Row level security is not configured for database entities, and therefore it is not safe to expose the database via PostgREST.
- To disable PostgREST, navigate to `Supabase > Your project > Settings > Data API Settings` and disable it.

### Resend

- Similar to local setup.

### Add remaining variables to your .env file

- Similar to local setup.
