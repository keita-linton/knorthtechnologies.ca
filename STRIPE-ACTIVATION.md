# Stripe activation — Keita only
1. Create Stripe account, enter bank/tax/GST details yourself. No monthly fee; 2.9% + 30c per successful card charge (confirm in Stripe).
2. In Stripe Dashboard > Payment Links, create one link per product with exact price, tax behaviour, shipping/pickup options, quantity limits.
3. In js/store.js set KNORTH_STRIPE.paymentLinks mapping product id to its buy.stripe.com link. Never put secret keys in site code.
4. Enable Apple Pay/Google Pay in Stripe, set receipt emails, refunds/returns policy.
5. Test with Stripe test mode link, then replace with live links.
Multi-item carts use reserve flow until a Checkout Session backend is added; single-item checkout goes straight to Stripe.
