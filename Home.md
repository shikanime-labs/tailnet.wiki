<!-- owner: Automata | zone: technical | purpose: wiki index for the tailnet GitOps ACL repository -->

# Tailnet

GitOps source of truth for the `taila659a.ts.net` tailnet policy file.
`policy.hujson` holds the ACL (tag owners, grants, SSH rules, policy tests);
CI tests it on pull requests and applies it to Tailscale on push to `main`
via `tailscale/gitops-acl-action` with workload identity federation — no
long-lived API key or OAuth secret stored in GitHub.

## Pages

- [Architecture](Architecture) — repository structure and deployment flow
- [Operations](Operations) — bootstrap, day-to-day edits, and pitfalls
- [Network Boundaries](Network-Boundaries) — every enforced grant, SSH rule, and deny test with line citations into the policy
