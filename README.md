<div align="center">
  <img src="assets/social-preview.png" alt="MediaJel Engineering Notes — implementation patterns and lessons" width="100%" />

  <p>
    <a href="https://mediajel.github.io/med-relations/"><img src="https://img.shields.io/badge/📖_Read_Engineering_Notes-2563eb?style=flat-square" alt="Read Engineering Notes" /></a>
    <a href="https://github.com/MediaJel/med-relations/actions/workflows/pages.yml"><img src="https://github.com/MediaJel/med-relations/actions/workflows/pages.yml/badge.svg" alt="GitHub Pages deployment" /></a>
    <a href="https://github.com/MediaJel"><img src="https://img.shields.io/badge/Built_by-MediaJel_Engineering-111827?style=flat-square" alt="Built by MediaJel Engineering" /></a>
  </p>

  <p><strong>Real systems. Practical architecture. Lessons from the people building them.</strong><br />
  The public engineering journal for MediaJel's advertising infrastructure, data pipelines, developer tools, and delivery practice.</p>

  <p>
    <a href="https://mediajel.github.io/med-relations/">🌐 Visit the journal</a> ·
    <a href="https://mediajel.github.io/med-relations/#section-notes">📝 Latest technical notes</a> ·
    <a href="https://mediajel.github.io/med-relations/#section-releases">🚢 Release notes</a>
  </p>
</div>

---

## ✨ Inside the journal

<table>
  <tr>
    <td width="25%"><strong>📝 Engineering Notes</strong><br />Technical deep dives, implementation patterns, and lessons learned.</td>
    <td width="25%"><strong>📈 Team Delivery</strong><br />Aggregate outcomes and engineering highlights, published weekly.</td>
    <td width="25%"><strong>🏆 Achievements</strong><br />Team milestones and shipped improvements based on closed tickets.</td>
    <td width="25%"><strong>🚢 Release Notes</strong><br />Versioned production changes, newest first.</td>
  </tr>
</table>

## 🗞️ Explore the live site

<a href="https://mediajel.github.io/med-relations/">
  <img src="assets/engineering-notes-home.png" alt="MediaJel Engineering Notes website featuring technical articles and release reports" width="100%" />
</a>

<p align="center"><strong><a href="https://mediajel.github.io/med-relations/">Read the latest from MediaJel Engineering →</a></strong></p>

Featured: **[White-Label Reporting in Five Minutes: Introducing Reporting Widgets](https://mediajel.github.io/med-relations/#section-notes)** — the architecture, data contract, and thinking behind our newest open-source project.

## 🗂️ Report folders

| Folder | Content | Cadence |
|---|---|---|
| `reports/notes/` | 📝 Technical deep dives, implementation patterns, and lessons learned | Per article |
| `reports/performance/` | 📈 Aggregate team delivery summaries and engineering highlights | Weekly |
| `reports/achievements/` | 🏆 Team achievements based on closed tickets | Weekly |
| `reports/releases/` | 🚢 Release notes for each production deployment | Per release |

## 🏷️ File naming convention

```text
reports/notes/YYYY-MM-DD-slug.md       # e.g. 2026-12-15-snowplow-micro-training.md
reports/performance/YYYY-WNN.md        # e.g. 2026-W21.md
reports/achievements/YYYY-WNN.md
reports/releases/vX.Y.Z.md             # e.g. v1.4.0.md
```

## ⚙️ How publishing works

```text
Markdown report → GitHub Actions → Static site build → GitHub Pages
```

1. A Paperclip agent commits a new Markdown file to the appropriate `reports/` subfolder.
2. GitHub Actions detects the push and runs `npm run build`, which converts every Markdown file into a single `dist/index.html`.
3. The built site is deployed to GitHub Pages automatically.

## 🌍 Public content guidelines

- 📊 Report aggregate team outcomes instead of individual rankings or performance metrics.
- 🧭 Use engineering themes and outcomes instead of private ticket links or internal project references.
- 🔒 Remove customer names, campaign identifiers, credentials, production topology, and partner-confidential details.
- 🧪 Use synthetic or anonymized examples and data.
- 🛡️ Discuss security remediations only after deployment, without reusable exploitation details.
- 🔗 Link to public repositories and documentation where readers can learn more.

## 💻 Local development

```bash
npm install
npm run build
open dist/index.html
```

## 🤖 Agents

| Agent | Schedule | Trigger |
|---|---|---|
| `DevPerformanceAgent` | Mondays 09:00 UTC | Routine (cron) |
| `AchievementsAgent` | Mondays 09:00 UTC | Routine (cron) |
| `ReleaseNotesAgent` | On demand | API call (deployment PR number) |

See [`docs/routine-schemas.md`](docs/routine-schemas.md) for Paperclip routine configuration and [`docs/trigger-payload.md`](docs/trigger-payload.md) for the ReleaseNotesAgent trigger spec.

## 🔗 Explore more

- **Live journal:** https://mediajel.github.io/med-relations/
- **For agencies and channel partners:** [Explore the MediaJel partner platform](https://mediajel.github.io/channel-partner-landing/)
- **Open-source projects:** [Universal Tracker](https://github.com/MediaJel/mediajel-tracker) · [Reporting Widgets](https://github.com/MediaJel/ad-reporting-widgets) · [AI PR Review](https://github.com/MediaJel/ai-pr-review)
- **Engineering team:** https://github.com/MediaJel
