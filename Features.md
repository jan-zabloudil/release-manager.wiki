# Features overview

- Release Manager is deployable per organization.

## Authentication

- Google SSO

## Roles & permissions

**Superadmin**
- Is a person who owns the whole instance of Release Manager. 
- With direct access to the database.
- Grants admin role to users.

**Admin**
- Role intended for engineering managers.
- Admin has access to all projects and can create new projects.
- Can invite users to a project. 

**Project membership**
- Non-admin users have to be invited to a project by an admin to access it.
- There are three roles within the project:
  - Owner
  - Editor (intended for engineers)
  - Viewer (intended for product managers etc.)

| Role           | Users RD | Settings | Project CRUD | Project membership CRUD | Project environments CRUD | Release CRUD | Populating release to GitHub | Sending Slack notification | Deployment CRD |
|----------------|----------|----------|--------------|-------------------------|---------------------------|--------------|------------------------------|----------------------------|----------------|
| Admin          | RD       | Yes      | CRUD         | CRUD                    | CRUD                      | CRUD         | Yes                          | Yes                        | CRD            |
| Project owner  | -        | No       | RU           | R                       | CRUD                      | CRUD         | Yes                          | Yes                        | CRD            |
| Project editor | -        | No       | RU           | R                       | CRUD                      | CRUD         | Yes                          | Yes                        | CRD            |
| Project viewer | -        | No       | R            | R                       | R                         | R            | No                           | No                         | R              |

> Owner and editor role have the same permissions at the moment. 
> Owner role was introduced to save information about who is project creator.
> And it might be more useful in the future when more features are implemented and different permissions are needed.
 
## Users management
- Admins can see all users within the app.
- Admins can delete non-admin users.
- Admin users can be deleted only by superadmin directly in the database. 
 
## Settings 
- Admin has access to settings in order to enable integrations with GitHub and Slack.

<img src="images/settings.png" alt="Settings" width="800">

## Project
- The project represents a deployable app for a specific platform (e.g. web or backend).
- Project has to be connected to a GitHub repository in order to create releases.
- Project settings also includes configuration for sending release notifications to Slack. See [Sending release notification](#sending-release-notification) for more details.

<img src="images/project-settings.png" alt="Project settings" width="800">

## Project membership
- Non-admin users have to be invited to access a project. / dopsat grant editor or viewer role
- Invitation link is sent to user's email.

<img src="images/email.png" alt="Email" width="600">

## Project environment
- Virtual entity that represents the environments where project is deployed (e.g. staging, production).
- To make tool more flexible, environments are not "hardcoded" but any number of environments can be defined for each project.

> For STRV, it would be enough to have 3 environments for each project: dev, staging and prod.

## Release
- Release can be created within a project.
- Release is linked with a source code by git tag.
  - Project must be connected to a GitHub repository in order to fetch repository tags for release creation.

> We have decided that ReleaseManager should not control the creation of git tags for now.
> Creation of git tags should stay as part of engineering workflow (e.g. creating git tag via CLI).
> But this functionality could be added in the future.

## Generating release notes 
- When git tag is provided for release notes, there is an option to generate release notes. 

<img src="images/new-release.png" alt="New release" width="600">

## Creating/updating release on GitHub 
- When release is created within the ReleaseManager, it can be populated to GitHub.
- If release on GitHub with given tag does not exist, it is created.
- If release on GitHub with given tag exists, it is updated.

## Sending release notification
- When release is created within the ReleaseManager, notification with release details can be sent to project's Slack channel.
- Release notification consists of message and following params:
  - Project 
  - Release title
  - Release notes
  - Git tag and link to GitHub
  - Last deployment

<img src="images/slack.png" alt="Slack" width="600">

- Message text and which params are included in the message can be configured for each project.

<img src="images/release-notification-config.png" alt="Release notification config" width="600">

> This solution was chosen because it is more flexible than having fixed notification content.
> But of course for needs of STRV, fixed message content could be enough.

## Comments on automation of release creation

- Initially, we planned to automate creating a GitHub release and sending a Slack notification when a release was made in ReleaseManager. 
- However, this could lead to issues, such as a release being created in ReleaseManager but not in GitHub, or a Slack notification failing.
- To improve reliability, we decided to separate these actions. 
- Users can create a release, manually publish it to GitHub when ready, deploy it (not using ReleaseManager yet :)), and then send a Slack notification once everything is confirmed to be successful. 
- This approach gives users more control and ensures each step is completed correctly.

## Deployment
- As far as MVP is concerned, deployment is purely virtual entity.
- It is basically a log that holds information about deployments to inform users on which environments given releases are deployed.

<img src="images/deployments.png" alt="Deployments" width="800">
