# Product Requirements Document: Ridgeway Trail Outfitters

- Repository: `w0010-trail-outfitter-guide`
- Concept: Outdoor outfitter and trail guide
- Owner: gtkrshnaaa
- Status: Implemented (v1)
- Design direction: Editorial monochrome

## 1. Product Summary
Ridgeway is a design stock site for an outdoor outfitter and trail guide. It pairs a practical gear catalog with route notes, packing checklists, and a trip planner tray that helps visitors assemble a kit without e-commerce clutter.

## 2. Goals
- Make gear comparison clear with weight, season, and capacity metadata.
- Connect gear to real trail use cases and packing lists.
- Provide reusable checklists that persist during planning.
- Keep the design editorial, durable, and easy to read outdoors.

## 3. Non-Goals
- No live stock or warehouse integration.
- No payment gateway or shipping estimator.
- No GPS tracking or interactive topographic maps in the first build.

## 4. Target Audience
Day hikers, weekend backpackers, and gift shoppers looking for practical, well-explained gear.

## 5. Brand and Visual Direction
Editorial monochrome theme on a warm white canvas, ink black type, stone gray surfaces, Newsreader display headings, DM Sans body text, and factual hairline rules.

## 6. Routes and Information Architecture
| Route | Purpose |
| --- | --- |
| `index.html` | Home with hero, featured gear, trail teaser, packing preview, and journal |
| `pages/gear.html` | Gear catalog with search, weight, and season filters |
| `pages/gear/<slug>.html` | Gear detail with specs, fit notes, and planner action |
| `pages/trails.html` | Trail guide index with difficulty filters |
| `pages/packing.html` | Interactive packing checklists with progress |
| `pages/journal.html` | Field notes and repair journal |

## 7. Content Model
- Gear item: name, slug, category, weight, season, capacity, materials, price, fit notes, care.
- Trail: name, slug, distance, ascent, difficulty, season, water notes, recommended gear.
- Checklist: title, groups, items, weight estimate.

## 8. MVP Features
- Gear catalog with live search and weight and season filters.
- Gear detail pages with specs and compatibility notes.
- Interactive packing checklist saved to localStorage.
- Trip planner tray with quantities, persistence, and checkout toast.

## 9. Future Features
- Printable pack list.
- Repair guide index.
- Seasonal route collections.

## 10. Interaction and State
- Storage keys: `ridgeway-planner`, `ridgeway-packed-list`, `ridgeway-favorites`.
- Checklist progress updates live and resets on request.
- Dialogs trap focus and restore focus on close.

## 11. Accessibility and Performance
- Semantic landmarks, skip link, visible focus rings, and live status messages.
- Gear and trail imagery compressed and dimensioned with responsive layouts.
- Axe and Playwright checks required after implementation.

## 12. Technical Constraints
- Static HTML, modular CSS, classic deferred JavaScript through `window.RidgewayApp`.
- Works from `file://` and the unprivileged nginx container.
- Deployment enforces the dynamic 50% host CPU and memory budget.

## 13. Scaffold Status
This repo contains the PRD, themed shell, placeholder routes, Docker config, and lifecycle scripts. Gear data, trail content, interactions, and tests come later.

## 14. Implementation Status
All PRD routes, data models, interactions, Three.js item renders, automated Playwright checks, and verification evidence are implemented in v1.
