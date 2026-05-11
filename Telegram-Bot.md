# Telegram Bot

An alternative way to purchase a [[Pro]] license for users in regions where the **Google Play Store** is unavailable, disabled, or refuses card payments.

- **Handle:** [@remote_for_transmission_bot](https://t.me/remote_for_transmission_bot)
- **Price:** $2 USD in crypto (same as the in-app Pro upgrade)
- **What you get:** a single-use Google Play promo code that unlocks Pro on your Google account

## When to use it

Use the bot **only** if you cannot buy Pro through Google Play. If Google Play works for you, the standard in-app upgrade (Settings → Pro) is simpler, supports refunds through Google, and is automatically restored when you switch devices.

## How it works

1. Open Telegram and message [@remote_for_transmission_bot](https://t.me/remote_for_transmission_bot).
2. Send `/buy`. The bot replies with a payment link to a hosted [NOWPayments](https://nowpayments.io) checkout page.
3. Open the link, pick your crypto, and pay. The page shows the exact amount and a wallet address (or a QR code).
4. Once the payment confirms on-chain, the bot DMs you a **Google Play promo code**.
5. Redeem the code on Google Play (see below). Open the app — Pro is unlocked on that Google account.

The whole flow is automated. You don't need to message anyone — the bot detects the payment via webhook and delivers the code within minutes of confirmation.

## Supported payment options

You can pay with **USDC** or **USDT** on a low-fee chain — Base, Arbitrum, Polygon, Optimism, Solana, BSC, and others. Several native coins (TRX, LTC, BCH, SOL, TON, XRP, XLM, etc.) are also accepted. The exact list is shown on the payment page.

**Avoid Bitcoin or Ethereum L1** — network fees on those chains can easily exceed the $2 price. Use Lightning, an L2, or a stablecoin on a cheap chain.

## Bot commands

| Command | What it does |
|---|---|
| `/start` | Greeting and overview |
| `/buy` | Get a payment link. If you already have an open invoice, the bot re-sends the same one |
| `/status` | Status of your most recent invoice |
| `/help` | List available commands |

## Redeeming the code

After payment confirms, you'll receive a message containing your promo code. To redeem:

1. **Tap the redeem link** the bot sends (`https://play.google.com/redeem?code=...`) on the Android device where the app is installed. Google Play opens with the code pre-filled.
2. Or open the **Play Store** → tap your profile → **Payments & subscriptions** → **Redeem gift code** → paste the code.

Pro is then unlocked for the Google account you used to redeem. Like any Google Play purchase, the entitlement follows that account across reinstalls and devices.

**Save the code somewhere safe.** The bot marks it as used immediately after delivery and cannot reissue it.

## Privacy

The bot only stores your Telegram user ID and the payment record (invoice ID, status, which code was assigned). No real name, no email, no wallet address.

## If something goes wrong

- **Payment didn't confirm:** crypto payments can take a few minutes to a few hours depending on chain congestion. Run `/status` to see the current state.
- **Paid the wrong amount (underpayment):** the bot will message you and ask you to contact support. The code is not delivered automatically in this case.
- **Code didn't work in Google Play:** Google Play promo codes have their own expiration set on Google's side. If the code is rejected at redemption time, contact support with your invoice ID.
- **General support:** [remote@jg.ar](mailto:remote@jg.ar) or DM [@jgalat](https://t.me/jgalat) on Telegram.

See also: [[Billing]] for details on how purchases are tied to Google accounts.
