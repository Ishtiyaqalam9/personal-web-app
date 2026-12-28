# Ishtiyaq Alam Portfolio

A lightweight, static portfolio for Ishtiyaq Alam. It is deployed on GitHub Pages and uses plain HTML, CSS and JavaScript, so it does not require a server, database or paid runtime.

## Live site

- GitHub Pages: https://ishtiyaqalam9.github.io/
- Django portfolio: https://ishtiyaq.vercel.app/

## Run locally

Open `index.html` directly in a browser, or run a simple static server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Repository structure

- `index.html` contains the page structure and content
- `style.css` contains responsive styling and animations
- `script.js` contains project data and interactions
- `assets/` contains the CV and favicon
- `django_portfolio/` contains the separate Django portfolio application

## Add a project

Edit the `projects` array near the top of `script.js`:

```js
{
  title: "Project Name",
  category: "Web Application",
  description: "Short project description",
  technologies: ["HTML", "CSS", "JavaScript"],
  liveUrl: "https://your-live-link.com",
  liveLabel: "Live Project",
  sourceUrl: "https://github.com/username/repository"
}
```

Use `liveLabel: "Demo Video"` when the link points to a video. Leave `sourceUrl` empty when the source code is private.
