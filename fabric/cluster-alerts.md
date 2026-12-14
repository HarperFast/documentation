---
title: Alerts from Your Applications
---

# Alerts from Your Applications

Code running on a Harper Fabric cluster can raise an alert about that cluster, and resolve it again, by recording its status with Harper's `logger.status()`. Fabric reads each node's status about every 90 seconds and raises, updates and ends the cluster's alerts from what it reads. Your code needs no credential for this and makes no outbound call: it only records its own state on the node.

An alert raised this way appears with the cluster's other alerts, marked as coming from your application. Its message is the text your code recorded, so write it for the person who will read it on their phone: say what is wrong and what to do.

Component status requires Harper <VersionBadge version="v5.4.0" /> on the cluster.

## Raising and resolving an alert

Name the problem with a key of your own, and log the message at the level it deserves:

```javascript
logger
	.status({ problem: 'payments.webhook' })
	.error('Stripe webhooks are failing with 401. Rotate the signing secret in Settings → Payments.');
```

The key identifies the alert: recording the same key again updates it rather than raising another. When the problem is gone, resolve the key:

```javascript
logger.status({ resolves: 'payments.webhook' }).info('Stripe webhooks are being accepted again.');
```

For a problem that clears itself, pass `expires`, in seconds, and Harper sets the key back to healthy once that long passes without the key being recorded again:

```javascript
logger.status({ problem: 'queue.backlog', expires: 300 }).warn('The order queue is more than 10,000 messages behind.');
```

The level comes from the log method you call:

| Call                                                           | Status level |
| -------------------------------------------------------------- | ------------ |
| `.error(…)`, `.fatal(…)`                                       | `error`      |
| `.warn(…)`, `.notify(…)`, `.info(…)`, `.debug(…)`, `.trace(…)` | `warning`    |

Harper keeps the first 500 characters of the message and removes credentials from any URL in it. Do not put secrets or personal data in a status message: it is shown to everyone who can view the cluster, and sent to their phones.

## What pages, and when

Fabric pages from a status only after it has held for the cluster's hold time, 5 minutes unless you change it: the node reported the key at that level on every read across those minutes. One missed read does not start the count again. A status that flickers on and off for less than that pages no one.

By default:

| Status                                                   | Raises                                              |
| -------------------------------------------------------- | --------------------------------------------------- |
| A key your code reports at `warning`                     | A warning alert (a Time Sensitive notification)     |
| A key your code reports at `error`                       | A critical alert (a Critical Alert, if allowed)     |
| Harper's disk, memory or CPU health check at `warning`   | A warning alert                                     |
| Harper's disk, memory or CPU health check at `error`     | A critical alert                                    |
| Every serving node's `availability` set to `Unavailable` | A critical alert: the cluster is serving no traffic |

Harper's health checks report as `system.disk`, `system.memory` and `system.cpu`, against the node's own storage quota and memory and CPU limits.

When a cluster has more than one node, Fabric judges the cluster as a whole:

- A key raises an alert as soon as any serving node has held it for the hold time. If nodes report it at different levels, the higher one counts.
- The alert ends once the hold time has passed since any node last reported it, and every node that reports status has answered twice since without it. A node that could not be read keeps the alert open, and so does a faulted, updating or restarting node that still reports the key. A node running a Harper too old to report status does not.
- If a critical key is still reported, but now only as a warning, the critical alert ends with a notification that says so.
- If a key that raised a warning goes on to raise a critical alert, the warning closes quietly and the critical alert takes over.
- Taking some nodes out of rotation pages no one. The `availability` alert fires only when every serving node has been `Unavailable` for the hold time, and ends once one reports `Available` again. Nodes that stop reporting do not end it, and neither do nodes that are updating or restarting. [Load Balancing and Node Availability](./load-balancing.md) explains the `availability` record.

## Who is paged

The alert goes to the cluster's alert list, where everyone who can view the cluster sees it. Each person decides for themselves, per cluster, whether its alerts reach their phone, and whether critical alerts may break through Do Not Disturb. They can also turn off notification previews in their phone's settings to keep the message off their lock screen.

## Changing what pages

Each cluster has one alert policy, which anyone who can update the cluster may change. It sets:

- the hold time, from 1 to 60 minutes;
- what a `warning` and an `error` from your code raise: nothing, a warning alert, or a critical alert;
- the same for Harper's health checks;
- what every serving node being `Unavailable` raises.

Change it in Studio, on the cluster's **Alerts** page, or with the Fabric API:

```bash
curl -X PUT https://fabric.harper.fast/ClusterAlertPolicy/<cluster id> \
  -H "Authorization: Bearer $FABRIC_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "holdMinutes": 10,
    "application": { "warning": "off", "error": "critical" },
    "healthChecks": { "warning": "warning", "error": "critical" },
    "drained": "critical"
  }'
```

Every field is required. `GET` on the same path returns the policy in effect, with `isDefault: true` for a cluster that has none of its own, and `DELETE` puts the cluster back on the defaults. A change applies within a minute. An alert the new policy cannot raise at all ends within a minute, and one it no longer raises at the level reported ends once the hold time has passed since it was last seen, both without a notification; one it still raises stays open until what it is about clears.
