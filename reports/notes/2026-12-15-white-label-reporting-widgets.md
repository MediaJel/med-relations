# White-Label Reporting in Five Minutes: Introducing Reporting Widgets

Agencies should not have to build a new analytics frontend for every client. They need reporting that matches their brand, works with their data, and can be embedded in the tools they already operate.

Today we are releasing **[MediaJel Reporting Widgets](https://github.com/MediaJel/ad-reporting-widgets)** as an Apache-2.0 open-source package. It includes three production-inspired reporting components, a typed data-provider interface, six themes, responsive layouts, and printable reports.

**[Try the live agency demo](https://mediajel.github.io/ad-reporting-widgets/)** or **[watch the recorded walkthrough](assets/demo.webm)**.

![MediaJel Reporting Widgets social preview](assets/reporting-widgets-social-preview.png)

## What is included

- **KPI scorecards** for spend, impressions, conversions, attributed revenue, and ROAS, with previous-period comparisons.
- **Performance charts** for daily spend, impressions, conversions, revenue, or ROAS.
- **Breakdown tables** for campaign, publisher, creative, or placement performance, with sorting and pagination.

The package supports React and plain HTML through Web Components. It includes loading, error, and empty states, responsive layouts, print styling, and a complete synthetic agency with three fictional clients.

## One typed data provider

The widgets do not require MediaJel services. Any API can supply data by implementing `ReportDataProvider`:

```ts
interface ReportDataProvider {
  getKpis(query: ReportQuery): Promise<Kpi[]>
  getPerformance(query: ReportQuery): Promise<TimePoint[]>
  getBreakdown(query: ReportQuery, dimension: BreakdownDimension): Promise<BreakdownRow[]>
}
```

This gives agencies a small integration surface. They can use their own reporting API, while the package handles rendering, theming, state management, sorting, pagination, and print output.

The bundled demo provider uses deterministic synthetic data. It lets developers evaluate all three widgets, switch between clients and themes, test loading and error states, and inspect embed code without credentials.

## From embed to client-ready report

The reporting flow is intentionally simple:

```text
Agency reporting API
        ↓
Typed data provider
        ↓
Normalized reporting data
        ↓
React and Web Component widgets
        ↓
Client-branded dashboards and print-ready reports
```

Agency developers can start with the demo provider, then replace it with an API-backed provider. Named providers can also be registered for plain-HTML embeds.

## Built for real agency evaluation

The demo includes:

- Client and theme switching
- Date-range and metric controls
- Campaign, publisher, creative, and placement breakdowns
- Sorting and pagination
- Loading, error, and empty states
- Printable client reports
- Copyable Web Component embed code

![An agency dashboard built with reporting widgets](assets/demo-dashboard.png)

## Engineering boundaries

The public package is self-contained and uses no production services, customer records, private repository history, or credentials. Hosted MediaJel supplies managed connectors, production attribution, multi-tenant permissions, and white-label client reporting.

That separation lets agencies evaluate the frontend independently and adopt hosted data capabilities when they are ready.

## Try it

- **[Live demo](https://mediajel.github.io/ad-reporting-widgets/)**
- **[Repository and quickstart](https://github.com/MediaJel/ad-reporting-widgets)**
- **[Data-provider guide](https://github.com/MediaJel/ad-reporting-widgets/blob/main/docs/data-provider.md)**
- **[Recorded walkthrough](assets/demo.webm)**

The package includes 15 unit and rendering tests, production build checks, and browser validation for client controls, pagination, failure states, mobile layout, and print output. The live demo is deployed through GitHub Pages.
