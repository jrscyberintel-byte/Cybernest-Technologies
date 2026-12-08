# Snack Express — Cloudflare Pages + Paystack M-Pesa STK Push

## Deployment status
This is a prepared integration package, not a live payment site. It requires Cybernest Technologies to open and activate a Paystack Kenya merchant account, complete compliance review, and configure test/live secrets in Cloudflare. Do not accept live orders until end-to-end tests and settlement checks pass.

## Payment architecture
- Cloudflare Pages hosts the store and Pages Functions API.
- D1 stores the authoritative catalogue and orders; the browser sends only product IDs and quantities.
- All catalogue prices are stored and charged in KSh. KV still caches USD/KES data for 30 minutes, but it is only used if a product is ever added in USD.
- `/api/checkout` validates the cart and phone/email, creates a D1 order, then calls Paystack's M-PESA Charge API with `mobile_money.provider=mpesa`.
- `/api/paystack/webhook` verifies Paystack's webhook signature against the raw request body and marks an order paid only for a matching successful KES charge with the exact expected amount.
- `/api/orders/status?id=...` lets checkout poll for final confirmation.

Paystack amounts are sent in the currency's subunit: KSh 1,000 is 100,000 cents. The app therefore sends `amount_kes * 100` and checks the webhook amount on the same basis.

## 1. Paystack merchant onboarding (Kenya)
1. Go to https://paystack.com/ke/ and select **Create account** (or https://dashboard.paystack.com/#/signup).
2. Register using Cybernest Technologies' business contact details and a business-controlled email/phone. Keep access under the business, not a developer's personal account.
3. In the dashboard, create/confirm the business profile and select the correct business type.
4. Complete the Kenya compliance/KYB checklist shown in the dashboard. Prepare business registration/incorporation documents if registered, owner/director or authorized representative identification, business contact details, settlement bank/account information, and the website/store URL and product/business description. The exact list depends on the business type and Paystack's review; follow the dashboard checklist rather than assuming every document applies.
5. Submit the compliance documents and wait for Paystack's approval. Paystack's getting-started guidance says document review is generally within 48 hours after submission, but timing can vary.
6. In the dashboard, confirm M-PESA is enabled as a payment channel for Kenya. Ask Paystack support to confirm the account is enabled for M-PESA STK Push via the Charge API, the applicable fees, settlement timetable, limits, refund/dispute process, and whether any additional website review is needed.
7. Open **Developers → API configuration**. Copy the **Test Secret Key** and create a **test webhook signing secret** (`whsec_...`). Do not paste either into chat, source code, HTML, or `wrangler.toml`.
8. After the test integration passes and Paystack approves the business for live payments, obtain the **Live Secret Key** and **Live Webhook Signing Secret** separately.

Paystack account creation is free. Compliance approval is required before live acceptance. Official onboarding: https://support.paystack.com/en/articles/2125250

## 2. Cloudflare setup
1. Create/sign in to https://dash.cloudflare.com/ and install Node.js LTS + Wrangler (`npm install -g wrangler`).
2. Run `wrangler login`.
3. Create D1: `wrangler d1 create tatwir-express-db`; copy the returned database ID into `wrangler.toml`.
4. Create KV: `wrangler kv namespace create CACHE`; copy the returned namespace ID into `wrangler.toml`.
5. Apply schema and seed catalogue: `wrangler d1 migrations apply tatwir-express-db --remote` then `wrangler d1 execute tatwir-express-db --remote --file=migrations/0002_seed_products.sql`. For an existing database that was seeded earlier, `migrations/0004_convert_catalogue_to_ksh.sql` updates every product to its KSh price and adds the new cars (it runs automatically with `migrations apply`; safe to re-run). `0005_add_subaru_nissan_mercedes.sql` adds the later Subaru, Nissan and Mercedes-Benz cars, and `0006_add_mercedes_mazda.sql` adds the Mercedes-Benz G/GL-Class, S-Class and Mazda cars. Product data for the storefront lives in `public/products-data.js`; product photos are loaded from `public/images/`. Products missing from the D1 `products` table cannot be bought at checkout.
6. Create the Pages project and deploy: `wrangler pages project create tatwir-express --production-branch main` then `wrangler pages deploy public --project-name tatwir-express`.
7. The resulting `*.pages.dev` URL becomes the store and webhook origin.

## 3. Add Paystack secrets to Cloudflare
Use test credentials first:

```sh
wrangler pages secret put PAYSTACK_SECRET_KEY --project-name tatwir-express
wrangler pages secret put PAYSTACK_WEBHOOK_SECRET --project-name tatwir-express
```

Paste the value into Wrangler's hidden prompt locally. Do not include the values in command arguments, files committed to Git, or chat.

## 4. Configure the Paystack webhook
1. In the Paystack Dashboard, open **Developers → API configuration → Webhooks** (wording may vary by dashboard version).
2. Set the webhook URL to `https://YOUR-PAGES-SUBDOMAIN.pages.dev/api/paystack/webhook`.
3. Generate/activate the webhook signing secret for the same mode (test or live) as the API key, and store it as `PAYSTACK_WEBHOOK_SECRET` in Cloudflare Pages.
4. Redeploy after setting secrets if required by your Pages deployment workflow.
5. Trigger a test event and confirm the endpoint returns HTTP 200 for a valid signature and rejects an invalid signature.

## 5. Test end-to-end before live mode
- Confirm Paystack dashboard is in Test Mode and Cloudflare has the matching test secret + test webhook signing secret.
- Use Paystack's current M-PESA test instructions/test phone details supplied in the dashboard or by Paystack; do not assume live Safaricom prompts are available from test credentials.
- Place a small test order. Confirm the phone gets the STK prompt, the customer authorizes it, Paystack sends `charge.success`, the webhook signature validates, the amount/currency/reference match the D1 order, and only then status becomes `paid`.
- Test decline/cancel, no response after the 180-second STK window, duplicate webhook delivery, invalid signature, wrong currency, wrong amount, and unknown reference. None may mark an order paid.
- Reconcile a successful test in the Paystack dashboard.
- For production, replace both secrets with live-mode values, configure the live webhook signing secret, confirm M-PESA is enabled, run a low-value real payment, and verify settlement to Cybernest's nominated account.

## 6. Separate Safaricom Send Money / B2C application
The Paystack checkout in this package collects customer payments through STK Push. It does not send money out. Cybernest's requested Send Money capability is Safaricom **B2C (Business-to-Customer) Bulk Payments**, a separate product for sending funds from a business shortcode to customer mobile-money numbers.

Safaricom's Business Hub says B2C is open to registered entities, including SMEs and Micro SMEs. The Business Hub also explains that B2C payments use a maker-checker process: a Business Web Operator initiates a payment and a Business Manager approves it. The B2C service uses a working/MMF account and a utility account; funds must be available in the utility account for customer payouts.

Suggested onboarding sequence for Cybernest:
1. Create a Safaricom M-PESA Business Hub account at https://hub.m-pesaforbusiness.co.ke/auth/signup using a company-controlled email and nominated phone number. Verify the email/phone and sign in.
2. In the Hub, open the B2C / Bulk Payments product information and start the application for a B2C shortcode. The portal's product application flow determines the exact current form and KYC checklist.
3. Prepare Cybernest's registration/KYC documents and authorized signatory information as requested by Safaricom. Ask Safaricom for the current B2C application form, tariff guide, utility-account funding instructions, and any additional documents for the company's legal form. Do not assume a Paybill or Till is required solely for B2C.
4. Submit the B2C application and track it under **My Applications** using the phone number used at registration. Safaricom's Business Hub FAQ says B2C shortcode applications are processed within 24 hours on working days after successful submission; actual timing may vary.
5. After approval, complete Safaricom's shortcode activation and user-role setup. Assign at least separate initiator and approver roles in line with maker-checker controls; do not share operator PINs.
6. Fund and confirm the B2C utility account using Safaricom's instructions. Test an approved low-value payout to a phone number confirmed by its owner.
7. If Cybernest later wants one combined collection/disbursement shortcode, Safaricom's One Account guidance says a new applicant without either Paybill or B2C is required to apply for both products first; that combined product is optional, not a prerequisite for Paystack checkout.

Official portal and product FAQ: https://hub.m-pesaforbusiness.co.ke/ (see B2C / Business to Customer Payments). Contact: M-PESABusiness@Safaricom.co.ke.

This package does **not** implement Safaricom B2C or Paystack transfers. If Cybernest wants automated customer refunds/payouts later, build a separate admin-only payout service with recipient confirmation, two-person approval, idempotency, limits, audit logs, webhook/verification handling, and a clear source-of-funds check. Never trigger a payout from a normal checkout action.

## Security notes
- Paystack secret keys and webhook signing secrets exist only as Cloudflare secrets.
- Webhook signature is checked on the exact raw body; timestamped signing secret format is preferred, with legacy signature support while Paystack transitions.
- Fulfilment waits for verified webhook; browser redirects and STK initiation responses are not payment proof.
- The webhook checks reference, KES currency, and exact amount in cents against the server-side D1 order.
- Orders with mismatched payment data go to `review`, not `paid`.
- No Paystack live credentials have been added to this package.

## Exchange rate
Catalogue prices are now all in KSh (the former USD prices were converted once at KSh 129.25 per USD and rounded). If a USD-priced product is ever added, its price is converted using the public ExchangeRate-API open endpoint and cached for 30 minutes. The exact rate is stored on the order; the server recalculates the final amount.

## Running / hosting the site (important for images)
The website lives in the `public/` folder (pages, `products-data.js`, `glass-theme.css` and `images/`). Always serve or deploy **`public`** as the site root:
- Local preview: `cd public && python -m http.server 8080`
- Cloudflare Pages: build output directory = `public`
The `index.html`, `product.html` and `checkout.html` files in the project root only redirect into `public/`.
