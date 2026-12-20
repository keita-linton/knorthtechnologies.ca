# Shopify activation — Keita only
1. Create Shopify account, choose Basic plan, enter bank/tax/GST details yourself.
2. Add each store product in Shopify with same name/price; copy each variant ID.
3. In js/store.js set KNORTH_SHOPIFY domain to your myshopify.com domain and variantIds mapping product id to variant ID.
4. Enable Shopify Payments, Shop Pay, Apple Pay, Google Pay, PayPal, taxes AB GST 5% / SK GST+PST, shipping zones/rates, Edmonton pickup.
5. Test one checkout in Shopify test mode, then go live.
Until then shop uses reserve + secure payment link flow; no payment taken on site.
