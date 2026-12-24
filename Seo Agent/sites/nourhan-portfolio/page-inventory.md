## Pages

| Page id | Route or anchor | Source files | Page type | Notes |
|---|---|---|---|---|
| home | / and #home | src/index.html, src/app/app.component.ts, src/app/components/hero/hero.component.html | landing | Single public document |
| about | #about | src/app/components/about/about.component.html | landing section | In-page section |
| skills | #skills | src/app/components/skills/skills.component.html, src/app/core/data/content.data.ts | landing section | Content from data file |
| projects | #projects | src/app/components/projects/projects.component.html, src/app/core/data/projects.data.ts | landing section | Project cards |
| experience | #experience | src/app/components/experience/experience.component.html, src/app/core/data/content.data.ts | landing section | Timeline content |
| approach | #approach | src/app/components/approach/approach.component.html, src/app/core/data/content.data.ts | landing section | Process steps |
| contact | #contact | src/app/components/contact/contact.component.html, src/app/core/config/portfolio.config.ts | landing section | Contact details |

## Content management
There is no CMS and no blog. Page copy lives in component templates and TypeScript data files. Shared identity and unused SEO fields live in `src/app/core/config/portfolio.config.ts`. Document title and social tags currently live in `src/index.html`.
