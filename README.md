<p>
  <a href="https://withone.ai/knowledge">
    <img src="https://raw.githubusercontent.com/withoneai/app-icons/main/assets/banner.svg" alt="One App Icons. SVG logos for every platform on One." width="100%">
  </a>
</p>

<h3 align="center">One App Icons</h3>

<p align="center">
  <a href="https://withone.ai/knowledge"><strong>Platforms</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://www.withone.ai/docs/api-reference/connectors/list_connectors"><strong>List Connectors API</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://withone.ai/docs"><strong>Docs</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://withone.ai"><strong>Website</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://app.withone.ai"><strong>Dashboard</strong></a>
</p>

<p align="center">
  <a href="https://withone.ai/knowledge"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fapi.withone.ai%2Fopen%2Fcount%2Fplatforms&color=447D5D&labelColor=132A21&style=flat-square" alt="platforms"></a>
</p>

The logo of every platform on [One](https://withone.ai), one SVG each. These are the files One's dashboard, docs and website show, served from One's&nbsp;CDN.

## Use a logo

Every logo has a URL on the&nbsp;CDN.

```
https://assets.withone.ai/connectors/<name>.svg
```

```html
<img src="https://assets.withone.ai/connectors/hubspot.svg" alt="HubSpot" width="32" height="32">
```

| | Platform | File |
| --- | --- | --- |
| <img src="https://assets.withone.ai/connectors/gmail.svg" alt="" width="24" height="24"> | Gmail | `logos/gmail.svg` |
| <img src="https://assets.withone.ai/connectors/slack.svg" alt="" width="24" height="24"> | Slack | `logos/slack.svg` |
| <img src="https://assets.withone.ai/connectors/google-calendar.svg" alt="" width="24" height="24"> | Google Calendar | `logos/google-calendar.svg` |
| <img src="https://assets.withone.ai/connectors/hubspot.svg" alt="" width="24" height="24"> | HubSpot | `logos/hubspot.svg` |

## Find a platform's logo

The [List Connectors](https://www.withone.ai/docs/api-reference/connectors/list_connectors) endpoint returns every platform on One with its logo's URL in `image`. It needs no&nbsp;key.

```bash
curl "https://api.withone.ai/v1/available-connectors?platform=hubspot"
```

```json
{
  "rows": [
    {
      "name": "HubSpot",
      "platform": "hubspot",
      "image": "https://assets.withone.ai/connectors/hubspot.svg"
    }
  ]
}
```

Use `image` rather than building the URL from `platform`. Most logos are named after their platform, but some are shared. The eight Abstract APIs, such as `abstract-email-reputation`, all use&nbsp;`abstract.svg`.

## Add or update a logo

1. Add the SVG to `logos/`, named after the platform in lowercase with hyphens, as in&nbsp;`google-calendar.svg`.
2. Match the files already here. Each is a square badge, the platform's mark on a light round ground. Use vector paths where you&nbsp;can.
3. Open a pull&nbsp;request.

When it merges to `main`, a workflow uploads the changed logos to the CDN. The upload sets a one-day cache, so a changed logo can take up to a day to show&nbsp;everywhere.

## License

Copyright &copy; [One](https://withone.ai). All rights&nbsp;reserved.
