# Gold Spike AI structured data examples

[Gold Spike AI](https://goldspike.us/) maintains these JSON-LD examples for a service business and an article. The business, URLs and people are fictional. Replace the sample facts and omit fields you cannot verify.

## Examples

- [Organization for a service business](professional-service.json)
- [Article With FAQ and Breadcrumb Schema](article-faq-breadcrumb.json)

Use a [specific local business type](https://developers.google.com/search/docs/appearance/structured-data/local-business) if you publish a real location and its address. The [Organization example](https://developers.google.com/search/docs/appearance/structured-data/organization) shows the publisher. Add `sameAs` links only for confirmed profiles.

Google [retired FAQ rich results](https://developers.google.com/search/updates#removing-faq-rich-result) in 2026. The FAQ example describes questions and answers that a reader can see.

## Checks

- Schema must match visible page content.
- Do not add fake social profiles, fake reviews, fake ratings, or fake locations.
- Keep founder/person schema separate from agency/company schema unless the relationship is explicit.
