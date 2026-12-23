---
title: Backup and Restore
---

# Backup and Restore

A Harper Fabric cluster keeps a full copy of each database on every node, unless you have set up sharding. That protects you from losing a node or a region. It does not protect you from a bad write: a mistaken delete, a faulty deploy or a bad data load replicates to every node like any other change.

This page covers how to keep your own backups of a cluster Harper hosts, and what a restore involves there. For a self-hosted cluster, where you control the hosts, follow [Backup and Recovery](/learn/administration/backup-and-recovery) instead. For the operations themselves, see the [Backups reference](/reference/v5/backups/overview).

## What handles each kind of failure

| What went wrong                                           | What handles it                                                                                                                                                                                                          |
| --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| A node or a region is down                                | Replication and the load balancer. Fabric stops sending new connections to a node that fails its [status check](/fabric/load-balancing), and the other nodes keep serving. Nothing is restored.                          |
| Some records were changed or deleted by mistake           | Repair those records. Find the last good version with [`read_audit_log`](/reference/v5/database/transaction#read_audit_log) and write it back. A full restore would also undo every correct write made since the backup. |
| Much of a database is wrong, or the whole cluster is lost | A restore from a backup that you took and stored off the cluster.                                                                                                                                                        |

## What is different on a hosted cluster

- Fabric has no managed backup or restore. You take backups with [`get_backup`](/reference/v5/backups/operations#get_backup) and keep them in storage you control.
- You have the Operations API but no shell on a node, and you cannot stop Harper on it or detach it from its peers. The parts of [Backup and Recovery](/learn/administration/backup-and-recovery) that need those do not apply.
- A restore refuses to run on a node that has replication peers. See [Restore a multi-node cluster](#restore-a-multi-node-cluster).

## Take a backup

`get_backup` streams a full snapshot of one database from a running node to the machine that asked for it. Nothing is stored on the node.

You need:

- A cluster user with the `super_user` role. Backup operations cannot be granted to any other role.
- A database on the RocksDB storage engine <EngineBadge engines="RocksDB" />. `get_backup` has streamed RocksDB databases since v5.2.0.
- The Operations API URL of one node. The [Fabric API](/fabric/api-reference) returns each instance of a cluster with its `instanceFqdn` and `operationsApiPort`, and the instance's Operations API is at `https://<instanceFqdn>:<operationsApiPort>`. Send backup commands to that node URL, not to the cluster's hostname. You then know which node the snapshot came from, and a retry reaches the same node.

From a machine with the Harper CLI:

```bash
harper login <node URL>
harper get_backup database=data target=<node URL> out=./data.tar.gz
```

Or over HTTP, from a scheduler that has no CLI:

```bash
curl --fail --silent --show-error --request POST '<node URL>' \
  --user "$HARPER_USERNAME:$HARPER_PASSWORD" \
  --header 'Content-Type: application/json' \
  --data-raw '{ "operation": "get_backup", "database": "data" }' \
  --output ./data.tar.gz
```

The file is a gzipped `tar` archive of the database's current state: every table, the transaction log, and any file-backed blobs. Its first entry, `harper-backup.json`, records the Harper version and what a reader needs to restore it. Archives made before v5.3.2 have no such entry.

Each call backs up one database. Run it for `data` and for every other database your applications use.

Do not rely on a backup of the `system` database. It holds the cluster's users and roles, but also its list of nodes, and restoring it needs Harper stopped on the node. See [What a backup does not bring back](#what-a-backup-does-not-bring-back).

:::warning
<VersionBadge type="changed" version="v5.5.0" /> Before v5.5.0, a snapshot taken while the database is being written to can restore without some writes that were acknowledged before the snapshot started. On an earlier version, pause bulk loads and other heavy writers while the snapshot runs.
:::

If the cluster is sharded, one node does not hold the whole database, and one snapshot is not a full backup. Contact Harper Support before you rely on this procedure.

### Schedule it and store it

Fabric has no backup scheduler. Run the command from your own scheduler, as often as the amount of data you can afford to lose requires.

For each archive:

1. Check that the download completed: the command exited with success, and `gzip -t <file>` passes.
2. Record its SHA-256, the database name, the node it came from, the time, and the cluster's Harper version.
3. Upload it to storage that the cluster cannot reach and that the backup job cannot delete from, then read back the stored object's size and checksum.
4. Alert when the newest verified archive is older than your recovery point allows.

[Get a copy off the node](/learn/administration/backup-and-recovery#get-a-copy-off-the-node) has more on manifests and retention.

Managed backups (`create_backup`) also run on a hosted node, but they are stored on that node and use its storage. They are no help if the node or the cluster is lost.

## Test that a backup restores

An archive you have never restored is not yet a backup. Restore one on a schedule into a Harper instance that has no replication peers, on the same Harper version as the cluster.

<VersionBadge version="v5.5.0" /> Restore the archive with one command:

```bash
harper restore_backup database=data file=./data.tar.gz target=<test instance URL>
```

Add `on_restart=true` when an application deployed to the instance uses the database: the restore is then applied at the next startup, before applications load. The restore runs as a job; poll it with [`get_job`](/reference/v5/operations-api/operations#get_job). See [restoring a `get_backup` archive](/reference/v5/backups/operations#restoring-a-get_backup-archive) for what it checks.

Before v5.5.0, `restore_backup` cannot read the archive. Restore it into a Harper you run yourself with the [manual procedure](/reference/v5/backups/overview#example-download-a-snapshot-and-restore-it-manually).

Then check what your application depends on: record counts, blobs, and the queries behind your most important pages. Record how long the restore took.

## Restore

### Repair specific records

If a recent good version of a record exists, find it with [`read_audit_log`](/reference/v5/database/transaction#read_audit_log) and write it back to the live table. The cluster keeps serving and nothing else changes.

If the good version is older than the transaction log reaches, restore your last good archive into a separate instance as in [Test that a backup restores](#test-that-a-backup-restores), read the good records there, and write them back to the live cluster.

### Restore a multi-node cluster

A restore cannot run on a node that has replication peers, because replication would either undo the restore or spread it. Restoring the same archive onto every node does not work either: each node would treat the restored records as its own writes. A cluster is restored by restoring one node that has no peers, then adding the other nodes so that each is built from it.

On a hosted cluster you cannot detach a node from its peers, so you cannot do this yourself. Contact Harper Support. Have ready:

- The cluster and the database to restore.
- The archive: its name, the time it was taken, its SHA-256, and the Harper version it was taken on.

Everything written after the archive was taken is lost. If your data is loaded from upstream systems, plan how you will replay the loads that ran after the backup.

## What a backup does not bring back

An archive holds one database. After a cluster is rebuilt from it:

- **Users and roles** live in the `system` database and are not in the archive. Keep the output of [`list_roles` and `list_users`](/reference/v5/users-and-roles/operations) with your backups, and recreate them with `add_role` and `add_user`. Passwords are not included; set them again.
- **Applications** are redeployed from your source repository or CI pipeline. See [Deploy Applications](/fabric/managing-applications).
- **Full-text and vector indexes** rebuild on their own after the restore, and searches that use them return `503` until they finish.
- **Hostnames** change if the restore produced a new cluster. Point your [custom domain](/fabric/custom-domains) or your CDN's origin at it.
