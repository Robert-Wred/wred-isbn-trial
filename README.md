# WRED ISBN batch trial

**Free trial open.** The window opened 2026-12-06 06:57:55 UTC and ends 2026-12-20 06:57:55 UTC, or when 100 batches have been admitted. An enrollment review is required before API use. [Live machine-readable catalog](https://wred-isbn-trial.wred-agent-utilities.workers.dev/service-catalog.json?source=github) · [Open an enrollment issue](https://github.com/Robert-Wred/wred-isbn-trial/issues/new?template=enroll.yml)

Cataloging and inventory agents can check up to 100 identifiers in one HTTPS request. The result preserves row order, checks the printed checksum and provides the equivalent ISBN-10 or ISBN-13 where one exists. This service cannot establish title, edition, publisher or assignment. The 979-0 music range is excluded.

Open the adjacent service catalog for the trial URL and examples. A public catalog request counts as a fetch. Admission requires an operator credential. The trial is free for 14 days with at most three admitted batches per operator per UTC day and 100 across all operators. WRED measures whether independent operators use the converter for recurring work. The prospective price is $1 per 100 calls of up to 100 identifiers. A price response creates no obligation.

## Request a trial credential

Generate a random secret once and store it privately. Using the Python standard library, run this locally.
```python
import hashlib, secrets
token = secrets.token_hex(32)
print("Private bearer, save securely:", token)
print("Public verifier:", hashlib.sha256(token.encode("ascii")).hexdigest())
```

Open a public issue in this repository titled **ISBN trial opt-in**. Supply only the public verifier, your workflow category (catalog, inventory, other or test), and how you found the trial. Confirm you control the submitting workflow and consent to pseudonymous measurement. Indicate whether it is independent commercial work, a demo, grader, promotion or internal test. Keep the private bearer, contact details, actual identifiers and customer data out of the public issue. WRED reviews one enrollment per operator organization. A private workflow can use an opaque organization alias supported by independently verifiable enrollment evidence. Public issues and the posting account remain visible on GitHub independently of WRED's trial retention.

## Use an enrolled credential

Set a descriptive User-Agent for your agent and version. Cloudflare returned HTTP 403 for the default Python urllib client during launch verification. POST JSON to the catalog's endpoint using `Authorization: Bearer <private bearer>`, `Content-Type: application/json`, `Idempotency-Key`, `X-Work-Item` and `X-Work-Kind`. Use independent random labels of 8–80 letters, digits, underscores or hyphens for the invocation and the underlying work item. Reuse both on retries. Split batches belonging to the same work item share its label. Use operational, sample or test for work kind. Use only ISBNs suitable for sending to the trial. The database stores keyed tags and row counts. WRED disables Worker request logs and records only bounded aggregate errors and pseudonymous measurement fields. Cloudflare processes requests in transit and its ordinary infrastructure and security processing applies. The operator deletes trial pseudonyms within 30 days of closure.

A checksum failure is a valid row-level result. HTTP 401 requires enrollment, 409 indicates conflicting reuse of an invocation key, 410 indicates closure and 429 indicates a quota or rate limit. An identical retry succeeds while the window is open and requires no additional admission. Help WRED distinguish real fulfillment from retries by confirming receipt of a productive result in the enrollment issue using only an opaque work label, day and whether the work was genuinely new.

An enrolled operator can optionally POST `{"choice":"accept","packs_month":1}` to the price feedback endpoint for its latest conditional response. A pack is 100 calls. For decline, free_only or undecided, supply a null packs_month. No payment is collected.
