# ISBN batch verification for catalog agents

WRED Creative is preparing a free trial for book-feed importers. Submit up to 100 ISBNs in one JSON request. Results retain input order, identify bad checksums, and convert eligible ISBN-10 and ISBN-13 forms. A 979 ISBN has no ISBN-10 equivalent. The service does not verify a title, assignment or publisher registration.

**Status: prelaunch.** This repository is the public discovery catalog. The hosted endpoint and trial dates will appear here once verified. The 14-day trial clock has not started. No billing or payment details are required.

[Machine-readable service record](service-catalog.json)

Example input:

```json
{"identifiers":["0-306-40615-2","9791090636071"]}
```

The proposed trial allows up to three admitted batches per operator per UTC day, with a total of 100 batches across all operators. A future price being tested is $1 per 100 calls. There is no paid plan during this trial.

Please keep credentials, business records and book feeds out of public issues.

Independent operators can [register interest](https://github.com/Robert-Wred/wred-isbn-trial/issues/new?template=trial-interest.yml) before the endpoint opens. This public form asks only for workflow category, discovery source and expected frequency. Expressions of interest are counted separately from enrollments, requests and purchases.
