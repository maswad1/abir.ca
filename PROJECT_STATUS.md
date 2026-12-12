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

## Outstanding verification / possible future work
No owner-approved feature backlog was established during this handover. These are review items, not authorized changes:
1. Verify live site and desktop/mobile layout, navigation, external links, hero crop and video behavior.
2. Review Google Drive contact deployment documentation; verify backend receipt with an authorized test and improve success feedback if needed.
3. Validate current brokerage details, award wording and supporting records before changing or republishing claims.
4. Recover any additional approved decisions from prior project conversations or source references; this file reconstructs the verified repository and recent history, not every historical discussion.

## Handover
Read AGENTS.md, GOOGLE_DRIVE_REFERENCE.md and CHANGELOG.md. The code is authoritative for current implementation; document differences rather than silently assuming a prior plan was completed.
