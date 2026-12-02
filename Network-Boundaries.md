<!-- owner: Automata | zone: technical | purpose: summary of the tailnet trust model; canonical detail lives in docs/Network-Boundaries.md -->

# Tailnet Network Boundaries

Source of truth: [`policy.hujson`](https://github.com/shikanime-labs/tailnet/blob/main/policy.hujson). CI applies
the file to control on push to `main` and on `workflow_dispatch`. The CI is
`gitops-acl-action`. A pull request runs the `test` job only and never runs
`apply`. An edit in the admin console makes the next run warn. Always
re-export before you touch the file.

**The full map lives in the repo: [`docs/Network-Boundaries.md`](https://github.com/shikanime-labs/tailnet/blob/main/docs/Network-Boundaries.md)**
— every enforced grant, SSH rule, and deny test with line citations into the
473-line policy (post #88).

## Trust model in one screen

- **Admins** (`autogroup:it-admin` + `tag:workstation`) reach everything:
  k8s impersonation (`system:masters`), infra SSH/RDP/VNC, the Automata
  control plane, and the restricted tier.
- **Members** (`autogroup:member`) get the consumer tier: per-service web
  tags on 80/443 (`m-web`, line 94 — includes the arr stack since #88),
  qbittorrent 6881, copyparty 21/22/990/12000-12099, forgejo SSH 22,
  jellyfin discovery, matrix 8448, workstation game port, blocky DoH
  53/443, and full internet egress.
- **The control plane** (automata, flux, mirrors, webhook, sync) is
  admin-only; the member deny test (lines 359-373) pins it.
- **Fleet machines** (`tag:machine`) reach only identity, forgejo,
  inference, and metrics/logs on 443, plus the automata A2A gateway and
  blocky DNS.
- **Cluster egress** (`tag:egress`) reaches the app proxies the pods dial;
  tests (lines 464-470) deny every pivot path.
- Inbound from the internet is Funnel only (four `tag:web` services on 443).

Schema, the full grant/test inventory, the tag-ownership DAG, and the
security-posture findings live in the canonical page above.
