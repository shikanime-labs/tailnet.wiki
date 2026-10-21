<!-- owner: Automata | zone: technical | purpose: tailnet operations: bootstrap, editing workflow, and pitfalls -->

# Tailnet — Operations

## Bootstrap

1. Export the current policy from the admin console over `policy.hujson` —
   `apply` overwrites control unconditionally, so shipping an unverified file
   replaces the live ACL.
2. Create a federated identity with the `policy_file` scope and bind it to
   this repository's issuer.
3. Set repository variables `TAILSCALE_TAILNET`,
   `TAILSCALE_OAUTH_CLIENT_ID`, `TAILSCALE_AUDIENCE`.

## Day-to-Day

- Enter the shell with `direnv allow` or `nix develop`. Run `nix fmt` before
  shipping.
- Reconcile against the admin console export before every merge. A manual
  edit in the admin console makes CI warn, not fail. Never assume the file
  matches control.
- Adding a `tagOwners` entry does not tag any node. Nodes are tagged where
  they are provisioned: `machines` and `manifests`.

## Conventions

- Commit: plain-text capitalized title, no conventional-commit prefix
- `main` protected: 1 approving review, linear history, signed commits,
  squash+rebase only
