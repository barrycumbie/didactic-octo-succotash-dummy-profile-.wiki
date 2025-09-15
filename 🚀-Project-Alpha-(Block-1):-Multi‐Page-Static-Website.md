
**BLUF:** Build and deploy a clean, multi-page static site using HTML, CSS, and GitHub Pages. Focus on sound structure, semantic markup, accessibility, and professional developer habits (wireframes, README, links, relative paths).  
**Due:** See Calendar.  
**Submit in Canvas:** link to Live Site (GitHub Pages) + GitHub Repo  

---

## User Story  

**AS A** burgeoning web developer who wants a job  
**I WANT** a showcase of my projects and talents  
**SO THAT** I ace this class, learn stuff, & get a great job  

---

## Agile User Story: What & Why  

A user story is a short, plain-language description of a feature from the end user’s perspective.  

**Format:**  
_As a [type of user] I want [goal] so that [benefit]._  

We use stories to:  
- Keep us focused on user value (not just checking tech boxes).  
- Enable conversation and iteration (stories are reminders to talk).  
- Produce testable outcomes (clear acceptance criteria → easy to verify).  

---

## 🎯 Learning Objectives (Block 1)  

- Apply modern web standards (HTML5/CSS3) to create a small site.  
- Practice professional workflow: wireframe → repo → deploy → validate.  
- Use relative paths correctly and isolate external assets.  
- Establish a habit of documentation and transparent attribution.  

---

## ✅ Minimum Acceptance Criteria (What your site must include)  

### Pages & Structure  
- At least 4 pages: `index.html` + 3 others (e.g., About, Projects, Blog, Resources).  
- Consistent navbar and footer on every page.  
- Internal navigation works (no broken links).  

### Content Blocks  
- **About/Dev Profile:** a “card” (image + text).  
  - PII note: You may use a fictional profile for privacy.  
- **Blog section:** 2–3 short, hard-coded entries.  
- **Projects:** links to any demos (or placeholders).  
- **Resources:** curated list of dev resources (links).  

### HTML  
- Semantic structure (headings, landmarks, lists, etc.).  
- Passes Nu HTML validator (no errors; warnings minimized).  

### CSS  
- External stylesheet in `/styles/` (no inline styles).  
- Normalize.css included.  
- Responsive layout using Bootstrap 5 grid or CSS Flex/Grid.  
- Include one advanced selector (pseudo-class, child/sibling, attribute selector).  
- One Google Font via `@import` or `<link>`.  

### JavaScript (light)  
- External script in `/scripts/` with a document ready function (`jQuery` or vanilla `DOMContentLoaded`).  
- At least one tiny interaction (e.g., button that toggles a class/theme) and a `console.log` for devs.  

### Accessibility & Checks  
- Images with alt text, meaningful headings, good contrast.  
- **WAVE pass:** fix errors (a few warnings are okay).  
- Footer or nav includes quick links to:  
  - Repo, Live Site, Nu report, WAVE report.  

### Paths, Assets, Naming  
- All internal links/images use **relative paths**.  
- If you reference an external image, link to the direct image URL (not a page; not behind login).  
- Web-friendly filenames: lowercase, kebab-case, no spaces.  

### GitHub Workflow  
- Public repo; GitHub Pages deployment from `main` (root).  
- Clean repo structure:  
