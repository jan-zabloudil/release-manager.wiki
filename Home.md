# ReleaseManager

<img src="images/rm.png" width="500">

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
