<!--
SPDX-FileCopyrightText: 2026 Marcel Scherello
SPDX-License-Identifier: AGPL-3.0-or-later
-->

# Smart Picker and report previews

Insert an Analytics report or panorama into Talk and other Nextcloud apps that support the Smart Picker. Choose a compact link or show report content directly inside the conversation or document.

> **Development preview:** These options are being developed for [pull request #582](https://github.com/Rello/analytics/pull/582). The screenshots show a development build on Nextcloud 34, including local refinements; they do not describe an already released version.

## Insert a report

1. Open the **Smart picker** from the host app's insert or attachment menu.
2. Choose **Analytics**.
3. Search for a report or panorama by name.
4. Select the result with the display mode you want. The same report can appear several times, with a different mode below its name.
5. Finish inserting or sending the content in the host app.

The picker currently searches your own reports and panoramas. You can also paste supported Analytics links manually; access permissions still apply.

<p align="center"><img src="smart-picker-report-modes.png" alt="Analytics Smart Picker showing Finance as Link, Chart and table, Chart only, and Table only" width="960"></p>

## Choose what to display

| Report configuration | Available choices |
| --- | --- |
| Chart only | Link, Chart only |
| Table only | Link, Table only |
| Chart and table | Link, Chart and table, Chart only, Table only |
| Panorama | Link, Content |

**Link** keeps the compact report card without embedding the chart or table. **Chart only** and **Table only** explicitly select that part of the report. For a report with both, **Chart and table** inserts its configured content using the `/content` URL.

A table-only report therefore offers **Table only**, not the generic **Content** option:

<p align="center"><img src="smart-picker-table-mode.png" alt="Table-only report offering Link and Table only in the original Analytics search dropdown" width="960"></p>

### The choice is stored in the link

These example paths illustrate the report modes. Replace the host and report ID with your own; normally the picker builds the URL for you.

| Mode | Example URL path |
| --- | --- |
| Link | `/apps/analytics/r/4` |
| Chart only | `/apps/analytics/r/4/chart` |
| Table only | `/apps/analytics/r/4/table` |
| Chart and table / configured content | `/apps/analytics/r/4/content` |

An inserted `/table` link remains table-only if the report is later changed to show both a chart and a table. Likewise, `/chart` stays chart-only. A `/content` link follows the report's configured visualization instead. If an explicitly selected part is no longer available, the preview falls back to a link card.

## What the preview shows

This existing Talk message embeds only the Finance chart, even though the report also has a table:

<p align="center"><img src="smart-picker-chart-preview.png" alt="Finance report rendered as a chart-only preview inside a Talk conversation" width="960"></p>

Table previews keep the pagination controls **below** the table. They show ten rows per page, without the search field or the page-length dropdown above the table.

Panoramas use `/apps/analytics/pa/7` for a link and `/apps/analytics/pa/7/content` for content. The content preview renders the **first panorama page**; open the panorama to explore its other pages. There are no separate chart-only or table-only choices for a panorama.

Previews load report content rather than inserting a static screenshot. Do not treat them as a frozen export or assume continuous live refresh.

## Sharing and permissions

**Inserting a link does not share the report.** Posting it in a Talk conversation does not automatically give every participant permission to view it.

Share the report or panorama with the intended recipients using Analytics' [Sharing](Sharing) controls first. Each viewer needs access to the underlying content. A viewer without access may see an unavailable preview or a link instead of the report data. Inserting a Smart Picker link does not create a public sharing token.

Public minimal-chart iframe embedding is a separate feature; see [Sharing and embedding](Sharing).

## If only a link appears

- Check that you selected a content mode: an unsuffixed report URL intentionally stays a link card.
- Where the host app offers preview options, enable **Show link preview**.
- Check that link previews are enabled on the server and that the viewer can open the report.
- After updating Analytics, reload the host app to load the updated preview assets.

See also [Reports and datasets](Reports-and-datasets) and [Panoramas and Dashboard](Panoramas-and-dashboard).
