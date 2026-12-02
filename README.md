# CODE: Web Agency Website

A multi-page website for CODE, a fictional web agency.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?logo=bootstrap&logoColor=white)

![The home page](docs/home.png)

<sub>The home page, served locally and captured with a headless browser.</sub>

## About

A static site with a home page, an article, a price calculator and account pages. It runs entirely in the browser,
with data loaded from JSON files. University project, 2025, built on a free MIT-licensed template by Inovatik.

## Features

- A home page with services, portfolio, team and testimonials, and a video header.
- A price calculator for the agency's services.
- Sign-up, sign-in and account pages that work without a backend.
- Team and price data kept in JSON files, separate from the HTML.

## Pages

| Page | Contents |
|---|---|
| `index.html` | home: services, portfolio, team (from `json/equipa.json`), testimonials and a video header |
| `article.html` | article page |
| `orcamento.html` | price calculator (prices from `json/servicos.json`) |
| `register_login.html`, `account_details.html` | sign-up, sign-in and account details |

![The price calculator](docs/price-calculator.png)

<sub>The price calculator.</sub>

The account pages are a front-end demo. Sign-in checks the accounts in `json/users.json`, new sign-ups last until
the page reloads, and the signed-in user is kept in `sessionStorage`.

Libraries, all included: Bootstrap, Swiper, Isotope, PureCounter and Font Awesome.

## Getting started

The pages load JSON with `fetch`, so serve the folder over HTTP instead of opening the files directly:

```bash
python3 -m http.server 8000      # then open http://localhost:8000
```

## Known limitations

- `index.html` and `orcamento.html` also load a placeholder Font Awesome kit (`yourkit.js`), so some icons may
  not show.
