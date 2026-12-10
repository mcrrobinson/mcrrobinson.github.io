# Homepage

Source for my personal site, served by GitHub Pages at <https://mcrrobinson.github.io/>.

It is a small static portfolio: a landing page, an "about" page and a page that lists my public GitHub repositories. The landing page also links out to a few of my apps that are deployed elsewhere. There is no build step and no framework; it is plain HTML, CSS and JavaScript.

## Pages

| Page | File | What it shows |
| --- | --- | --- |
| [Home](https://mcrrobinson.github.io/) | `index.html` | Name and title, with links to the other pages and to the externally hosted apps below. |
| [About](https://mcrrobinson.github.io/about.html) | `about.html` | Short bio, languages, work experience, education and contact links. |
| [Projects](https://mcrrobinson.github.io/project.html) | `project.html` | A grid of my public, non-fork GitHub repositories, fetched live from the GitHub API. Each tile links to the repository. |

### External apps linked from the home page

These are not hosted in this repository. The home page only links to them, and each lives in its own repository and deployment:

- Flights
- Steam Compare
- Contract Calculator

The link targets are in `index.html`.

## How it works

- **Page transitions**: [Barba.js](https://barba.js.org/) swaps the `<main data-barba="container">` element between pages without a full reload, and GSAP animates a wipe across the screen (`js/page_transition.js`). Elements with the class `animate-this` fade in after each transition.
- **Title animation**: Velocity.js slides the name and subtitle in on the home page (`js/script.js`).
- **Projects grid**: `js/draw_boxes.js` calls `https://api.github.com/users/mcrrobinson/repos`, drops forks and the profile repository, and deals the remainder into four columns. Each tile shows the repository name, description and main language, with a language icon from the devicon CDN where one exists. The request is unauthenticated, so it is subject to GitHub's anonymous rate limit and only returns the first page of results.

Barba, GSAP and Font Awesome are loaded from CDNs; jQuery and Velocity are vendored in `js/`.

## Layout

```
index.html              Landing page
about.html              About page
project.html            Projects page (filled in by js/draw_boxes.js)
main.css                All styling
js/script.js            Title slide-in animation
js/page_transition.js   Barba + GSAP page transitions
js/draw_boxes.js        Fetches repositories and builds the projects grid
js/*.min.js             Vendored jQuery and Velocity
images/                 Profile photo and the animated water fill used by the language tiles
```

## Running locally

Nothing needs installing. Serve the folder with any static file server, for example:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000/>. Opening `index.html` straight from disk mostly works, but Barba's page transitions fetch the next page over HTTP, so a local server is the reliable way to test.

## Deploying

Pushing to `main` publishes the site through GitHub Pages.

## Notes

- `package-lock.json` is a leftover from an older Barba install; the site now loads Barba from a CDN and has no npm dependencies to install.
- The email link on the about page is a placeholder address.
