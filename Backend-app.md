# Backend app development notes

- Backend app is written in Go (1.22) and provides REST API.
- REST API documentation is available in project's repository.
  - It was decided to not version the API (at least for MVP) 
- Layered architecture is used:
  - Transport layer (`transport` package)
  - Service layer (`service` package)
  - Repository layer (`repository` package)
  - External services layer (packages `auth`, `github`, `resend`, `slack`)

- [Supabase](https://supabase.com) is used for auth and Postgres database.
  - Go application accessing Postgres database directly ([PostgREST](https://supabase.com/docs/guides/api) is not used).
  - Go application uses Supabase Auth API for validating user's access tokens.
  - There is no official Go client for Supabase, therefore [nedpals/supabase-go](https://github.com/nedpals/supabase-go) is used. To fix some issues and add missing functionalities, forked repos are used:
    - [nedpals/supabase-go](https://github.com/jan-zabloudil/supabase-go)
    - [nedpals/postgrest-go](https://github.com/jan-zabloudil/postgrest-go)
- [Resend](https://resend.com) is used for sending emails.

> At the initial stage of the project, PostgREST was considered as a possible solution for accessing the database.
> This approach was abandoned because it would introduce limitations (complex queries and transactions).

## Tests 

- Unit tests are written only for service layer.
- To run tests use `make run_tests`.

## Linters

- `golangci-lint` is used for linting.
- To run linters use `make run_linter`.

## Auth

### Google SSO
- Supabase Auth is used for authentication.
- Google SSO is preferred method for signing in.
- How to setup Google SSO and use it, see [Running the app](Running-the-app.md#google-sso-). 

### Supabase Auth API
- Supabase Auth API provides endpoints for refreshing access tokens, therefore this endpoint is not implemented in the backend app.
- If email authentication would be allowed in the future, Supabase also provides endpoints for email verification, password reset etc.
- To access Supabase API documentation, go to `Supabase > Choose project > API Docs > Authentification\User Management`

> The only exception (endpoint is provided by the backend app) is endpoint for accessing user's custom data (e.g. role) that is stored in `public.users` table. [Read](https://github.com/jan-zabloudil/release-manager/pull/156) why this solution was chosen and what could be the alternative.

### Public users table
- In Supabase, user's data are stored in `auth.users`.
- But data in `auth.users` cannot be accessed directly in the database.
- `public.users` table is used for storing user's data that can be easily accessed in the database as [suggested by Supabase](https://supabase.com/docs/guides/auth/managing-user-data).

### Implication of not controlling user registration

- Since user registration is not controlled by the backend app, there are scenarious that needs to be handled only on database level. Such as populating data to `public.users` table when user signs up for the first time.
- See migrations file for overview of triggers and postgres functions that are used for this purpose.

## Using GitHub webhooks 

- ReleaseManager is build on the idea that it is a tool that should be source of truth for releases.
- The idea is that releases are managed in ReleaseManager and then populated to GitHub.
- Of course, it can still happen that GitHub release is directly created in GitHub or release is updated in GitHub.
- These cases could be solved by using GitHub webhooks. 
- But for MVP we were not sure if all that cases should be handled therefore it could be implemented in the future.

- But using GitHub webhooks was potentially interesting theme for diploma theses. So at least one scenario is handled in the app.
- If git tag is deleted in repository, if webhook is configured and ReleaseManager receives the event, given release will be deleted.

- Other potential scenarios that could be handled by GitHub webhooks:
  - GitHub repository URL changes
  - GitHub repository is deleted

## Refactoring candidates

### Tests

- As creating MVP as a new Go developer, tests suffer from lack of experience.
- Tests are written only for service layer.
- Would be useful to write integration and E2E tests as well.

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

#### Possible solutions 

- Introduce a new entity, `github_repo`.
- Each project would reference a `github_repo`.
- Each release would reference a `github_repo` instead of a project.

> We discussed this during implementation but decided to refactor it in the post-MVP phase once we have a clearer understanding if this change is in a good direction.

