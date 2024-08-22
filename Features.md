### Table of contents

- [Scope](#scope)
- [Authentication](#authentication)
- [Roles & permissions](#roles--permissions)
- [Users management](#users-management)
- [Settings](#settings)
- [Project](#project)
- [Project membership](#project-membership)
- [Project environment](#project-environment)
- [Release](#release)
- [Generating release notes](#generating-release-notes)
- [Creating/updating a release on GitHub](#creatingupdating-a-release-on-github)
- [Sending release notification](#sending-release-notification)
- [Comments on automation of release creation](#comments-on-automation-of-release-creation)
- [Deployment](#deployment)

### Scope

- ReleaseManager is deployed on a per-organization basis.

### Authentication

- Google SSO

### Roles & permissions

**Superadmin**
- Person who owns the whole instance of Release Manager. 
- With direct access to the database.
- Can grant admin role to users.

**Admin**
- Role intended for engineering managers.
- Admin has access to all projects and can create new ones
- Admin invites users to projects. 

**Project membership**
- Non-admin users must be invited by an admin to access a project
- There are three roles within the project:
  - Owner
  - Editor (intended for engineers)
  - Viewer (intended for product managers etc.)

| Role           | Users management | Settings | Project CRUD | Project membership CRUD | Project environment CRUD | Release CRUD | Creating release on GitHub | Sending Slack notification | Deployment CRUD |
|----------------|------------------|----------|--------------|-------------------------|--------------------------|--------------|----------------------------|----------------------------|-----------------|
| Admin          | Yes              | Yes      | CRUD         | CRUD                    | CRUD                     | CRUD         | Yes                        | Yes                        | CRUD            |
| Project owner  | -                | No       | RU           | R                       | CRUD                     | CRUD         | Yes                        | Yes                        | CRUD            |
| Project editor | -                | No       | RU           | R                       | CRUD                     | CRUD         | Yes                        | Yes                        | CRUD            |
| Project viewer | -                | No       | R            | R                       | R                        | R            | No                         | No                         | R               |

> The owner and editor roles currently have the same permissions.
> The owner role was introduced to track who created the project.
> This role may become more useful in the future when additional features are implemented and different permissions are required.
 
### Users management
- Admin user can view all users within the app.
- Admin user can delete non-admin users.
- Admin users can only be deleted by a superadmin directly in the database. 
 
### Settings 
- An admin has access to the settings to enable integrations with GitHub and Slack.

<img src="./images/settings.png" alt="Settings" width="800">

### Project
- Project represents a deployable app for a specific platform (e.g., web or backend).
- Project must be connected to a GitHub repository to create a release within the project.
- Project settings also include configuration options for sending release notifications to Slack. See [Sending release notifications](#sending-release-notification) for more details.

<img src="./images/project-settings.png" alt="Project settings" width="800">

### Project membership
- Non-admin users must be invited to access a project.
- Invited users can be assigned either the editor or viewer role.
- An invitation link is sent to the user's email.

<img src="images/email.png" alt="Email" width="600">

### Project environment
- A virtual entity represents the environments where the project is deployed (e.g., staging, production).
- To make the tool more flexible, environments are not "hardcoded"; instead, any number of environments can be defined for each project.

> For STRV, having three fixed environments per project (dev, staging, and prod) would be sufficient

### Release
- Release can be created within a project.
- Release is linked to the source code by a git tag.
  - Project must be connected to a GitHub repository to fetch repository tags for release creation.

> We have decided that ReleaseManager should not control the creation of git tags for now.
>
> The creation of git tags should remain part of the engineering workflow (e.g., creating a git tag via CLI).
However, this functionality could be added in the future.

### Generating release notes
- When a git tag is provided, there is an option to generate release notes.

<img src="./images/new-release.png" alt="New release" width="600">

### Creating/updating a release on GitHub 
- When a release is created within ReleaseManager, it can be populated to GitHub.
- If a release with the given tag does not exist on GitHub, it will be created.
- If a release with the given tag already exists on GitHub, it will be updated.

### Sending release notification
- When a release is created within ReleaseManager, a notification with release details can be sent to the project's Slack channel.
- Release notification consists of a message and the following parameters:
  - Project 
  - Release title
  - Release notes
  - Git tag and link to GitHub
  - Last deployment

<img src="./images/slack.png" alt="Slack" width="600">

- Message text and parameters included in the message can be configured for each project.

<img src="./images/release-notification-config.png" alt="Release notification config" width="600">

> This solution was chosen because it is more flexible than having fixed notification content. 
> However, for STRV's needs, fixed message content might be sufficient.

### Comments on automation of release creation

- Initially, we planned to automate creating a GitHub release and sending a Slack notification when a release was made in ReleaseManager. 
- However, this could lead to issues, such as a release being created in ReleaseManager but not in GitHub, or a Slack notification failing.
- To improve reliability, we decided to separate these actions. 
- Users can create a release, manually publish it to GitHub when ready, deploy it (not using ReleaseManager yet :)), and then send a Slack notification once everything is confirmed to be successful. 
- This approach gives users more control and ensures each step is completed correctly.

### Deployment

- As far as the MVP is concerned, deployment is purely a virtual entity. 
- It essentially serves as a log that holds information about deployments, informing users about the environments where each release has been deployed

<img src="./images/deployments.png" alt="Deployments" width="800">
