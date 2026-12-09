# Streetcode Client — DevOps fork

This fork of
[project-studying-dotnet/Streetcode-Client-December2026](https://github.com/project-studying-dotnet/Streetcode-Client-December2026)
is where the DevOps work for the SoftServe course *DevOps and CyberSecurity*
happens before it goes to the course repository as pull requests.

[![React 18](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-webpack%205-3178C6?logo=typescript&logoColor=white)](tsconfig.json)
[![License: MIT](https://img.shields.io/github/license/mainocean/Streetcode-Client-December2026)](LICENSE.md)

| What | Where |
|---|---|
| Course client repo (upstream) | https://github.com/project-studying-dotnet/Streetcode-Client-December2026 |
| Course server repo | https://github.com/project-studying-dotnet/Streetcode-Server-December2026 |
| Server fork (deployment code, architecture diagrams) | https://github.com/mainocean/Streetcode-Server-December2026 |
| Team board (UA-4843 .Net Project-Based Learning) | https://github.com/orgs/project-studying-dotnet/projects/31/views/1 |
| DevOps task board (HC-NN cards) | https://trello.com/b/h3k7BiZk/historycode-streetcode-devsecops |

The client is a React 18 + TypeScript single-page app built with webpack. In
production it is plain static files served by nginx; all data comes from the
server API.

## Environments

| | Local | Staging today | Staging planned |
|---|---|---|---|
| How | webpack dev server | not deployed | nginx container on K3s |
| Address | `http://localhost:3000` | — | `https://<elastic_ip>.sslip.io/` |
| API it calls | `https://localhost:5001/api` | — | `/api` on the same host |
| Card | — | — | HC-23, HC-25 |

The architecture diagram lives in the server fork:
[docs/architecture](https://github.com/mainocean/Streetcode-Server-December2026/tree/develop/docs/architecture).

---

## Local environment

### Requirements

- Node.js 18 or newer with npm.
- The server API running at `https://localhost:5001` — see
  *Running the client against a local API* in the
  [server fork README](https://github.com/mainocean/Streetcode-Server-December2026#running-the-client-against-a-local-api).

### Start

```bash
npm install
```

```bash
npm start
```

The dev server opens http://localhost:3000. The server's `Local` profile
allows CORS from this origin.

### Why the API must be on port 5001

The API address is hard-coded in `src/app/api/agent.api.ts`:

- development build → `https://localhost:5001/api`;
- production build → an external Azure App Service URL.

`REACT_APP_BACKEND_URL` in `.env` is not read by that code. The server's
`docker compose` stack listens on `http://localhost:5000`, so for now run the
API from the .NET SDK with HTTPS on 5001. Reading the address from
configuration is HC-25.

### Production build in Docker

```bash
docker build -t streetcode-client:local .
```

```bash
docker run --rm -p 127.0.0.1:3000:3000 streetcode-client:local
```

Note that this build calls the **external Azure API**, not your local one
(see above). Use it to check the image, not to test against local data.

---

## Staging environment

### Today

The client is not deployed to staging yet. The staging VM (Oracle Linux 9 on
AWS EC2, Terraform + Ansible) runs only the API and MS SQL; see the
[server fork README](https://github.com/mainocean/Streetcode-Server-December2026#staging-environment).

### Planned (HC-23)

- GitHub Actions builds the image and pushes it to GHCR, tagged with the
  commit SHA.
- K3s on the staging EC2 runs it as a Deployment behind the Traefik ingress:
  `/` → client, `/api` → API, on one host, so no CORS is needed.
- HTTPS from Let's Encrypt on `https://<elastic_ip>.sslip.io`; only members of
  the `project-studying-dotnet` GitHub organisation get in (oauth2-proxy).
- Prerequisite: the client reads its API address from configuration and
  defaults to `/api` (HC-25).

---

## Known issues found during the DevOps review

| Issue | Why it matters | Card |
|---|---|---|
| API address hard-coded; the production build calls an external Azure API | a staging build would send data to someone else's backend | HC-25 |
| `.env`, `.env.production` and `.vs/` are committed although `.gitignore` lists them | local settings and IDE caches leak into the repo | HC-25 |
| `package-lock.json` is git-ignored | every build may resolve different dependency versions | HC-25 |
| `Dockerfile` uses unpinned `node:alpine`, `npm install` instead of `npm ci`, nginx runs as root | builds are not reproducible, the container has more rights than it needs | HC-09 |
| `azure-static-web-apps-*.yml` deploys to Azure on every push to `main`/`dev` | the fork has no deployment token, so the workflow can only fail | HC-05 |

---

# Upstream README

The original README of the project follows.

<a href="https://softserve.academy/">
  <div align="center">
    <img src="https://raw.githubusercontent.com/project-studying-dotnet/Streetcode-Server-December2026/main/StreetCodeLogo.jpg" 
        title="Streetcode, a SoftServe IT Academy project"
        alt="Streetcode logo">
  </div>
</a>

# Streetcode

This is a front-end part of our Streetcode project.
Back-end part: https://github.com/project-studying-dotnet/Streetcode-Server-December2026

[![Course issues](https://img.shields.io/github/issues/project-studying-dotnet/Streetcode-Client-December2026)](https://github.com/project-studying-dotnet/Streetcode-Client-December2026/issues)
[![Course pull requests](https://img.shields.io/github/issues-pr/project-studying-dotnet/Streetcode-Client-December2026)](https://github.com/project-studying-dotnet/Streetcode-Client-December2026/pulls)

---

## Table of Contents

- [Installation](#installation)
  - [Required to install](#required-to-install)
  - [Clone](#clone)
  - [Setup](#setup)
  - [How to run local](#how-to-run-local)
- [Usage](#usage)
  - [How to run tests](#how-to-run-tests)
- [Documentation](#documentation)
- [Contributing](#contributing)
  - [GitHub flow](#github-flow)
  - [Issue flow](#github-flow)
- [Team](#team)
- [FAQ](#faq)
- [Support](#support)
- [About Us](#about-us)
- [License](#license)

---

## Installation

First of all, make sure you have installed dependencies below and back-end part of project from: 
https://github.com/ita-social-projects/Streetcode-Admin.git.

### Required to install
* NodeJS (16.0.0) or higher
* npm (7.10.0) or higher
* npx (10.2.2) or higher

### Clone

Clone this repo to your local machine using: 
```
git clone https://github.com/ita-social-projects/Streetcode-Admin.git
```

### Setup
To setup this project use this command in project folder:
```
npm install
```

### How to run local
To start project locally, write following command:
```
npm start
```
Open your browser and enter http://localhost:3000 url.
If you had this page already opened, just reload it. 

---

## Usage
### How to run tests


---

## Documentation
Learn more about our documentation <a href="https://github.com/ita-social-projects/Streetcode-Admin.git/wiki" target="_blank">*here*</a>.

---

## Contributing

### Gitflow

Gitflow is a lightweight, branch-based workflow.

Gitflow is an alternative Git branching model that involves the use of feature branches and multiple primary branches.

#### Step 1

- First step is checkout to `developer` branch and pull the recent changes.

#### Step 2

- 🍴 Fork this repo from `developer` branch and name it! A short, descriptive branch name enables your collaborators to see ongoing work at a glance. For example, `increase-test-timeout` or `add-code-of-conduct`. 

#### Step 3

- 🔨 On your branch, make ANY reasonable & desired changes to the repository.

#### Step 4

- :chart_with_upwards_trend: Commit and push your changes to your branch. 
Give each commit a descriptive message to help you and future contributors understand what changes the commit contains. 
For example, `fix typo` or `increase rate limit`. Note: you don't need to commit every line of your code in separate commits.

#### Step 5

- Before creating pull request you need to check the `developer` branch state! To avoid conflicts, you should merge `developer` branch to your local branch! And resolve your local conflicts. Mini manual: checkout to your local branch and write in console `git merge developer`.

#### Step 6

- 🔃 Create a new pull request using <a href="https://github.com/ita-social-projects/StreetCode_Client/pulls" target="_blank">*this link*</a>.

#### Step 7

- :raising_hand: Assign reviewers! Reviewers should leave questions, comments, and suggestions. After receiving comments, improve the code. Get Approved status on the request and be satisfied with it! 

#### Step 8

- :tada: After 3 approved reviews, merge your pull request with `developer` branch! Also, it is important to wait for your scrum master to approve your changes. If there are some conflicts, resolve them, again.

#### Step 9

- :scissors: Delete redundant branch. Done!

### Hotfixes

Oops, some fixed needs to be done immediately? Use this guide for Hotfixes!

Some fixes will be needed due to the nature of Gitflow. You would have to do a 'hotfix' or something outside of the normal process, but it's simply part of our normal process. 

#### Step 1 

- :fire: To implement an urgent change, a Hotfix branch is created off the `developer` branch to test and implement the fix.

#### Step 2

- :dancer: Once it’s complete, the Hotfix is merged with the `developer` branch.

### Issue flow
Find issues to work on <a href="https://github.com/orgs/ita-social-projects/projects/21" target="_blank">*here*</a>.

---

## Team

<div align="center">

***Project manager***

[![@IrynaZavushchak](https://avatars.githubusercontent.com/u/45690640?s=100&v=4)](https://github.com/IrynaZavushchak) 

***Tech expert***

[![@LanchevychMaxym](https://avatars.githubusercontent.com/u/47561209?s=100&v=4)](https://github.com/LanchevychMaxym) 

***Business analyst***

[![@vladnvp](https://avatars.githubusercontent.com/u/112704799?s=100&v=4)](https://github.com/vladnvp)

***Dev team***

[![@PingvinAustr](https://avatars.githubusercontent.com/u/94307620?size=100&v=4)](https://github.com/PingvinAustr) [![@EyR1oN](https://avatars.githubusercontent.com/u/91558615?s=100&v=4)](https://github.com/EyR1oN) [![@Tatiana2424](https://avatars.githubusercontent.com/u/92846322?s=100&v=4)](https://github.com/Tatiana2424) [![@AleXLaeR](https://avatars.githubusercontent.com/u/99609396?s=100&v=4)](https://github.com/AleXLaeR) [![@dimasster](https://avatars.githubusercontent.com/u/65833018?s=100&v=4)](https://github.com/dimasster) [![@grygorenkod](https://avatars.githubusercontent.com/u/113851742?s=100&v=4)](https://github.com/grygorenkod) [![@valllentine](https://avatars.githubusercontent.com/u/90246019?s=100&v=4)](https://github.com/valllentine)

[![@Kotusyk](https://avatars.githubusercontent.com/u/72945528?s=100&v=4)](https://github.com/Kotusyk) 
[![@Kasterov](https://avatars.githubusercontent.com/u/96317477?s=100&v=4)](https://github.com/Kasterov)
[![@Katerix](https://avatars.githubusercontent.com/u/92515141?s=100&v=4)](https://github.com/Katerix)
[![@Tysyatsky](https://avatars.githubusercontent.com/u/77460353?s=100&v=4)](https://github.com/Tysyatsky)
[![@MementoMorj](https://avatars.githubusercontent.com/u/98163405?s=100&v=4)](https://github.com/MementoMorj)
[![@Chynchenko](https://i.ibb.co/LP9n7w3/Svetlana.jpg)](https://github.com/Chynchenko)
[![@NadiaKishchuk](https://i.ibb.co/s3kgMSM/Nadia.jpg)](https://github.com/NadiaKishchuk)

[![@Dobriyr](https://avatars.githubusercontent.com/u/67451349?s=100&v=4)](https://github.com/Dobriyr)
[![@DanyilTerentiev](https://avatars.githubusercontent.com/u/96494594?s=100&v=4)](https://github.com/DanyilTerentiev)
[![@ValDekh](https://avatars.githubusercontent.com/u/61435019?s=100&v=4)](https://github.com/ValDekh)
[![@ormykhalyshyn](https://avatars.githubusercontent.com/u/92263517?s=100&v=4)](https://github.com/ormykhalyshyn)
[![@MaksBrat](https://avatars.githubusercontent.com/u/113379463?s=100&v=4)](https://github.com/MaksBrat)
[![@Lolimkeri](https://avatars.githubusercontent.com/u/57957843?s=100&v=4)](https://github.com/Lolimkeri)

</div>

---

## FAQ

- **Project falls after *npm start* command?**
    - Try to install exactly the same version of NodeJS specified in the requirements (16.0.0)

---

## Support

Reach out to us at one of the following places!

- Telegram at <a href="https://t.me/ira_zavushchak" target="_blank">`Iryna Zavushchak`</a>

---

## About Us

Visit our <a href="https://streetcode.com.ua" target="_blank">*site*</a>, we will be happy for everyone!

---

## License

- **[MIT license](http://opensource.org/licenses/mit-license.php)**
- Copyright 2022 © <a href="https://softserve.academy/" target="_blank"> SoftServe IT Academy</a>.
