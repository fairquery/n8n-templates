## Who it's for
SaaS, newsletter and waitlist owners who want fewer fake signups and bounces, without sending verification emails or probing mail servers.

## How it works
1. Your backend POSTs `{"email": "..."}` to the webhook before it saves a signup.
2. Apify checks the address: syntax, DNS/MX, disposable providers, typos such as gamil.com, domain age, and a 0-100 risk score.
3. Invalid, disposable, mistyped and high-risk addresses get a 422 with a message you can show, such as "Did you mean jane@gmail.com?".
4. Everything else gets a 200. If the check itself fails, the signup is allowed (fail open).

## Setup
1. Add a Header Auth credential (for example `X-Api-Key`) to **Signup webhook**. Call it from your backend, not from the browser.
2. Add a Bearer Auth credential with your Apify API token to **Validate email on Apify**.
3. Activate the workflow and point your signup handler at the production URL.

## Requirements
- Apify account. Pay per event: about $0.00084 per email checked.

## Example
`{"email": "someone@gamil.com"}` returns HTTP 422 with `{"accept":false,"did_you_mean":"someone@gmail.com","message":"Did you mean someone@gmail.com?"}`

## How to customize
- Send `"b2b": true` to reject free webmail on business forms.
- Tag high-risk signups in your CRM instead of rejecting them.
- Add a welcome email or CRM step after **Respond 200 accepted**.
