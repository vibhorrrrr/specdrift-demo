# specdrift demo

A live demo of [specdrift](https://github.com/vibhorrrrr/specdrift), the GitHub bot that spots a breaking change in an upstream API and opens a pull request that fixes your client code.

This repo holds `ledgerly/`, a small hand-written Python client for the fictional Ledgerly payments API, written against **v1**. `.specdrift/spec.json` is the v1 spec the client was last checked against.

The [specdrift workflow](.github/workflows/specdrift.yml) checks the "upstream" spec, which is now **v2**: `/charges` became `/payments`, two fields (`customer_email`, `amount_cents`) and a query parameter (`limit`) were renamed, `currency` became required and `fee_cents` was removed. specdrift opened a pull request that rewrites the five mechanical changes, runs the tests against the new API, and points at the exact lines for the two changes that need a person.

See the [pull requests](../../pulls) for the result.
