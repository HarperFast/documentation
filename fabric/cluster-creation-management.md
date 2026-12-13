---
title: Cluster Creation & Management
---

# Cluster Creation & Management

## What is a Cluster?

A cluster is a group of instances managed together to run applications and services within a Harper organization; it is the deployable environment where your workloads live. Clusters can be created and managed directly from the Fabric Studio UI (no DevOps required!)

## Creating a Cluster

1. Navigate to your organization page.
2. Click the "+ New Cluster" button in the upper right of the sub-menu.
3. Enter the required fields:
   - **Cluster Name**: A unique name for your cluster within the organization.
   - **Harper Deployment**: Choose between Colocated, Dedicated, or Self-hosted (see below for details).
   - **Performance & Usage**: Select the cluster size that best fits your needs. Examples include Free, Medium, High, Very High.
   - **Host Name (Full Host Name)**: Enter the host name for your cluster. This will be part of the URL used to access your cluster (e.g., `<cluster name>.<your organization subdomain>.harperfabric.com`).
   - **Region**: Select the geographic region where you want your cluster to be hosted. Examples include US, Global, Europe.
   - **Estimated P90 Latency, Distribution**: Displays estimated latency based on your selected region and instance size.
4. Click the "Confirm Payment Details" or "Create New Cluster"(if you chose the free tier) button on the bottom right of the page.
5. \*Confirm or replace the preferred payment method. Add a new card if necessary
6. Cluster will begin provisioning as soon as you complete your selections.

## Editing a Cluster

To edit an existing cluster:

1. Navigate to your organization page.
2. Locate the cluster you want to edit in the list of clusters.
3. Click the three dots menu next to the cluster name and select "Edit" from the dropdown.
4. Make the necessary changes to the cluster configuration such as:
   - Performance & Usage
   - Modifying the Region location and Estimated P90 Latency
   - Adding or removing additional regions.
5. Click the "Save Changes" or "Confirm Payment Details" button to summarize and apply your modifications.

On a sharded cluster, a change that removes instances must leave each owning shard enough running owners. See [Scaling a Sharded Cluster](#scaling-a-sharded-cluster).

## Sharded Clusters

A sharded cluster splits the records of its `@sharded` tables among groups of instances called shards. Each owner instance keeps every record of its shard. Fabric assigns each instance a shard and refuses removals that would leave a shard with too few owners. Which tables are sharded is up to your application's schema. See [Schema-defined sharding](/reference/v5/replication/residency) for the `@sharded` directive and what it requires.

Fabric configures sharding for Colocated and Dedicated clusters running Harper 5.4.0-beta.3 or later. For a self-hosted cluster, see Harper's [sharding configuration](/reference/v5/replication/residency#configuration).

### Creating a Sharded Cluster

Choose the number of owning shards and the minimum number of owners when you create the cluster.

- **Shards (`shards`).** The number of owning shards, from 2 to 256 without spares. With spares, one owning shard is allowed, and the total of owning and spare shards can be at most 256.
- **Owners per shard (`minOwners`).** The fewest running owners each owning shard must keep. Use a whole number of at least 1. The default is 2.

On Harper 5.4.0 or later, the Fabric API can also place replicas on spare shard IDs. Replicas own no records and do not count toward `minOwners`. Find `sharding.spares` and `regionPlans[].replicas` under `POST /Cluster/` in the [Fabric REST reference](https://fabric.harper.fast/docs/reference/rest/).

Fabric refuses to create the cluster, and creates nothing, unless:

- the cluster is Colocated or Dedicated.
- its regions give it at least `shards` multiplied by `minOwners` owner instances. Two shards with two owners each need four owner instances.
- it runs Harper 5.4.0-beta.3 or later.
- if the request includes spare shards, it runs Harper 5.4.0 or later and Fabric can place it on hosts that support spare shards in the selected regions.

The sharding settings, including the number of spare shards, are fixed at creation. Sharded clusters must stay on Harper 5.4.0-beta.3 or later, or 5.4.0 or later if they have spare shards.

With the Fabric API at `https://fabric.harper.fast`, send the settings as `"sharding": { "shards": 2, "minOwners": 2 }` in the `POST /Cluster/` body. Invalid sharding settings return 400. After an accepted request, check the cluster's `status` for the provisioning outcome. `PUT /Cluster/<cluster id>/` also answers 400 to any body that includes `sharding`, even one with the cluster's current values.

With `minOwners: 1`, a shard can be left with one owner. While that owner is down, the shard has no running owner to read its records from. At any `minOwners`, losing the data on every owner loses the shard's records. Harper can rebuild a lost shard from a complete backup, and Fabric has no full-backup restore. See [Recovery sources](/reference/v5/replication/residency#recovery-sources).

### How Fabric Assigns Shards

- **A shard is permanent.** Fabric picks an instance's shard when it creates the instance and never changes it. When Fabric replaces an instance, for example to move it to a new host after a plan change, the new instance takes the old one's shard.
- **New owners keep shards balanced.** Each new owner joins the owning shard with the fewest owners. Among equally small shards, Fabric picks the one whose nearest owner is farthest from the new owner, so each shard's owners tend to be spread across locations.
- **Fabric configures the shard.** It writes [`replication.shard` and `replication.shards`](/reference/v5/replication/residency#configuration) into each instance's configuration, and a new instance [joins](/reference/v5/replication/residency#cloning-a-node-into-a-sharded-cluster) with its shard already chosen. Do not set or change these yourself: a shard is part of an instance's identity, and Fabric relies on the one it assigned.

The members of a record's owning shard are its owners. Another instance that reads the record fetches it from an owner, which may be in another region, and can keep a temporary copy of it. See [Ownership, reads, and writes](/reference/v5/replication/residency#ownership-reads-and-writes). Check the shard of each owner before relying on a region to read every shard locally.

To see an instance's shard, send Harper's [`get_configuration`](/reference/v5/configuration/operations#get-configuration) operation to the instance's own hostname, as when [taking a node out of rotation](/fabric/load-balancing#taking-a-node-out-of-rotation): `replication.shard` in its answer is that instance's shard, and `replication.shards` lists every shard. Sent to the cluster hostname, it answers for whichever instance the load balancer picks.

### Scaling a Sharded Cluster

To add owners, increase the cluster's instance count. See [How Fabric Assigns Shards](#how-fabric-assigns-shards) for where the new owners go.

Removing instances from Studio's Edit page or with `PUT /Cluster/<cluster id>/` must leave every owning shard at least `minOwners` running owners.

- Fabric counts the owners it records as running. Owners still copying data or in an error state are excluded. It can take a few seconds to record a host failure. Wait for the shard to recover before scaling in. If an owner has been offline longer than its peers retain history, or you cannot verify that history is retained, contact Harper support. See the [long-absent node recovery policy](/learn/administration/operating-replication#what-moves-automatically-and-what-does-not).
- When a change removes some of a region's instances rather than the whole region, Fabric chooses which ones go, keeping enough in every shard.
- A change that would leave a shard short fails with 400 and changes nothing. The error names the shard and how many running owners it has now.
- Replica removal is currently unavailable in Fabric. A request that would remove a replica returns 400 before changing plans. Find the replica scaling limits under `PUT /Cluster/{id}` in the [Fabric REST reference](https://fabric.harper.fast/docs/reference/rest/).
- Fabric answers before it removes anything and rechecks the recorded owner count just before removal. If the recount finds too few owners, Fabric removes nothing. A removal-only update can return the cluster to `RUNNING` with its old plans. An update that also adds or moves instances can leave the cluster `FAILED`. Poll the cluster's `status` and `plans` for the outcome.
- A workflow that removes or moves instances can pause in `UPDATING`. If it pauses, give Harper support the `workflowId` from the cluster read.
- A cluster with `status: FAILED` refuses further edits from Studio or `PUT` until Harper support repairs it. Ask for help on [Discord](https://harper.fast/discord) and keep the cluster in its current state. A restart can clear the failed status while the stored `plans` still describe the refused change.
- `regionPlans` in a `PUT` lists every region the cluster keeps. A region left out is removed. Build the writable `regionPlans` entries from a fresh `GET /Cluster/<cluster id>/` and its `plans` field. Include the required fields for each plan and leave out `sharding`. A body built from an older read can undo someone else's change.
- During a scale-in, Fabric rechecks the stored region ID for each region losing instances against the ID it read at the start of that `PUT`. A mismatch returns 409 before applying the change. Read the cluster again and apply your change to what it returns.

Fabric checks this only when you remove instances. If an owner fails and its shard drops below the minimum, the shard stays short until an owner recovers or another joins the shard.

### Not Yet Supported

- Sharding an existing cluster: choose sharding when you create the cluster.
- Changing the number of shards. That needs Harper to move records between shards ([harper-pro#1053](https://github.com/HarperFast/harper-pro/issues/1053)).

## Preview Hosts

Colocated and Dedicated clusters can serve short-lived copies of an application, such as one per pull request, under their own host name. A name one label below `app.` and the cluster's full host name reaches the [isolated application](/reference/v5/components/applications#isolated-applications) deployed with that name as its `host`:

```
pr-42.app.<cluster name>.<organization subdomain>.harperfabric.com
```

Fabric points every name under `app.<cluster name>.<organization subdomain>.harperfabric.com` at the cluster and adds `*.app.<cluster name>.<organization subdomain>.harperfabric.com` to each instance's certificate, so a new preview needs a deploy and nothing else: no custom domain to add, verify, or bind, and no setting to turn on.

- Only isolated applications answer on preview hosts. A preview host that no running isolated application lists gets no response; it never reaches the cluster's other applications.
- A preview host is exactly one label below `app.` and the cluster's host name: `pr-42.app.<cluster name>.…` works, and neither `a.pr-42.app.<cluster name>.…` nor `pr-42.<cluster name>.…` does.
- Self-hosted clusters have no preview hosts: Fabric does not serve their host names.
- New clusters serve preview hosts from the start. A cluster created earlier gains them one instance at a time, as each instance's certificate renews, which happens automatically within about seven weeks. Until every instance has renewed, a request for a preview host that reaches an instance without the new certificate gets no response, so on a cluster with several instances previews work only intermittently.

### Previews share a site with production

A preview runs under the cluster's own host name, so browsers treat it as the same site as anything your production application serves from that host name. Deploy as a preview only code you would trust in production. What production serves only from a custom domain is a different site from the cluster's previews, and the cautions below don't apply to it.

- A preview can set a cookie with `Domain=<cluster name>.<organization subdomain>.harperfabric.com`, which browsers then send to every application on the cluster, alongside any cookie of the same name the cluster set itself. For a cookie your production application relies on, such as a session cookie, use a name that starts with `__Host-` and set it with `Secure`, `Path=/` and no `Domain`, as browsers require of that prefix: a preview can then neither set nor replace it, and browsers never send it to a preview, as they do any cookie production sets with a `Domain`. Harper's own session cookie keeps its name, so it cannot take this protection.
- `SameSite` does not separate a preview from production: a page served from a preview can send requests to your production application with production's cookies attached. Protect requests that change state with a CSRF token or an `Origin` check, not `SameSite` alone.

## Harper Deployment Types:

### Colocated:

Multi-tenant clusters are deployed on shared hosts alongside clusters from other organizations, but data and workloads remain completely isolated. Colocated deployments are optimal for organizations seeking excellent performance across available regions.

### Dedicated:

Dedicated clusters run on hosts reserved for a single organization. These environments are available in ten more specialized regions, and offer performance isolation and higher resource limits. Dedicated deployments are ideal for organizations with stricter compliance or performance requirements

### Self-hosted:

Self-hosted clusters are provisioned entirely outside of Harper’s infrastructure, on an organization's owned and operated servers or cloud accounts.
Please follow the cluster configuration menu for more information on estimated performance and cost. Clusters will begin provisioning as soon as you complete your selections.
Clusters are provisioned in real time, as soon as selections are complete

### Additional Information:

- Cannot guarantee any provisioning time for self-hosted. (**Note**: All performance metrics are estimates unless otherwise noted.)
- Once a cluster is created, you will be prompted to set a username and password for each cluster.

## Connecting the Harper CLI to a Cluster

The cluster's **Config → Overview** page exposes its **Application URL** — the hostname the Harper CLI and SDKs target. Pass it to `harper login` to authenticate; the CLI stores the token so subsequent commands don't need credentials repeated. It also saves the URL as the CLI's default target. If the current directory already has a `.env` file, and neither that file nor your environment sets `HARPER_CLI_TARGET` or `CLI_TARGET`, login appends `HARPER_CLI_TARGET` to it.

```bash
harper login <Application URL>
# Provide cluster username and password when prompted
```

See [CLI Authentication](/reference/v5/cli/authentication) for the full set of authentication methods, and [Deploying from a CI/CD Pipeline](/learn/developers/deploying-from-ci) for deploying from GitHub Actions with no stored credential.
