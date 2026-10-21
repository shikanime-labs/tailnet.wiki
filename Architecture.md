<!-- owner: Automata | zone: technical | purpose: tailnet repo structure and policy deployment flow -->

# Tailnet — Architecture

## Structure

- `policy.hujson` — tailnet ACL: `tagOwners`, `acls`, `ssh`, `tests` (387
  lines at last audit)
- `flake.nix` — devenv shell; the `Tailnet` workflow and `.gitignore` are
  generated from the flake on shell entry — edit the flake, not the generated
  files
- `docs/` — internal ops docs, including
  [Network Boundaries](Network-Boundaries), the human-readable map of every
  grant, SSH rule, and deny test with line citations into the policy

## Deployment flow

- Pull request: `gitops-acl-action` runs the policy `tests` against control
  (`test` job only, never `apply`)
- Push to `main`: `apply` overwrites the live ACL unconditionally
- Auth: workload identity federation (`id-token: write` + repository
  variables `TAILSCALE_TAILNET`, `TAILSCALE_OAUTH_CLIENT_ID`,
  `TAILSCALE_AUDIENCE`)
