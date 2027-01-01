---
type: Architecture
title: web-app-with-database architecture
description: What the blueprint creates and why it is built this way.
resource: web-app-with-database
tags:
  - krateo
  - blueprint
  - web
  - postgresql
timestamp: 2027-01-01T00:00:00+00:00
---
# Overview

| Object | What it is for |
|---|---|
| `Deployment` | the app. It runs without root, with a read-only file system except `/tmp`, and starts when the database answers |
| `Service` | one address inside the cluster, port 80 |
| `Cluster` (`postgresql.cnpg.io`) | PostgreSQL 18 with one, two or three servers. The CloudNativePG operator runs it and makes the password |
| `NetworkPolicy` | lets only this app, the database's own servers and the operator reach the database |
| `ConfigMap` | settings of the example app; not there with an image of your own |
| `ServiceAccount` | only with `serviceAccount.create`: the database's account, under the name you entered |

With a public host name there are also:

| Object | What it is for |
|---|---|
| `Gateway` | the app's own public address, with the ports 80 and 443. agentgateway runs it |
| `HTTPRoute`, twice | https goes to the app; plain http is sent on to https |
| `Certificate` and its `Secret` | cert-manager gets the certificate for the name and renews it |

- **Gateway API, not Ingress:** it is what Krateo's platform installs, with agentgateway. The platform has no Ingress controller.
- **A Gateway for each order, not a place on the platform's shared one:** the shared one takes new names and certificates only from the platform
  team. With an address of its own, an order can't take traffic from another order or from the platform, whatever name it enters.
- **The certificate's Secret is made empty by the chart** and filled by cert-manager, so that it is deleted with the order.
- **The password** is made by the operator in a Secret. It is in no form, value or Helm release; the app reads it from the Secret.
- **The example images** are pinned by digest. For your own image a tag or a digest is required, and the tag `latest` is refused, because
  it can change without anybody ordering it.
- **No DNS record and no backups** are part of it.
