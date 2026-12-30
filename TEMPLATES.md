### Template repositories

I maintain a number of template repositories, showcasing the integration of the [BabylonJS](http://www.babylonjs.com) 3D engine into various frontend frameworks.

All of them deploy to [GitHub Pages](https://docs.github.com/de/pages), have linting and formatting set up with [BiomeJS](https://biomejs.dev/) if applicable and are prepared to run as [Github Codespace](https://github.com/features/codespaces).

They show the same small scene with the same controls, so you can compare how each framework is connected to the engine.

| | BabylonJS | Babylon Lite |
| :-- | :-- | :-- |
| **Angular** | [![babylonjs-angular-github-starter](https://img.shields.io/badge/Angular-+_BabylonJS-BB464B?style=for-the-badge&logo=angular&logoColor=white&labelColor=DD0031)](https://github.com/axeljaeger/babylonjs-angular-github-starter)<br>[Live demo](https://axeljaeger.github.io/babylonjs-angular-github-starter/) · 390 kB | [![babylon-lite-angular-github-starter](https://img.shields.io/badge/Angular-+_Babylon_Lite-BB464B?style=for-the-badge&logo=angular&logoColor=white&labelColor=DD0031)](https://github.com/axeljaeger/babylon-lite-angular-github-starter)<br>[Live demo](https://axeljaeger.github.io/babylon-lite-angular-github-starter/) · 100 kB |
| **Lit** | [![babylonjs-lit-github-starter](https://img.shields.io/badge/Lit-+_BabylonJS-BB464B?style=for-the-badge&logo=lit&logoColor=white&labelColor=324FFF)](https://github.com/axeljaeger/babylonjs-lit-github-starter)<br>[Live demo](https://axeljaeger.github.io/babylonjs-lit-github-starter/) · 320 kB | – |
| **React** | [![babylonjs-react-github-starter](https://img.shields.io/badge/React-+_BabylonJS-BB464B?style=for-the-badge&logo=react&logoColor=white&labelColor=087EA4)](https://github.com/axeljaeger/babylonjs-react-github-starter)<br>[Live demo](https://axeljaeger.github.io/babylonjs-react-github-starter/) · 370 kB | – |
| **Svelte** | [![babylonjs-svelte-github-starter](https://img.shields.io/badge/Svelte-+_BabylonJS-BB464B?style=for-the-badge&logo=svelte&logoColor=white&labelColor=FF3E00)](https://github.com/axeljaeger/babylonjs-svelte-github-starter)<br>[Live demo](https://axeljaeger.github.io/babylonjs-svelte-github-starter/) · 320 kB | – |
| **No framework (Vite)** | [![babylonjs-vite-ts-github-starter](https://img.shields.io/badge/TypeScript-+_BabylonJS-BB464B?style=for-the-badge&logo=typescript&logoColor=white&labelColor=3178C6)](https://github.com/axeljaeger/babylonjs-vite-ts-github-starter)<br>[Live demo](https://axeljaeger.github.io/babylonjs-vite-ts-github-starter/) · 310 kB | – |

The sizes are the gzipped JavaScript that the browser loads to show the scene, rounded, as of December 2026. Every pull request in the templates gets a report with the exact numbers from [bundle-report-action](https://github.com/axeljaeger/bundle-report-action).

[Babylon Lite](https://www.npmjs.com/package/@babylonjs/lite) is the small version of BabylonJS. It needs a browser with WebGPU support.

### How the engine is connected

Each template connects it in the way that fits its framework:

| | Connected with | In the code |
| :-- | :-- | :-- |
| **Angular** | Directive on the canvas | `<canvas babylonCanvas>` in [babylon-canvas.ts](https://github.com/axeljaeger/babylonjs-angular-github-starter/blob/main/src/app/babylon-canvas.ts) and [for Babylon Lite](https://github.com/axeljaeger/babylon-lite-angular-github-starter/blob/main/src/app/babylon-canvas.ts) |
| **Lit** | Custom element | `<babylon-canvas>` in [babylon-canvas.ts](https://github.com/axeljaeger/babylonjs-lit-github-starter/blob/main/src/components/babylon-canvas.ts) |
| **React** | Custom hook | `useBabylonScene()` in [useBabylonScene.ts](https://github.com/axeljaeger/babylonjs-react-github-starter/blob/main/src/hooks/useBabylonScene.ts) |
| **Svelte** | Attachment on the canvas | `{@attach babylon.scene(…)}` in [babylon.svelte.ts](https://github.com/axeljaeger/babylonjs-svelte-github-starter/blob/main/src/lib/babylon.svelte.ts) |
| **No framework (Vite)** | Function in its own module | `createBabylonScene()` in [babylon-scene.ts](https://github.com/axeljaeger/babylonjs-vite-ts-github-starter/blob/main/src/babylon-scene.ts) |
