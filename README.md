# Project Milestone Manager

A browser-based project timeline dashboard. It has screens for capabilities, milestones, plan creation, Gantt charts, and plan history.

## Preview locally

With Python 3 installed, run this from the repository root:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [the dashboard](http://127.0.0.1:8000/pages/dashboard.html). The repository includes the compiled stylesheet, so you can preview the existing pages before installing the CSS tools.

## Edit and rebuild the styles

Use a current Node.js LTS release for the npm scripts.

```bash
npm install
npm run build:css
```

Use `npm run dev` to watch the Tailwind source and rebuild `css/main.css`. Keep the Python server running in a separate terminal to preview your changes.

## Project layout

- `index.html` redirects to `pages/dashboard.html`.
- `pages/` contains the dashboard, milestone, and planning screens.
- `css/tailwind.css` is the Tailwind source. `css/main.css` is the compiled stylesheet.
- `tailwind.config.js` defines the Tailwind configuration.

Built with [Rocket.new](https://rocket.new), HTML, and Tailwind CSS. The package metadata declares MIT.
