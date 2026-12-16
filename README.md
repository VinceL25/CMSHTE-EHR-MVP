# EHR MVP: From the Original July 2026 MVP to February 2027

A static website for the CMS Health Tech Ecosystem EHR Workgroup's EHR MVP and bidirectional write-back: the round-trip workflow, the four roles, the standards (FHIR, US Core, USCDI), all 87 requirements, conformance tests T1 to T13, open decisions, next steps, a hands-on simulator, and the full v1.2 implementation guide.

Written by Vincent Lopez, Chair, CMS Health Tech Ecosystem EHR Workgroup.
Status: proposed working draft. Recommended workflow for the Workgroup, not CMS policy.

## What is in this folder

| Path | What it is |
| --- | --- |
| `index.html` | The whole site, one self-contained page |
| `assets/` | The HTE EHR Interoperability Ecosystem diagram, v2.0 |
| `ig2/` | Figures from the v1.2 implementation guide |
| `files/` | The v1.2 implementation guide as a Word file |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

No build step, no server, no database, no tracking. Fonts load from Google Fonts; the PDF export loads jsPDF from cdnjs. All patient data in the simulator is synthetic, from [Apex Atlas](https://github.com/ParkerApex/apex-atlas) (Apache 2.0).

## Publish on GitHub Pages

1. Repository: https://github.com/VinceL25/CMSHTE-EHR-MVP (private until the Workgroup approves publication).
2. The site files are already on the `main` branch.
3. In the repository, open Settings > Pages. Under Build and deployment choose Deploy from a branch, branch `main`, folder `/ (root)`, and save.
4. After a minute the site is live at https://vincel25.github.io/CMSHTE-EHR-MVP/

## Use your own domain (optional)

1. In Settings > Pages, enter the domain under Custom domain (for example `www.example.org`) and save. GitHub adds a `CNAME` file.
2. At your domain registrar, add a `CNAME` record for `www` pointing to `<organization>.github.io`. For an apex domain, add `A` records for GitHub Pages as listed in GitHub's documentation.
3. When the certificate is issued, tick Enforce HTTPS.

## Updating the site

Edit `index.html` and commit. Use issues and pull requests for proposed changes, so the Workgroup has a public record of every revision.

## Before making the repository public

- Confirm the Workgroup has approved publication.
- Keep the "Proposed working draft" status visible until CMS confirms Section 3.0.
- Do not add the CMS logo without a CMS licence (see the CMS brand guide).
- Choose a licence for the content (for example CC BY 4.0) and add a `LICENSE` file.
