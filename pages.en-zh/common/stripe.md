# stripe

## English introduction

> Interact with a Stripe account.
> More information: <https://github.com/stripe/stripe-cli>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Follow the logs of activity on the account:

`stripe logs tail`

- EN (no matching Chinese example): Listen for events, filtering on events with the name `charge.succeeded` and forwarding them to localhost:3000/events:

`stripe listen --events="{{charge.succeeded}}" --forward-to="{{localhost:3000/events}}"`

- EN (no matching Chinese example): Send a test webhook event:

`stripe trigger {{charge.succeeded}}`

- EN (no matching Chinese example): Create a customer:

`stripe customers create --email="{{test@example.com}}" --name="{{Jenny Rosen}}"`

- EN (no matching Chinese example): Print to JSON:

`stripe listen --print-json`
