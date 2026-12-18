## HEART measurement guide

The [measurement plan](https://github.com/FRESHxJZ/garagelink/blob/main/docs/METRICS.md) defines the 16 metrics. For each result, record the build, dates, data source, numerator and denominator. Use the same reporting window when comparing versions.

| Goal | Signal | Measures and sources |
| --- | --- | --- |
| Happiness | Buyers recommend the app and describe a useful experience. | Calculate Net Promoter Score from valid survey ratings and group written reviews by theme. |
| Engagement | Visitors interact with searches and provide feedback. | Count survey submissions, measure engagement time and compare result clicks with searches that displayed results. Keep chatbot activity separate from user messages. |
| Adoption | Visitors install the app and register. | Compare store acquisitions with listing visitors, then compare signups with first opens. |
| Retention | Users return after their first visit. | Track seven-day return rate and daily active users. Count Community visitors only if that screen has a distinct event. |
| Task success | Buyers find parts and sellers manage inventory. | Compare task reviews, seller ratings, confirmed sales, discovery channels, posts and new listings. |

### Interpreting results

- For NPS, subtract the percentage of detractors (0–6) from the percentage of promoters (9–10). Include passive ratings (7–8) in the denominator. Keep the beta survey and in-app samples separate.
- Count a new listing once by document ID and creation date. Edits do not create additional listings. A Sold status alone cannot establish that a payment cleared.
- Report unavailable measures explicitly. A missing event or collection does not mean nobody used a feature.

[Experiment plans](https://github.com/FRESHxJZ/garagelink/blob/main/docs/ABTEST.md) · [Database fields](https://github.com/FRESHxJZ/garagelink/wiki/D.-Database-Schema)