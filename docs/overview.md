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
timestamp: 2026-12-31T00:00:00+00:00
---
# Overview

| Object | What it is for |
|---|---|
| `Deployment` | the app. It runs without root, with a read-only file system except `/tmp`, and starts when the database answers |
| `Service` | one address inside the cluster, port 80 |
| `Cluster` (`postgresql.cnpg.io`) | PostgreSQL 18 with one, two or three servers. The CloudNativePG operator runs it and makes the password |
| `NetworkPolicy` | lets only this app, the database's own servers and the operator reach the database |
| `ConfigMap` | settings of the example app; not there with an image of your own |

- **The password** is made by the operator in a Secret. It is in no form, value or Helm release; the app reads it from the Secret.
- **The example images** are pinned by digest. For your own image a tag or a digest is required, and the tag `latest` is refused, because
  it can change without anybody ordering it.
- **No public address, no certificate and no backups** are part of it.
