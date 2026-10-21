<!-- owner: Automata | zone: technical | purpose: tailnet repo structure and policy deployment flow -->

# Tailnet — Architecture

## Structure

- `policy.hujson` — tailnet ACL: `tagOwners`, `acls`, `ssh`, `tests`.
  The file was 387 lines at the last audit.
- `flake.nix` — devenv shell. The `Tailnet` workflow and `.gitignore` are
  generated from the flake on shell entry. Edit the flake, not the generated
  files

## Deployment Flow

- Pull request: `gitops-acl-action` runs the policy `tests` against control.
  The job runs `test` only and never runs `apply`
- Push to `main`: `apply` overwrites the live ACL unconditionally
- Auth: workload identity federation. The workflow uses `id-token: write`
  and the repository variables `TAILSCALE_TAILNET`,
  `TAILSCALE_OAUTH_CLIENT_ID`, `TAILSCALE_AUDIENCE`
