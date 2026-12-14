![Puzzles the Bar — Website](assets/images/site.png)

# Puzzles the Bar

A preservation-focused reconstruction of the *Puzzles the Bar* website associated with the television series *How I Met Your Mother*.

**Click <a href="https://adevnameddell.github.io/puzzlesthebar.com/" target="_blank" rel="noopener noreferrer">here</a> to see the site online**

This project recreates the archived website as a static site using modern HTML and CSS. The aim is to retain the original presentation, content, imagery, navigation, and overall layout while replacing obsolete implementation details that are no longer practical in modern browsers.

## Project pages

- `index.html` — Home page
- `calendar.html` — Event calendar
- `menu.html` — Menu
- `style.css` — Shared styles for the website
- `assets/images/` — Recovered website images, backgrounds, logos, and navigation graphics

The home page includes the YouTube video embed supplied for this reconstruction.

## Or Run locally

No build tools, package manager, or external framework is required. The project can be served with Python's built-in HTTP server.

```bash
python -m http.server 8000
```

Then open <http://localhost:8000> in a browser.

You can also open `index.html` directly, although using a local server is recommended for consistent browser behaviour.

## Preservation and ownership notice

This is an independent, unofficial preservation project created for historical, archival, and educational purposes. It is not an official *How I Met Your Mother* website and is not affiliated with, endorsed by, or sponsored by the series' creators, production companies, studios, networks, or broadcasters.

*How I Met Your Mother*, Puzzles the Bar, and all associated names, characters, dialogue, logos, artwork, photographs, video, and other original material remain the property of their respective rights holders. No ownership of, or claim to, those materials is made by this project. The reconstructed website is provided to document and preserve the historical presentation of the original site; it does not imply permission, endorsement, or transfer of rights.

If you are a rights holder and have a concern about material included in this preservation project, please contact the project maintainer.

## Notes

- The reconstruction uses locally stored copies of recovered website assets wherever available.
- The original website relied on legacy technology and external resources that may no longer function. Those dependencies have been replaced only where necessary to make the preserved content usable in current browsers.
- The image at `assets/images/site.png` is intended to show a preview of the reconstructed website. Add the screenshot at that path to display it above this README.
