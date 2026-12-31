# QA Playwright Framework (`qa-pw-framework`)

End-to-end automated testing framework built with **Playwright (TypeScript)** targeting a demo e-commerce web application (`app/`). The suite validates functional flows, REST APIs, responsive mobile viewports, accessibility, performance under load, and basic access-control security (IDOR)-with automated CI/CD execution via **GitHub Actions**.

## Key Features
- **Cross-Browser & Responsive Web Testing:** Runs across Chromium, Firefox, WebKit, and a simulated Pixel 7 mobile viewport (layout, touch, and user-agent checks).
- **CI/CD Integration:** Automated runs on every push/pull request and scheduled nightly cross-browser pipelines with HTML reports and run summaries.
- **Accessibility Testing:** Integrated `axe` checks and keyboard navigation assertions to catch common WCAG issues.
- **Security & Exploratory Checks:** Dedicated exploratory tests including customer order privacy validation (IDOR / Broken Access Control).
- **API Performance Testing:** Built-in load testing script (`perf/load.mjs`) and `k6` alternative (`perf/search.k6.js`) to simulate concurrent search traffic.

---

## Setup & Installation

**Prerequisites:** Node.js 22+ and Git.

```bash
npm install
cp .env.example .env   # Windows: copy .env.example .env
# Add SHOP_PASSWORD inside .env
npm test
