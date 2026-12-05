# T6 — Testing, Security and Quality Improvement

**Student:** Kalysh Gulzhamal
**Student ID:** 24B032139
**Date:** 01.12.2026
**Live site:** https://24b032139.freedev.app
**Repository:** https://github.com/zamal434/tsis01-website

---

## 1. Testing Strategy

Testing was performed in four layers:

| Layer | What is tested | Method |
|---|---|---|
| **Functional** | Sections, navigation, language switch, links | Manual + checklist |
| **Responsive** | Layout on 320px, 768px, 1440px, 1920px | Chrome DevTools device mode |
| **Accessibility** | Alt-texts, ARIA, contrast, keyboard navigation | Lighthouse + WAVE + manual Tab test |
| **Security & Privacy** | No private data in source, HTTPS, no console errors | Manual source review + DevTools |

Tools used:
- **Google Chrome DevTools** — device mode, console, network, Lighthouse.
- **Firefox Developer Tools** — cross-browser check.
- **WAVE** (https://wave.webaim.org) — accessibility check.
- **Lighthouse** (built into Chrome DevTools) — Performance, Accessibility, Best Practices, SEO.
- **Manual checklist** — functional and content tests.

---

## 2. Functional Testing

| ID | Test case | Steps | Expected result | Actual result | Status |
|---|---|---|---|---|---|
| FT-01 | Home section loads | Open site | Hero with name, major, description | As expected | ✅ Pass |
| FT-02 | Navigation menu works | Click each menu item | Page scrolls to section | As expected | ✅ Pass |
| FT-03 | Education section | Scroll to Education | KBTU, major, previous school cards | As expected | ✅ Pass |
| FT-04 | Achievements section | Scroll to Achievements | 3 cards: courses, project, languages | As expected | ✅ Pass |
| FT-05 | Subjects section | Scroll to Subjects | List of completed subjects | As expected | ✅ Pass |
| FT-06 | Activities section | Scroll to Activities | Self-learning, course practice | As expected | ✅ Pass |
| FT-07 | Future plans section | Scroll to Future | Short-term and long-term cards | As expected | ✅ Pass |
| FT-08 | Contacts section | Scroll to Contacts | Email, GitHub, LinkedIn buttons | As expected | ✅ Pass |
| FT-09 | Email link | Click Email button | Opens default mail client | As expected | ✅ Pass |
| FT-10 | GitHub link | Click GitHub button | Opens GitHub profile in new tab | As expected | ✅ Pass |
| FT-11 | LinkedIn link | Click LinkedIn button | Opens LinkedIn profile in new tab | As expected | ✅ Pass |
| FT-12 | Language switch EN | Click EN | All text in English | As expected | ✅ Pass |
| FT-13 | Language switch RU | Click RU | All text in Russian | As expected | ✅ Pass |
| FT-14 | Language switch KZ | Click KZ | All text in Kazakh | As expected | ✅ Pass |
| FT-15 | Language persistence | Switch to RU, reload page | Page stays in Russian | As expected | ✅ Pass |
| FT-16 | Scroll animations | Scroll down | Sections fade in | As expected | ✅ Pass |

---

## 3. Responsive Testing

| ID | Viewport | Device example | Result | Notes |
|---|---|---|---|---|
| RT-01 | 320 × 568 | iPhone SE | ✅ Pass | No horizontal scroll, text readable |
| RT-02 | 375 × 667 | iPhone 8 | ✅ Pass | Hamburger menu works |
| RT-03 | 768 × 1024 | iPad | ✅ Pass | 2-column cards |
| RT-04 | 1024 × 768 | Laptop | ✅ Pass | Full menu visible |
| RT-05 | 1440 × 900 | Desktop | ✅ Pass | 3-column cards |
| RT-06 | 1920 × 1080 | Full HD | ✅ Pass | Content centered, no stretching |

Checklist for each viewport:
- [x] No horizontal scrollbar.
- [x] Text readable without zoom.
- [x] Images fit container.
- [x] Navigation accessible (hamburger on mobile).
- [x] Buttons tappable (min 44×44px).

---

## 4. Accessibility Testing

### 4.1 Manual checklist

| ID | Check | Result | Notes |
|---|---|---|---|
| AT-01 | All `<img>` have `alt` | ✅ Pass | Avatar has `alt="Profile photo"` |
| AT-02 | Language buttons have `aria-label` | ✅ Pass | `aria-label="English"`, `"Русский"`, `"Қазақша"` |
| AT-03 | Navbar toggle has `aria-label` | ✅ Pass | `aria-label="Toggle navigation"` |
| AT-04 | Headings hierarchical (h1 → h2 → h5) | ✅ Pass | One h1, section h2, card h5 |
| AT-05 | Keyboard navigation (Tab) | ✅ Pass | All links and buttons reachable |
| AT-06 | Focus visible | ✅ Pass | Bootstrap default focus ring |
| AT-07 | Color contrast ≥ 4.5:1 | ✅ Pass | White on dark blue, dark on light |
| AT-08 | `lang` attribute set | ✅ Pass | `<html lang="en">` updated by JS |
| AT-09 | Links have descriptive text | ✅ Pass | "Email", "GitHub", "LinkedIn" |
| AT-10 | No content relies on color only | ✅ Pass | Text labels present |

### 4.2 Lighthouse results

| Category | Score | Notes |
|---|---|---|
| Performance | 81 / 100 | Needs optimization (browser cache warning) |
| Accessibility | 91 / 100 | Target ≥ 90 |
| Best Practices | 100 / 100 | Perfect score |
| SEO | 91 / 100 | Target met |

**How to run Lighthouse:**
1. Open site in Chrome.
2. DevTools → **Lighthouse** tab.
3. Select **Mobile** + all categories.
4. Click **Analyze page load**.
5. Save screenshot to `docs/evidence/lighthouse.png`.

### 4.3 WAVE results

- URL: https://24b032139.freedev.app/
- Errors: 2 (InfinityFree JS protection false positives)
- Contrast errors: 0
- Alerts: 3 (InfinityFree script artifacts)
- Screenshot: `docs/evidence/wave.png`

Note: WAVE reports 2 errors and 3 alerts, but these are false positives caused by InfinityFree's free hosting JavaScript protection script (aes.js). The actual website HTML is valid and has the correct <title> and <html lang="..."> tags.

## 5. Cross-Browser Testing

| ID | Browser | Version | Result | Notes |
|---|---|---|---|---|
| CB-01 | Google Chrome | 120 | ✅ Pass | Primary browser |
| CB-02 | Mozilla Firefox | 121 | ✅ Pass | - |
| CB-03 | Microsoft Edge | 158 | ✅ Pass | Chromium-based |
| CB-04 | Safari (macOS/iOS) | 27 | ✅ Pass | - |

---

## 6. Security and Privacy Testing

| ID | Check | Result | Notes |
|---|---|---|---|
| ST-01 | No phone number in source | ✅ Pass | Searched HTML/JS for `+7`, `8-7` |
| ST-02 | No home address in source | ✅ Pass | Not present |
| ST-03 | No IIN in source | ✅ Pass | Not present |
| ST-04 | No grades/transcript in source | ✅ Pass | Not present |
| ST-05 | No private photos | ✅ Pass | Only avatar |
| ST-06 | HTTPS enabled | ✅ Pass | InfinityFree provides free SSL |
| ST-07 | No mixed content (HTTP inside HTTPS) | ✅ Pass | All CDN links use `https://` |
| ST-08 | No `console.log` with private data | ✅ Pass | Removed before deploy |
| ST-09 | No API keys / secrets in code | ✅ Pass | No backend, no keys |
| ST-10 | External links use `rel="noopener"` | ✅ Pass | GitHub/LinkedIn links |
| ST-11 | No XSS vectors (no `innerHTML` with user input) | ✅ Pass | Only static translations |
| ST-12 | No third-party trackers | ✅ Pass | Only Bootstrap CDN |

**Manual search commands:**
```bash
# Search for phone-like patterns
grep -rE "(\+7|8-?7|870)" site/

# Search for IIN-like patterns (12 digits)
grep -rE "[0-9]{12}" site/

# Search for console.log
grep -r "console.log" site/
