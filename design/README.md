# Design assets (PORT-77, wave 2)

Design source for the rebuilt Bulky front end (PORT-31 shells, PORT-32 storefront, PORT-33 admin, PORT-34 demo mode). Not deployed and not part of the Angular build; the app copies what it needs.
Spec: Paca Docs › 04 Design › Wave 2 › **UX Spec — App Kit** (shell + components) and **UX Spec — Bulky**.

| Path | What |
|---|---|
| `tokens.json` → `tokens.css` | App-kit tokens, light/dark (built on the wave-1 portfolio tokens, PORT-49). Copy `tokens.css` to `src/styles/tokens.css`. |
| `tools/build-tokens.mjs` | Generates the CSS and checks WCAG contrast: `node design/tools/build-tokens.mjs tokens.json --check` (Node ≥ 18, no dependencies). Copied unchanged from `tamer196.github.io/design/tools/`. |
| `prototype/index.html` | List of screens. Storefront layout: catalogue, book details, cart, checkout, order placed, my orders, order details, sign in (demo accounts), register, access denied. Admin layout (`prototype/admin/`): orders, order status flow, products, product form with cover upload, categories, companies, users and roles. |
| `prototype/assets/app.css` | Reference CSS for the shell and every component. Port it into the app's component styles; it uses only the token variables. |
| `prototype/assets/app.js`, `theme-init.js` | Prototype behaviour only (theme, navigation rail/drawer, dialogs, toasts, validation, quantity stepper, demo-account fill). The app uses Angular CDK / `@angular/aria` instead. |
| `prototype/assets/icons.svg` | Original icons drawn for this project (24 grid, stroke 2). Nothing to credit. |

View locally (static, no build):
`docker run --rm -p 4500:8080 -v "$PWD/design:/usr/share/nginx/html:ro" nginxinc/nginx-unprivileged:1.30.6-alpine3.24` → http://localhost:4500/prototype/

The dashed "Prototype" bar on a page switches states (loading, empty, error, not found); it is not part of the UI. The amber pill bottom-right only marks the demo badge placement (`placement="bottom-end"`, PORT-34).

Fonts: Inter and Space Grotesk (SIL OFL 1.1, from Fontsource), self-hosted in `prototype/fonts/` with their licences. Book titles, authors, prices, companies and people are invented (NFR-LEGAL-3); covers are CSS title cards. Demo account passwords are placeholders; PORT-34 sets the real demo credentials.
