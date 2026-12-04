# PERAMAR — product website

Marketing site for **PERAMAR**, a role-based operations platform for supermarket chains. It explains the product through interactive mockups: the order journey, role screens, live price monitoring, audits and logistics.

![PERAMAR site hero](docs/screenshots/hero.webp)

**Live site:** https://perabayt.github.io/peramar-site/
**App prototype:** https://perabayt.github.io/peramar/
**Case study:** https://emirhanerdal.com/work/peramar

## What's on the page

- Hero with animated phone mockups and rotating feature headlines
- Before/after comparison: WhatsApp, paper forms and Excel versus the PERAMAR workflow
- Role switcher showing what each of the nine roles sees
- Step-by-step "journey of an order" animation across roles
- Module sections: ordering, audits, competitor prices, stock and expiry, logistics, owner dashboard
- Security and audit-trail section, onboarding steps, FAQ
- Demo request form (front end only) and links into the live prototype and its guided tour

## Tech

- Hand-written HTML, CSS and vanilla JavaScript. No framework, no build step.
- Scroll-triggered reveal animations with `IntersectionObserver` and `requestAnimationFrame`
- Self-hosted fonts, SVG icon sprite, real app screenshots

Run locally:

```bash
python -m http.server 8080
```

## Screens

The order journey across roles:

![Order journey](docs/screenshots/order-journey.webp)

Competitor price monitor:

![Price monitor](docs/screenshots/price-monitor.webp)

Role-based screens:

![Role screens](docs/screenshots/role-screens.webp)

## Notes

PERAMAR is a product concept. Screens and figures on the site come from the prototype's sample data.

---

© 2026 Emirhan Erdal · [emirhanerdal.com](https://emirhanerdal.com)
