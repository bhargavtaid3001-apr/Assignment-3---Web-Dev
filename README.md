# Web Dev I — Lab Assignment 3: Responsive Personal Portfolio Website (CSS Advanced)

**Author:** Bhargav Shekhar Taid  
**Institution:** KR Mangalam University  

## Description
This project builds upon Lab Assignment 2 (`Assignment2.html` and `Assignment2.css`) and upgrades it into a polished, mobile-first, responsive one-page personal portfolio website (`Assignment3.html` and `Assignment3.css`) using advanced CSS3 techniques:

- **Semantic One-Page Structure:** Organized into `Header`, `Hero`, `About`, `Skills`, `Projects`, `Contact`, and `Footer` sections, plus a floating `Back to Top` anchor.
- **Flexbox Layouts:** Used for header alignment (brand logo and navigation links), hero layout (intro text on the left, circular profile photo `profilephoto.jpeg` on the right), action buttons, highlight pills, and footer alignment.
- **CSS Grid Layouts:** Used for both the **Skills** section (1 column → 2 columns → 3 columns) and the **Projects** section (1 column → 2 columns).
- **Mobile-First Media Queries & Relative Units:** Styled using `rem`, `em`, `%`, `vw`, `vh`, `ch`, and `clamp()` so typography, spacing, cards, and images scale smoothly across devices.
- **Typography & Color Theme:** Uses Google Fonts (`Poppins` for headings and `Inter` for body text) with a consistent royal blue (`#004aad`), coral accent (`#ff6b4a`), and neutral slate (`#f4f6f9` / `#ffffff`) theme.
- **Animations & Hover Effects:** Features `@keyframes colorShift` on the `"Full Stack Developer"` hero title, `@keyframes fadeInUp` / `fadeInScale` section entrance animations, gentle image floating, `prefers-reduced-motion` support, and smooth hover transitions/transforms on navigation links, buttons, skill cards, and project cards.

---

## Project Files
- `Assignment3/Assignment3.html` — Lab 3 semantic HTML5 portfolio page
- `Assignment3/Assignment3.css` — Lab 3 mobile-first stylesheet
- `Assignment3/profilephoto.jpeg` — Profile photo used in the Hero section
- `Assignment1/Assignment1.html`, `Assignment2/Assignment2.html`, `Assignment2/Assignment2.css` — Previous lab submissions preserved for reference
- `Assignment3/README.md` — Assignment documentation and responsive testing instructions

---

## Steps to View Responsive Behavior

1. Open `Assignment3.html` directly in a modern browser (Chrome, Edge, or Firefox), or serve the folder locally (e.g., VS Code Live Server or `python -m http.server`).
2. Open **Browser Developer Tools** (`F12` or `Ctrl + Shift + I` on Windows / `Cmd + Option + I` on macOS).
3. Toggle the **Device Toolbar / Responsive Design Mode** (`Ctrl + Shift + M` on Windows / `Cmd + Shift + M` on macOS).
4. Test the layout across the following breakpoints (written mobile-first in `em` units inside `Assignment3.css`):

| Viewport Category | Media Query Breakpoint | Tested Widths | Observed Layout Behavior |
| :--- | :--- | :--- | :--- |
| **Mobile (Base)** | Default (`< 48em` / `< 768px`) | `375px`, `414px` | Header stacks vertically with wrapped navigation; Hero stacks intro text **above** profile photo; Skills and Projects stack in `1` column; Footer stacks vertically. |
| **Tablet** | `@media (min-width: 48em)` (`768px+`) | `768px`, `834px` | Header switches to horizontal Flexbox row; Hero places intro text on the left and profile photo on the right; Skills and Projects display in a `2`-column CSS Grid; Footer aligns horizontally. |
| **Desktop** | `@media (min-width: 64em)` (`1024px+`) | `1024px`, `1280px`, `1440px` | Container expands up to `70rem` (`90%` width); Hero uses generous spacing (`78vh` min-height); Skills expand to a `3`-column CSS Grid (`3 × 2`); Projects display cleanly in a `2`-column Grid (`2 × 2`). |
