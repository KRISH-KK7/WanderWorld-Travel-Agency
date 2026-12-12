# 🌍 WanderWorld Travel Agency

> **Explore the world. Discover yourself.**

WanderWorld is a clean, modern, fully responsive landing page for a travel agency. It takes a visitor from *"I want to go somewhere"* to *"Booking submitted"* in a single scroll: no clutter, no confusing menus, just inspiring destinations, clear pricing and a one-step booking form.

Built with **pure HTML and CSS**. No frameworks, no build tools, no dependencies. Open `index.html` and it works.

---

## ✨ Why WanderWorld?

Most travel sites bury the visitor in options. WanderWorld does the opposite:

- **Inspire first.** A full-width hero with a bold headline and a single call to action: *Explore Now*.
- **Show real value.** Destination cards with photos, a one-line hook and the price per person, right up front.
- **Make choosing easy.** Three clearly tiered packages (Basic, Premium, Family) with the **Premium** plan highlighted as the popular pick.
- **Build trust.** An About section with the promises that matter: affordable packages, professional guides, comfortable hotels and 24/7 support.
- **Convert.** Every button leads to the same place, the booking form. Name, email, destination, date, travellers and a message. Done.

---

## 🧭 Site Tour

| Section | What it does |
|---|---|
| **Navbar** | Sticky navigation with smooth-scroll links and a persistent **Book Now** button |
| **Home (Hero)** | Full-screen travel imagery, headline and primary call to action |
| **Destinations** | Three hover-animated cards: Goa, Switzerland and Agra, each with price per person |
| **Packages** | Basic (₹4,999), Premium (₹9,999) and Family (₹14,999) with a highlighted "Popular" plan |
| **About Us** | Company story and four key selling points |
| **Book Your Trip** | Validated booking form with destination dropdown and date picker |
| **Footer** | Branding, tagline and copyright |

---

## 🎨 Design at a Glance

- **Palette:** Teal `#00a99d` for action and accent, deep navy `#172b4d` for trust and contrast, soft `#f8fbfc` for breathing room
- **Typography:** [Poppins](https://fonts.google.com/specimen/Poppins) (300–800 weights) for a friendly, modern feel
- **Motion:** Subtle card lift on hover, smooth scrolling, animated button states
- **Imagery:** High-quality travel photography via Unsplash

---

## 📱 Responsive by Default

WanderWorld looks right on every screen:

| Screen | Layout |
|---|---|
| **Desktop** (> 900px) | 3-column cards, side-by-side About section |
| **Tablet** (≤ 900px) | 2-column cards, wrapping navigation |
| **Mobile** (≤ 600px) | Single column, stacked navbar, resized hero text |

---

## 🚀 Getting Started

No installation needed.

```bash
# 1. Clone or download the project
git clone <your-repo-url>
cd wanderworld

# 2. Open it in your browser
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

Or just double-click `index.html`.

### Project structure

```
wanderworld/
├── index.html    # Page structure and content
├── style.css     # All styling and responsive rules
└── README.md
```

---

## 🛠️ Customize It in Minutes

Rebrand it for your own agency with a few quick edits:

- **Brand colors:** Search and replace `#00a99d` (teal) and `#172b4d` (navy) in `style.css`
- **Destinations and prices:** Edit the `.destination-card` blocks in `index.html`
- **Packages:** Edit the `.package-card` blocks. Move the `popular` class to highlight a different plan
- **Hero image:** Change the `url(...)` in the `.home` rule in `style.css`
- **Company name:** Update the logo, footer and `<title>` in `index.html`

---

## 🗺️ Roadmap

Ideas for taking WanderWorld from a great front end to a full booking platform:

- [ ] Connect the booking form to a backend or a service like Formspree or EmailJS (the form currently submits to `#`)
- [ ] Add a Manali card to the Destinations section (it's already in the booking dropdown)
- [ ] Mobile hamburger menu
- [ ] Testimonials and traveller reviews
- [ ] Photo gallery and destination detail pages
- [ ] Online payment integration
- [ ] Multi-language and currency support

---

## 🧰 Tech Stack

- **HTML5**: semantic, accessible structure
- **CSS3**: Flexbox, Grid, transitions, media queries
- **Google Fonts**: Poppins
- **Unsplash**: travel photography

---

## 📄 License

Free to use, modify and build on for personal and commercial projects. Image credit goes to the original photographers on [Unsplash](https://unsplash.com).

---

<p align="center">
  <b>Ready for your next adventure?</b><br>
  ✈️ <i>Explore the world. Discover yourself.</i>
</p>
