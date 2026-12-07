---
title: "GA4 Setup & Event Tracking"
date: 2026-12-07
tags:
  - analytics
  - ga4
---

# GA4 Setup & Event Tracking

Google Analytics 4 (GA4) uses an event-based data model rather than session-based hit tracking, allowing marketers to measure micro-interactions and conversions consistently across websites and apps.

## Core Event Categories in GA4

1. **Automatically Collected Events:** Basic interactions such as `page_view`, `first_visit`, and `session_start`.
2. **Enhanced Measurement Events:** Scroll depth (`90%`), outbound link clicks, site search, and file downloads enabled without custom code.
3. **Recommended & Custom Key Events:** High-value actions marked as conversions—such as `generate_lead`, `sign_up`, or `purchase` from [[paid-advertising/ppc-search-campaigns|PPC Search Campaigns]].

> **Key Takeaway:** Standardize UTM naming conventions (`utm_source`, `utm_medium`, `utm_campaign`) in lowercase across all [[email-marketing/automated-drip-sequences|Automated Drip Sequences]] and [[social-media/social-media-metrics|Social Media Metrics & Analytics]] so traffic never fragments into `(other)` or `Unassigned`.

## Related Pages

* [[analytics-data/conversion-funnels-attribution|Conversion Funnels & Attribution]]
* [[analytics-data/kpi-dashboards-reporting|KPI Dashboards & Reporting]]
* [[references|References]]
