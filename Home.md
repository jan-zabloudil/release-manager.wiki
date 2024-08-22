### Wiki pages

Welcome to the ReleaseManager Wiki! See the list of available pages below:

- [Running the app](Running-the-app.md)
- [App settings](App-settings.md)
- [Implementation notes](Implementation-notes.md)
- [Features](Features.md)
- [Features ideas](Features-ideas.md)

### What is ReleaseManager?

<img src="images/rm.png" width="500">

The vision is to develop a cloud and platform-agnostic tool that streamlines daily operations in release management, planning and deployments.

ReleaseManager should be the source of truth for releases (and possibly deployments). Meaning that all releases should be created in ReleaseManager and then propagated to other services (e.g. GitHub).  

### Motivation

- Currently, there aren’t many tools available, especially tools that are cloud and platform-agnostic. 
- Meaning a tool that could be used to manage releases and deployments to various cloud providers, such as AWS or GCP, and that would be suitable for platforms like the backend, web or mobile.

### Open source

- The project is open-source and primarily designed for internal use at [STRV](https://www.strv.com/). 
- Its features were developed based on the needs of STRV's engineering teams. 
- However, whenever possible, more generic and flexible solutions were chosen to ensure the tool's usability for other companies as well.

### Platforms 

- The goal of this project is to **develop a backend application**.
- The frontend application is not within the scope of this project.
- At STRV, the backend application is intended for use with a low-code platform (e.g., Retool) to create a frontend application.
- Screenshots of the UI created in Retool will be used in this Wiki for demonstration purposes

### MVP

- The MVP was implemented for a diploma thesis at [FIS VSE](https://fis.vse.cz/).

#### MVP goal

- The tool is deployed on a per-organization basis.
- The tool enables the creation of new releases and tracks those currently deployed in each environment.
- The tool provides functionality to communicate new releases to all team members.

See detailed [features list](Features.md).

### Future development

See [features ideas](Features-ideas.md).

### Running the app

- See page [Running the app](Running-the-app.md) for instructions on running the app locally or deploying it to the cloud.
- See page [Initial app setup](App-settings.md) for instructions on setting up the app after deployment.

### Backend app

- The backend app is written in Go (version 1.22) and provides a REST API.
- REST API documentation is available in the project's repository.
- Other technologies/services used:
  - [Supabase](https://supabase.com/) (Auth, Postgres database)
  - [Resend](https://resend.com) (email service)

Refer to the [backend app development notes](Implementation-notes.md) page for additional technical details worth mentioning.
