# MCP compatibility and maintenance

Reviewed against the public repositories and package registries on 24 December
2026. Dependency updates alone do not establish support for a new protocol
revision.

## Current SDK status

The [2026-07-28 MCP revision](https://modelcontextprotocol.io/specification/2026-07-28/changelog)
changed negotiation and discovery: clients supply version metadata per request,
and servers implement `server/discover` instead of relying on an initialization
handshake. It also changed subscriptions, removed HTTP protocol sessions, and
required explicit result types. The first SDK2 releases of eight modules shipped
on 2 October 2026 and keep older clients working. PBPK is the exception.

| Modules | SDK in the latest release | Notes |
| --- | --- | --- |
| Direct-Use, Dietary, Environmental Fate | Python SDK 2.2.0 | Legacy and modern clients over stdio and HTTP. |
| AOP, CompTox, O-QT, ADMETlab | Python SDK 2.2.0 | Modern requests use an SDK2 adapter beside the existing legacy handler. |
| Epigenomics | TypeScript SDK 2.3.0 | `main` has moved to 2.4.0. |
| PBPK | Existing bridge, without the official SDK | A separate SDK2 transport package under `sdk2/` is a review candidate and is not part of the release. |

Python modules pin the SDK exactly. Moving to a later 2.x version is a separate
change for each module and needs the evidence below. Do not merge an SDK version
bump while its protocol compatibility job fails.

## Required compatibility evidence

For each candidate, record the exact server commit, SDK version, client version,
transport, and requested protocol revision. Run supported legacy clients and a
client implementing the new revision against the same installed distribution.
Cover discovery, tool listing/calling, resources, errors, version rejection,
authentication failures, origin/host rejection, request limits, cancellation,
and clean stdio shutdown. Exercise subscriptions only where the module offers
them. Check server-minted job handles and authorization across stateless HTTP
requests wherever jobs are implemented.

Retain schema, golden-payload, deterministic numerical, governance, and
scientific-boundary checks. Compare user-visible outputs with the prior release.
A successful handshake is insufficient evidence for a scientific module.

Publish a supported-client matrix only after these checks pass. Keep the prior
release available for rollback. Document any removed client support and use an
appropriate version increment before release.

## Routine maintenance

Run dependency and source-security checks on pull requests and at least weekly.
Keep patched dependency minimums in distribution metadata as well as locks.
Investigate failures before changing suppressions; record the advisory, reachable
code path, evidence, owner, and next review date for any exception.

Check scheduled workflows for inactivity disablement. GitHub documents that a
write-authorized commit changing the cron schedule can reactivate an inactive
workflow; verify its active state and a successful run after merging. See
[GitHub's schedule documentation](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule).

Prepare patch releases when main contains security fixes missing from the latest
published package. Require current CI, a clean installed-artifact smoke, and any
module-specific upstream or scientific release gates before tagging. Review
older dependency pull requests against current main; close or supersede them
only after the replacement is merged and verified.
