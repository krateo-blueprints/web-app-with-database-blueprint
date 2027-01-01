---
type: Configuration
title: web-app-with-database configuration
description: Every field of the form, and what an app must do to work with the blueprint.
resource: web-app-with-database
tags:
  - krateo
  - blueprint
  - web
  - postgresql
timestamp: 2027-01-01T00:00:00+00:00
---
# Configuration

| Field | Default | Meaning |
|---|---|---|
| `image` | empty | a public image with a fixed tag or a digest; empty for the notes app |
| `port` | `8080` | where your app listens, 1024 or higher |
| `healthPath` | `/` | a path that answers when your app is ready |
| `host` | empty | the public host name; empty: the app is reachable inside the cluster only |
| `certificateIssuer` | `krateo-selfsigned-ca` | only used with a host name: the cert-manager `ClusterIssuer` that signs the certificate |
| `copies` | `1` | copies of the app, 1 to 10 |
| `size` | `small` | each copy: small half a processor and 256 MiB, medium 1 and 1 GiB, large 2 and 4 GiB |
| `databaseSize` | `small` | small one server with 5 GiB, medium two with 20 GiB each, large three with 100 GiB each |
| `serviceAccount.name` | empty | the ServiceAccount of the database can be named. The name is final |
| `serviceAccount.create` | `false` | the blueprint makes that account |

`global` is filled in by Krateo. Any other field is refused.

## The public host name

- **Format:** the name alone, in lowercase, with at least one dot. A scheme, port, path, wildcard or IP address is refused, and so are names that
  end in `.svc` or `.cluster.local`, because they belong to the inside of the cluster.
- **Only with an image of your own.** Whoever opens the notes app first becomes its administrator, so a host name with an empty image is refused,
  in a new order and in a change.
- **Certificate issuer:** `krateo-selfsigned-ca` comes with Krateo's ingress blueprints. Browsers warn about it until they trust that authority.
  For a certificate every browser accepts, enter an issuer that proves the name through DNS, such as `krateo-acme-dns01`, if your platform team
  has set it up. **An issuer that proves the name over http, such as `krateo-acme`, does not work here:** it answers on the platform's address,
  and your name points at the app's own.
- An issuer signs whatever name an order asks for. A platform team that wants to limit the names does that in cert-manager, not here.

## The database's ServiceAccount

The ServiceAccount of the database can be named, with `serviceAccount.name` (the `Cluster`'s `spec.serviceAccountName`). It is off by
default: the CloudNativePG operator then makes an account with the database's own name, `<name>-db`. `<name>` is the order's name; for a name
that is long, has a dot or starts with a digit, look it up: `kubectl -n <namespace> get clusters.postgresql.cnpg.io`.

**The name is final.** It can't be changed later; the operator refuses another one.

| The database | `serviceAccount.name` | `serviceAccount.create` |
|---|---|---|
| exists already | `<name>-db`, the account it has; no other name | `false` |
| is new, with an account made by this blueprint | a name other than `<name>-db` | `true` |
| is new, with an account you made before | that account's name | `false` |

**An account made with `serviceAccount.create` stays** after the order is deleted, and when `create` is turned off. Delete it by hand when no database
uses it: `kubectl -n <namespace> delete serviceaccount <name>`. A new order can't make an account of that name again while it is there; with
`create: false` it can use it.

The name is lowercase letters, digits and hyphens, at most 253 characters. CloudNativePG accepts no dots.

About an account the operator did not make, from CloudNativePG 1.31.0
([security](https://github.com/cloudnative-pg/cloudnative-pg/blob/v1.31.0/docs/src/security.md#using-a-shared-serviceaccount),
[source](https://github.com/cloudnative-pg/cloudnative-pg/blob/v1.31.0/internal/controller/cluster_create.go)):

- the operator only checks that it exists, and does not change it. Without it the database waits.
- the operator makes the database's `Role` and `RoleBinding` for that account itself. It does not move an existing binding to another account.
- the operator adds no image pull secrets to it. If the database's image needs one, put it on the account.

## What your app must do

- read its connection from `DATABASE_URL` (`postgresql://...`), or from `PGHOST`, `PGPORT`, `PGDATABASE`, `PGUSER` and `PGPASSWORD`
- listen on the port you enter, on all addresses. It also gets the port as `PORT`
- run as the user 10001 without root, and write files only to `/tmp`, which is emptied whenever a copy is replaced. Everything that must stay
  belongs in the database
- answer on the health path with a status from 200 to 399, whatever host name it is asked for
- with a public host name: it is reached over plain http inside the cluster and finds the name, `https` and 443 in the headers `X-Forwarded-Host`,
  `X-Forwarded-Proto` and `X-Forwarded-Port`
- create its own tables. With two or more copies, they may start at the same moment

The app starts only when the database answers. If the database goes away later, the app is not restarted for it.
