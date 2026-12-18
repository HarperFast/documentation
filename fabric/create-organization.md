---
title: Create an Organization
---

# Create an Organization

What is an organization?
An organization is a way to group and manage multiple clusters and users within Fabric Studio. Organizations help you:

- Organize your clusters and resources
- Control access based on roles and permissions
- Collaborate with team members effectively.
- Manage billing and subscriptions for multiple clusters under a single entity.

To create a new organization in Fabric Studio, follow these steps:

1. Log in to your Fabric Studio account.
2. Click on the "New Organization" button in the right of the sub-menu.
3. Enter Organization Details:
   - **Name**: The name of your organization.
   - **Subdomain**: A short, unique name for your organization, such as `acme`. Each cluster Harper hosts gets its own [host name](./cluster-creation-management.md#host-names), which does not include the subdomain; only clusters created before Fabric assigned host names use it, as in `<short name>.acme.harperfabric.com`. Subdomains shaped like assigned host names, such as `brave-otter`, are reserved: if Studio reports a subdomain as reserved, choose another.

4. Click the "Create New Organization" button to finalize the creation of your new organization.

Once your organization is created, you can invite team members and manage your organization's settings.
