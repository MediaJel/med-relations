# MED Relations

![MediaJel Engineering Notes — implementation patterns and lessons](assets/social-preview.png)

Automated team delivery summaries, achievements, and release notes — deployed as a static site on GitHub Pages.

## Report folders

| Folder | Content | Cadence |
|---|---|---|
| `reports/notes/` | Technical deep dives, implementation patterns, and lessons learned | Per article |
| `reports/performance/` | Aggregate team delivery summaries and engineering highlights | Weekly |
| `reports/achievements/` | Team achievements based on closed tickets | Weekly |
| `reports/releases/` | Release notes for each production deployment | Per release |

## File naming convention

```
reports/notes/YYYY-MM-DD-slug.md       # e.g. 2026-12-15-snowplow-micro-training.md
reports/performance/YYYY-WNN.md        # e.g. 2026-W21.md
reports/achievements/YYYY-WNN.md
reports/releases/vX.Y.Z.md             # e.g. v1.4.0.md
```

## How it works

1. A Paperclip agent commits a new Markdown file to the appropriate `reports/` subfolder.
2. GitHub Actions detects the push and runs `npm run build`, which converts every Markdown file into a single `dist/index.html`.
3. The built site is deployed to GitHub Pages automatically.

## Public content guidelines

- Report aggregate team outcomes instead of individual rankings or performance metrics.
- Use engineering themes and outcomes instead of private ticket links or internal project references.
- Remove customer names, campaign identifiers, credentials, production topology, and partner-confidential details.
- Use synthetic or anonymized examples and data.
- Discuss security remediations only after deployment, without reusable exploitation details.
- Link to public repositories and documentation where readers can learn more.

## Local development

```bash
npm install
npm run build
open dist/index.html
```

## Agents

| Agent | Schedule | Trigger |
|---|---|---|
| `DevPerformanceAgent` | Mondays 09:00 UTC | Routine (cron) |
| `AchievementsAgent` | Mondays 09:00 UTC | Routine (cron) |
| `ReleaseNotesAgent` | On demand | API call (deployment PR number) |

See `docs/routine-schemas.md` for Paperclip routine configuration and `docs/trigger-payload.md` for the ReleaseNotesAgent trigger spec.

## Links

- **Repo:** https://github.com/MediaJel/med-relations
- **Live site:** https://mediajel.github.io/med-relations/
