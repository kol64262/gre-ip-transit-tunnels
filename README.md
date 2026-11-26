# IP Transit over GRE: How the Tunnel Works, Where TTL, MTU and ECMP Break It, and What to Ask Before You Buy

GRE can carry IP transit traffic. An inner IP packet goes inside an outer IP header, routers in the middle forward on the outer header alone, and the far endpoint strips the wrapper and routes on the inner destination. The specification is RFC 2784, a Standards Track document from March 2000, and nothing about it has changed in a way that affects transit: IPv4 as payload means Protocol Type `0x800`, GRE inside IPv4 means IP protocol 47, and the version field must be zero.

What GRE does not do is encrypt, authenticate, or tell either end that the other side has stopped working. Whether it is the right transport for a transit handoff comes down to four things: how TTL is handled at encapsulation, whether MTU and path MTU discovery survive the tunnel, whether your routers hash GRE across ECMP links, and what the specific platform does with GRE at line rate. Those four decide more outcomes than the encapsulation itself.

## Quick answer if you are deciding right now

- **GRE fits** when you need a logical point-to-point link over an IP underlay, want to run an IGP or multicast across it, and can accept unencrypted traffic.
- **GRE does not fit** when you need confidentiality or source authentication (use GRE over IPsec, or IPsec on its own), sub-50 ms failure detection, or GRE tunnel load-balancing on hardware that does not support it.

If you are evaluating SixtyNet as the vendor for either end of that tunnel, its published catalogue is VPS and residential-IP capacity rather than a per-megabit transit product, and none of its public pages document GRE termination or an SLA. More on what is actually listed below.

👉 [Check SixtyNet's current plan list before you specify tunnel endpoints](https://sixtynet.net/aff.php?aff=39)

## What "IP transit over GRE" actually describes

There are three layers in any tunnel, and naming them separately clears up most confusion. The **passenger protocol** is what you are carrying, usually IPv4 or IPv6. The **GRE header** is the carrier. The **delivery header** is the outer IP header that gets the packet across the underlay, and it can be IPv4 or IPv6 independently of the passenger.

So an IPv6 packet crossing an IPv4-only underlay enters the tunnel interface, gets a GRE header, and is then encapsulated by the IPv4 stack. The routers between the two endpoints never look at the inner header. They forward on the outer destination, which is the remote tunnel endpoint.

RFC 2784 also deprecated a set of fields from RFC 1701: Routing Present, Key Present, Sequence Number Present, Strict Source Route, and the Recursion Control field. A compliant GRE header will never contain the Key, Sequence Number or Routing fields. That matters in practice because "tunnel key" is not a portable feature. Cisco's ASR 920 documentation states plainly that tunnel key is not supported and that you must configure a unique source/destination pair per tunnel. If you inherit a design that relied on keys to multiplex many tunnels between two boxes, check the platform before assuming it still works.

## The packet walk, and the TTL rule people get wrong

Encapsulation adds an outer header. Transit routers parse only that outer header. At the far endpoint the GRE header comes off, and RFC 2784 is specific about what happens next: the destination address in the inner IPv4 header must be used to forward the packet, and the TTL of the payload must be decremented. The RFC also flags the loop case. If the inner destination turns out to be the encapsulator itself, the packet must be discarded.

Platform behaviour at encapsulation is where surprises appear. On Cisco 8000 series routers, the default is that the inner packet's TTL is decremented by one *before* GRE encapsulation. An arriving packet with TTL 1 becomes TTL 0, gets dropped, and the router sends an ICMP message back to the originating host. Release 7.3.2 added the `tunnel ttl disable` command, which stops that decrement so the original TTL is preserved into the tunnel.

That single setting changes what your customers see. Decrementing makes the tunnel visible in traceroute and protects against loops. Disabling it makes the tunnel closer to transparent, which is what you want if you are carrying somebody else's transit traffic and do not want to burn a hop count on every packet, or if low-TTL traffic is arriving from a source you do not control.

## Why a GRE tunnel stays up when the far end is dead

GRE is stateless by design. A tunnel endpoint has no idea whether the remote endpoint is alive or whether the path between them still forwards. Shut the remote tunnel interface and the local tunnel's line protocol can still report up, the static route pointing at that tunnel stays in the routing table, and traffic keeps being encapsulated into a hole.

Two things mitigate this. Sourcing the tunnel from a loopback lets the underlay routing protocol reroute around a failed physical link without touching the tunnel configuration. Running an IGP over the tunnel gives you a control plane that will eventually notice, though "eventually" is doing real work in that sentence, which is exactly why BFD support matters and why its absence on a platform is a design constraint rather than a footnote.

## Platform limits decide whether this works at all

The same protocol behaves very differently across router generations. Cisco's ASR 920 guide for IOS XE 16 and the Cisco 8000 configuration guide for IOS XR 7.3.x through 7.5.4 describe feature sets that barely overlap.

| Capability | Cisco ASR 920 (IOS XE 16) | Cisco 8000 (IOS XR 7.3.x–7.5.4) |
| --- | --- | --- |
| GRE scale | 510 tunnels maximum | Not documented in the guide |
| ECMP across GRE tunnels | Not supported; a single tunnel uses one path even when several are configured | Transit nodes hash on outer and inner tuples (source IP, destination IP, protocol, router ID), added in 7.3.1 |
| ACL / QoS over GRE | Not supported | ABF v4/v6 over GRE and VRF over GRE supported |
| MTU and path MTU | Not supported on the tunnel | Not documented |
| BFD over the tunnel | Not supported | Not documented |
| MPLS over GRE | Not supported; GRE over an MPLS core works only with explicit-null disabled on the tunnel end routers | MPLS PoP label over GRE supported, and decapsulation forwards inner MPLS payload |
| TTL / TOS handling | Pipe mode only | Decrement by default, `tunnel ttl disable` from 7.3.2 |

Two more ASR 920 details worth carrying into a design review: GRE tunnels there work only with the video, max-qos-video, and max-ipv4-tunnel templates, and the platform tops out at 70–75% of line rate with GRE. The documented pre-16.12.x figures of 520 kbps unidirectional and 250 kbps bidirectional read like a documentation artefact, but either way they are history: from IOS XE Gibraltar 16.12.x onward the tunnel runs at interface size.

On the newer platform the useful capability is unidirectional GRE. A tunnel interface is either encapsulation or decapsulation, never both. A decapsulation tunnel needs only a tunnel source and no destination, which makes it behave like a point-to-multipoint tunnel: inbound GRE packets can arrive from any source IP as long as the destination matches the configured source. The constraint is that once a source IP is bound to one decapsulation tunnel, it cannot be reused on another. Cisco's guidance is to keep every tunnel's source/destination pair and interface name unique, including the single-ended ones.

Release 7.5.4 added GRE over BVI, which lets you keep Layer 2 connectivity between physical interfaces while carrying encapsulated packets over Layer 3.

👉 [See which SixtyNet plans include BGP and 95th-percentile billing](https://sixtynet.net/aff.php?aff=39)

## Encryption, authentication, and when to put IPsec under the GRE

GRE has no encryption and no source authentication. Anyone who can inject packets with the right outer header and a matching tunnel endpoint address can push traffic into a decapsulation tunnel.

Cloudflare's Magic Transit documentation is a useful public description of the trade-off, since it offers both GRE and IPsec for the same job. GRE there is described as stateless and simpler to configure, with no encryption of the traffic. IPsec encrypts and authenticates the source, and it requires IKEv2 with pre-shared key authentication, supports NAT-T including from port 4500, and in newer deployments supports RFC 9370 multiple key exchange with ML-KEM for post-quantum key establishment (Transform ID 36 for ML-KEM-768, 37 for ML-KEM-1024). Because those keys and ciphertexts are larger, IKEv2 fragmentation has to be enabled to stay under a 1,500-byte MTU.

Two operational limits from the same documentation are worth knowing before you design policy around a tunnel: Cloudflare supports only one set of traffic selectors per Child SA, and a single IPsec tunnel holds roughly 100 Child SAs. That caps how many distinct policies you can express per tunnel, and it is the kind of number that only shows up after the design is already drawn.

The common pattern for transit-like deployments is GRE inside IPsec: GRE gives you the multicast support an IGP needs for hello messages, IPsec gives you confidentiality and peer authentication around it. On the GRE side, the tunnel interface looks like a directly connected link, which is what lets an IGP form an adjacency across an underlay that would never pass multicast natively.

## What SixtyNet publishes today

SixtyNet's public price pages list VPS and residential-IP products. Nothing on them describes an IP transit product, GRE tunnel termination, port commits, or a service-level agreement, so treat the table below as what is actually purchasable, not as a transit quote.

| Line | Plan | What the listing shows | Price (USD) | Billing | Order |
| --- | --- | --- | --- | --- | --- |
| VPS | LAX-STARTER | 2 core / 2 GB RAM / 40 GB NVMe / 2 Gbps / 5 TB traffic / DDoS protection | $200 (list $240) | Annual | [Order LAX-STARTER](https://sixtynet.net/aff.php?aff=39) |
| VPS | LAX-MICRO | 4 core / 4 GB RAM / 80 GB NVMe / 4 Gbps / 10 TB traffic / DDoS protection | $400 (list $480) | Annual | [Order LAX-MICRO](https://sixtynet.net/aff.php?aff=39) |
| VPS | LAX-MEDIUM | 8 core / 8 GB RAM / 160 GB NVMe / 10 Gbps / 20 TB traffic / DDoS protection | $800 (list $960) | Annual | [Order LAX-MEDIUM](https://sixtynet.net/aff.php?aff=39) |
| VPS | LAX-LARGE | 8 core / 16 GB RAM / 320 GB NVMe / 10 Gbps / 40 TB traffic / DDoS protection | $1,600 (list $1,920) | Annual | [Order LAX-LARGE](https://sixtynet.net/aff.php?aff=39) |
| VPS | Los Angeles China Unicom Premium | AS9929 / 100M base with 3x burst / 95th-percentile billing / free BGP session / limited BGP technical support | $2,500 (list $3,000) | Annual | [Order China Unicom Premium](https://sixtynet.net/aff.php?aff=39) |
| Residential | Residential-STARTER | 2 core / 2 GB RAM / 40 GB NVMe / 2 Gbps / 5 TB traffic / residential IP | $25 | Monthly | [Order Residential-STARTER](https://sixtynet.net/aff.php?aff=39) |
| Residential | Residential-MICRO | 4 core / 4 GB RAM / 80 GB NVMe / 4 Gbps / 10 TB traffic / residential IP | $45 | Monthly | [Order Residential-MICRO](https://sixtynet.net/aff.php?aff=39) |
| Residential | Residential-MEDIUM | 8 core / 8 GB RAM / 160 GB NVMe / 10 Gbps / 20 TB traffic / residential IP | $85 | Monthly | [Order Residential-MEDIUM](https://sixtynet.net/aff.php?aff=39) |
| Residential | Residential-LARGE | 16 core / 16 GB RAM / 320 GB NVMe / 10 Gbps / 40 TB traffic / residential IP | $165 | Monthly | [Order Residential-LARGE](https://sixtynet.net/aff.php?aff=39) |

The China Unicom Premium listing is the only one that mentions routing features a transit buyer cares about: AS9929, a free BGP session, 95th-percentile billing, and a 100M base rate with 3x burst. Note the wording: free BGP session, limited BGP technical support. If you plan to originate prefixes and terminate GRE on the same box, that distinction is worth clarifying in writing before payment.

The residential line has a hard limitation printed on every plan: ports 80 and 443 are closed because of IP risk control. The residential variants on the AS9929-optimised listing also state that refunds are issued to website balance only, not back to the original payment method. Read the refund terms on the specific plan page rather than assuming they are uniform across the catalogue.

## Questions to put to a provider before you sign

1. **Who terminates the GRE tunnel?** You, them, or one direction each. Ask whether unidirectional encapsulation and decapsulation are supported, because a single bidirectional tunnel interface is not universal.
2. **Point-to-point or point-to-multipoint?** If decapsulation accepts arbitrary source IPs, ask how source addresses are kept unique across tunnels.
3. **What is the tunnel MTU, and is fragmentation handled?** A platform that does not support MTU configuration on the tunnel, and therefore no path MTU discovery, will silently drop large packets once you add encryption.
4. **Does the provider preserve or decrement TTL?** This decides whether traceroute through the tunnel shows intermediate hops and whether low-TTL traffic survives.
5. **How is ECMP hashed?** Hashing on outer and inner tuples spreads flows properly. Hashing on the outer header alone sends every tunnel between the same two endpoints down one link.
6. **What convergence is promised, and is BFD supported inside GRE?** "Sub-50 ms" is a number a platform either guarantees or does not.
7. **GRE only, or GRE over IPsec?** Ask who holds the pre-shared key, what the rekey interval is, and whether the scrubbing path sits before or after decapsulation.
8. **Commercial terms:** port speed, committed rate versus burst, 95th-percentile versus flat billing, contract length, and the SLA credit formula.

## FAQ

**Does GRE encrypt traffic?**
No. RFC 2784 defines encapsulation only. Encryption and peer authentication require IPsec underneath or around it.

**Can GRE cross NAT?**
RFC 2784 defines no NAT traversal mechanism, and GRE has no port numbers to translate. Where NAT sits in the path, the practical answer is IPsec transport, whose NAT-T support runs over UDP port 4500.

**Why did my TTL-1 packets disappear?**
On Cisco 8000, the default is to decrement the inner TTL before encapsulation. A packet arriving with TTL 1 becomes 0, is dropped, and generates an ICMP message to the source. `tunnel ttl disable` stops the decrement.

**Can GRE carry MPLS?**
On Cisco 8000, MPLS PoP label over GRE is supported and decapsulation forwards inner MPLS payload. The ASR 920 guide explicitly excludes MPLS over GRE and GRE over MPLS, with GRE over an MPLS core allowed only when explicit-null is disabled on the tunnel end routers.

**Why is my tunnel still up when the remote site is down?**
GRE is stateless. The local line protocol has nothing to check against, so it stays up and the route through it stays installed. Use a routing protocol, loopback-sourced tunnels, and hardware that supports BFD if fast detection matters.

## Choosing a transport in one pass

Need a simple stateless tunnel between two sites, multicast across the underlay for an IGP, and no confidentiality requirement? GRE is the cheapest thing that works. Need encryption and peer authentication? GRE over IPsec, or IPsec alone if you do not need multicast inside the tunnel. Need fast failure detection or load-balancing across several GRE tunnels? Confirm the router and release support it first, because the ASR 920 and the Cisco 8000 disagree on both.

Before you place an order anywhere, get the port speed, SLA, tunnel MTU, TTL policy and billing cycle confirmed in writing, then size the endpoints around those numbers rather than around the marketing page.

👉 [Review SixtyNet's VPS and residential plans and current pricing](https://sixtynet.net/aff.php?aff=39)
