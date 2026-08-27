# # Health Connect(A Biometric, Analytic, Systemic and Emergency Diagnostic Health Platform)

HealthCamp Connect is a responsive React application for discovering free health camps, medical checkups, and emergency services in Indore. It also provides demo dashboards for administrators and camp organizers to manage listings.

## Features

- Browse approved and upcoming health camps.
- Filter camps by area, services, and status.
- View camp locations on an interactive map.
- Find emergency helplines and nearby hospital information.
- Use separate organizer and administrator dashboard flows.
- Add, edit, approve, reject, and delete camp listings in the demo UI.
- Persist camp changes in the browser with `localStorage`.
- Use the responsive interface on mobile, tablet, and desktop screens.

## Tech Stack

- React 19 and TypeScript
- Vite 6
- Tailwind CSS 4
- Motion for React animations
- Lucide React icons
- Pigeon Maps
- React Router

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm

### Install and run

From the project root:

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

No environment variables are required for the current demo. Camp data starts from the mock dataset and changes are saved to the browser's local storage.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server on port 3000. |
| `npm run build` | Create a production build in `dist/`. |
| `npm run preview` | Preview the production build locally. |
| `npm run lint` | Run the TypeScript compiler without emitting files. |
| `npm run clean` | Remove generated build and server files. |

## Main Routes

| Route | Purpose |
| --- | --- |
| `/` | Landing page |
| `/camps` | Health camp discovery and filtering |
| `/emergency` | Emergency contacts and facilities |
| `/about` | About the platform |
| `/contact` | Contact page |
| `/login` | Demo role selection |
| `/admin` | Administrator dashboard |
| `/organizer` | Organizer dashboard |

The `/admin` and `/organizer` areas are protected demo routes. Use the login page to enter either role; there is no external authentication service in this version.

## Production Build

Create and locally serve a production build with:

```bash
npm run build
npm run preview
```

The generated files are written to `dist/`.

## Author

**Govind Nagar**
- **GitHub**: [github.com/govind-codex](https://github.com/govind-codex)
- **LinkedIn**: [linkedin.com/in/govind-nagar-6b16771ab/](https://www.linkedin.com/in/govind-nagar-6b16771ab/)

## 📄 License

This project is created for healthcare awareness in Indore. Please contact the author for licensing details.
