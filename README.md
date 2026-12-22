# ◈ GHOST-WATCH APEX // INTERFACE STUDY

**TACTICAL NETWORK VISUALIZATION · RF CONCEPTS · CRYPTOGRAPHIC WORKBENCH**

[![Node.js 20+](https://img.shields.io/badge/Node.js-20%2B-339933.svg?style=for-the-badge&logo=nodedotjs)](https://nodejs.org/)\n[![Simulation only](https://img.shields.io/badge/scope-prototype%20%2F%20simulation-lightgrey.svg?style=for-the-badge)](#safety-and-scope)\n[![React 19](https://img.shields.io/badge/React-19-61dafb.svg?style=for-the-badge&logo=react)](https://react.dev/)
[![Vite 6](https://img.shields.io/badge/Vite-6-646cff.svg?style=for-the-badge&logo=vite)](https://vite.dev/)
[![TypeScript 5.8](https://img.shields.io/badge/TypeScript-5.8-3178c6.svg?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org/)

*A standalone React interface prototype for exploring tactical network operations, RF/SATCOM concepts, and cryptographic-workbench interactions.*

**Project status:** prototype. The repository has no configured CI workflow, lockfile, or root license file. No build-status or license badge is displayed until those controls exist and are verified.

**Safety and scope:** interface simulations are not live SIGINT, RF interception, satellite command, or cryptographic assurance systems. Connect only authorized test services and equipment.


---

## Stack

- React 19
- TypeScript 5.8
- Vite 6
- Tailwind CSS 4
- Motion and Lucide React

## Quick start

Requires Node.js and npm.

```bash
npm install
npm run dev
```

## Validate and build

```bash
npm run lint
npm run build
npm run preview
```

## Repository layout

```text
src/
  App.tsx
  components/
  utils/
  types.ts
  main.tsx
```

## Engineering notes

- Keep API keys and provider credentials server-side; never place secrets in Vite-exposed variables.
- Treat all sample telemetry and simulated signal data as non-operational.
- Add a lockfile and CI workflow before using this project as a release artifact.
- Add a root license only after the intended licensing terms and copyright attribution are confirmed.

