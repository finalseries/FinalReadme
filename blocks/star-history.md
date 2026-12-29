# star-history

## variant: light-dark

````markdown
<!-- block:star-history · light and dark chart -->
## Star History

<a href="https://www.star-history.com/?repos={{owner}}%2F{{repo}}&type=date&legend=top-left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos={{owner}}/{{repo}}&type=date&theme=dark&legend=top-left">
    <img src="https://api.star-history.com/chart?repos={{owner}}/{{repo}}&type=date&legend=top-left" alt="Star history chart of {{owner}}/{{repo}}" width="800">
  </picture>
</a>
````

Live third-party service (Star History); counts as one live widget. Requests without a token can answer 403: docs/RENDERING.md, "Third-party hosts".
If that happens, the owner generates the embed on star-history.com and copies its `&sealed_token=` value into both image URLs. Never invent one.

## variant: single-image

````markdown
<!-- block:star-history · single image -->
## Star History

[![Star history chart of {{owner}}/{{repo}}][star-history-chart]][star-history-url]

[star-history-chart]: https://api.star-history.com/chart?repos={{owner}}/{{repo}}&type=date&legend=top-left
[star-history-url]: https://www.star-history.com/?repos={{owner}}%2F{{repo}}&type=date&legend=top-left
````

The same chart as a Markdown image, on a white background in both themes. The token note of the first variant applies.
