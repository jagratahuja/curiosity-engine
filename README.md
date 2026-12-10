# Curiosity Engine

A small discovery app that turns a spare minute into a research question. It serves prompts about science, history, technology and other topics from a collection bundled with the app.

[Open Curiosity Engine](https://curiosity-jagratahuja.vercel.app/)

## How it works

The browser shuffles the prompt collection using Fisher–Yates and draws from the remaining pool. It saves the current prompt, draw count and remaining pool in local storage. **Learn More** turns the current prompt into a Google search. **Reset Curiosities** starts a fresh pass through the collection.

[`src/App.tsx`](src/App.tsx) holds the prompt data, shuffle and UI state. The app uses React, TypeScript, Vite, Tailwind CSS and Lucide icons. Prompts are bundled at build time.

## Run locally

Use Node.js 18 or later and npm. Run these commands from the repository root.

```bash
npm ci
npm run dev
```

Open the address Vite prints. Use `npm run build` for a production build and `npm run typecheck` to check the TypeScript project.

## Status and limitations

This is a working browser project with a finite prompt collection. Progress belongs to the current browser, and the app delegates research to an external search engine. Topic filters and a separate prompt data file would make the collection easier to browse and maintain.

## Author and license

Jagrat Ahuja. [MIT license](LICENSE).
