## Who it's for
Teams that want a dependency vulnerability gate for npm, PyPI and Go projects without installing a scanner in every CI pipeline.

## How it works
1. Your CI job POSTs a package-lock.json, a pinned requirements.txt, a go.mod or a list of packages to the webhook.
2. One Apify run checks every exact version against the free OSV.dev database.
3. The workflow answers with `fail`, counts per severity and the top 15 findings with their fixed versions.
4. Missing input returns 400 and a failed check returns 502. A check that covered no packages returns `fail: true`, so the gate never passes by accident.

## Setup
1. Add a Header Auth credential (for example `X-Api-Key`) to **CI webhook** and send the same header from CI.
2. Add a Bearer Auth credential with your Apify API token to **Run OSV check on Apify**.
3. Activate the workflow and fail the CI job when the response has `"fail": true`.

## Requirements
- Apify account. Pay per event: $0.0005 per package and $0.0015 per reported vulnerability.
- A CI system that can send an HTTP request.

## Example
`{"packages":[{"ecosystem":"npm","name":"lodash","version":"4.17.20"}]}` returns `{"fail":true,"packages_checked":1,"high":2,"top":[{"id":"GHSA-r5fr-rjxr-66jc",...},{"id":"GHSA-35jh-r3h4-6jhm","severity":"HIGH","pkg":"lodash","fix":"4.17.21"}]}`

## How to customize
- Send `"minSeverity": "MEDIUM"` for a stricter gate or `"CRITICAL"` for a looser one.
- Post the summary to Slack or as a pull request comment.
