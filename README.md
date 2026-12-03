# Book funnel: Vercel + Apps Script + KudiSMS

Opt-in page -> Google Sheet -> 5 emails (days 0,1,2,4,6) + 4 SMS (days 0,1,3,6) -> your sales page

## 1. KudiSMS
Get your API key, register a promotional Sender ID (max 11 characters), fund the wallet.
Optional: a corporate Sender ID lets the first SMS go at any hour. Without it, SMS waits for 9am-7pm Lagos time.

## 2. Apps Script
1. New Google Sheet > Extensions > Apps Script. Add two files: Code.gs and Content.gs.
2. Project Settings > Script Properties:
   KUDI_API_KEY, SENDER_ID, CORPORATE_SENDER_ID (optional), SHARED_SECRET (long random text),
   SITE_URL (your Vercel URL), DRY_RUN = true
3. Run `setup` once and approve permissions.
4. Deploy > New deployment > Web app. Execute as: Me. Access: Anyone. Copy the /exec URL.
   After code edits: Manage deployments > edit > New version.

## 3. Vercel
Import the `vercel` folder (GitHub, or `npx vercel` inside it). Environment variables:
APPS_SCRIPT_URL, SHARED_SECRET (same), BUY_URL (your Selar/Paystack product link).
Redeploy, then set SITE_URL in Apps Script.

## 4. Test
Submit the form with DRY_RUN = true and check the Leads and Log tabs. Then set DRY_RUN = false,
delete the test row and sign up again with your own phone and email.

## Daily use
- A buyer: set status to `converted` to stop messages (sales are not detected automatically).
- `check`: KudiSMS gave no clear answer; look at its report before setting back to `active`.
- Don't sort the Leads tab while it is sending; use a filter view.

## Limits and costs
- A free Gmail account can email about 100 recipients a day from Apps Script. Extra emails wait.
- SMS over 160 characters costs more pages. A short domain helps.
- Promotional SMS (gateway 2) does not reach DND numbers.
- Edit copy and timing in Content.gs. Check that the emails match what your book really teaches.
