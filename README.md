# CoinPayments for MyBill

Crypto payments in 100+ coins through CoinPayments, confirmed by an HMAC-SHA512 signed IPN and a transaction status check.

This is the official CoinPayments payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- CoinPayments website: https://www.coinpayments.net
- CoinPayments API documentation: https://www.coinpayments.net/apidoc

## What it does

- Signed webhook notifications

## Supported currencies

USD, EUR, GBP, CAD, AUD, INR, ZAR and BRL

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **CoinPayments** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the CoinPayments credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| API Public Key | text | Yes |
| API Private Key | password | Yes |
| Merchant ID | text | Yes |
| IPN Secret | password | Yes |
| Receive coin | text | No |

- **Merchant ID** — Account Settings > Merchant ID. Every IPN is checked against it.
- **IPN Secret** — Account Settings > Merchant Settings. Without it the IPN cannot be verified.
- **Receive coin** — Coin ticker you want to be paid in, for example BTC, LTCT or USDT.TRC20. Leave empty to let the customer choose at CoinPayments.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-coinpayments/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
