# Microsoft 365 Administrator Training Hub

A responsive, static training-notes website for Microsoft 365 administration. It is intentionally a **separate repository** from the dedicated Intune deep-dive website.

## What's included

- `index.html` — complete searchable training website
- `assets/hero-banner.png` — course cover artwork
- `assets/favicon.svg` — site icon
- `.nojekyll` — GitHub Pages helper

## Topics

1. Cloud fundamentals: private/public/hybrid, on-premises, IaaS, PaaS and SaaS
2. Microsoft 365 plans and licensing
3. Users, groups and administrative roles
4. Microsoft 365 Admin Center
5. Microsoft Entra admin center
6. Exchange Online and message trace
7. SharePoint Admin Center and OneDrive
8. Teams Admin Center
9. Intune overview (the detailed Intune course remains in its own repository)
10. Microsoft Defender and Purview
11. Training delivery plan
12. Knowledge checks and real-world scenarios

## Publish with GitHub Pages

1. Create a **new repository** on GitHub, for example `m365-admin-training-hub`.
2. Choose Public if you want anyone to view the notes.
3. Upload the files and folders from this ZIP. Make sure `index.html` is in the repository root.
4. Open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch `main` and folder `/ (root)`, then Save.
7. Wait for GitHub Pages to publish. The public URL will appear in the Pages settings.

## Update the notes

Edit `index.html` to update text, links or examples. Replace `assets/hero-banner.png` to change the cover image.

## Safety note

Use a dedicated lab tenant for practical demonstrations. Do not test account deletion, mail-flow changes, Conditional Access, device wipes or production policies in a live company tenant. Feature availability and portal navigation can change; verify current Microsoft documentation and tenant licensing before implementation.

## Content scope

This site is based on the supplied Microsoft 365 administrator training notes and webinar trainer guide. Intune is intentionally kept at overview level to avoid duplicating the separate Intune-focused website.
