# Frontend Mentor — Social Links Profile

A solution to the Social links profile challenge on
[Frontend Mentor](https://www.frontendmentor.io): a single dark profile card
with a photo, name, location, short bio, and a stack of social link buttons.
Plain HTML and CSS — no JavaScript, no build step.

## What's on the card

- Circular profile photo (`my-img.jpg`)
- Name: **Lupo Oluwatobi**
- Location: Lagos, Nigeria (in the accent green)
- Bio line: "Full-stack developer with a passion for solutions."
- Five outbound link buttons: GitHub, Frontend Mentor, LinkedIn, Twitter,
  and Instagram

## Verified interactions

- Each link button fills with the accent green (`hsl(75, 94%, 57%)`) and its
  text darkens on hover.
- The card width adapts across three breakpoints: 70% on phones (≤480px),
  50% on small tablets (481–767px), and 30% on larger screens.

## Layout flow

```mermaid
flowchart TD
    A[body: dark background] --> B[.container card<br/>centred, rounded, dark grey]
    B --> C[Profile photo<br/>circular]
    B --> D[Name + location + bio]
    B --> E[5 link buttons<br/>block-level, hover = green]
    E --> F[GitHub / Frontend Mentor /<br/>LinkedIn / Twitter / Instagram]
```

## Tech stack

- HTML5 (`index.html`)
- CSS3 (`style.css`) — HSL colours, block-level buttons, media queries;
  Verdana/system sans-serif type

## Project structure

```text
.
├── index.html      # card markup and links
├── style.css       # card styling + responsive widths
├── my-img.jpg      # profile photo
└── style-guide.md  # Frontend Mentor style guide
```

## Running it

No install needed. Open `index.html` in a browser, or serve the folder
statically:

```bash
python3 -m http.server
# then visit http://localhost:8000
```

## Known limitations

- The favicon referenced in `index.html` (`./assets/images/favicon-32x32.png`)
  is not in this repo, so the browser tab shows a default icon.
- The profile photo has an empty `alt` attribute.
- Some outbound URLs in the markup may be stale (for example the LinkedIn
  href contains a space); they are reproduced as originally written.

## What this practised

- Centring a card with auto margins and percentage widths
- Responsive sizing with media queries at three breakpoints
- Hover states and an HSL colour palette from a style guide
- Turning a static design brief into a personalised, working profile card
  by swapping in a real photo, name, location, and outbound links

## Attribution

Challenge by [Frontend Mentor](https://www.frontendmentor.io?ref=challenge).
Coded by Lupo Oluwatobi.
