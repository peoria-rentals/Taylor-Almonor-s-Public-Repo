# Setup

1. Rotate the exposed Airtable token and revoke the old one.
2. Create a Cloudflare Worker. Set `AIRTABLE_TOKEN`, `AIRTABLE_BASE_ID`, and `ALLOWED_ORIGIN` as environment secrets/variables; set the allowed origin to the deployed static site's origin.
3. Deploy the Worker and copy its URL into `config.js` as `SUBMIT_ENDPOINT`.
4. Confirm `config.js` is gitignored before pushing.
5. Do not reuse the exposed token anywhere.
