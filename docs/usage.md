---
type: Usage
title: Using the web-app-with-database blueprint
description: Open the app, change it, delete it, and what was tested.
resource: web-app-with-database
tags:
  - krateo
  - blueprint
  - web
  - postgresql
timestamp: 2026-12-31T00:00:00+00:00
---
# Usage

## Open it

```
kubectl -n <namespace> port-forward "$(kubectl -n <namespace> get service -o name -l krateo.io/composition-name=<name>,app.kubernetes.io/name=web-app-with-database)" 8080:80
```
Then open http://localhost:8080. To give it a public address, point your Ingress or Gateway at that Service, port 80.

## Change it later

- **Image, port, health path, app size, copies:** the new version takes over once it answers.
- **Database size:** it can grow, never shrink; a smaller size is refused. A single server restarts when it grows, and the app has no database
  for that time.
- **PostgreSQL's version** comes with the blueprint, not from the form.

## Cost and deletion

- The app and the database use processors and memory of your cluster, and one disk for each database server.
- **Deleting it deletes the database and everything in it, for good.** Nothing is kept. (Only a storage class that keeps volumes, with the
  reclaim policy `Retain`, leaves the disks behind; somebody then has to delete them by hand.)
- **Backups are not included.** Two or three servers protect against a failing server, not against a deletion or a mistake: every server
  holds the same data. When the first server fails, the last moments of writing can be lost. For data that matters, make your own copies, for example with `pg_dump`,
  or set up CloudNativePG's backups.

## Tested

On 1 January 2027, with the published version 0.1.1, in a test cluster with one node (kind, Kubernetes 1.37.0), ordered through Krateo (core-provider 2.13.203), with the
operator from the cloudnative-pg blueprint 0.30.0. All 74 checks passed:

- **Used:** an account, a note and an attached file made in the notes app, and found in PostgreSQL. An image of one's own wrote and read
  through `DATABASE_URL`.
- **Failures:** the app's pod and the database's pod were deleted, and later the first of two database servers. The notes were still there.
- **Two orders side by side:** neither app reaches the other one's database, and neither does another pod.
- **Changes:** three copies, a bigger app and a bigger database, with the data kept. A smaller database was refused and the app went on working.
- **Wrong input:** 12 wrong values were refused in the form.
- **Deleting:** no database, disk or Secret was left, and the other order went on working.

Not tested: a cluster with several nodes, the failure of a whole node, the size large, an update from one version of this blueprint to the
next, and restoring a backup.
