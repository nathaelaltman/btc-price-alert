# btc-price-alert

Push notifications with the Bitcoin price in USD every 30 minutes.

Example: `BTC: $98,123 USD ▲ +0.23%`

## How it works

A GitHub Actions workflow fetches the BTC-USD price from Coinbase and sends it to a private [ntfy](https://ntfy.sh) topic, which pushes it to a phone. [cron-job.org](https://cron-job.org) triggers the workflow every 30 minutes.

## Setup

1. Fork or copy this repo.
2. Install the ntfy app and subscribe to a long, random topic name.
3. Add that topic name as a repository secret called `NTFY_TOPIC`.
4. Create a cron-job.org job that sends a `POST` with body `{"ref":"main"}` to `https://api.github.com/repos/<user>/btc-price-alert/actions/workflows/btc.yml/dispatches` every 30 minutes. Authenticate with a fine-grained token (Actions: read and write) in an `Authorization: Bearer <token>` header.
