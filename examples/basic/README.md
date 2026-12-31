---
type: Example
title: Basic web-app-with-database example
description: The notes app with its own database, and how to order your own app.
resource: web-app-with-database
tags:
  - krateo
  - example
timestamp: 2027-01-01T00:00:00+00:00
---
# Basic example

[composition.yaml](composition.yaml) orders the notes app with a small database.

```sh
kubectl create namespace my-team
kubectl apply -f composition.yaml
kubectl -n my-team wait webappwithdatabases.composition.krateo.io/notes --for=condition=Ready --timeout=10m
```

Replace `v0-1-1` with the version you registered (dots as dashes). For your own app, fill in `spec`:

```yaml
spec:
  image: ghcr.io/example/shop:1.4.2
  healthPath: /healthz
  copies: 2
  # Optional: the app answers at https://shop.example.com. What this needs: ../../docs/usage.md
  host: shop.example.com
  databaseSize: medium
```
