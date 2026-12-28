# Page inventory

## Pages

There is one discovered document, `/`. Fragment anchors are sections of that document, not separate indexable pages.

| Page id | Route or anchor | Source files | Page type | Notes |
|---|---|---|---|---|
| portfolio | / | `src/index.html`, `src/main.ts`, `src/app/app.component.ts` | Portfolio landing page | Browser-rendered content in app-root |
| home | /#home | `src/app/components/hero/hero.component.html`, `src/app/core/data/content.data.ts` | Hero section | One H1; project and email calls to action |
| about | /#about | `src/app/components/about/about.component.html`, `src/app/core/data/content.data.ts` | About section | Biography and source-authored experience statistics |
| skills | /#skills | `src/app/components/skills/skills.component.html`, `src/app/core/data/content.data.ts` | Skills section | Backend, frontend, database, production categories |
| projects | /#projects | `src/app/components/projects/projects.component.html`, `src/app/components/project-card/project-card.component.html`, `src/app/core/data/projects.data.ts` | Project section | Four cards; no local project-detail routes |
| experience | /#experience | `src/app/components/experience/experience.component.html`, `src/app/core/data/content.data.ts` | Experience section | Three engineering-practice entries |
| approach | /#approach | `src/app/components/approach/approach.component.html`, `src/app/core/data/content.data.ts` | Process section | Four development steps; not included in NAV_LINKS |
| contact | /#contact | `src/app/components/contact/contact.component.html`, `src/app/core/config/portfolio.config.ts` | Contact section | Email, GitHub, LinkedIn links; no form handler found |

## Content management

Content is maintained in TypeScript data/config files and Angular templates; no external CMS is configured. Navbar links use `NAV_LINKS` in `content.data.ts`. Hero, about, and contact copy also lives directly in templates. There is no discovered blog, article template, pagination, taxonomy, or content collection.

## Project cards and assets

`projects.data.ts` contains Easy Deal, E-Invoice & VAT Management System, Olumira, and Healthcare Management System. Their external live URLs identify portfolio projects, not the canonical domain of this portfolio. No external project was fetched or verified.

The first three cards reference `src/assets/easy-deal.png`, `e-invoice.png`, and `olumira.png`; none is tracked at discovery. `src/assets/README.md` documents those filenames. `project-card.component.html` and `.ts` implement an image-error placeholder and lazy-loaded images with project-title alt text. Do not fabricate screenshots or claim the referenced assets exist.

## Shared output

`src/app/components/navbar/` and `footer/` provide navigation and identity. `src/styles.scss` and component SCSS control appearance. `src/index.html` controls the document head for the single page.
