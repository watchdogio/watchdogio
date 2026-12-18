[![Watchdog.io — Live analytics. Data you own.](./watchdog.svg)](https://watchdog.io/)

<p align="center">
  <strong><a href="https://app.watchdog.io/demo/all">Explore the live demo</a></strong>
  &nbsp; · &nbsp;
  <a href="https://watchdog.io/docs">Quickstart</a>
  &nbsp; · &nbsp;
  <a href="https://github.com/watchdogio/watchdog#tracking-clients">20 integrations</a>
  &nbsp; · &nbsp;
  <a href="https://watchdog.io/docs/mcp">MCP</a>
</p>

**Watchdog shows you what’s happening on your website or app right now.** Spot a traffic spike, see where visitors came from, and follow signups as they happen. Your history goes into your own private S3-compatible bucket as Parquet events and JSON summaries.

### What are you building?

- **A website** · Add the [browser tracker](https://watchdog.io/docs/tracker) or serve it from your own domain with the [first-party proxy](https://github.com/watchdogio/watchdog-proxy).
- **A mobile app** · Track screens and actions with [Swift](https://github.com/watchdogio/watchdog-ios), [Kotlin](https://github.com/watchdogio/watchdog-android), or [Flutter](https://github.com/watchdogio/watchdog-dart).
- **A custom dashboard** · Read the [bucket specification](https://github.com/watchdogio/watchdog-bucket-spec/blob/main/SPEC.md) and run the [local viewer](https://github.com/watchdogio/watchdog-bucket-spec).

### Try a query on 10,000 pageviews

Download the [sample Parquet file](https://watchdog.io/blog/assets/events-10000-3890273c50ce.parquet) as `example.parquet`. Run this in DuckDB from the same folder to find the three most popular paths.

```sql
SELECT page, count(*) AS views
FROM 'example.parquet'
WHERE event = 'pageview'
GROUP BY page
ORDER BY views DESC
LIMIT 3;
```

The top path has **1,302 views**. The sample uses synthetic traffic and the same file format Watchdog writes to your bucket.

[Browse all projects](https://github.com/watchdogio/watchdog) · [Use the CLI](https://watchdog.io/docs/cli) · [Query the reporting API](https://watchdog.io/docs/api)
