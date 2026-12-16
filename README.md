# Signal Lab · Verceltics Test One

Signal Lab is a two-page static site for checking how Verceltics reports visits. Its links let you change the URL on the same page, switch routes, and return home with a distinct query parameter.

## Generate a test visit

Deploy the repository root as a static site on Vercel and enable Web Analytics for the project. There are no dependencies to install or build steps to run. Open the deployment’s home page and follow these links in order:

| Click | Destination | What to look for in Verceltics |
| --- | --- | --- |
| Add campaign query | `/?campaign=signal-lab` | The home route with a campaign value |
| Open test route | `/about?source=home` | A visit to the second route with `source=home` |
| Return home | `/?return=about` | A return visit to the home route |

For a comparison without query parameters, use **About** and **← Signal Lab** in the navigation bar. To check referrers, follow a link from another site that sends referrer information.

## How it works

Both [Home](index.html) and [About](about.html) load Vercel’s Web Analytics script from `/_vercel/insights/script.js`. [The Vercel configuration](vercel.json) serves `about.html` at `/about` without a trailing slash. A basic local file server may show the HTML but won’t provide the analytics endpoint or automatically resolve the clean URL.
