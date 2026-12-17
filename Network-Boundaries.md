<!-- owner: Automata | zone: technical | purpose: summary of the tailnet trust model -->
# Network Boundaries

Canonical page:
[docs/Network-Boundaries.md](https://github.com/shikanime-labs/tailnet/blob/main/docs/Network-Boundaries.md)
— the in-repo doc is versioned with
[`policy.hujson`](https://github.com/shikanime-labs/tailnet/blob/main/policy.hujson)
and carries the line-anchored map of every grant, test, and tag invariant.

Shape in one line: members reach the consumer service tier on web ports;
it-admin and workstations hold the admin, drive and infra planes while the
operator plane sits with it-admin and the automata tier;
pods stay inside the cluster mesh; egress proxies are the only path out; the
deny tests pin the zero-trust backstops.
