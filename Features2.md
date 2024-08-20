## Features

- Screenshots from the UI created in Retool will be used in this Wiki for demonstration purposes.
- This page will introduce the app features by going through the scenarios of using the app.

## 1. Granting admin roles to users

- To grant admin role to users, you need to have access to the Supabase instance (role is granted directly in the database).
- Admin role is intended for engineering managers.

### How to grant admin role to user?

- If user has already signed up, go to `public.users` and change the `role` column to `admin`. Default role is `user`.
- But to wait for all engineering managers to sign up and then grant them the admin role is not the best approach.
- Therefore, you can use entity `public.pending_admin_user_role_assignments` and add all emails of engineering managers there.
  - Once the user signs up with the email, the role is granted automatically.

> When granting the admin role using `public.pending_admin_user_role_assignments`, the role is granted only to user with verified email.
> 
> When signing using Google SSO, email is verified automatically. 
> 
> This check was added to prevent granting the admin role to users with unverified emails if email login would be allowed in the future.
 
## 2. ReleaseManager settings 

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
5. In the **Instal the app** section, you will also find **Bot User OAuth Token**.
6. Copy the token and paste it to the Release Manager settings.
7. To set permissions for your app, go to **OAuth & Permissions > Scopes > Bot Token scopes** and add `chat:write` or `chat:write.public` (bot can send messages to channels he is not a member of).









