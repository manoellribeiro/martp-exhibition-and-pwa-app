<p align="center">
  <img src="previews/exhibition-home-desktop.jpg" width="98%" alt="Digital Exhibition home with the globe of arts"/>
</p>
<p align="center">
  <img src="previews/exhibition-rooms-desktop.jpg" width="48.5%" alt="Choosing a room, one door per continent"/>
  <img src="previews/exhibition-wall-desktop.jpg" width="48.5%" alt="A room's wall with framed map arts"/>
</p>

<details>
  <summary><b>📱 See the mobile version</b></summary>
  <br />
  <p align="center">
    <img src="previews/exhibition-home-mobile.jpg" width="30%" alt="Digital Exhibition home on a phone"/>
    <img src="previews/exhibition-rooms-mobile.jpg" width="30%" alt="Choosing a room on a phone"/>
    <img src="previews/exhibition-wall-mobile.jpg" width="30%" alt="A room's wall on a phone"/>
  </p>
</details>

<h1 align="center">Martp Digital Exhibition</h1>

<p align="center">
  <a href="https://www.gnu.org/licenses/gpl-3.0"><img alt="License" src="https://img.shields.io/badge/License-GPLv3-blue.svg"/></a>
  <a href="https://github.com/manoellribeiro/martp-webpwa/actions/workflows/deploy.yml"><img alt="Deploy" src="https://github.com/manoellribeiro/martp-webpwa/actions/workflows/deploy.yml/badge.svg"/></a>
  <img alt="Svelte" src="https://img.shields.io/badge/Svelte%205-FF3E00?logo=svelte&logoColor=white"/>
  <img alt="SvelteKit" src="https://img.shields.io/badge/SvelteKit-FF3E00?logo=svelte&logoColor=white"/>
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white"/>
  <img alt="p5.js" src="https://img.shields.io/badge/p5.js-ED225D?logo=p5dotjs&logoColor=white"/>
  <img alt="PWA" src="https://img.shields.io/badge/PWA-5A0FC8?logo=pwa&logoColor=white"/>
</p>

<div align="center">
  <p align="center">
    A digital exhibition of map arts created all around the world
    <br />
    <a href="https://martp.app/exhibition"><strong>Visit the exhibition at martp.app/exhibition »</strong></a>
    <br />
    <br />
    <a href="https://martp.app">Open the web app</a>
    ·
    <a href="https://play.google.com/store/apps/details?id=manoellribeiro.dev.martp">Get the Android app</a>
    ·
    <a href="https://github.com/manoellribeiro/map-arts">Android repository</a>
  </p>
</div>

> [!NOTE]
> This repository also has **the web version of the Martp app**: a Progressive Web App (PWA) at [martp.app](https://martp.app) that lets anyone without an Android phone generate map arts from their location, keep them in a gallery and send them to the Digital Exhibition.

## About The Project

[Martp](https://github.com/manoellribeiro/map-arts) is an interactive art generator that uses geolocation as a user interaction interface. It is an open-source and educational project developed at the Federal University of Bahia by student Manoel Ribeiro.

Every art created on Martp, in the Android app or on the web, can join the **Digital Exhibition**: a shared gallery where anyone can walk through the arts created on each continent, right from the phone browser. This repository holds both:

- **The Digital Exhibition** at [martp.app/exhibition](https://martp.app/exhibition), the main focus of this README.
- **The Martp web app** at [martp.app](https://martp.app), a PWA port of the Android app.

### Digital Exhibition

* A 3D dotted globe on the home page, with a pin for every place an art was created. Drag it to spin.
* One room per continent, entered through its door. Only rooms with arts are shown.
* Each room is a wall of framed arts: scroll, swipe or use the arrow keys to walk through it, and go on to the next room at the end.
* Every art shows its place, its author, the date and the art style.
* Made for beginners on a phone browser with a weak connection: the first art shows up fast, images load lazily and the exhibition never downloads the app or its service worker.
* Works on desktop and mobile, using the whole window.
* Its own link preview for social media, and every room is listed in the sitemap.
* Available in English, Portuguese, Spanish, French and German, following the browser language.

### Martp web app (PWA)

* The same art styles as the Android app: **Colorful Map**, **Classic** and **Pointillism**, drawn with p5.js over a static map image of the streets around you.
* Pick an art style, a color palette and a map zoom before creating, and tap the art to shuffle the colors.
* Keep every art in a gallery stored in the browser (IndexedDB).
* Share the arts through the Web Share API, or download the PNG where sharing files is not supported.
* Sign your arts with an optional username and send them to the Digital Exhibition.
* Installable and available offline as a PWA.

## Tech stack & Open-source libraries

- [SvelteKit](https://svelte.dev/docs/kit) with [Svelte 5](https://svelte.dev/) runes and [TypeScript](https://www.typescriptlang.org/), built as a static single-page app with `adapter-static`.
- [COBE](https://github.com/shuding/cobe): the WebGL dotted globe of the exhibition home.
- [p5.js](https://p5js.org/) 2.x in instance mode: renders the map arts, ported from the Android Processing sketches.
- SvelteKit's own service worker: precaches the app so it works offline and asks before updating to a new version.
- IndexedDB and `localStorage`: the gallery, the art settings, the color palettes and the user info.
- [Firebase App Check](https://firebase.google.com/docs/app-check) with reCAPTCHA Enterprise: protects the Martp API so only the real site can call it.
- [Mapbox Static Images API](https://docs.mapbox.com/api/maps/static-images/): the map images behind the arts.
- Fonts: Unbounded and IBM Plex Mono for the exhibition, Nunito for the app, all self-hosted.
- [GitHub Actions](.github/workflows/deploy.yml) and GitHub Pages: type check, build and deploy on every push to `main`.

## Architecture

```mermaid
flowchart LR
    subgraph Site["martp.app (static SvelteKit build)"]
        direction TB
        Exhibition["Digital Exhibition<br/>/exhibition"]
        App["Martp web app (PWA)<br/>/edit, /gallery, /profile..."]
        Data["src/lib/data<br/>(API client, repositories)"]
        Exhibition --> Data
        App --> Data
        App --> Sketches["p5.js sketches"]
    end

    Data -- "App Check token" --> API["Martp API<br/>(exhibition, palettes,<br/>geocoding, uploads)"]
    Data --> Browser[("IndexedDB<br/>localStorage")]
    Sketches --> Mapbox["Mapbox Static Images"]
```

- Routes are thin pages; the data access lives in `src/lib/data/` and is shared by the exhibition and the app.
- The exhibition lives in the `src/routes/(exhibition)/` group and every room is prerendered. It never registers the service worker, so a visitor only downloads what the exhibition needs.
- The app screens follow the Android app's logic, names and layout, one screen at a time, with all Android strings synced in five languages.

## Getting Started

If you just want to see the arts, visit [martp.app/exhibition](https://martp.app/exhibition). To run the code on your machine, make modifications or contribute, follow these steps.

### Prerequisites

[Node.js](https://nodejs.org/) 24 and [pnpm](https://pnpm.io/) 10.

### Installation

1. Get a free public access token at [Mapbox](https://www.mapbox.com/)
2. Clone the repo
   ```sh
   git clone git@github.com:manoellribeiro/martp-webpwa.git
   ```
3. Install the dependencies
   ```sh
   pnpm install
   ```
4. Copy `.env.example` to `.env` and fill it in: your Mapbox token, the Martp API URL (defaults to `http://localhost:8080`) and the Firebase settings for App Check. For development, put an App Check debug token in `.env.development`.
5. Start the dev server
   ```sh
   pnpm dev
   ```
   and open [localhost:5173/exhibition](http://localhost:5173/exhibition).

### Commands

```sh
pnpm dev          # dev server
pnpm build        # static build into build/
pnpm preview      # serve the build
pnpm check        # svelte-check + service worker type check
pnpm strings:sync # regenerate the strings from the Android project
pnpm pwa:assets   # regenerate the icons from static/favicon.svg
```

## Contributing

Contributions are what make the open source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

1. Check the repo issues to see any suggestion of new features.
2. Fork the Project
3. Create your Feature Branch `git checkout -b feat/newFeature`
4. Commit your Changes `git commit -m 'feat: add some amazing new feature'`
5. Push to the Branch `git push origin feat/newFeature`
6. Open a Pull Request

<!-- LICENSE -->
## License

Distributed under the GNU GENERAL PUBLIC LICENSE v3. See `LICENSE` for more information.

<!-- CONTACT -->
## Contact

Manoel Ribeiro - [Linkedin](https://www.linkedin.com/in/manoellribeiro/)

## Acknowledgments

* [Federal University of Bahia](https://www.ufba.br/)
* [Icon Lab UFBA](https://www.instagram.com/lab.icon/)
* [IHAC UFBA](https://ihac.ufba.br/pt/home/)
* [Mapbox](https://www.mapbox.com/): map data © Mapbox © OpenStreetMap contributors
