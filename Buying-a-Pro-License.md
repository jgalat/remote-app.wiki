# Buying a Pro License

Pro licenses can be purchased by sending **2 USDC** to a designated wallet address. Once the payment is verified, your pro entitlement is granted and linked to your **App ID**.

You can find your App ID in the app under **Settings > Pro**.

The purchase page is available at [https://remote.jg.ar/buy](https://remote.jg.ar/buy).

## Supported chains

Payments are accepted on the following networks:

- Ethereum
- Base
- Optimism
- Arbitrum
- Polygon

Make sure to send **USDC** (not USDT or other tokens) on one of the supported chains.

## Option 1: Pay with a connected wallet

This is the recommended option. It allows you to recover your App ID later if needed.

1. Go to [https://remote.jg.ar/buy](https://remote.jg.ar/buy) and select the **Pay with Wallet** tab.
2. Connect your wallet (MetaMask or any injected wallet).
3. Enter your **App ID** from the app.
4. Select the **chain** you want to pay on.
5. Click **Pay 2 USDC** and confirm the transaction in your wallet.
6. Wait for the transaction to be confirmed on-chain. The page will show "Confirming..." and then "Activating..." automatically.
7. Once done, you will see a confirmation message.
8. In the app, go to **Settings > Pro** and tap **Restore purchase** to activate your pro features.

If the activation fails after the payment is confirmed (e.g., due to a network error), a **Retry activation** button will appear. This will not send another payment -- it only retries the activation step.

### Recovering your App ID

If you purchased via a connected wallet, you can recover your App ID at any time:

1. Go to [https://remote.jg.ar/buy](https://remote.jg.ar/buy) and select the **Recover** tab.
2. Connect the **same wallet** you used to pay.
3. Enter the **transaction hash** of your original payment.
4. Select the **chain** used for the payment.
5. Click **Sign & Recover** and sign the message in your wallet.
6. Your App ID will be displayed.

This works because the wallet address is stored alongside the purchase. Signing proves you own the wallet, so the App ID can be safely returned.

## Option 2: Pay from an exchange or external wallet

If you do not have a browser wallet, you can send 2 USDC directly from an exchange (e.g., Coinbase, Binance) or any other wallet via a withdrawal.

1. Send **2 USDC** to the recipient address shown on the [buy page](https://remote.jg.ar/buy) on any supported chain.
2. Wait for the transaction to be confirmed.
3. Find the **transaction hash** in your exchange's withdrawal history or in a block explorer.
4. Go to [https://remote.jg.ar/buy](https://remote.jg.ar/buy) and select the **Pay from Exchange** tab.
5. Enter your **App ID**, the **transaction hash**, and select the **chain**.
6. Click **Verify & Activate**.
7. In the app, go to **Settings > Pro** and tap **Restore purchase** to activate your pro features.

**Important:** Since no wallet is linked to the purchase, the App ID **cannot be recovered** if lost. Store your App ID securely.

## Troubleshooting

- **"Transaction not confirmed yet"** -- The transaction has not been included in a block yet. Wait a few minutes and try again.
- **"Transaction failed"** -- The on-chain transaction reverted. Check the transaction on a block explorer.
- **"No matching USDC transfer"** -- The transaction does not contain a USDC transfer to the correct recipient with at least 2 USDC. Verify the chain, token, and amount.
- **"Transaction already used"** -- This transaction hash was already used to activate a license. Each transaction can only be used once.
- **Activation failed after payment** -- If paying via wallet, use the **Retry activation** button. If paying via exchange, go to the **Pay from Exchange** tab and submit the transaction hash manually.

## Contact

For assistance or feedback, reach out at [remote@jg.ar](mailto:remote@jg.ar).
