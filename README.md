# Sentosa Catering Website

A responsive, single-page website for **Sentosa Cafe & Catering**, a fictional catering business. It was built with plain HTML, CSS and JavaScript (plus jQuery) for the Monash **FIT1050 Web Fundamentals** unit.

![Sentosa Catering home page](docs/screenshots/hero.jpg)

---

## 1. What it does

The page introduces the business and lets a visitor browse its services, menu, photos and reviews. It ends with an appointment form.

| Section | What you see |
|---|---|
| **Top bar and navigation** | Phone number, ordering cut-off notice, social links, a sticky menu bar and an **Order Now** button. On phones the menu collapses into a hamburger toggle. |
| **Hero banner** | Full-width banner introducing the catering and cafe services. |
| **Why Choose Our Catering Services** | Side-by-side image and text section that lists what the business offers. |
| **Our Menu** | Cards for Breakfast, Lunch, Afternoon Tea and Dinner. |
| **Special Events / Catering Packages** | Two side-by-side sections that describe event catering and packages. |
| **Our Photo Gallery** | Filterable gallery. Click **Main Course**, **Snacks** or **Beverages** to show only that category (jQuery show/hide animation). *Main Course* is selected by default. |
| **Our Customer Reviews** | Review cards that you can **sort by number of stars or by date**, in ascending or descending order. |
| **Make An Appointment** | Contact form (name, email, phone, message) and the business's contact details. |

### Examples

**Menu**

![Our Menu section](docs/screenshots/menu.jpg)

**Why choose us**

![Why choose us section](docs/screenshots/why-choose-us.jpg)

**Filterable photo gallery**

![Photo gallery with category filter](docs/screenshots/gallery.jpg)

**Sortable customer reviews**

![Customer reviews with sort controls](docs/screenshots/reviews.jpg)

**Mobile layout**

<img src="docs/screenshots/mobile.jpg" alt="Mobile layout" width="300">

> Some small icons (check marks, quote marks, reviewer photos) are loaded from an external CDN and are not shown in these screenshots. They appear when you view the live page.

---

## 2. Project structure

```
FIT1050_WebsiteDevelopment/
├── index.html                  # The whole single-page site
├── script.js                   # Mobile nav toggle, scroll effect, gallery filter, review sorting
├── css/
│   ├── menu_bar.css            # Top bar and navigation (incl. mobile hamburger menu)
│   ├── banner.css              # Hero banner
│   ├── side_by_side.css        # "Why choose us", "Special events" and "Packages" sections
│   ├── collection.css          # "Our Menu" cards
│   ├── catering_services.css   # Gallery category buttons
│   ├── gallery.css             # Photo gallery grid
│   ├── review.css              # Customer review cards and sort controls
│   ├── contact.css             # Appointment / contact form
│   └── footer.css              # Footer
├── images/                     # Photos, logo, favicon and social / contact icons
└── docs/screenshots/           # Screenshots used in this README
```

**How `script.js` works**

- **Navigation:** toggles the mobile menu (`cs-active`) and keeps `aria-expanded` up to date for accessibility.
- **Scroll effect:** adds a `scroll` class to `<body>` after 100px so the navbar can restyle itself.
- **Gallery filter:** each `.cs-item-services` button has a `data-filter` (`main-course`, `snacks`, `beverages`). Clicking one shows only the images and captions with the same `data-filter`.
- **Review sorting:** reads each review card's `data-stars` and `data-date` attributes and re-orders the cards from the *Sort by* and *Order* drop-downs.

---

## 3. Setup and usage

The site needs no build step, server or package install.

### Run it locally

1. Clone the repository:
   ```bash
   git clone https://github.com/RachelToh2901/FIT1050_WebsiteDevelopment.git
   ```
2. Open `index.html` in any modern browser (double-click it, or drag it into a browser window).

You need an internet connection for jQuery (loaded from `code.jquery.com`) and some icons. Without it the gallery filter won't work.

You can also serve it locally, which is handy if you use a live-reload editor extension:

```bash
cd FIT1050_WebsiteDevelopment
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

### Using the page

- Use the **menu bar** to jump between sections. On a narrow screen, tap the hamburger icon.
- In **Our Photo Gallery**, click a category to filter the photos.
- In **Our Customer Reviews**, change **Sort by** (Number of Stars / Date) and **Order** (Ascending / Descending).
- Fill in the **Make An Appointment** form. The form is front-end only and does not send data anywhere.

### Publish with GitHub Pages (optional)

Go to **Settings → Pages**, choose **Deploy from a branch**, then pick `main` / `(root)`. The site will be published at `https://racheltoh2901.github.io/FIT1050_WebsiteDevelopment/`.
