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
timestamp: 2027-01-01T00:00:00+00:00
---
# Usage

## Open it

```
kubectl -n <namespace> port-forward "$(kubectl -n <namespace> get service -o name -l krateo.io/composition-name=<name>,app.kubernetes.io/name=web-app-with-database)" 8080:80
```
Then open http://localhost:8080.

## Give it a public host name

Enter the name in the form, with an image of your own. It can be added, changed and removed at any time. Then:

1. Find the address:
   ```
   kubectl -n <namespace> get gateway -l krateo.io/composition-name=<name>
   ```
2. Point the name at that address in your DNS: an A record for an IP address, a CNAME for a name.
3. Open `https://<host name>`. Plain http only sends people on to https.

If the page doesn't open, look at the certificate: `kubectl -n <namespace> get certificate -l krateo.io/composition-name=<name>` shows whether it
is ready. The issuer must exist, see [configuration.md](configuration.md#the-public-host-name).

- **Every order with a host name gets an address of its own.** On most clouds that is a load balancer, which costs money.
- **Two orders with the same name:** both are accepted, each with its own address and certificate. Visitors go where DNS points, so the second order
  takes nobody away from the first. Krateo doesn't warn you about it.
- **The DNS record stays yours.** The blueprint tells external-dns to skip its routes. external-dns joins the addresses of all routes with the same
  name into one record, so an order could otherwise draw part of the visitors away from an app that already has that name.
- **Removing the name** removes the address, the certificate and its Secret. Remove your DNS record too: the address may be given to somebody else.

## Change it later

- **Image, port, health path, app size, copies:** the new version takes over once it answers.
- **Database size:** it can grow, never shrink; a smaller size is refused. A single server restarts when it grows, and the app has no database
  for that time.
- **Public host name:** adding, changing or removing it doesn't restart the app. After a change the old certificate stays until the new one is there.
- **PostgreSQL's version** comes with the blueprint, not from the form.
- **With `kubectl`, right after an update of the blueprint:** for some minutes the cluster still offers the version before as well, and `kubectl`
  may pick that one. It then warns about an `unknown field` and drops what is new, such as `host`. Name the version in the command, for example
  `kubectl -n <namespace> edit webappwithdatabases.v0-2-0.composition.krateo.io <name>`.

## Cost and deletion

- The app and the database use processors and memory of your cluster, and one disk for each database server. A public host name
  adds one small gateway and a load balancer.
- **Deleting it deletes the database and everything in it, for good.** Nothing is kept. (Only a storage class that keeps volumes, with the
  reclaim policy `Retain`, leaves the disks behind; somebody then has to delete them by hand.)
- An account that `serviceAccount: create` made stays, see [configuration.md](configuration.md#the-databases-serviceaccount).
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

**The published version 0.2.0** on 1 January 2027, in test clusters with two and three nodes. All checks passed, 178 for the first point, 119 for the others:

- **Public host name:** with agentgateway and cert-manager the app answered at its name over https, and plain http only sent people on. Another name got
  nothing. Two orders with the same name each kept their own address. The name was changed, removed and added again while the app went on
  working. Wrong names were refused. What 0.1.1 was tested for was repeated as well.
- **The database's ServiceAccount:** every choice, and changes between them, with the CloudNativePG operator 1.30.1; before publishing also with 1.31.0. Each time the
  database's pod was deleted, and the database came back with its data.
- **Update from 0.1.1, back to it, and forward again:** the data was kept, and the update restarted nothing.

Not tested: a public host name with a real DNS record and a public certificate, a cloud's load balancer, the failure of a whole node, the size large, and restoring a backup.
