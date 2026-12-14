# Abir.ca project status
Last reviewed: 2026-12-12. Baseline: main at cee566c0 before handover documentation.

## Purpose and architecture
Abir Hlal Real Estate website for buyers, sellers, renters and investors in Toronto and surrounding areas. Public repository: maswad1/abir.ca; default branch: main. CNAME declares abir.ca. Static HTML/CSS/vanilla JavaScript; no build system or package manifest found in the baseline tree. Live deployment and DNS settings were not independently tested.

## Current implementation
- index.html: responsive homepage, sticky navigation and mobile menu, hero, About/Meet Abir (directly below hero in visual order), service links, Buy/Rent property search, selling, featured listings, How Abir Works, awards, contact form and footer.
- listings.html: redirects to Realty ONE Group featured listings; homepage listing links also go directly there. Earlier embedding/prototype attempts were replaced by outbound links. Do not reinstate an iframe or introduce manual listing maintenance without agreement.
- Property search: Buy/Rent modes route to REALTOR.ca for Mississauga, Toronto, Oakville, Brampton, Milton and Burlington. This is outbound search, not an onsite MLS feed.
- Intro video: video/Video1.mp4, opened in a modal with native video controls.
- Contact: public call/email options and inquiry form posting to Google Apps Script. Frontend uses no-cors, so a resolved fetch does not verify server-side delivery. Do not claim the backend was tested.
- Brand: dark charcoal (#0b0b0c), ivory (#f4f1ea), gold (#c9a66b), Georgia headings and Arial body; AH logo in header/footer; real photos; hero text “Move with confidence.”
- Current hero: pictures/Abir_on_Desk_1_HQ_Hero_Full_Mug.jpg, selected after multiple crop/quality revisions. Preserve the mug/full composition and check desktop/mobile crop. Other active assets: abir_logo_ah.png and abir_photo_2/3/5/7.png under pictures/.
- History records removal of manually maintained sections; avoid reintroducing them without approval. Earlier testimonials and community/event work should not be assumed to remain active.

## Action Items

Each item has an accountable owner (Mounir, ChatGPT, or Codex), priority (High / Medium / Low), and status (Not Started / In Progress / Completed). **These are review proposals, not authorization to change the live website.** Preserve all existing decisions and implementation.

### Mounir
1. **[Medium | Not Started]** Approve any new features or changes after reviewing the current site; no owner-approved feature backlog has been established.
2. **[Medium | Not Started]** Confirm current brokerage details, award wording, and supporting records before any public claims are changed.

### ChatGPT
1. **[Medium | Not Started]** Verify live site, desktop/mobile layout, navigation, external links, hero crop, and video behavior; report findings without making unapproved changes.
2. **[Medium | Not Started]** Review contact deployment documentation and coordinate an authorized backend delivery test.
3. **[Low | Not Started]** Recover additional approved decisions from prior conversations or source references where available.

### Codex
1. **[Medium | Blocked: awaiting review/approval]** Address any confirmed website or responsive-layout defects identified in review.
2. **[Medium | Blocked: awaiting authorized test and approval]** Improve contact-form delivery feedback if testing demonstrates a need.

## Handover
Read AGENTS.md, GOOGLE_DRIVE_REFERENCE.md and CHANGELOG.md. The code is authoritative for current implementation; document differences rather than silently assuming a prior plan was completed.
