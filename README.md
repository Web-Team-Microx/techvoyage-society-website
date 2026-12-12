# TechVoyage Society Website — Team Task Brief

**Project:** TechVoyage Society Website, COMSATS University Islamabad, Sahiwal Campus
**Tagline:** Learn. Build. Showcase. Earn.
**Deadline:** Deploy online **Sunday night**. Work time: tonight + tomorrow (day and night). No extensions.

## Design (final — follow exactly)

Source: Canva "Purple Black Gradient Galaxy" — https://www.canva.com/templates/EAHPURJg0d8/

- **Background:** near-black plum `#050308`–`#12081C`, deep purple nebula gradient `#2A0A3D`–`#4B1766`
- **Headlines:** pink-magenta `#C94B8F`–`#D94F9E`, elegant serif font, ALL CAPS, wide letter-spacing, very large
- **Cards / buttons:** violet `#7B2FBF`–`#8A3FFC` and pink, rounded pill shape, white text, alternating pink/purple
- **Glow:** soft blurred pink/purple orbs in corners (low opacity)
- **Text:** white/off-white, small light sans-serif body text
- **Layout:** black sections, starfield/nebula imagery, lots of empty space, huge headlines
- **No icons, no borders, no drop shadows**

## Scope for Sunday deploy (Phase 1 only)

Pages: **Home, About, Events, Projects, Membership Registration form, Contact.** Everything else comes after launch.

## Who does what

### Adeel Sattar — branch `feature/frontend-home-about`
- Home page: hero, activities highlights, upcoming events strip, membership CTA
- About page: vision, mission, objectives, society structure
- Common header/nav + footer first (everyone reuses it)

### Maryam — branch `feature/frontend-events-projects`
- Events page: upcoming + past events, event cards
- Projects Showcase page: project cards grid, dummy data in a JS array

### Nida Nasreen — branch `feature/backend-membership-api`
- Membership registration form (name, registration number, department, semester, section, university email, contact, interests, reason for joining)
- Validation + success message; save to Supabase table `membership_applications`, status `pending`, no duplicate registration numbers

### Aiemanab — branch `feature/backend-admin-dashboard`
- Password-protected admin page listing applications; approve/reject updates status
- Announcements section on Home (JS array data for now)

### Team Lead — `main`
- Reviews Pull Requests, merges, integration, deployment Sunday night

## Git rules (strict)

1. Work **only on your own branch**.
2. **Never push directly to `main`** — open a Pull Request.
3. Commit small and often with clear messages.
4. Pull latest `main` into your branch before the PR.
5. Stuck more than 30 minutes? Ask in the group.

## Timeline

- **Tonight:** header/footer, page skeletons with design colors/fonts, form page.
- **Tomorrow day:** pages complete, form connected to Supabase, admin working.
- **Tomorrow evening:** PRs merged, tested on mobile + desktop.
- **Sunday night:** deploy live (Vercel/Netlify), share link.

## Tech

Plain HTML, CSS, JavaScript. Supabase free tier for membership data. Vercel/Netlify free hosting.

## Definition of done

Matches Canva design style · fully responsive · no broken links or lorem ipsum · PR merged before Sunday evening.
