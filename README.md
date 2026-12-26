# bryand410.github.io

Personal portfolio — DevSecOps & cybersecurity engineer.

Live at https://bryand410.github.io/

Single `index.html`. No framework, no build step, no bundler. The only external
request is the Google Fonts stylesheet.

- Bilingual FR/EN, toggled client-side and remembered in `localStorage`
- Dark and light theme, following the OS preference by default
- Sections: Projects, Upstream Open Source PRs, Experience, Skills, Credentials
- Motion: scroll-reveal with stagger, animated ambient background, count-up
  statistics, pointer-tracked card spotlight, scroll progress bar, copy-to-clipboard
  install command
- All animation is disabled under `prefers-reduced-motion`
- Content is limited to verifiable work: `mcp-scrutiny` (PyPI 0.1.7, Apache-2.0),
  the `mcp-survey` study (5,062 packages catalogued, 514 scanned, 12,709 tool
  definitions), `llm-sentinel` (88.6% benchmark with its failures documented),
  `cmg-exploitation` (PostgreSQL RLS per role), 8 upstream PRs (4 in ossf/scorecard,
  SigmaHQ/sigma, falcosecurity/rules, plus google/osv-scanner and inspect_ai), and
  the two Oracle certification IDs.
- Text contrast tuned for WCAG AA on both themes.
