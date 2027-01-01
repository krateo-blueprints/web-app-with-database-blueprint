# web-app-with-database-blueprint

After this, you can open your app, and it keeps its data in its own PostgreSQL database.

**Status: beta.** The published version 0.1.1 was used in a test cluster on 1 January 2027. What is new in 0.2.0 was tested before it was published. See [what was tested](docs/usage.md#tested).

## What is this

A Krateo blueprint with a form of nine fields. It gives you:

- your app, from its container image, in as many copies as you ask for
- a PostgreSQL 18 database of its own, with a generated password that nobody types and no form shows
- a firewall inside the cluster: only this app, the database's own servers and the CloudNativePG operator reach the database. It works where
  the cluster's network enforces NetworkPolicies; most do, some small test clusters don't
- one address inside the cluster for the app
- if you enter a public host name: an address of its own for your app, where it answers over https with a certificate

No app yet? Leave the image empty. You get [Memos](https://github.com/usememos/memos), a small notes app: open it, create the first account,
write a note. It was chosen because it is one small image (about 31 MB), actively maintained, open source (MIT), runs without root, and
keeps accounts, notes and attached files in PostgreSQL, so you can see that the data stays.
**The first account becomes the administrator,** so open the app and create it before you share the address.

## Install

It needs, before you order:

- the CloudNativePG operator, from the **cloudnative-pg** blueprint 0.29.1 or later. One per cluster is enough
- a default storage class. To let the database grow later, that class must allow its volumes to expand

Only for an order with a public host name, it also needs:

- [agentgateway and the Gateway API](https://github.com/krateo-blueprints/ingress-blueprint), and a cluster that can hand out load balancer addresses
- cert-manager with an issuer. Krateo's ingress blueprints bring both, with the issuer `krateo-selfsigned-ca`
- a DNS record that points the name at the app's address. You make it once the order runs

Without the operator the order isn't carried out: its message ends with `NoKindMatchError`. Krateo doesn't show there which kind is missing. Without a default storage class the database keeps waiting for a disk and the app waits for it.

Then register it with [chart/compositiondefinition.yaml](chart/compositiondefinition.yaml), with `CHART_VERSION` replaced by a released
version, and order it in Krateo's portal, or with [examples/basic](examples/basic/README.md). How to open the app, change it and
delete it: [docs/usage.md](docs/usage.md).

**Deleting it deletes the database and everything in it, for good. Backups are not included.**

## Configure

| Field | Meaning |
|---|---|
| Your app's image | a public image with a fixed tag or a digest; empty for the notes app |
| Port | where your app listens, 1024 or higher |
| Health path | a path that answers when your app is ready |
| Public host name | the name people open your app at, for example `shop.example.com`; empty: inside the cluster only. Needs an image of your own |
| Certificate issuer | only with a host name: who signs the certificate |
| Copies of the app | 1 to 10 |
| App size | small, medium or large |
| Database size | small (one server, 5 GiB), medium (two servers, 20 GiB each) or large (three servers, 100 GiB each) |
| Database's ServiceAccount | optional: [the ServiceAccount of the database can be named](docs/configuration.md#the-databases-serviceaccount): operator, existing or create |

What your app must do to work with it: [docs/configuration.md](docs/configuration.md).

## Examples

- [examples/basic](examples/basic/README.md): the notes app, and an app of your own.

## Docs

- [docs/index.md](docs/index.md), [docs/overview.md](docs/overview.md), [docs/usage.md](docs/usage.md),
  [docs/configuration.md](docs/configuration.md), [docs/api.md](docs/api.md), [docs/examples.md](docs/examples.md),
  [docs/release.md](docs/release.md), [docs/log.md](docs/log.md)

## Develop & release

```sh
helm lint --strict "$(hack/stamp.sh)"
```

A release is a plain `X.Y.Z` tag on a commit of `main` that passed `lint`; see [docs/release.md](docs/release.md).
