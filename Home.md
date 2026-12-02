<!-- owner: Automata | zone: technical | purpose: wiki index for the tailnet GitOps ACL repository -->

# Tailnet

GitOps source of truth for the `taila659a.ts.net` tailnet policy file.
`policy.hujson` holds the ACL: tag owners, grants, SSH rules, and policy
tests. CI tests the file on pull requests and applies it to Tailscale on
push to `main` via `tailscale/gitops-acl-action` with workload identity
federation. No long-lived API key or OAuth secret is stored in GitHub.

## Pages

- [Architecture](Architecture) — repository structure and deployment flow
- [Operations](Operations) — bootstrap, day-to-day edits, and pitfalls
- [Network Boundaries](Network-Boundaries) — trust-model summary; the full grant/test map with line citations lives in [`docs/Network-Boundaries.md`](https://github.com/shikanime-labs/tailnet/blob/main/docs/Network-Boundaries.md)
