### Table of contents

- [Backend app overview](#backend-app-overview)
- [Tests](#tests)
- [Linters](#linters)
- [Implementation notes](#implementation-notes)
- [Refactoring candidates](#refactoring-candidates)

## Backend app overview

- The backend application is written in Go (version 1.22) and provides a REST API.
- The REST API documentation is available in the project's repository.
  - For the MVP, it was decided not to version the API.


- The application follows a layered architecture:
  - Transport layer (`transport` package)
  - Service layer (`service` package)
  - Repository layer (`repository` package)
  - External services layer (packages `auth`, `github`, `resend`, `slack`)


- [Supabase](https://supabase.com) is used for auth and Postgres database.
  - Go application access Postgres database directly ([PostgREST](https://supabase.com/docs/guides/api) is not used).
  - Go application uses Supabase Auth API for validating user's access tokens.
  - There is no official Go client for Supabase, therefore [nedpals/supabase-go](https://github.com/nedpals/supabase-go) is used. To fix some issues and add missing functionalities, forked repos is used:
    - [jan-zabloudil/supabase-go](https://github.com/jan-zabloudil/supabase-go)
- [Resend](https://resend.com) is used for sending emails.

> At the initial stage of the project, PostgREST was considered as a possible solution for accessing the database.
> 
> However, this approach was abandoned due to the limitations it would introduce, particularly with complex queries and transactions.

## Tests 

- Unit tests are written only for service layer.
- To run tests use `make run_tests`.

## Linters

- `golangci-lint` is used for linting.
- To run linters use `make run_linter`.

## Implementation notes

This section provide detailed implementation information that is worth mentioning.

### Auth

#### Google SSO
- Supabase Auth is used for authentication.
- Google SSO is preferred method for signing in.
- How to setup Google SSO and use it, see [Running the app](Running-the-app#google-sso-) page. 

#### Supabase Auth API
- Supabase Auth API provides endpoints for refreshing access tokens, so this functionality is not implemented in the backend app. 
- If email authentication is enabled in the future, Supabase also offers endpoints for email verification, password resets, and other related functions. 
- To access Supabase API documentation, navigate to `Supabase > Choose project > API Docs > Authentication\User Management`. 


> The only exception, where the backend app provides an auth related endpoint, is for accessing custom user data (e.g., roles) stored in the `public.users` table. [Read](https://github.com/jan-zabloudil/release-manager/pull/156) why this solution was chosen.

#### Users table
- In Supabase, user data is stored in the `auth.users` table.
- However, data in `auth.users` cannot be directly accessed in the database.
- The `public.users` table is used for storing user data that can be easily accessed in the database, as [suggested by Supabase](https://supabase.com/docs/guides/auth/managing-user-data).

#### Implications of not controlling user registration

- Since user registration is not controlled by the backend app, certain scenarios must be handled exclusively at the database level. 
- For example, populating data in the public.users table when a user signs up for the first time.
- See migration files for an overview of the triggers and PostgreSQL functions used for this purpose.

### Using GitHub webhooks

- ReleaseManager is built on the idea that it should be the source of truth for releases.
- The concept is that releases are managed within ReleaseManager and then propagated to GitHub.
- However, it is possible that a release might be directly created or updated in GitHub.
- These cases could be addressed using GitHub webhooks, but for the MVP, it was unclear whether all such scenarios needed to be handled, so this functionality may be implemented in the future.
- But using GitHub webhooks was considered a potentially interesting topic for a diploma thesis, so at least one scenario is handled in the app:
  - If a git tag is deleted in the repository, and a webhook is configured, ReleaseManager will receive the event and delete the corresponding release.
- Other potential scenarios that could be handled by GitHub webhooks include:
  - GitHub repository URL changes
  - GitHub repository is deleted

## Refactoring candidates

The following sections describe potential refactoring candidates that were identified during the MVP implementation phase.

### Tests

- As an MVP created by a new Go developer, the tests may reflect a lack of experience.
- Currently, tests are only written for the service layer.
- It would be beneficial to write integration and end-to-end (E2E) tests as well.

### Database model improvement 

You can set a GitHub repository for a project, but you cannot unset it because project should always represent a deployable app that is linked to a GitHub repository.
Scenarios:
- **Connecting a Project**: You can link a project to a GitHub repository.
- **Repository URL changes**: If the repository's URL changes, you can reconnect the repository. Since it's the same repository, all releases referencing git tags remain valid.
- **Switching to a New Repository**: If the project moves to a different repository, you should create a new project in ReleaseManager for the new repository and archive the current one. (Note: Archiving functionality will be implemented in the future.)
- **Deleting a Repository:** If you delete the GitHub repository, you will need to delete the corresponding project in ReleaseManager as well.

In practice, you should never need to unset a GitHub repository for a project. This is why unsetting a repository is not an available option in ReleaseManager.

But the database model **does not enforce this behavior**. It allows for the possibility of having a project entity without GitHub repo, while still having releases associated with git tags.

- Project's GitHub repository information is stored in `projects.github_owner_slug` and `projects.github_repo_slug` columns.
- Release entity contains `git_tag_name` and has relation to a project.
- There is no direct relationship between the git tag and the GitHub repository in the database model.
- This is "practically acceptable" because:
  - When you create a release, the project must be connected to a GitHub repository.
  - Since the GitHub repository cannot be unset from a project, you can always trace a release back to its associated GitHub repository, ensuring that you know to which repository the git tag belongs.

But we agreed the database model could be improved to better reflect the application's behavior.

#### Possible solution 

- Introduce a new entity, `github_repo`.
- Each project would reference a `github_repo`.
- Each release would reference a `github_repo` instead of a project.

> We discussed this during implementation but decided to refactor it in the post-MVP phase once we have a clearer understanding if this change is in a good direction.

### Repository issues

See also repository [issues](https://github.com/jan-zabloudil/release-manager/issues).
