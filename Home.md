# ReleaseManager 

The vision is to develop a cloud and platform-agnostic tool that streamlines daily operations in release management, planning and deployments.

ReleaseManager should be the source of truth for releases (and possibly deployments). Meaning that all releases should be created in ReleaseManager and then propagated to other services (e.g. GitHub).  

### Motivation

Currently, there aren’t many tools available, especially tools that are cloud and platform-agnostic, meaning that can be used to manage releases and deployments to various cloud providers, such as AWS or GCP, and that would be suitable for platforms like the backend, web or mobile.

### Open source

- The project is open-source. The tool is primarily designed for internal use at [STRV](https://www.strv.com/).
- Features were designed based on the needs of STRV's engineering teams. 
- But when possible more generic and flexible solutions were chosen to make the tool usable for other companies as well.

### Platforms 

- The goal of the project is to **provide a backend app**.
- The frontend app is not part of the project.
- In STRV, it is intended to use the backend app in combination with a low-code platform (e.g. Retool) to create a frontend app.
- Screenshots of the UI created in Retool will be used in this Wiki for demonstration purposes.

### Current project phase

MVP was implemented for diploma thesis at [FIS VSE](https://fis.vse.cz/).   

#### MVP goal 

- The app is deployed per organization.
- The app enables to create new releases and track the ones that are currently deployed on each environment. 
- The app provides the functionality to communicate new releases to all team members.

See detailed [features list](Features.md).

#### Future development

See [features ideas](Features-ideas.md).

### Running the app

- See page [Running the app](Running-the-app.md) for instructions on how to run the app locally or deploy it to the cloud.
- See page [Initial app settings](Initial-app-settings.md) for initial app settings after deployment.

### Backend app

- Backend app is written in Go (1.22) and provides REST API.
- REST API documentation is available in project's repository. 
- Other technologies/services used:
  - [Supabase](https://supabase.com/) (Auth, Postgres database)
  - [Resend](https://resend.com) (email service)

See [backend app development notes](Backend-app.md) where you can find some technical details worth mentioning.











Represents user of the app.

### User roles 

- Admin (intended for engineering managers)
- User (intended for engineers, product managers, etc.)





## Project

- The project represents a deployable app for specific platform (e.g. web or backend).
- Each project has a repository on GitHub.
- Each project has dedicated Slack channel.
- For each project release message config can be set. If not set, default config is used (UPDATE).

> Two level structure **project > apps** was also considered. 
> 
> In that case project would represent a software solution delivered to the client. The project would consist of multiple apps (e.g. web, backend, mobile).
> 
> But we agreed two level structure just introduces unnecessary complexity without offering significant benefits. See [original discussion](https://github.com/jan-zabloudil/release-manager/pull/13#issuecomment-2053629639|discussion).

### Project membership



## User 

Represents user of the app.

### Roles 

- Admin
- User 

- Admin role is intended for engineering managers.  


## User

- role (admin, user)
- name 
- email 
- avatar url 
- public users table 

- supabase login 
- flow for google sso
- but easily enabled other sso or login (endpoints already provided)
- public user table

- problems: adding admin role flow

- zmínit také, že pokud by bylo potřeba mít uložené info o roli přímo v JWT tokenu, použít supabase

- zmínit také, jaké endpointy jsou dostupné pro supabase (https://github.com/jan-zabloudil/release-manager/pull/156)

- Mazání uživatele (můžu smazat ostatního admina?)

## Settings

- OrganizationName (not used)
- DefaultReleaesMessage (používá se, pokud není nastaveno pro projekt)
- SlackEnabled (API key)
- GithubEnabled (API key, webhook secret - odkázat na samostatnou sekci a vysvětlit, že je zbytečný)

## Project 

- represents a repository (not project > app level)
- SlackChannelID (for now only one channel per project)
- GithubRepo (one github repo per project) - unikátní v rámci projektů
  - URL
  - OwnerSlug
  - RepoSlug 
  - Máme uloženo samostatně, abychom nemuseli pokaždé parsovat 
- ReleaseNotificationConfig (konfigurace, co má být v notifikace)
  - možná zbytečné
  - bylo trochu uděláno pro open source
  - default release message, která se nepoužije, pokud je nastaveno v projektu
  - TODO: insead of seed, add it to the migration
- only admin can create project

## Project membership

- roles (owner, editor, viewer)
- viewer not any special role, just for the future role (to know how created project)
- editor -> can create release,...
- viewer -> read permissions
- invitation send to email
- user added to project 
- or accepted invitation once user registeres (done via supabase functions because api does not control the registration)

- members 
- only admin can invite members (grant editor / viewer role)

## Environments 

- name 
- service url
- pro potřeby strv by stačilo mít fixně dev, staging, prod
- ale zejména pro open source je potřeba mít možnost přidat další
- možná vylepšení:
  - trochu otravné, že se správně neřadí dev, staging, prod
  - TODO řadit podle vytvoření
- pro STRV nějak defaultně nastavit dev, staging, prod (?)

## Release 

- name (povinné)
- release notes 
- author id
- git tag name (povinné) - unikátní v rámci projektu
- git tag url 
- nelze u releasu změnit git tag

- přes git tag propojeno s github 
- git tag nelze vytvořit přes release manager

- zmínit problém s project a release a github repo  

- vytvoření releasu (projekt musí mít nastavené github repo)

- todo, co se stane, když unset github repo a mám releases s tagy (?)

- upravit tak, že git tag bude volitelné a pokud nemá project nastavené github repo, tak se nevrátí url 

## Repo, Project 

- Changing repo URL -> reconnecting the repo
- Tags stays the same 
- Possibly using webhook in the future

- Deleting repo -> nebude uděláno, pokud by náhodou, prostě smažu 

- Archiving repo -> project would use different repo from now on, archive functionality in release manager

## Release Manager vs GitHub 

- Release Manager should be the source of truth
- GitHub should be only a mirror
- Release is connected via Git tag 
- Release manager does not control git tags itself (-> webhook)

- GitHub release 
  - Smazán na githubu 
  - Upraven na githubu

- Git tag 
  - Smazán 

- V rámci jednoho kroku vytvořit release, poslat slack message, vytvořit github release (seems too complicated)












