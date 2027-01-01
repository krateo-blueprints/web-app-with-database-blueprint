---
type: Log
title: web-app-with-database changelog
description: Notable changes to the blueprint.
resource: web-app-with-database
tags:
  - krateo
  - changelog
  - log
timestamp: 2027-01-01T00:00:00+00:00
---
# Log

## Not released yet

The ServiceAccount of the database can be named. It is optional and off by default.

## 0.2.0

A public host name, if you want one: the app answers over https at an address of its own, with a certificate. Empty means as before: inside the
cluster only. A host name needs an image of your own.

The database no longer waits for its clients before a restart, so the app is without it for a shorter time. CloudNativePG 0.29.1 is now enough.

## 0.1.1

First version: an app from its container image, a PostgreSQL database of its own, and a firewall around the database. Alpha.
0.1.0 was never published: its release check stopped.
