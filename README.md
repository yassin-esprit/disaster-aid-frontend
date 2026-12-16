# DisasterAid Frontend

Angular web application for DisasterAid, a platform focused on disaster-response information, incident reporting, opportunities and coordination workflows.

This repository is the frontend component of the [DisasterAid project](https://github.com/yassin-esprit/disaster-aid-backend). The project also has an [infrastructure overview](https://github.com/yassin-esprit/disasteraid-infra).

## Project at a glance

| Area | Technologies |
|---|---|
| Framework | Angular 18 |
| Language | TypeScript |
| UI components | Angular Material, Angular CDK |
| Reactive programming | RxJS |
| Realtime messaging | STOMP.js, SockJS |
| Styling | SCSS, Tailwind CSS |
| Unit testing | Jasmine, Karma |
| Build tooling | Angular CLI |

## Application areas

The route configuration and source tree include the following application areas:

- **Public access:** landing page, login, registration and password recovery.
- **Identity and profiles:** authenticated profile views and social-login callback handling.
- **Incident response:** incident reporting, alerts map and emergency dashboard.
- **Coordination:** opportunities, resources, skills and coordination-related modules.
- **Communication:** chat, conversations, messages and notifications.
- **Administration and insights:** user management, analytics, organisation dashboard, hours, reviews and gamification.

Some routes are protected by an authentication guard. Several feature areas are loaded lazily to keep the application modular.

## Project structure

A simplified view of the source tree:

```text
src/app/
├── core/                  # Shared models, guards, interceptors and services
├── layouts/               # Authenticated and role-oriented layouts
├── modules/
│   ├── communication/
│   ├── coordination/
│   ├── evacuation/
│   ├── identity/
│   ├── incident/
│   ├── opportunity/
│   ├── resource/
│   ├── reviews/
│   ├── skills/
│   └── ...
└── pages/                 # Landing, authentication, dashboards and profiles
```

## Prerequisites

- Node.js compatible with Angular 18
- npm
- Git

## Getting started

Clone the repository and install the locked dependencies:

```bash
git clone https://github.com/yassin-esprit/disaster-aid-frontend.git
cd disaster-aid-frontend
npm ci
```

Configure the backend API endpoint in the appropriate Angular environment configuration before running the application.

Start the development server:

```bash
npm start
```

Open [http://localhost:4200](http://localhost:4200).

## Available scripts

| Command | Purpose |
|---|---|
| `npm start` | Start the Angular development server |
| `npm run build` | Build the application |
| `npm run watch` | Build in watch mode |
| `npm test` | Run unit tests |

## Backend integration

The frontend communicates with the DisasterAid backend for application data and identity-related workflows. Realtime communication dependencies are present for messaging features.

See the [backend repository](https://github.com/yassin-esprit/disaster-aid-backend) for API implementation and local backend configuration.

## Security and configuration

Do not commit access tokens, private API keys or environment-specific secrets. Keep deployment-specific endpoints and credentials out of source control. Client-side environment values are bundled into the browser and must never be treated as secret storage.

## Related repositories

- [DisasterAid Backend](https://github.com/yassin-esprit/disaster-aid-backend)
- [DisasterAid Infrastructure Overview](https://github.com/yassin-esprit/disasteraid-infra)

## Project status

This documentation reflects the routes, modules and dependencies currently present in the repository. It does not claim that every listed feature has been independently tested or is deployed to a production environment.
