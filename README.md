# Hong Kong EV Charging Visualization

Interactive visualization of Hong Kong's public EV charging infrastructure, 2015–2025.

Explore how the number and ranking of public EV chargers changed across Hong Kong’s 18 districts from 2015 to 2025.

## Data sources and coverage

The visualization credits Hong Kong’s Environmental Protection Department and Environment and Ecology Bureau. Annual district counts and validation totals are embedded in `index.html`.

## Features

- Switch both charts between charger counts and share of the Hong Kong total.
- Animated Bar Chart Race with five-district and All 18 views and high-to-low and low-to-high sorting.
- Full historical Line Chart highlighting Kowloon City, Kwun Tong, Sha Tin, Tai Po and Tuen Mun.
- Linked timeline with click and drag scrubbing and a single Play / Pause / Replay button.
- Responsive layout and a 12-second full playback.

## Technology and deployment

The project uses HTML, CSS, JavaScript, SVG and D3.js 7.9.0, loaded from jsDelivr. It has no build step. [View the visualization on GitHub Pages](https://weiqianxiao.github.io/hong-kong-ev-charging/).

## Updating the project

1. Work on a branch from the current default branch and keep the deployment entry point at `index.html`.
2. Preview the page in a browser with internet access for D3. Check the data, timeline interactions, sorting, playback and desktop and mobile layouts.
3. Record meaningful updates in `CHANGELOG.md` and open a pull request for review. Keep the existing Pages deployment settings and URL.
