# Hospital Booking

![React](https://img.shields.io/badge/React-16.10-61DAFB?logo=react&logoColor=white)
![MobX](https://img.shields.io/badge/MobX-5-FF9955?logo=mobx&logoColor=white)
![MobX State Tree](https://img.shields.io/badge/MobX--State--Tree-3-FF7102)
![Material-UI](https://img.shields.io/badge/Material--UI-4-0081CB?logo=mui&logoColor=white)
![React Router](https://img.shields.io/badge/React%20Router-5-CA4245?logo=reactrouter&logoColor=white)
![Sass](https://img.shields.io/badge/Sass-node--sass%204-CC6699?logo=sass&logoColor=white)
![Node](https://img.shields.io/badge/node-12.x%20%7C%2014.x-339933?logo=nodedotjs&logoColor=white)
![Yarn](https://img.shields.io/badge/yarn-1.x-2C8EBE?logo=yarn&logoColor=white)
![Build](https://img.shields.io/badge/build-no%20CI%20configured-lightgrey)
![License](https://img.shields.io/badge/license-not%20specified-lightgrey)

A small single-page app for booking a hospital appointment. You pick a hospital on an interactive map, choose a doctor at that hospital, set a date, and save the booking. Saved bookings appear in a table.

The project is mainly a playground for **MobX** state management in React. It uses two approaches side by side: plain MobX service classes and a MobX-State-Tree store. All data is mocked in the app, so there's no backend to run.

## Features

- **Interactive hospital map.** Hospitals are drawn as clickable SVG markers.
- **Step-by-step booking wizard.** A Material-UI stepper guides you through *Select a Hospital → Select a Doctor → Select Date*.
- **Doctors filtered by hospital.** Clicking a hospital opens a popover listing only the doctors who work there.
- **Bookings table.** Bookings you save on the map show up on the Booking page.
- **Simulated network latency.** Hospital loading and booking saves use timed promises, so you see loading indicators as you would with a real API.
- **To-do demo.** A separate page shows the MobX-State-Tree approach: models, actions, views and patch logging.
- **Debugging support.** Every state-tree patch is logged to the console, and the store can be inspected with `mobx-devtools-mst`.

## Tech stack

| Area      | Library                                                                         |
| --------- | ------------------------------------------------------------------------------- |
| UI        | React 16, Material-UI v4 (`@material-ui/core`, `icons`, `pickers`)              |
| State     | MobX 5 (`decorate` API), MobX-State-Tree 3, `mobx-react`                        |
| Routing   | React Router v5                                                                 |
| Styling   | SCSS via `node-sass` 4, MUI `makeStyles` / `withStyles`                         |
| Tooling   | Create React App (`react-scripts` 3), Jest, ESLint (`react-app` config)         |

## Prerequisites

- **Node.js 12.x or 14.x.** Newer versions won't work. The project depends on `node-sass@4`, which has no prebuilt binaries for newer Node versions and won't compile against them. `react-scripts@3` also predates current Node and OpenSSL releases.
- **Yarn 1.x.** The repo ships a `yarn.lock`.
- **Git.**

### Switching Node versions with NVM

If you have a newer Node installed globally, use a version manager to switch to Node 14 for this project.

**macOS / Linux** ([nvm](https://github.com/nvm-sh/nvm)):

```bash
nvm install 14
nvm use 14
```

**Windows** ([nvm-windows](https://github.com/coreybutler/nvm-windows)):

```powershell
nvm install 14.21.3
nvm use 14.21.3
```

Then confirm the active version and install Yarn if you don't have it:

```bash
node -v          # should print v14.x (or v12.x)
npm install -g yarn
```

> **Apple Silicon (M1/M2/M3):** `node-sass@4` can't compile natively for arm64 on Node 14. Run your terminal under Rosetta (`arch -x86_64 zsh`) before you install Node 14 with nvm, so that you get an x64 build.

## Getting started

```bash
# 1. Clone the repository
git clone https://github.com/ptitsynamv/hospital-booking.git
cd hospital-booking

# 2. Install dependencies (with Node 12/14 active)
yarn install

# 3. Start the dev server
yarn start
```

The app opens at **http://localhost:3000**. Use the menu button in the top-left corner to move between pages:

| Route      | Page                                                       |
| ---------- | ---------------------------------------------------------- |
| `/`        | Home                                                       |
| `/map`     | Hospital map and booking wizard. Start here.               |
| `/booking` | Table of saved bookings                                    |
| `/todo`    | MobX-State-Tree to-do demo                                 |

### Available scripts

| Command                         | Description                                               |
| ------------------------------- | --------------------------------------------------------- |
| `yarn start`                    | Run the dev server with hot reload                        |
| `yarn build`                    | Create an optimized production build in `build/`          |
| `yarn test`                     | Run Jest in interactive watch mode                        |
| `CI=true yarn test`             | Run the tests once without watch mode                     |
| `yarn eject`                    | Eject from Create React App. This is irreversible.        |

### Troubleshooting

| Symptom                                                            | Fix                                                                                          |
| ------------------------------------------------------------------ | -------------------------------------------------------------------------------------------- |
| `node-sass` fails to install or build (`gyp ERR!`, missing binding) | Switch to Node 12/14, delete `node_modules`, then run `yarn install` again.                 |
| `Node Sass does not yet support your current environment`          | The binary was built for a different Node version. Run `npm rebuild node-sass`.              |
| `error:0308010C:digital envelope routines::unsupported`            | You're on Node 17 or newer. Switch to Node 14.                                               |

## Project structure

```
hospital-booking/
├── public/                         # Static HTML shell, favicon, PWA manifest
├── src/
│   ├── index.js                    # Entry point: creates the MST store, Provider, devtools
│   ├── index.scss                  # Global styles
│   ├── serviceWorker.js            # CRA service worker (unregistered)
│   ├── models/                     # MobX-State-Tree root store
│   │   ├── store.js                #   RootStore (todos, booking map)
│   │   └── Todo.js                 #   Todo model
│   └── modules/                    # Feature modules
│       ├── layout/
│       │   └── components/         # App shell, menu + router (SimpleMenu), Home
│       ├── booking/
│       │   ├── components/
│       │   │   ├── simple-map/     #   SVG hospital map + doctor popover (main flow)
│       │   │   ├── custom-step/    #   Stepper for the booking wizard
│       │   │   ├── booking-form/   #   Hospital / doctor / date form + Save
│       │   │   └── booking/        #   Bookings table
│       │   ├── services/           #   MobX services: Booking, Hospital, Doctor (mock data)
│       │   └── models/             #   MST models for Doctor and Hospital
│       └── todo/
│           └── components/         # To-do list and form (MST demo)
├── package.json
└── yarn.lock
```

### How state flows

- **Booking feature (plain MobX).** `SimpleMenu` creates one `BookingService` instance and passes it to both the `/map` and `/booking` pages. That's how a booking made on the map appears in the table. `SimpleMap` creates its own `HospitalService` and `DoctorService`. The services are ES classes made observable with MobX's `decorate()` API, because CRA 3 doesn't support decorator syntax.
- **To-do feature (MobX-State-Tree).** `RootStore` is created in `src/index.js` and handed to components through `mobx-react`'s `Provider` and `inject('store')`.

## Known limitations

- All data (hospitals, doctors, bookings) is hard-coded mock data, and it resets when you reload the page.
- The single test, `App.test.js`, renders `App` without the MobX `Provider`, so it currently fails.
- No CI pipeline or license file has been set up yet.
