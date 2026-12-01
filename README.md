# Birthday Betrayal public information

This folder contains only the public information site. It has no game backend, guest data, credentials, signup submission, or SMS sending.

To publish for free with GitHub Pages:

1. Create a separate **public** repository, for example `birthday-betrayal-info`.
2. Upload the contents of this folder to the repository root, including `index.html`. Do not upload the parent app folder.
3. Go to **Settings → Pages → Build and deployment**.
4. Choose **Deploy from a branch**, branch **main**, folder **/(root)**, and save.
5. Open the URL GitHub provides and check every link while signed out.

Expected URL if using the suggested repository name:
`https://alielwart.github.io/birthday-betrayal-info/`

Privacy policy: append `privacy.html`. SMS terms: append `sms-terms.html`.
Do not submit an unconfirmed URL to Twilio. The joining page is informational; it cannot be used as evidence of a functioning opt-in form. Supply the real enrollment URL/evidence separately once available. Live texting, phone verification, and STOP/HELP integration remain pending.

The support address is aelwart@umich.edu. Generated pages can be regenerated from the app using `.venv/bin/python scripts/build_public_site.py`; change their source rather than editing exported copies.
