# Abir.ca — Technical setup

## Domain and repository
- Domain: abir.ca.
- GitHub repository: https://github.com/maswad1/abir.ca; default branch main.
- CNAME in repository declares abir.ca. Hosting/DNS records, registrar, GitHub Pages configuration and live HTTPS are not independently verified. Namespro registration and GitHub-directed DNS are now confirmed by the registrar; see below.

## Stack and integration
- Static HTML, CSS and vanilla JavaScript; no build system observed in reviewed baseline.
- index.html is the main page; listings.html redirects to the brokerage's featured listings.
- Source assets under pictures/; introduction video at video/Video1.mp4.
- Buy/Rent search uses external REALTOR.ca routes; featured listings use external Realty ONE Group links, not an onsite MLS feed.
- Contact form posts to Google Apps Script using no-cors; frontend completion does not establish backend receipt. Authorized end-to-end test pending.

## Operational safeguards
Preserve existing DNS/mail records, live listing links, selected hero imagery, and contact integration. Obtain authorization for external deployment or configuration changes. Record actual verified DNS/IPs and deployment settings here when known; never invent them or commit secrets.

## Registrar confirmation — 2026-12-13
Namespro confirms registration and DNS records pointing to GitHub: four apex A records and one www CNAME. Expiry 2032-06-05. No Namespro web hosting subscription. Exact record values, authoritative nameservers, live routing and HTTPS not independently verified. Source: Namespro ticket 790547096. Earlier tickets 790544934 and 790544968 not specifically resolved in reply.
