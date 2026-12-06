# btc-price-alert

Push notifications with the Bitcoin price in USD every 30 minutes.

Example: `BTC: $98,123 USD ▲ +0.23%`

## How it works

A GitHub Actions workflow fetches the BTC-USD price from Coinbase and sends it to a private [ntfy](https://ntfy.sh) topic, which pushes it to a phone.

## Setup

1. Fork or copy this repo.
2. Install the ntfy app and subscribe to a long, random topic name.
3. Add that topic name as a repository secret called `NTFY_TOPIC`.
4. Run the workflow once from the Actions tab to test it.
