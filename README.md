<div align="center">

# Foodie Hub

**A restaurant landing page built with plain HTML and CSS: hero, about, menu, table booking and footer.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![No build step](https://img.shields.io/badge/build%20step-none-2ea44f?style=flat-square)
![Deployed on Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

[**Live demo**](https://frontend-teal-psi.vercel.app) · [Sections](#sections) · [Screenshots](#screenshots) · [Run locally](#run-locally) · [Limitations](#known-limitations)

</div>

Foodie Hub is a single-page restaurant site. It uses no framework or build step: one HTML file and one stylesheet, plus Font Awesome icons from a CDN.

![Foodie Hub on desktop](docs/screenshots/01-home-desktop.jpg)

**Stack:** HTML5 · CSS3 (flexbox, grid, media queries) · Font Awesome · Vercel

## Sections

| Section | Content |
|---|---|
| **Header** | Logo and navigation (Home, About, Menu, Contact) |
| **Hero** | Full-width photo banner with a headline, tagline and an "Order now" button |
| **About us** | Short story with two photos side by side |
| **Our menu** | A four-column grid of dish cards, each with a photo, name and price |
| **Book your table** | Reservation form: name, email, phone, number of people, date and special requests |
| **Footer** | Copyright line and social icons |

## Screenshots

| Desktop (1280 px wide) | Mobile (390 px wide) |
|---|---|
| ![Desktop](docs/screenshots/01-home-desktop.jpg) | <img src="docs/screenshots/02-mobile.jpg" width="260" alt="Mobile layout"> |

These are captures of `index.html` rendered in Chrome.

## Run locally

No install is needed. Clone the repo and open the page in a browser:

```bash
git clone https://github.com/MacharlaNagamanojreddy/Frontend.git
cd Frontend
open index.html        # macOS; on Linux use xdg-open, on Windows use start
```

Or serve it over HTTP:

```bash
python3 -m http.server 8000     # then open http://localhost:8000
```

## Project structure

```text
Frontend/
├── index.html           # Page structure and content
├── week1.css            # Layout, colours and typography
└── docs/screenshots/    # Captures used in this README
```

## What it demonstrates

- Semantic page structure with `header`, `section` and `footer`
- Flexbox for the navigation and CSS grid for the menu cards
- A hero image with an overlay and centred content
- A form with several input types (text, email, number, date) and a textarea
- Media queries for smaller screens

## Known limitations

- **Static only.** The booking form and the "Order now" buttons are not connected to a back end, and the navigation links point to `#`.
- **Hotlinked photos.** The images load from Unsplash, so the page needs an internet connection to look right.
- **Narrow screens.** On a phone-width window the navigation wraps onto two lines.

## Author

**Macharla Naga Manoj Reddy** · [GitHub](https://github.com/MacharlaNagamanojreddy) · [LinkedIn](https://www.linkedin.com/in/nagamanoj-reddy-8a9888258/)

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 Macharla Naga Manoj Reddy.

The code is MIT-licensed. The photos are loaded from Unsplash and remain under Unsplash's own licence.
