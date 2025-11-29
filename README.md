# Apolo Beach Event Center Website

Multi-page HTML & CSS website for an event center, built as part of the Event Center Website Project.

## Pages

- `index.html` – Home page with:

  - hero section introducing Apolo Beach Event Center
  - event type tags (Weddings, Conferences, Concerts, Private Events)
  - featured experiences (3-card grid)
  - contact & booking form

- `about.html` – About the venue, including:

  - overview of Apolo Beach Event Center
  - our story
  - our mission
  - description of key spaces

- `events.html` – Events & scheduling, including:
  - upcoming events as cards
  - sample weekly schedule displayed in a table
  - link back to the Home page contact section for booking

All pages share a consistent navigation bar, footer, and external stylesheet (`style.css`).

## Features

- Semantic HTML structure (`header`, `nav`, `main`, `section`, `article`, `footer`)
- Shared navigation menu linking all pages (`index.html`, `about.html`, `events.html`)
- Internal anchor links (e.g. `#contact`, `#schedule`)
- Mix of headings, paragraphs, ordered and unordered lists
- Event schedule table on `events.html` (sample weekly schedule)
- Contact form with:
  - text input
  - email input
  - general event type input
  - textarea for event details
  - submit button
- Responsive layout using Flexbox (navbar) and CSS Grid (featured/events layouts)
- Hover and focus styles for links, buttons, and cards
- Background gradient and custom pill-style tags and button styles
- Bonus:
  - “Back to top” button on every page

## How to View

1. Clone or download this repository.
2. Open `index.html` in your web browser.
3. Use the navigation bar to move between the Home, About, and Events pages.
4. On the Events page, use the “Jump to schedule” link or `Events → Schedule` anchor to view the sample weekly table.
