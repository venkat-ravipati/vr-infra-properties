# VR Infra Properties

A responsive website for a Hyderabad real-estate company that sells residential villa plots. Visitors can browse projects, view plot and location details, and get in touch.

**Live demo:** https://vrinfraproperties.venkatravipati.in/

## Preview

<img width="1068" height="617" alt="image" src="https://github.com/user-attachments/assets/063ae8b5-93f8-4666-887d-a363b4c37ce6" /> 

<img width="1064" height="615" alt="image" src="https://github.com/user-attachments/assets/d6a748d6-cbc5-4443-8670-c36a40d19403" />

<img width="1063" height="611" alt="image" src="https://github.com/user-attachments/assets/d55ebce5-05dc-4c2d-b76e-0fae9b49b4f3" />

## Features

- Seven routes: Home, Projects, Project Detail, Services, About, Contact and a 404 page
- Pages are code-split with `React.lazy` and `Suspense`
- Content is data-driven: company info, navigation and projects live in `src/data/`, so copy can change without touching components
- Project listing sorted with ongoing projects first, and dynamic detail pages at `/projects/:slug`
- Project detail page with phase image switcher, project highlights and location highlights
- GSAP animations: SplitText headings and ScrollTrigger reveals
- Responsive layout with a slide-in mobile menu

## Tech Stack

- **Framework:** React 19, TypeScript
- **Build tool:** Vite
- **Styling:** Tailwind CSS 4
- **Routing:** React Router
- **Animation:** GSAP (`@gsap/react`, SplitText, ScrollTrigger)
- **Icons:** lucide-react
- **Hosting:** Cloudflare Pages

## Getting Started

**Prerequisites:** Node.js 20 or later and npm.

```bash
# Clone the repository
git clone https://github.com/venkat-ravipati/vr-infra-properties.git
cd vr-infra-properties

# Install dependencies
npm install

# Start the dev server
npm run dev
```

Other scripts:

| Command | Description |
| --- | --- |
| `npm run build` | Type-check and create a production build in `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

## Project Structure

```
src/
├── components/
│   ├── layout/      # Navbar, Footer, ScrollToTop
│   └── project/     # ProjectCard
├── data/            # info.ts, links.ts, projects.ts (site content)
├── pages/           # Home, Projects, ProjectDetail, Services, About, Contact, NotFound
├── App.tsx          # Routes
└── main.tsx
```

## Updating Content

Company details, navigation links and projects are plain TypeScript files in `src/data/`. Edit `info.ts` for company info, `links.ts` for nav and social links, and `projects.ts` to add or change projects.
