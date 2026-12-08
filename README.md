# Interactive Maths Lab

A browser-based interactive mathematics learning project focused on **Matrix Rank and Row Operations**.

## Features

- Interactive matrix input (up to 6 × 6)
- Row Echelon Form and Normal Form methods
- Step-by-step row/column operation visualization
- Playback controls to move through calculation steps
- Concepts and theory section
- Practice question bank
- Responsive layout for desktop and mobile screens

## Run locally

No build tools or package installation are required.

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.

The page loads Tailwind CSS, fonts, and Material Symbols from public CDNs, so an internet connection is needed for those external resources.

## Deploy on Vercel

This is a static HTML project; it does not require React, Vite, or a build command.

1. Push this repository to GitHub.
2. In Vercel, choose **Add New → Project**.
3. Import this GitHub repository.
4. Set **Framework Preset** to **Other**.
5. Leave **Root Directory** as `./`.
6. Leave **Build Command** and **Output Directory** empty (or use `.` as the output directory if Vercel requires a value).
7. Deploy.

Vercel serves `index.html` as the website's entry page.

## Project structure

```text
interactive-maths-lab/
├── index.html
├── README.md
└── vercel.json
```

## Notes

- The project is currently a single-page static website. Its HTML, CSS, and JavaScript are contained in `index.html`.
- The second and third curriculum units are displayed as "Coming soon" in the current version.
- No environment variables or server-side functions are required.
