---
name: adi-fleet
description: >-
  Pair and manage remote ADI machines over the peer-to-peer iroh mesh, grant or
  revoke access to local *.adi services, and manage BYO shared credentials via
  adi-mono mesh. Use when connecting multiple ADI machines, troubleshooting
  *.n.adi remote access, or configuring fleet permissions.
compatibility: Requires the adi-mono CLI installed locally.
---

# ADI Fleet & Peer-to-Peer Mesh

ADI Fleet connects remote machines running ADI over an iroh peer-to-peer mesh without opening inbound firewall ports. Paired nodes expose granted services at `*.n.adi`.

Run `adi-mono mesh llm` for the complete flag reference.

## Enable & Check Status

The mesh is opt-in on fresh installs:

```bash
adi-mono mesh status
adi-mono mesh enable
adi-mono mesh disable
```

## Pair Two Machines

1. On the **viewer** machine, mint a one-time invite token:
   ```bash
   adi-mono mesh invite
   ```
2. On the **remote node**, join using that token (dials out; opens no inbound ports):
   ```bash
   adi-mono mesh join <invite-token>
   ```
3. Inspect paired nodes:
   ```bash
   adi-mono mesh fleet
   ```

## Manage Grants, Names & Passwords

```bash
# Grant or revoke access to specific local services (e.g. http:app, http:nosh, http:*)
adi-mono mesh grant --help
adi-mono mesh revoke --help

# Local petnames and remote nicknames
adi-mono mesh name --help
adi-mono mesh rename --help
adi-mono mesh accept-name --help

# Optional peer password or unpairing
adi-mono mesh passwd --help
adi-mono mesh unpair --help
```

## Shared Credentials (BYO)

```bash
# Configure shared values for a server connection (writes connections.toml only)
adi-mono mesh share --help

# Unwrap, reseal to the server session, and upload shared values
adi-mono mesh unlock --help

# Revoke active lease on the server
adi-mono mesh lock --help
```

Note: Raw TCP port exposure and peer-to-peer forwarding are configured in the control panel at `http://app.adi/settings/mesh` rather than the CLI.
