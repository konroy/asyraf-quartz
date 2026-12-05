# 01 – Apps, Programming Model, Modular Programming

## App types
- **Web App** – runs in browser, responsive layout (you design it; not automatic).
- **Mobile App** (phone/tablet) – native Android/iOS, or PWA. Dedicated mobile UI patterns.
- **Library** – reusable UI + logic; lives independently, can't run on its own, no screens as entry point.
- Reactive apps: React under the hood, single-page, async data requests, screen logic compiled to JS, HTML generated from JS (client-side).

## Web vs Mobile
| | Web | Mobile |
|---|---|---|
| Reuse | common logic for all devices/screen sizes | common logic for native platforms + PWA |
| Audience | any browser, no install | Android/iOS (PWA = any supported browser) |
| Hardware | HTML5-supported only | GPS, camera, Touch/Face ID, etc. |
| Offline | **No** | **Yes** (native: local storage; PWA: browser storage) |
| Updates | automatic on page refresh | native can auto-update; PWA updates on new version |
| Distribution | share a link | app stores / in-house; PWA from website, add to home screen |
| Performance | roughly same – same tech stack | |

## Modular programming
- Encapsulate one functional aspect per app; split into independent, replaceable pieces.
- App types: Web, Tablet, Phone, Library.
- **Producer** = shares elements; **Consumer** = uses them. An app can be **both** at once.
