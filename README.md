# Awesome Payment Gateways [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Services that let online businesses charge customers and receive the money.

**Scope:** merchant of record platforms, payment gateways, payout accounts and company formation services for SaaS, app and digital product businesses selling anywhere in the world. Fees and seller eligibility come from each provider's own pages. Not included: crypto-only processors, in-person card terminals, and invoicing tools that are not payment providers.

**Last full review:** December 2026 · [What changed](CHANGELOG.md)

## Contents

- [Start Here: MoR or Gateway](#start-here-mor-or-gateway)
- [What a $20 Sale Costs](#what-a-20-sale-costs)
- [Merchant of Record Platforms](#merchant-of-record-platforms) (13)
- [Payment Gateways](#payment-gateways) (7)
- [What You Can Sell](#what-you-can-sell)
- [Reviews and Payout Holds](#reviews-and-payout-holds)
- [Disputes and Refunds](#disputes-and-refunds)
- [Payment Methods Buyers Can Use](#payment-methods-buyers-can-use)
- [Regional Gateways](#regional-gateways) (16)
- [Receive Your Payouts](#receive-your-payouts) (4)
- [Can't Use Stripe Where You Live: Open a US Company](#cant-use-stripe-where-you-live-open-a-us-company) (5)

> **Using Lemon Squeezy?** It stops processing payments on 31 March 2027. See [closing and unconfirmed providers](ARCHIVE.md) for dates and the migration path.

**How to read the tables:** _Fee_ is the standard published rate for a card payment. _Sell from_ means where you, the seller, can be based and get paid, which is different from where your customers can be. Always check your own country against the linked list. _Verified_ is the month the entry was last checked against the provider's own pages.

---

## Start Here: MoR or Gateway

|                        | Merchant of Record (MoR)                                 | Payment gateway                                                |
| ---------------------- | -------------------------------------------------------- | -------------------------------------------------------------- |
| Who sells to the buyer | The MoR resells your product, so it is the legal seller  | You                                                            |
| Sales tax, VAT and GST | The MoR collects, files and pays them worldwide          | You do (tools like Stripe Tax help)                            |
| Chargebacks and fraud  | Handled by the MoR                                       | Handled by you                                                 |
| Typical fee            | About 4–5% + a fixed fee                                 | About 3% + a fixed fee                                         |
| Who it suits           | Solo founders selling SaaS or digital products worldwide | Businesses selling mostly at home, or big enough to handle tax |
| Where you can be based | Often far more countries than Stripe                     | Only where the gateway itself operates                         |

**A quick way to decide:**

| Your situation                                   | Start with                                                                                      |
| ------------------------------------------------ | ----------------------------------------------------------------------------------------------- |
| Stripe works in your country                     | Stripe, the cheapest start. Add Stripe Tax or Stripe Managed Payments when sales tax gets hard. |
| Stripe doesn't work in your country              | An MoR that pays out to your country. The fastest way to sell worldwide.                        |
| Most customers pay with local methods            | A regional gateway for UPI, Pix, mobile money and similar.                                      |
| You don't want to deal with sales tax or VAT     | An MoR, wherever you are based.                                                                 |
| You sell an AI product, a service or a course    | Check the What You Can Sell table before you integrate. Policies differ a lot.                  |
| You need Stripe anyway (investors, marketplaces) | A US company (last section of this list).                                                       |

## What a $20 Sale Costs

Headline fee on a $20 card payment from a US customer, at each provider's standard rate. This leaves out payout, currency conversion and dispute fees.

| Provider                                             | Fee on $20             | Handles sales tax and VAT   |
| ---------------------------------------------------- | ---------------------- | --------------------------- |
| Stripe (2.9% + 30¢)                                  | $0.88                  | No (Stripe Tax costs extra) |
| Kelviq (3.5% + 40¢; 2.9% + 40¢ on your first $5,000) | $1.10 ($0.98 at first) | Yes                         |
| Creem (3.9% + 40¢)                                   | $1.18                  | Yes                         |
| Dodo Payments (4% + 40¢)                             | $1.20                  | Yes                         |
| Paddle (5% + 50¢)                                    | $1.50                  | Yes                         |
| Polar (5% + 50¢, free plan)                          | $1.50                  | Yes                         |
| Fungies (5% + 50¢)                                   | $1.50                  | Yes                         |
| Stripe Managed Payments (3.5% + Stripe's 2.9% + 30¢) | $1.58                  | Yes                         |
| Gumroad (10% + 50¢)                                  | $2.50                  | Yes                         |

---

## Merchant of Record Platforms

They sell your product on your behalf and handle sales tax, VAT, fraud and chargebacks.

| Provider                                                                     | Fee                                                                            | Extra fees                                                                                                                                                                | Sell from                                                                                                                                                  | No company needed?                                                                                                                                   | Verified |
| ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| [Paddle](https://www.paddle.com/pricing)                                     | 5% + 50¢                                                                       | Products under $10 need custom pricing                                                                                                                                    | Anywhere except a [sanctions list](https://www.paddle.com/help/start/intro-to-paddle/which-countries-are-supported-by-paddle)                              | Yes: [Business check skipped for individuals and sole traders](https://www.paddle.com/help/start/account-verification/what-is-business-verification) | Dec 2026 |
| [Polar](https://polar.sh/resources/pricing)                                  | 5% + 50¢ free; 3.8% + 40¢ ($20/mo), 3.6% + 35¢ ($100/mo), 3.4% + 30¢ ($400/mo) | +1.5% non-US cards; $15 per dispute                                                                                                                                       | [118 countries](https://polar.sh/docs/merchant-of-record/supported-countries)                                                                              | Not stated; [owner ID and selfie](https://polar.sh/docs/merchant-of-record/account-reviews)                                                          | Dec 2026 |
| [Creem](https://www.creem.io/pricing)                                        | 3.9% + 40¢                                                                     | No international card fee; payout fee 7 USD/EUR or 1%, whichever is higher                                                                                                | [143 countries](https://docs.creem.io/merchant-of-record/supported-countries), 6 with partner restrictions                                                 | Not stated in docs                                                                                                                                   | Dec 2026 |
| [Kelviq](https://kelviq.com/pricing/)                                        | 3.5% + 40¢; 2.9% + 40¢ until $5,000 in sales                                   | +1.5% non-US cards; +0.7% subscriptions; $15 per dispute                                                                                                                  | [120 countries](https://docs.kelviq.com/getstarted/review-process)                                                                                         | Not stated in docs                                                                                                                                   | Dec 2026 |
| [Dodo Payments](https://dodopayments.com/pricing)                            | 4% + 40¢; domestic India 4% + 15¢                                              | +1.5% international; +0.5% subscriptions; +3% PayPal and BNPL                                                                                                             | [177 countries](https://docs.dodopayments.com/miscellaneous/accepted-countries-and-territories)                                                            | Yes: [Choose "Individual" at verification](https://docs.dodopayments.com/miscellaneous/verification-process)                                         | Dec 2026 |
| [Stripe Managed Payments](https://docs.stripe.com/payments/managed-payments) | [3.5%](https://stripe.com/managed-payments) on top of Stripe processing fees   | Digital products only; Checkout and Payment Links only; migrating Lemon Squeezy stores pay 1.5% until 1 Dec 2027                                                          | [37 locations](https://docs.stripe.com/payments/managed-payments/eligibility): US, Canada, EU/EEA, UK, Switzerland, Australia, Hong Kong, Japan, Singapore | Reviewed case by case                                                                                                                                | Dec 2026 |
| [Gumroad](https://gumroad.com/pricing)                                       | 10% + 50¢                                                                      | 30% on sales through its Discover marketplace                                                                                                                             | Not listed on pricing page                                                                                                                                 | Yes: [Choose "Individual" for payouts](https://gumroad.com/help/article/260-your-payout-settings-page)                                               | Dec 2026 |
| [Fungies](https://fungies.io/pricing)                                        | 5% + 50¢                                                                       | None listed; negotiable at higher volume                                                                                                                                  | [55 countries](https://help.fungies.io/getting-paid/global-availability)                                                                                   | Not stated in help center                                                                                                                            | Dec 2026 |
| [Freemius](https://freemius.com/pricing/)                                    | 3.8% + 50¢ plus gateway fees                                                   | +2.3% for WordPress products; lower % above $50K/mo                                                                                                                       | [190+ countries](https://freemius.com/help/documentation/selling-with-freemius/supported-countries) (via PayPal, Payoneer, Wise or wire)                   | Yes: [Can start as an individual](https://freemius.com/help/payout-methods/)                                                                         | Nov 2026 |
| [FastSpring](https://fastspring.com/pricing/)                                | On request (revenue share by volume)                                           | Not published                                                                                                                                                             | Not listed on pricing page                                                                                                                                 | Not stated                                                                                                                                           | Dec 2026 |
| [2Checkout (Verifone)](https://www.2checkout.com/pricing/)                   | By plan: 2Sell, 2Subscribe, 2Monetize                                          | [+2% cross-border fee](https://docs.2checkout.com/product-catalog/product-catalog/pricing-and-charge-scenarios/cross-border-payments-fee-charges) on 2Sell and 2Subscribe | Not listed on pricing page                                                                                                                                 | Not stated                                                                                                                                           | Nov 2026 |
| [PayPro Global](https://payproglobal.com/pricing/)                           | On request (one price, all features)                                           | Not published                                                                                                                                                             | Not listed on pricing page                                                                                                                                 | Not stated                                                                                                                                           | Dec 2026 |
| [Cleverbridge](https://grow.cleverbridge.com/pricing)                        | On request (a cut of each transaction)                                         | Not published                                                                                                                                                             | Not listed on pricing page                                                                                                                                 | Not stated                                                                                                                                           | Dec 2026 |

**How MoRs pay you:**

| Provider      | Payout methods                                                                                          | Minimum              | Schedule and payout fees                                                           |
| ------------- | ------------------------------------------------------------------------------------------------------- | -------------------- | ---------------------------------------------------------------------------------- |
| Paddle        | Wire or Payoneer                                                                                        | $100                 | Monthly: created on the 1st, sent by the 15th; $15 SWIFT fee in some countries     |
| Polar         | Stripe Connect Express                                                                                  | Not stated           | Stripe fees: $2/mo while active, 0.25% + 25¢ per payout                            |
| Creem         | Bank transfer, USDC, Alipay (China only); no PayPal                                                     | $50                  | 1st and 15th; 7 USD/EUR or 1%, whichever is higher                                 |
| Kelviq        | Bank account or eligible debit card, via Stripe                                                         | Not stated           | Rolling 7-day schedule; no payout fee                                              |
| Dodo Payments | Local bank transfer, SWIFT wire or Payoneer                                                             | $50 (default $100)   | Twice a month by default; $5 on payouts under $1,000; $25 for SWIFT outside the US |
| Gumroad       | Local bank or PayPal, depending on country                                                              | Not stated           | Not stated on pricing page                                                         |
| Fungies       | Your connected payout account                                                                           | None                 | Daily by default; weekly, monthly or manual; no payout fee                         |
| Freemius      | PayPal, Payoneer, Wise or wire                                                                          | $100                 | Monthly                                                                            |
| 2Checkout     | [Wire, PayPal or Payoneer prepaid card](https://docs.2checkout.com/get-started/getting-started/payouts) | $50 (2Monetize $100) | Weekly (2Monetize monthly); wire $15, PayPal and Payoneer no 2Checkout fee         |

**Handles tax, but not an MoR:** [Payhip](https://payhip.com/pricing) collects and pays EU/UK VAT and US/Canadian sales tax for you, but payments go through your own Stripe or PayPal account, so you still need one of those in your country. Fees: 5% on the free plan, 2% on Plus ($29/mo), 0% on Pro ($99/mo), plus Stripe or PayPal fees (checked Dec 2026).

## Payment Gateways

You are the seller and handle sales tax yourself.

| Provider                                                                | Fee                                                 | Extra fees                                                                         | Sell from                                                                                                                                        | Verified |
| ----------------------------------------------------------------------- | --------------------------------------------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | -------- |
| [Stripe](https://stripe.com/pricing)                                    | 2.9% + 30¢ (US cards)                               | +1.5% international cards; +1% currency conversion; Billing 0.7% of volume         | [51 countries](https://stripe.com/global); India and Indonesia in preview                                                                        | Nov 2026 |
| [PayPal](https://www.paypal.com/us/business/paypal-business-fees)       | PayPal Checkout 3.49% + 49¢; cards 2.99% + 49¢ (US) | +1.5% international; 3–4% currency conversion                                      | Depends on your country's PayPal account type                                                                                                    | Nov 2026 |
| [Braintree](https://www.paypal.com/us/enterprise/paypal-braintree-fees) | 2.89% + 29¢ (US cards and wallets)                  | +1% cards issued outside the US; +1% non-USD presentment                           | US rates shown; other countries need PayPal approval                                                                                             | Nov 2026 |
| [Mollie](https://www.mollie.com/pricing)                                | 1.8% + €0.25 (EEA consumer cards)                   | Non-EEA cards 3.25% + €0.25; iDEAL €0.32                                           | Not listed on pricing page (Europe-focused)                                                                                                      | Dec 2026 |
| [Airwallex](https://www.airwallex.com/us/pricing)                       | 2.8% + 30¢ (US domestic cards)                      | International cards 4.3% + 30¢; FX 0.5% above interbank (major currencies)         | [69 countries and territories](https://help.airwallex.com/hc/en-gb/articles/4408591334937-Eligible-Countries-and-Territories)                    | Dec 2026 |
| [Square](https://squareup.com/us/en/payments/our-fees)                  | Online 3.3% + 30¢ (Free plan); API 2.9% + 30¢       | 2.9% + 30¢ online on paid plans                                                    | [8 countries](https://squareup.com/help/us/en/article/4956-international-availability): US, Canada, UK, Ireland, France, Spain, Australia, Japan | Dec 2026 |
| [Authorize.net](https://www.authorize.net/sign-up/pricing.html)         | 2.9% + 30¢ + $25/mo (All-in-One)                    | Gateway only (bring your own merchant account): 10¢ + 10¢ daily batch fee + $25/mo | Not listed on pricing page (US-focused)                                                                                                          | Dec 2026 |

Stripe accepts individuals and [sole proprietors without a separate business entity](https://support.stripe.com/questions/selling-on-stripe-without-a-separate-business-entity), though requirements vary by country.

## What You Can Sell

Getting rejected or closed for the wrong product type is the most common way founders lose a payment account. This is what each provider's own policy says. "Review" means it is decided case by case.

| Provider      | AI products                                                                                                    | Services and coaching                                 | Courses and ebooks                             | Crypto and NFTs                                                                                  | Physical goods                                 | Policy                                                                                                     |
| ------------- | -------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------- | ---------------------------------------------- | ------------------------------------------------------------------------------------------------ | ---------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| Paddle        | Review; content generation using real people's likeness (deepfakes, face swaps, voice impersonation) is barred | Only tied to software; no pure consulting or coaching | Only courses you created                       | No exchanges or trading platforms                                                                | No                                             | [Paddle policy](https://www.paddle.com/help/start/intro-to-paddle/what-am-i-not-allowed-to-sell-on-paddle) |
| Polar         | Review; no voice cloning or NSFW output                                                                        | No human services                                     | Yes; ebooks get a closer review                | No                                                                                               | No                                             | [Polar policy](https://polar.sh/docs/merchant-of-record/acceptable-use)                                    |
| Creem         | Review for generative AI; no deepfakes or companion chatbots                                                   | Review                                                | Ebooks yes; trading courses restricted         | No                                                                                               | No                                             | [Creem policy](https://docs.creem.io/merchant-of-record/account-reviews)                                   |
| Kelviq        | Yes, "a core use case"                                                                                         | Only sold with a software product                     | Yes                                            | No                                                                                               | No                                             | Review process page                                                                                        |
| Dodo Payments | Yes; content generators need review                                                                            | No custom work; productised services need review      | Ebooks need review; no wealth-building courses | No                                                                                               | No                                             | [Dodo policy](https://docs.dodopayments.com/miscellaneous/merchant-acceptance)                             |
| Fungies       | Yes; no explicit output                                                                                        | Digital only; nothing delivered in person             | Yes                                            | No                                                                                               | No                                             | [Fungies policy](https://fungies.io/high-risk-payments)                                                    |
| Gumroad       | No subscriptions to AI services fulfilled outside Gumroad                                                      | No consulting firms                                   | Yes                                            | No                                                                                               | Some categories barred (food, jewelry, beauty) | [Gumroad policy](https://gumroad.com/prohibited)                                                           |
| Stripe        | Yes; no AI-generated adult content                                                                             | Yes                                                   | Yes; no "get rich quick" schemes               | Exchanges, wallets and first-party NFTs need approval; no mining, staking or secondary NFT sales | Yes                                            | [Stripe policy](https://stripe.com/legal/restricted-businesses)                                            |

All eight bar adult content and gambling. Paddle, Polar, Creem, Kelviq and Dodo Payments also bar marketplaces that sell other people's products, and donations where nothing is delivered; Fungies reviews platforms for third-party creators case by case. VPNs are reviewed case by case at Paddle and Polar and barred at Creem and Dodo Payments. Checked Dec 2026. A provider missing from this table does not publish this on a page we could read.

## Reviews and Payout Holds

How long approval takes, when the money reaches you, and when it can be held back.

| Provider      | Account review                                                    | When you get paid                                                                                              | Holds and reserves                                                         | Source                                                                                   |
| ------------- | ----------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Stripe        | Not stated                                                        | First payout 7–14 days after your first live payment; then 2 business days (US)                                | Not stated on the payouts page                                             | [Stripe payouts](https://docs.stripe.com/payouts)                                        |
| Paddle        | Not stated                                                        | Monthly: created on the 1st, sent by the 15th; no on-demand withdrawals                                        | None mentioned                                                             | [Paddle payouts](https://www.paddle.com/help/manage/get-paid/when-and-how-do-i-get-paid) |
| Polar         | Automated first check takes minutes; reviewed again as sales grow | On request, after review; new sales count toward your balance after 7 days (accounts created from 12 May 2026) | Payouts held during reviews; can be held for the 120-day chargeback window | Account reviews page                                                                     |
| Creem         | 1–2 working days; up to 3 at peak                                 | 1st and 15th                                                                                                   | None mentioned                                                             | Policy page                                                                              |
| Kelviq        | Usually 1–2 business days                                         | Rolling 7-day schedule                                                                                         | Restricted businesses may get a reserve                                    | Review process page                                                                      |
| Dodo Payments | Not stated                                                        | Twice a month by default; weekly on request                                                                    | Can hold back a share of payments as a reserve                             | [Dodo payouts](https://docs.dodopayments.com/features/payouts/payout-structure)          |
| Fungies       | Not stated                                                        | Daily by default; first payout 7–14 days after your first payment                                              | None mentioned                                                             | Pricing page                                                                             |
| Freemius      | Not stated                                                        | Monthly, once your balance reaches $100                                                                        | Not stated                                                                 | Pricing page                                                                             |

Pages named without a link are already linked in the tables above. Checked Dec 2026. A provider missing from this table does not publish this on a page we could read.

## Disputes and Refunds

What a chargeback or refund costs you. Fees are per dispute and are usually charged whether you win or lose.

| Provider      | Dispute fee                                             | Refunds                                                    | Source                                                                                        |
| ------------- | ------------------------------------------------------- | ---------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Stripe (US)   | $15, plus $15 if you counter it (returned if you win)   | No refund fee; the original processing fee is not returned | [Stripe support](https://support.stripe.com/questions/june-2025-pricing-updates-for-disputes) |
| Square        | None                                                    | Processing fee is not returned on a lost dispute           | [Square help](https://squareup.com/help/us/en/article/3882-payment-disputes-walkthrough)      |
| Paddle        | No separate fee listed; chargeback handling is included | Not stated                                                 | Pricing page                                                                                  |
| Polar         | $15, whatever the outcome                               | Not stated                                                 | Pricing page                                                                                  |
| Kelviq        | $15, whatever the outcome                               | The transaction fee is not returned                        | [Kelviq fees](https://docs.kelviq.com/getstarted/fees)                                        |
| Creem         | 25 USD/EUR                                              | No refund fee; the original processing fee is not returned | [Creem docs](https://docs.creem.io/merchant-of-record/finance/refunds-and-chargebacks)        |
| Dodo Payments | $30                                                     | $1 per refund                                              | Pricing page                                                                                  |
| Fungies       | None; covered by the 5% + 50¢                           | Not stated                                                 | Pricing page                                                                                  |

"Pricing page" means the provider's pricing link in the tables above. Checked Dec 2026. A provider missing from this table does not publish this on a page we could read.

## Payment Methods Buyers Can Use

What your customers can pay with. Providers show each buyer only the methods that fit their country, currency and device, and many local methods work for one-time payments only. "Pricing page" means the provider's pricing link in the tables above. Checked Dec 2026. A provider missing from this table does not publish this on a page we could read.

| Provider      | Cards | PayPal                      | Apple Pay and Google Pay | Local methods                                                                                                                                                                                                                                  | Full list                                                                      |
| ------------- | ----- | --------------------------- | ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Paddle        | Yes   | Yes                         | Yes                      | Alipay, WeChat Pay, iDEAL, Bancontact, BLIK, MB WAY, Pix, UPI, KakaoPay, Naver Pay, Payco, Samsung Pay, bank transfer                                                                                                                          | [Paddle docs](https://developer.paddle.com/concepts/payment-methods/overview)  |
| Polar         | Yes   | No                          | Yes                      | Link, Alipay (one-time), Korean cards, Amazon Pay, Cash App Pay, WeChat Pay, iDEAL, Bancontact, EPS, UPI, Kakao Pay, Naver Pay, Samsung Pay                                                                                                    | [Polar docs](https://polar.sh/docs/features/checkout/payment-methods)          |
| Creem         | Yes   | Not listed                  | Yes                      | Alipay and iDEAL (one-time only), Alipay HK                                                                                                                                                                                                    | [Creem docs](https://docs.creem.io/merchant-of-record/finance/payment-methods) |
| Dodo Payments | Yes   | Paused for new transactions | Yes                      | UPI, RuPay, Pix, SEPA and ACH debit, iDEAL, Bancontact, EPS, BLIK, Multibanco, Klarna, Afterpay, Amazon Pay, Cash App Pay, Revolut Pay, Satispay, WeChat Pay, Alipay HK, GCash, Touch 'n Go, Kakao Pay, Naver Pay and more; some need approval | [Dodo docs](https://docs.dodopayments.com/features/payment-methods)            |
| Kelviq        | Yes   | Not listed                  | Wallets (not itemised)   | UPI and SEPA are named; others chosen by buyer region                                                                                                                                                                                          | [Kelviq checkout](https://kelviq.com/checkout-suite/)                          |
| Fungies       | Yes   | Yes                         | Yes                      | SEPA debit, iDEAL, Multibanco, Naver Pay, Kakao Pay, Samsung Pay, Payco, buy now pay later, stablecoins; some off by default                                                                                                                   | [Fungies methods](https://fungies.io/payment-methods)                          |
| Freemius      | Yes   | Yes                         | Not listed               | None listed                                                                                                                                                                                                                                    | Pricing page                                                                   |
| Stripe        | Yes   | Yes, in Europe              | Yes                      | Link, Alipay, WeChat Pay, iDEAL, Bancontact, BLIK, EPS, P24, SEPA and ACH debit, Pix, UPI, Klarna, Affirm, Cash App Pay, Amazon Pay and more                                                                                                   | [Stripe docs](https://docs.stripe.com/payments/payment-methods/overview)       |

## Regional Gateways

Gateways built for one country or region. Use one when most of your customers pay with local methods (UPI, Pix, mobile money, bKash) or when Stripe and the MoRs above don't cover you. Most need a local business or bank account.

| Provider                                                                                                 | Sellers based in                                   | Fee                                                                                   | Verified |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------- | ------------------------------------------------------------------------------------- | -------- |
| [Razorpay](https://razorpay.com/pricing/)                                                                | India                                              | 2% (cards, netbanking, wallets) + GST                                                 | Dec 2026 |
| [Cashfree](https://www.cashfree.com/payment-gateway-charges/)                                            | India                                              | 1.95% + taxes                                                                         | Dec 2026 |
| [PayU](https://payu.in/pricing/)                                                                         | India                                              | 2% + GST                                                                              | Dec 2026 |
| [Instamojo](https://www.instamojo.com/pricing/)                                                          | India                                              | 2% + ₹3 (gateway) + GST                                                               | Dec 2026 |
| [Safepay](https://safepay.helpscoutdocs.com/article/131-safepay-fee-breakdown)                           | Pakistan                                           | 2.9% + Rs30 (excl. tax)                                                               | Dec 2026 |
| [SSLCommerz](https://sslcommerz.com/pricing/)                                                            | Bangladesh                                         | 2.5% (cards, bKash, Nagad, Rocket)                                                    | Dec 2026 |
| [aamarPay](https://aamarpay.com/pricing)                                                                 | Bangladesh                                         | 2.55% cards; 2% bKash, Nagad (Growth plan)                                            | Dec 2026 |
| [PayHere](https://www.payhere.lk/fees)                                                                   | Sri Lanka                                          | 3.30% (Lite plan)                                                                     | Nov 2026 |
| [Khalti](https://khalti.com/payment-gateway/)                                                            | Nepal                                              | On request                                                                            | Dec 2026 |
| [Xendit](https://help.xendit.co/hc/en-us/articles/360039086452-What-are-the-pricing-for-Xendit-products) | Indonesia, Philippines and more                    | Indonesia: 2.9% + IDR 2,000; Philippines: 3.2% + ₱10                                  | Nov 2026 |
| [Paystack](https://support.paystack.com/hc/en-us/articles/360009881920)                                  | Nigeria, Ghana, Kenya, South Africa, Côte d'Ivoire | Nigeria: 1.5% + ₦100, capped at ₦2,000; ₦100 waived under ₦2,500                      | Dec 2026 |
| [Flutterwave](https://flutterwave.com/ng/pricing)                                                        | Nigeria, Kenya, Ghana, South Africa and more       | Nigeria: 2% local; 4.8% international                                                 | Dec 2026 |
| [Telr](https://telr.com/pricing/)                                                                        | UAE, Saudi Arabia, Jordan, Bahrain                 | UAE: 2.25–2.45% + AED 0.50–1 by monthly volume; under AED 10,000/mo a flat AED 249/mo | Dec 2026 |
| [iyzico](https://www.iyzico.com/en/business/easy-pos)                                                    | Turkey                                             | Per merchant, shown in your merchant panel                                            | Dec 2026 |
| [Paymob](https://paymob.com)                                                                             | Egypt and more                                     | Varies by merchant; adjusts as volume grows                                           | Nov 2026 |
| [Mercado Pago](https://www.mercadopago.com.br/ferramentas-para-vender/check-out)                         | Brazil, Argentina, Mexico and more                 | Brazil: credit cards up to 4.98% (less if you wait for the payout); Pix 0.99%         | Dec 2026 |

## Receive Your Payouts

Accounts that give you USD, EUR or GBP bank details, so an MoR, client or marketplace can pay you like a local.

| Provider                                                   | What it does                                                                       | Fees                                                                                                                                                    | Verified |
| ---------------------------------------------------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| [Wise](https://wise.com/us/pricing/receive)                | USD, EUR and GBP account details where you're eligible to hold money               | Free to receive local USD, EUR and GBP payments; USD wire/Swift $6.11                                                                                   | Dec 2026 |
| [Payoneer](https://www.payoneer.com/pricing/)              | Receiving accounts in major currencies; a common MoR payout option                 | Free from other Payoneer accounts and into local-currency receiving accounts, otherwise 1% (min $1); $29.95/yr if you receive under $6,000 in 12 months | Dec 2026 |
| [Airwallex](https://www.airwallex.com/us/business-account) | Business account with local details in multiple currencies; also a gateway (above) | Explore plan $0/mo; FX 0.5% above interbank for major currencies, 1% for others                                                                         | Dec 2026 |
| [Grey](https://grey.co/pricing)                            | USD, GBP and EUR accounts with US, UK and European bank details                    | Free to open; no maintenance fee; deposit fees not listed on pricing page                                                                               | Dec 2026 |

## Can't Use Stripe Where You Live: Open a US Company

A US company can open a Stripe account no matter where you live. It also adds US tax filings every year, so talk to an accountant first.

| Service                                       | Price to start                                                     | Yearly cost after that                                           | Verified |
| --------------------------------------------- | ------------------------------------------------------------------ | ---------------------------------------------------------------- | -------- |
| [Stripe Atlas](https://stripe.com/atlas)      | $500 one time (Delaware company, EIN, first-year registered agent) | $100/yr registered agent                                         | Dec 2026 |
| [doola](https://www.doola.com/pricing/)       | Starter $297/yr + state fees                                       | Same; Tax & Compliance plan $1,999/yr (both discounted at times) | Dec 2026 |
| [Firstbase](https://www.firstbase.io/pricing) | $99 one time + state fee                                           | Registered agent $299/state; optional Firstbase One $2,388/yr    | Dec 2026 |

**A bank account for your US company:**

| Provider                               | Monthly fee                                                               | Fees                                                                    | Who can apply                                                                                                            | Verified |
| -------------------------------------- | ------------------------------------------------------------------------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | -------- |
| [Mercury](https://mercury.com/pricing) | $0                                                                        | Domestic and USD international wires $0; 1% conversion on non-USD wires | US-registered companies; [founders don't need to be US residents](https://mercury.com/faq), with some countries excluded | Dec 2026 |
| [Relay](https://relayfi.com/pricing)   | $0 (Starter); Grow $30; Scale $120 (discounted to $90 for a limited time) | Wire fees not shown in the plan table                                   | Not stated on pricing page                                                                                               | Dec 2026 |

---

## Contributing

Found a provider that's missing, or a fee that changed? Pull requests are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first, or [open an issue](https://github.com/atharvtathe/awesome-payment-gateways/issues/new/choose) without writing any markdown.

## Footnotes

Fees and country support change often. Everything here comes from the providers' public pages and may be out of date, so confirm with the provider before you sign up. This is not financial, legal or tax advice. No listing here is paid or endorsed.
