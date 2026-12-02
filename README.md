# Mind Forge

A browser-based learning prototype with individual lesson pages and a practice section. Start at [`index.html`](index.html) to explore the topics.

## Preview locally

Open [`index.html`](index.html) in your browser, or run a static server from the repository root with Python 3:

```sh
python -m http.server 8000
```

Visit [localhost:8000](http://localhost:8000/). There is no package install or build step. Some pages use CSS from the Tailwind CDN, so keep internet access enabled for the intended styling.

| Page | What to look for |
| --- | --- |
| [`index.html`](index.html) | Main navigation and lesson links |
| [`calc.html`](calc.html) | Introductory calculus lesson |
| [`que.html`](que.html) | Practice page |
| [`demo.html`](demo.html) | Alternate welcome page |
| [`login.html`](login.html) | Demo sign-in form |

The sign-in form demonstrates navigation only. It does not validate credentials or create accounts. Do not enter real credentials.
