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
timestamp: 2026-12-31T00:00:00+00:00
---
# Configuration

| Field | Default | Meaning |
|---|---|---|
| `image` | empty | a public image with a fixed tag or a digest; empty for the notes app |
| `port` | `8080` | where your app listens, 1024 or higher |
| `healthPath` | `/` | a path that answers when your app is ready |
| `copies` | `1` | copies of the app, 1 to 10 |
| `size` | `small` | each copy: small half a processor and 256 MiB, medium 1 and 1 GiB, large 2 and 4 GiB |
| `databaseSize` | `small` | small one server with 5 GiB, medium two with 20 GiB each, large three with 100 GiB each |

`global` is filled in by Krateo. Any other field is refused.

## What your app must do

- read its connection from `DATABASE_URL` (`postgresql://...`), or from `PGHOST`, `PGPORT`, `PGDATABASE`, `PGUSER` and `PGPASSWORD`
- listen on the port you enter, on all addresses. It also gets the port as `PORT`
- run as the user 10001 without root, and write files only to `/tmp`, which is emptied whenever a copy is replaced. Everything that must stay
  belongs in the database
- answer on the health path with a status from 200 to 399, whatever host name it is asked for
- create its own tables. With two or more copies, they may start at the same moment

The app starts only when the database answers. If the database goes away later, the app is not restarted for it.
