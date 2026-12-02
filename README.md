# Tynaro Legal & Support

Static HTML and local CSS for Tynaro's public legal and support pages. The site itself uses no JavaScript, cookies, analytics, trackers, external fonts, CDNs, or build system. It is a GitHub Pages project site; links are relative so they work under `/tynaro-legal/`.

## Files and published URLs

| File | Published URL |
| --- | --- |
| `index.html` | https://lilm00nly.github.io/tynaro-legal/ |
| `privacy-policy/index.html` | https://lilm00nly.github.io/tynaro-legal/privacy-policy/ |
| `terms/index.html` | https://lilm00nly.github.io/tynaro-legal/terms/ |
| `support/index.html` | https://lilm00nly.github.io/tynaro-legal/support/ |
| `styles.css` | Shared local stylesheet |
| `assets/tynaro-mark.png` | Local header and homepage logo |
| `assets/favicon-32.png` | Browser favicon |
| `assets/apple-touch-icon.png` | Apple touch icon |

The new and revised pages will be public at these URLs only after the owner reviews, commits, and deploys them. The existing privacy URL is retained.

Brand assets are resized copies of the authentic Flutter app assets: `assets/brand/tynaro_mark.png` for the site mark, and `assets/brand/source/tynaro_icon_light_1254.png` for the favicon and Apple touch icon. The source files remain in the separate Flutter repository. The official public Tynaro contact is `tynaroapp@icloud.com`.

## Preview and deployment

From the repository root, run `python3 -m http.server 8000` and open `http://localhost:8000/`. Check all four pages at desktop and 320px mobile widths, zoom text, tab through the navigation, and follow all links. GitHub Pages is expected to publish from the `main` branch repository root. No build step is needed. Do not change Pages settings or publish before owner review.

To verify local paths, follow the overview, privacy, terms, and support links from each page, including footer links. Nested pages must use `../styles.css` and `../`-relative navigation; the homepage uses `styles.css` and root-relative-to-repository paths such as `privacy-policy/`. Use `git diff --check` before committing. Check official external links separately.

## Policy maintenance

Keep public text aligned with the actual shipped build, the in-app privacy information, subscription purchase screen, and App Store Connect App Privacy answers. Update the revision date when changing a policy. Review vendor privacy documents and legal requirements before publication.

- **AdMob or rewarded ads:** update advertising, data sharing, identifiers, consent choices, terms for temporary rewards, support help, and App Store privacy answers *before* ad requests are enabled. Verify regional consent/CMP and App Tracking Transparency requirements for the actual implementation. Current pages say AdMob is not integrated.
- **Firebase collection enabled:** update the Analytics/Crashlytics section for actual event and diagnostic data, purposes, retention, consent controls, and App Store privacy answers before enabling either collection flag. The app's current iOS defaults disable both.
- **Accounts or cloud sync introduced:** update local storage, deletion, rights, security, international processing, and backup descriptions, plus support instructions and App Store privacy answers.
- **Subscription changes:** update products, renewal wording, paywall, and support instructions if Apple or RevenueCat behavior changes. Prices belong on the live purchase screen, not in static terms.

## Owner pre-release review

- Confirm the legal operator's name, address or other legally required contact details, and any jurisdiction-specific notices with counsel. No company identity or governing law is invented here.
- Confirm Apple Standard EULA is the chosen app license in App Store Connect; if a custom EULA is supplied, revise the Terms reference.
- Verify Monthly and Yearly product names, cancellation/restore flow, paywall pricing, and any future trial against the actual App Store listing and signed release build.
- Verify Firebase collection flags in the release build and reconcile the Privacy Policy, in-app text, and App Store App Privacy answers. Do the same before enabling AdMob.
- Confirm the support email is monitored and that support/data requests have an operational process.
- Check the GitHub Pages URL, all internal and external links, mobile layout, text zoom, keyboard focus, and final publication date.

This repository contains a drafting implementation for owner review; it is not a legal certification.
