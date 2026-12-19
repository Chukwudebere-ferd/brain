# Brain

**Lightweight real-time analytics infrastructure for the web.**

Brain is an analytics platform that collects, processes, and presents website activity data for developers and product teams. A small JavaScript SDK installed on a website sends events to Brain, which turns them into visitor, session, geographic, and live-traffic insights.

> **Status:** Early development. This repository currently contains project documentation; the SDK, ingestion service, and dashboards have not been released yet.

## Overview

Understanding how visitors use a website is essential for improving content, product decisions, and growth. Building that visibility from scratch requires a client-side tracking component, an event-ingestion pipeline, storage and processing, and a reporting interface.

Brain addresses this by providing that stack as a single platform. Developers add the SDK to their site, generate page-view and custom events, and use Brain to analyse activity as it happens — demonstrating event ingestion, data processing, and analytics in one system.

## How it works

1. **Instrument:** a lightweight JavaScript SDK is installed on a website.
2. **Collect and ingest:** the SDK captures page views and custom events and sends them to the Brain platform.
3. **Process:** incoming events are processed into visitor and session activity.
4. **Analyse:** activity is presented through dashboards and filtered views, including a live visitor count.

## Planned capabilities

| Capability | Description |
| --- | --- |
| Page views | Recording of page loads as the core traffic signal for a website. |
| Custom events | Application-defined events for meaningful actions on a site, such as sign-ups, purchases, or interactions. |
| Visitor analytics | Aggregated views of visitors and their activity over time. |
| Session tracking | Grouping a visitor's activity into sessions so behaviour can be understood as visits rather than isolated events. |
| Live visitor count | A near-real-time view of visitors currently active on a website. |
| Geographic analytics | A geographic breakdown of visitors, showing where traffic originates. |
| Custom dashboards | Configurable reporting views for presenting the metrics a site owner or product team cares about. |
| Event filtering | Filtering collected events and reports by criteria such as event type, page, or time period. |

## Intended audience

Brain is being designed for:

- Website owners who need visitor and traffic insight without building an analytics stack themselves.
- Product and growth teams who need timely visibility into how people use their sites.
- Developers who need a lightweight analytics component, or a working demonstration of event ingestion, processing, and reporting.

## Design principles

- **Lightweight by design:** the client-side component should add minimal overhead to the websites it instruments.
- **Real-time oriented:** insights, including the live visitor count, are designed to reflect activity as it occurs rather than only through delayed reports.
- **Developer experience:** event collection should be simple to integrate, and custom events should let applications describe the actions that matter to them.
- **Analysable by default:** collected events should be immediately usable through dashboards and filters, not left as raw, unprocessed data.

## Roadmap

- [ ] JavaScript SDK for website instrumentation
- [ ] Event ingestion and processing pipeline
- [ ] Page-view and custom-event collection
- [ ] Visitor analytics and session tracking
- [ ] Live visitor count
- [ ] Geographic analytics
- [ ] Custom dashboards and event filtering
- [ ] Integration documentation and examples

## License

To be announced.
