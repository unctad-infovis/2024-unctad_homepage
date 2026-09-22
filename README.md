# 2024-unctad_homepage

**Live demo** https://unctad-infovis.github.io/2024-unctad_homepage/

## About

A full redesign prototype of the unctad.org homepage and its rebrand ("brand hub") landing page, built to demo a reimagined visual identity — new logo, mega menu, news/publications/media/statements/events feeds, a "brand book" page, and a data-visualisations showcase page. The `data/` folder holds the rebrand logo test images used while exploring the new brand.

Internal demo/prototype only — not the live unctad.org homepage.

## Rights of usage

Contact Teemo Tebest.

## How to build and develop

This is a Webpack + React project.

* `npm install`
* `npm start`

Project should start at: http://localhost:8080

For developing please refer to `package.json`

## Files and folders

All public assets go to folder `public`.

All source code goes to folder `src`.

### Mount point

Single mount point, mounted in `src/index.js`:

| DOM id | Component | Content |
|---|---|---|
| `app-root-2024-unctad_homepage` | `src/jsx/App.jsx` | TopBar, MegaMenu, Header, News, Publications, Media, Statements, Events, Datavisualisations, BrandPage/DataPage, Footer |

## Packages

The following packages are used in this project by default.

### Project specific

* **bootstrap** — layout grid and UI components
* **@popperjs/core** — positioning engine required by Bootstrap's dropdowns/tooltips/popovers
* **uuid4** — generates unique ids (e.g. for list keys)

### Build & Dev Server

* **webpack** / **webpack-cli** / **webpack-dev-server** — development server and production bundler
* **babel-loader** + **@babel/preset-env** / **@babel/preset-react** — transpiles modern JS and JSX
* **html-webpack-plugin** / **copy-webpack-plugin** — injects the bundle into `index.html` / copies static assets
* **mini-css-extract-plugin** / **css-loader** / **css-minimizer-webpack-plugin** — extracts and minifies CSS
* **sass** / **sass-loader** / **postcss-loader** / **autoprefixer** — compiles and post-processes stylesheets
* **file-loader** / **html-loader** — asset and HTML imports

### React

* **react** — UI component library
* **react-dom** — renders React components to the DOM

### Formatter & Linter

* **eslint** + **eslint-config-airbnb** (with **eslint-plugin-import**/**jsx-a11y**/**react**/**react-hooks**) — lints JS/JSX on save

### Minification

* **terser-webpack-plugin** — minifies the production JavaScript bundle
