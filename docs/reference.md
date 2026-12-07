# CoinPayments integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `coinpayments`
- Class: `Modules\PaymentGateways\Coinpayments\CoinpaymentsGateway`
- Installed path: `modules/payment-gateways/coinpayments/CoinpaymentsGateway.php`

## Features

- `webhooks` — signed webhook notifications

## Settings

- `public_key` (text), required — API Public Key
- `private_key` (password), required — API Private Key
- `merchant_id` (text), required — Merchant ID. Account Settings > Merchant ID. Every IPN is checked against it.
- `ipn_secret` (password), required — IPN Secret. Account Settings > Merchant Settings. Without it the IPN cannot be verified.
- `receive_currency` (text) — Receive coin. Coin ticker you want to be paid in, for example BTC, LTCT or USDT.TRC20. Leave empty to let the customer choose at CoinPayments.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
