# BGP Security Notes: Prefix Hijacking and RPKI

## Case study: the 2018 Amazon Route 53 / MyEtherWallet hijack

On April 24, 2018, between 11:05 and 13:03 UTC, a small Ohio ISP called eNET (AS10297) started announcing BGP routes for IP space it did not own. The real owner was Amazon (AS16509), which normally announced blocks like `205.251.192.0/23` for its Route 53 DNS service. eNET announced narrower `/24` slices carved out of those same blocks.

Because those `/24`s were more specific than Amazon's `/23`s, routers across the internet preferred eNET's routes and sent traffic for that slice of Route 53 to eNET instead of Amazon. eNET forwarded that traffic to a rogue DNS server, which was used to resolve `myetherwallet.com` to a phishing site instead of the real one. Victims who ignored the resulting invalid-certificate warning entered their wallet credentials on the fake site, and roughly $150,000 in Ethereum was stolen before the hijack was noticed and the routes withdrawn about two hours later.

The technically interesting part isn't that eNET was compromised — it's *why the rest of the internet believed it*. Nothing in BGP required eNET to prove it had any relationship to Amazon's address space. The protocol just did what it always does: pick the most specific matching route.

## Why longest-prefix-match makes hijacking possible

Every router forwards a packet by finding the most specific (longest) prefix in its routing table that covers the destination IP, regardless of which prefix has been "true" the longest or which AS legitimately owns the space.

- Amazon announces `205.251.192.0/23` (covers ~512 addresses).
- eNET announces `205.251.192.0/24` (covers half that many addresses, but is *more specific*).
- Every BGP router that hears both routes will forward matching traffic via eNET's route, because `/24` beats `/23` — even though eNET has zero legitimate claim to that address space, and even though Amazon's announcement was there first.

This is a structural feature of BGP, not a bug: longest-prefix-match is what lets networks do fine-grained traffic engineering (e.g., splitting a `/23` into two `/24`s to route each half differently). But BGP was designed in an era of implicit trust between operators — it has no built-in concept of "who is allowed to originate this prefix." Any AS can announce any prefix, and by default the internet's routers will believe it, with longest-prefix-match guaranteeing the attacker's more-specific route wins even against the legitimate origin's announcement. A hijacker doesn't need to out-argue the real owner; a /24 automatically beats a /23 no matter who sent it or when.

This class of attack is called a **sub-prefix hijack**, and it's the most effective and hardest-to-notice variant because it doesn't even need to fully replace the victim's route globally — it just needs routers to prefer the attacker's more specific one.

## What RPKI and ROAs do about it

**RPKI (Resource Public Key Infrastructure)** is a cryptographic system that lets IP address holders publish signed statements about which ASes are authorized to originate which prefixes.

The core object is the **ROA (Route Origin Authorization)**: a signed record saying, in effect, "AS16509 is authorized to originate 205.251.192.0/23, with a maximum prefix length of /23." Regional internet registries (ARIN, RIPE, etc.) run the certificate authorities that let resource holders sign these.

Routers (or route servers upstream of them) fetch the current set of ROAs and use them to classify incoming BGP announcements as one of:

- **Valid** — the announced prefix and origin AS match a ROA (and the prefix isn't longer than the ROA's max length).
- **Invalid** — a ROA exists for that address space, but this specific announcement doesn't match it (wrong origin AS, or the prefix is more specific than the max length allows).
- **NotFound** — no ROA exists at all, so nothing to check against.

With **Route Origin Validation (ROV)** enabled, operators configure their routers to reject or deprioritize `Invalid` announcements. This is the piece that would have stopped the 2018 attack: if Amazon had published a ROA for `205.251.192.0/23` with max length `/23`, eNET's `/24` sub-prefix announcement would have been flagged Invalid everywhere ROV was enforced, and would never have won the longest-prefix-match contest in those networks because it would have been dropped before routing decisions were made at all.

## Why RPKI doesn't fully solve the problem

- **It's opt-in and adoption is partial.** ROAs only protect a prefix if the owner bothers to publish one, and ROV only blocks bad routes on networks that bother to enforce it. A hijack can still succeed through any AS in the path that hasn't deployed ROV.
- **It validates origin, not the full path.** RPKI confirms which AS is *allowed to originate* a prefix — it doesn't verify the AS-path in between. A form of hijack called **route leaking**, where a legitimate origin AS's route is re-announced through an unauthorized path, isn't caught by ROV.
- **Misconfigured max-length fields create their own risk.** If a ROA's max length is set too loosely (e.g., allowing anything up to /24 when only /23 is actually used), it can still leave room for a sub-prefix hijack that passes validation.

## The one-line interview answer

*BGP trusts whoever announces the most specific route, with no built-in way to check if they're allowed to; RPKI/ROAs fix that by cryptographically tying prefixes to their legitimate origin AS, so routers doing Route Origin Validation can reject impostor announcements like the eNET /24 that redirected Amazon's Route 53 traffic in the 2018 MyEtherWallet heist — though it only helps where operators have actually deployed it, and it doesn't fully protect against leaked (as opposed to forged) paths.*
