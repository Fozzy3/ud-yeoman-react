<p align="center"><img src="docs/assets/banner.svg" width="100%" alt="Yeoman React: A React app scaffolded with generator-react-webpack"></p>

Coursework at Universidad Distrital on project scaffolding, for the course *Tendencias Avanzadas de Ingeniería de Software* (Advanced Trends in Software Engineering), June 2024. The team generated a React app with Yeoman's `generator-react-webpack` and replaced the default page with a landing page that lists the team.

> **Status:** finished in 2024. Kept as an archive; not maintained.

## What it does

- Shows the result of running the Yeoman generator: Webpack config per environment, Karma and Mocha tests, ESLint.
- Replaces the generated main component with a landing page: the Yeoman logo, the title "Practica Yeoman", the course name and the team members.

## Stack

Yeoman (`generator-react-webpack`) · React 15 · Webpack 1 · Babel 6 · Karma · Mocha · Chai · ESLint.

## Run it

Untested since 2024. These old tool versions may not install on a current Node.js.

```bash
npm install
npm start      # dev server
npm test       # Karma tests, then lint
npm run dist   # production build into dist/
```

## Structure

```
src/
  components/Main.js   the landing page
  styles/App.css       its styles
  config/              per-environment settings
cfg/                   Webpack config for dev, dist and test
test/                  generated Karma/Mocha tests
server.js              webpack-dev-server launcher
.yo-rc.json            Yeoman generator record
```

## Credits

Carlos Stiven Mora Hoyos, Steven Espejo Cabarcas, Diego Alejandro Bautista Castañeda and Jose Daniel Peña Peña.
