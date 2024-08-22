# Initial app settings

- This page should provide guidance on how to configure the app once you get it running.

#### Table of contents

- [1. Granting admin roles to users](#1-granting-admin-roles-to-users)
- [2. Settings](#2-releasemanager-settings)
  - [Slack integration](#slack-integration)
  - [GitHub integration](#github-integration)
  - [GitHub webhooks](#github-webhooks)


## 1. Granting admin roles to users

- To grant admin role to users, you need to have **access to the Supabase instance** (role is granted directly in the database).

### How to grant admin role to user?

- If user has already signed up, go to `public.users` and change the `role` column to `admin`. Default role is `user`.
- If you want to grant to more users, it would be quite tedious to wait for each of them to sign up for first time and then change the role manually.
- Therefore, you can use entity `public.pending_admin_user_role_assignments` and add all emails of users there.
  - Once the user signs up with the email, the admin role is granted automatically.

> When granting the admin role using `public.pending_admin_user_role_assignments`, the role is granted only to user with verified email.
> 
> When signing using Google SSO, email is verified automatically. 
> 
> This check was added to prevent granting the admin role to users with unverified emails if email login would be allowed in the future.
 
## 2. Settings 

1. Login as **admin user**.
2. Navigate to the settings page.
3. Configure the settings.

- Organization name is the name of the organization using the Release Manager.
- Default release message is the default message that is used for release notification.

### Slack integration

- To enable integration with Slack, you need to provide **Slack OAuth Access Token**. 
- Getting OAuth Access Token (or you can watch a [tutorial here](https://youtu.be/h94FK8h1OJU?si=3WgSmL-C024oOV6W)): 

1. Go to [api.slack.com](https://api.slack.com/).
2. Go to **Your apps**. 
3. **Create a new app** for workspace where you want to integrate the Release Manager.
4. First you need to **Install the app** to the workspace.
5. In the **Install the app** section, you will also find **Bot User OAuth Token**.
6. Copy the token and paste it to the Release Manager settings.
7. To set permissions for your app, go to **OAuth & Permissions > Scopes > Bot Token scopes** and add `chat:write` or `chat:write.public` (bot can send messages to channels he is not a member of).

### GitHub integration

- To enable integration with GitHub, you need to provide **[GitHub Personal Access Token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)**.
- Creating Personal Access Token:

1. Go to your `GitHub account > Settings > Developer settings > Personal access tokens > Fine-grained tokens`.
2. Generate a new token and choose appropriate resource owner.
3. Choose repositories (all repositories or only selected ones).
4. Grant following **repository permissions**:
   - Read access to metadata
   - Read and write access to contents

#### GitHub webhooks 

> **Note**: Listening to GitHub webhooks is not mandatory, and it is more of experimental feature. Read more about it here [TODO]

Configuring [GitHub webhook](https://docs.github.com/en/webhooks/using-webhooks/creating-webhooks):
 - Webhook should listen to `delete tag event` and point it to the ReleaseManager endpoint `/webhooks/github/tags`
 - If you add `webhook secret` to the GitHub webhook, you need to provide it in the ReleaseManager settings as well.
 - _At current stage, the app expects that all repositories will use the same webhook secret. This will be improved in the future if webhooks will be used more extensively._
