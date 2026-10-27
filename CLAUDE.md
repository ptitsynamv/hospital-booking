# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Stack

This is a **React 16 + MobX** app built with Create React App (`react-scripts` 3), not Angular. The global Angular rules (OnPush, NgRx, `slg-` prefixes, `$localize`, etc.) do not apply here. It's plain JavaScript (no TypeScript), uses Material-UI v4 for components, `react-router-dom` v5 for routing, and SCSS via `node-sass`.

**Use Node.js 12.x or 14.x** (from the README). `node-sass@4` won't build on newer Node versions. The package manager is Yarn (`yarn.lock`).

## Commands

```bash
yarn install
yarn start                          # dev server on http://localhost:3000
yarn build                          # production build to build/
yarn test                           # Jest in watch mode
CI=true yarn test                   # single non-watch run
CI=true yarn test App.test.js       # run one test file (pattern match on path)
```

Linting runs only through CRA's built-in `react-app` ESLint config, which shows warnings in `yarn start` and `yarn build`. There's no separate lint script.

The only test is `src/modules/layout/components/app/App.test.js`, and it's stale. It renders `<App/>` without the MobX `Provider`, and `App` is wrapped in `inject('store')`, so the test fails unless you wrap it in a `Provider` with a store.

## Architecture

The code lives in feature folders under `src/modules/<feature>/{components,models,services}`. The features are `layout` (app shell and menu), `booking` (the main feature), and `todo` (a MobX-State-Tree demo).

### Two state-management approaches coexist

1. **MobX-State-Tree root store**: `src/models/store.js`. `RootStore` holds `todos` (the `Todo` model) and a `booking` map of `BookingModel`. It's created in `src/index.js`, provided via `mobx-react`'s `<Provider store={...}>`, and pulled into `App` with `inject('store')`. `index.js` also logs every MST patch (`onPatch`) and registers `mobx-devtools-mst`. Only the todo feature actually uses this store. The `booking` map and `BookingModel`, plus `models/Doctor.js` and `models/Hospital.js`, are defined but unused.
2. **Plain MobX service classes**: `src/modules/booking/services/*Service.js`. These are ES classes made observable with `decorate(Class, {...})` instead of decorator syntax, because CRA 3 doesn't support decorators. Private observable fields start with `_`, and public getters are marked `computed`. When you add or rename a field, update the `decorate` map too. The key must match the field name exactly. (For example, `DoctorService` currently decorates `_doctor` while the field is `_doctors`, so the doctor list isn't observable.)

### How services are wired (no DI, no context)

- `SimpleMenu` (`layout/components/SimpleMenu.js`) owns the `<Router>` and the route table. It creates **one `BookingService` instance** in its component state and passes it as a prop to both the `/booking` (`Booking` table) and `/map` (`SimpleMap`) routes. That shared instance is how a booking created on the map shows up in the table.
- `SimpleMap` creates its own `HospitalService` and `DoctorService` instances in its constructor and calls `hospitalService.fetch()` in `componentDidMount`.
- Routes are declared as `component={() => <X .../>}`. That inline arrow creates a new component type on every `SimpleMenu` render, so the route remounts, and `SimpleMap` recreates its services and refetches. Use `render={...}` if you need state to survive.

### Booking flow

`SimpleMap` draws hospitals as SVG circles, using `cx/cy/textCx/textCy` coordinates from `HospitalService`. Clicking a circle:

1. Sets the doctor filter.
2. Calls `bookingService.updateCurrentItem({hospital})`.
3. Opens a `Popover` listing the matching doctors.

Picking a doctor advances `activeStep`, which drives `CustomStep` (an MUI Stepper) and `BookingForm`. Saving calls `bookingService.addCurrentItem()`. A MobX `reaction` on the doctors in the items list then fires a fake `fetch()` that toggles `isLoading`.

All "backend" data is mocked inline in the services, using `setTimeout` promises followed by `runInAction`. There's no API layer.

### Conventions and gotchas

- Components are mostly class components. Wrap any component that reads observables in `observer(...)`. `Booking.js` currently isn't wrapped, so it only re-renders when its route remounts.
- Several class components call `makeStyles` through a `useStyles = () => makeStyles(...)` instance method. That returns a hook, not a classes object, so the `classes.*` values are `undefined`. In class components, use `withStyles` instead, as `BookingForm`'s `CssTextField` does.
- MUI is imported by deep path (`@material-ui/core/Button/Button`). Follow the same style in the file you're editing.
- Lists use the array index as `key` throughout.
