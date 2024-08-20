# Technical documentation 
- Layered architecture is used:
  - Transport layer (`transport` package)
  - Service layer (`service` package)
  - Repository layer (`repository` package)
  - External services layer (packages `auth`, `github`, `resend`, `slack`)

- [Supabase](https://supabase.com) is used for auth and Postgres database.
  - Go application accessing Postgres database directly ([PostgREST](https://supabase.com/docs/guides/api) is not used).
  - Go application uses Supabase Auth API for validating user's access tokens.
  - `supabase` folder in project root contains database migrations.
  - There is no official Go client for Supabase, therefore [nedpals/supabase-go](https://github.com/nedpals/supabase-go) is used. To fix some issues and add missing funcionalities, forked repos are used:
    - [nedpals/supabase-go](https://github.com/jan-zabloudil/supabase-go)
    - [nedpals/postgrest-go](https://github.com/jan-zabloudil/postgrest-go)
- [Resend](https://resend.com) is used for sending emails.

## Tests 

- Unit tests are written only for service layer.
- To run tests use `make run_tests`.

## Linters

- `golangci-lint` is used for linting.
- To run linters use `make run_linter`.

## Auth

- Supabase Auth API provides endpoints for user registration, login, password reset etc., therefore these endpoints are not implemented in the backend app.
- The only exception is endpoint for accessing user's custom data (e.g. role) that is stored in `public.users` table. [Read](https://github.com/jan-zabloudil/release-manager/pull/156) why this solution was chosen and what could be the alternative.

### Public users table
- In Supabase, user's data are stored in `auth.users`.
- But data in `auth.users` cannot be accessed directly in the database.
- `public.users` table is used for storing user's data that can be easily accessed in the database as [suggested by Supabase](https://supabase.com/docs/guides/auth/managing-user-data).

### Implication of not controlling user registration

- Since user registration is not controlled by the backend app, there are scenarious that needs to be handled only on database level. Such as populating data to `public.users` table when user signs up for the first time.
- See migrations file for overview of triggers and postgres functions that are used for this purpose.

### Generating GitHub links dynamically

- It might change in the future
- Not all links are provided by GitHub API 

### Release is linked with a source code by git tag 

- Only existing git tag
- Storing only git tag in the database
- Nezajímá mě release, protože jsme zkrátka udělali upsert operaci 
- A URL je vlastně stejná pro tag i release
- Vlastně me nezajímá jestli existuje nebo neexistuje github release
- Protože url je stejná
- A upsert operace je taková, že pokud release neexistuje, tak se vytvoří

### Database model - git tag has no direct relation to the GitHub repo

- You can only set GitHub repo for a project but you cannot unset it. That is by design. Because:

- Project should always represent a deployable app that is stored in a GitHub repository. So what are possible scenarious?
  - You connect a project to a GitHub repository.
  - If a repository url changes, you can reconnect the project to a new repository. That is fine. It is still the same repository, so all releases referencing git tags are still valid.
  - If a project has a new repository, then you should create a new project for it in ReleaseManager and archive the current one (archive funcionality will be implemented in the future).
  - If you would really delete a github repository, then you would have to delete the project in ReleaseManager as well. That is possible as well.

- So in practice, you should never unset a GitHub repository for a project. And therefore it is not possible now in ReleaseManager as well.


Let's now look on the database model:
- Information about project's GitHub repo is stored in columns `projects.github_owner_slug` and `projects.github_repo_slug`.
- Release entity contains `git_tag_name`.

As you can see, in current database model, there is no direct relation between git tag and GitHub repo. 
Which is in practise fine, because once you create a release, you need to have a project connected to a GitHub repo and because you cannot unset a GitHub repo for a project, you can always find the GitHub repo for a release, so you always know to which github repo, git tag belongs.
But still...

It feels like this behaviour should be more explicit and enforced by the database model. 
Bececause database model itself allows to have project entity without github information but still release entity with git tag.

Possible solution:
- Having entity `github_repo`.
- Each project would have a reference to a `github_repo`.
- Release would have a reference to a `github_repo` instead of a project.

We were discussing it while implementing but decided that it should be refactored in the post MVP phase.






- `projects.github_owner_slug` and `projects.github_repo_slug`
- 
