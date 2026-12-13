# Mixed Messages: IPv4, IPv6 and the labels inbetween

Can an MPLS network built on an IPv6-only core transit IPv4 packets?  An expired [internet draft](https://datatracker.ietf.org/doc/html/draft-mishra-idr-v4-islands-v6-core-4pe-10) describes several ways to do this with existing protocols, and indeed there may be more.  But it was never adopted as a standard and what vendors support is unclear.

This repo contains several [containerlab](https://containerlab.dev/) topologies to test what does and doesn't work across Juniper, Arista and Cisco IOS-XR, as well as analysis from a protocol perspective.

## Introduction

[Daryll Swer](https://www.swernetworks.com/author/daryll-swer/) nerd-sniped me on this one a few weeks back, drawing my attention to what he described as a "bug" in Juniper MX devices whereby IPv4 traffic could not be carried over an MPLS network with an IPv6-only core.  He explained the same setup works just fine with Arista.

The question piqued my interest for two reasons:

1. Why exactly doesn't it work, and can it be made to work?
2. What do the standards say about this setup?  Should we expect it to work?

## Lab Topology

We have an MPLS network, composed of PE and P routers, which only have IPv6 addressing on their links, and only an IPv6 loopback address.

In the containerlab topologies we use the most basic network of this kind possible, with three core routers, PE1, P and PE2, as well as two CEs, one connected to each PE.

### Protocols

In the lab we use ISIS as the IGP protocol, configuring it on link and loopback interfaces.  We also enable MPLS, and for most of the tests use [SR-MPLS](https://www.rfc-editor.org/info/rfc8660/) with signalling carried in [IS-IS](https://www.rfc-editor.org/info/rfc8667/) itself.  For completeness I also tested [LDP](https://www.ietf.org/proceedings/85/rfc/rfc5036.txt) with JunOS, to validate the signalling protocol was irrelevant. 

Each PE learns a route for the IPv6 loopback of the other PE from ISIS, and an MPLS LSP is built to use for traffic to that IP.

IBGP is enabled between the PE IPv6 loopbacks.  We enable both IPv6 and IPv4 address families on the IBGP sessions, and configure the PEs to use the methods described in [RFC 8950](https://www.rfc-editor.org/info/rfc8950/) to advertise IPv4 addresses with a next-hop of their IPv6 loopback.

The CE devices have two EBGP sessions to the PEs.  One over the IPv6 addressing on the link from PE to CE, with the IPv6 address fam enabled, and another over the IPv4 addresses on the link, with the IPv4 address fam.  The IPv4 addresses on the PE side of these links are the only IPv4 addresses on the core network.

[![v6mpls lab topology](diagram/v6mpls_lab.png)](diagram/v6mpls_lab.pdf?raw=true)

The IPv4 route PE1 learns from CE1 is announced to PE2 with a next-hop of the PE1 IPv6 loopback address.  The question we want to answer is what will PE2 do with this route?  Given that the next-hop is an IPv6 address - _reachable via an MPLS path_ - will the route be installed?  And how will the data-plane encapsulation work on the wire for traffic to this destination?

## The Gory Details

### MPLS Origins

It is easy to forget today that MPLS was in development before longest-prefix matching in hardware was possible.  Back when telco's were pushing technologies such as [ATM](https://en.wikipedia.org/wiki/Asynchronous_Transfer_Mode), which switched "cells" based on exact-matches of fixed-length IDs.  MPLS initially aimed to bridge the gap and provide a way for high-speed forwarding of IP packets using similar hardware.  [RFC 3031](https://www.rfc-editor.org/info/rfc3031/#section-2.1) alludes to this stating _"MPLS forwarding can be done by switches which are capable of doing label lookup and replacement, but are either not capable of analyzing the network layer headers, or are not capable of analyzing the network layer headers at adequate speed."_

By the time MPLS was being widely deployed hardware had begun to catch up, and hardware-based LPM forwarding was getting more common.  Nonetheless the history is worth bearing in mind when examining how MPLS operates.  Many design choices seek to minimise the number of packet header inspections needed, or forwarding table lookups required.  That's still a good design goal today, but it was much more  important with the limited capabilities of 1990s switches.

### Ultimate Hops and Pops

This is not, in fact, a cheesy 80s hip hop compilation.

[Penultimate Hop Popping](https://www.rfc-editor.org/info/rfc3031/#section-3.16) (PHP) defines a method by which the last 'P' router can **pop** the outer label from a packet before it is sent to the egress PE.  This is also known as *implicit null*.  The RFC explains that it allows the egress PE *"to do a single lookup"* on the resulting packet, rather than having to first inspect a packet's label and then examine what's inside.  The rationale for this optimisation is probably best considered in light of the previous section.

If the last P router *does not* remove the outer label we call it **ultimate hop popping" (UHP)**.  Meaning the incoming label is instead popped at the _ultimate hop_, the egress PE.  The standards give us two variants of this mode:

* *Explicit-null* means the last P router swaps the incoming label with a well-known generic one
  * 0 is used if the label is bound to an IPv4 prefix
  * 2 is used if the label is bound to an IPv6 prefix
* *Non-null* means the last P router swaps the incoming label with an arbitrary label chosen by the PE

Putting it all together there are three ways the last P router can behave.  For this post I will call this the "Last P Mode" and give each a number, as we come back to them frequently.  Which gets used depends on how the PE signals the label information to P routers in the first place:

|No| Last P Mode | P router label operation | PE Signalling: LDP Label | PE Signalling: IS-IS SR Flags |
|--|---|---|---|---|
|1| **UHP / Non-Null** | SWAP → arbitrary label | Any arbitrary label | P=1, E=0 |
|2| **UHP / Explicit Null** | SWAP → 0 (IPv4) / 2 (IPv6) | 0 (IPv4 FEC) / 2 (IPv6 FEC) | P=1, E=1 |
|3| **PHP / Implicit Null** | POP | 3 (Implicit Null) | P=0 |

### BGP-LU, Label Stacks and Overlays

To add to the fun there are also several BGP address families which include a label attribute when announcing routes.  When these address families are used the ingress PE will add the label from BGP as an "inner" or "service" label, and then add the label associated to the route's next-hop as outer label.

This results in two labels on the packet, which can be thought of as a "stack" (hence push/pop/swap terminology as in the last section).  The bottom label is the one from BGP, the topmost label is the one bound to the egress PE loopback by the IGP (or LDP).

[BGP Labelled Unicast](https://www.rfc-editor.org/info/rfc8277/) is a BGP SAFI which attaches a label to regular unicast BGP routes.  It is used in the [6PE](https://www.rfc-editor.org/info/rfc4798) standard to include a label with IPv6 routes announced with IPv4 next-hops.  The use of an inner label in this way provides flexibility, separating the address-family of the IP payload from the address family of the destination (PE loopback / BGP next-hop).  When the egress PE sees a packet with this label it announced in BGP it knows the address family, and thus what routing table to look up the destination in.

Several other BGP address families, like [VPNv4](https://www.rfc-editor.org/info/rfc4364/) and [EVPN](https://www.rfc-editor.org/info/rfc9136/), also send labels along with routes.  In both cases the service label included in BGP announcements represents a specific VRF table on the egress PE.

Here I want to avoid sending labels in BGP, though it's a perfectly valid approach.  That means using regular unicast BGP rather than BGP-LU.  And definitely not VPNv4 or EVPN, as which would require defining a VRF for the IPv4 internet table.

### 4PE

The 4PE draft tries to codify how IPv4 packets can be sent over a core MPLS network.  Rather than define new protocol elements it describes how existing building blocks can be used to achieve the desired result.  IMO it is not the easiest read, but to surmise it describes the following deployment options:

|Section|Last P Mode|Description|
|-------|-----------|--------|
|[8.1](https://datatracker.ietf.org/doc/html/draft-mishra-idr-v4-islands-v6-core-4pe-10#name-deployment-mode-1-arbitrary)|1|BGP-LU based, arbitrary outer label used on last hop, inner label tells egress PE how to forward payload|
|[8.2](https://datatracker.ietf.org/doc/html/draft-mishra-idr-v4-islands-v6-core-4pe-10#name-deployment-mode-2-explicit-)|2|BGP-LU based, IPv6 explicit-null label of 2 used on last hop, but payload is another MPLS packet (invalid according to RFC3032 2.1.4.iii).  The inner label tells egress PE how to forward payload|
|[8.3](https://datatracker.ietf.org/doc/html/draft-mishra-idr-v4-islands-v6-core-4pe-10#name-deployment-mode-3-implicit-)|3|BGP-LU based, PHP at last P so only the label from BGP is on packet when it reaches egress PE.  This label tells egress PE how to forward payload.|
|[8.4](https://datatracker.ietf.org/doc/html/draft-mishra-idr-v4-islands-v6-core-4pe-10#name-arbitrary-topmost-with-cust)|1|Regular unicast BGP, no service label from BGP.  The same arbitrary label is used on last hop, whether the payload is IPv4 or IPv6|
|[8.5](https://datatracker.ietf.org/doc/html/draft-mishra-idr-v4-islands-v6-core-4pe-10#name-explicit-null-topmost-with-c)|2|Regular unicast BGP, no service label from BGP.  IPv6 explicit null label is used on last hop, for both IPv6 and IPv4.  This results in label of 2 with payload of an IPv4 packet, which isn't valid according to standards.|

Modes 8.1-8.3 use BGP-LU and thus two labels across the core. There is always an MPLS packet across last hop from P to PE, even with implicit null, and the problem of determining what address family the payload belongs to on the PE is solved with the second/inner label distributed in BGP.

Modes 8.4 and 8.5 use no inner label, so the egress PE receives both IPv4 and IPv6 packets from the last P with the same label.  That label will either be '2' (technically invalid for an IPv4 payload), or an arbitrary label it signalled for its IPv6 loopback.  In either case the label does not convey the IP version of the packet within.  So the PE needs to inspect the payload twice, once to check the IP version, and then to find the destination IP in the IP header and route it based on the appropriate table.

There is no mode defined which uses implicit null without BGP-LU.  That would involve sending a raw IPv4 packet from P to PE, I guess the authors excluded this as it breaks the concept of an "IPv6-only" core.

### IP header inspection

The ideal in label-switching is when all information needed to forward a packet is fixed based on the incoming topmost label.  This should provide:

* The outbound interface to send the packet on
* The label operation - SWAP/PUSH/POP
* If the outbound interface is Ethernet:
  * The Ethertype to use
    * Always 0x8847 if the packet is an MPLS packet
    * Either 0x0800 (IPv4) or 0x86DD (IPv6) if the packet is plain IP
  * The destination MAC address to use (this should come from ARP/ND for the outbound link's other-side IP)

In the scenario we are considering it may not be possible to always have a fixed set of header encapsulations solely based on the incoming label.  Specifically whether the payload is IPv4 or IPv6 might play a role, which would require inspecting the inner IP header not just the topmost label.

The original MPLS standards are a little unclear about when routers may need to inspect the IP payload of labelled packets.  Many older routers were unable to do this kind of packet recirculation / repeat header inspection (still true today in some cases), but its worth knowing what the standards say:

[RFC3031 section 2.1](https://www.rfc-editor.org/info/rfc3031/#section-2.1) states that _"In the MPLS forwarding paradigm, once a packet is assigned to a FEC, no further header analysis is done by subsequent routers; all forwarding is driven by the labels."_

[RFC3032 section 2.2](https://www.ietf.org/ietf-ftp/rfc/rfc3032.html#section-2.2) states that _"the identity of the network layer protocol must be inferable from the value of the label which is popped from the bottom of the stack"_.  But then immediately goes on to say that _"the label must be one which is used ONLY for packets of a particular network layer, or the label must be one which is used ONLY for a specified set of network layer protocols, where packets of the specified network layers can be distinguished by inspection of the network layer header."_


### Get to the point



That last sentence would seem to provide for a single label to carry both IPv4 or IPv6 packets, with routers inspecting the "network layer header" (IP version) to distinguish between them (the behaviour required in 4PE modes 8.4 and 8.5.)


The point of all this is there are various modes of operation for MPLS (specifically on the last hop across core), some BGP considerations, and 

## Lab Images

The labs have containerlab 'kinds' that expect to find the following image names locally available in docker.  Users may need to "docker tag" the name of their equivalent images to match these, or update the YAML topology files to reference the names they have locally:

|Image Type|Image Name|
|----------|----------|
|Juniper vjunos-router|vrnetlab/juniper_vjunos-router:25.4R1-S2.3|
|Cisco xRD control plane|ios-xr/xrd-control-plane:latest|
|Arista cEOS|ceos:latest|
|Debian / FRR (CE)|debian:clab|

The linux image should have FRR installed.  The vanilla debian container image with _apt install frr_ should be sufficient.

### Single-Vendor Labs

The topology files, startup configs and results of testing can be found in the relevant directories in this repo:

[Juniper vJunos Router - SR](sr-mpls-v6-junos)  
[Cisco xRD Control Plane](sr-mpls-v6-xrd)  
[Arista cEOS](sr-mpls-v6-arista)  
[Juniper vJunos Router - LDP](ldp-mpls-v6-junos)  

### Multi-Vendor Labs

There are also some labs defined with nodes from different vendors to test interoperability:

[Arista PE + Juniper PE with Juniper P](interop-sr-pjunos) 
[Arista PE + Juniper PE with Arista P](interop-sr-parista) 
[Arista PE + Juniper PE with two Ps, one Juniper, one Arista](interop-sr-4node) 

## Results

### Juniper

In all cases PE1 processes the BGP route from PE2 correctly, and we see packets for IPv4 destinations with PE2's IPv6 loopback being sent out with the MPLS label bound to that IPv6 address.  Whether it works or not depends on how we signal the labels for the IPv6 loopback:

If "implicit null" is requested (mode 3) then the last P router will correctly inspect the IP version of the remaining packet after popping the ingress label.  It will then correctly apply the right EtherType in the L2 header based on whether the payload version is IPv4 or IPv6 (the outbound interface and dest. MAC can still be fixed based on the incoming label).

If an arbitrary label is used (mode 1) then things also work.  The egress PE pops the label the packet arrives with, and then checks the IP version of the remaining payload.  It correctly forwards v4 or v6.

To make these modes work on Juniper devices "family inet" needs to be configured on all P-PE interfaces, however no IP or other configuration under this is required.

If the perfix SID is signalled to use explicit null (mode 2) things don't work, however.  We see the last P router swaps the incoming label to '2' as expected, creating an invalid packet with a single label=2, but an IPv4 payload.  This gets sent out to the PE:
```
18:15:20.803764 aa:c1:ab:1c:a4:04 > aa:c1:ab:aa:c0:85, ethertype MPLS unicast (0x8847), length 102: MPLS (label 2 (IPv6 explicit NULL), tc 0, [S], ttl 62)
	 [version 4 != 6] (invalid)
```
PE2 just silently drops this packet.  We can see a clue as to why in this default MPLS forwarding entry all the Juniper routes have:
```
admin@pe2> show route table mpls.0 label 2 exact 

mpls.0: 11 destinations, 11 routes (11 active, 0 holddown, 0 hidden)
+ = Active Route, - = Last Active, * = Both

2                  *[MPLS/0] 03:50:54, metric 1
                       to table inet6.0
```
Packets arriving with label=2 are always looked up in the inet6.0 table.  So if the payload is IPv4 it fails.

Interestingly, however, if we go back to mode 1, we see that the arbitrary label it has bound to the IPv6 loopback also points to table inet6.0:
```
admin@pe2> show route table mpls.0 label 400003 exact 

mpls.0: 13 destinations, 13 routes (13 active, 0 holddown, 0 hidden)
+ = Active Route, - = Last Active, * = Both

400003             *[L-ISIS/14] 00:08:08, metric 0
                       to table inet6.0, Pop
```
Yet in that case the device inspects the version header and routes via eiter inet.0 or inet6.0 based on the type of packet it sees.


#### LDP

I also tested LDP with Juniper.  It still works fine for mode 3 / implicit-null, however I couldn't find a way to get mode 1 / UHP working with LDP, for either IPv6 or IPv4 packets.

#### BGP-LU

I also tested BGP-LU for the sake of completeness, but it also does not work.  Configuring "extended-nexthop" - required to set IPv6 next-hops for IPv4 routes - does not seem to be an option within the "labelled-unicast" address family.  So the box supports RFC8950 and RFC8277 separately, but they can't be combined.

### Arista

The Arista lab was the most successful.  Again the ingress PE happily sent IPv4 packets encapsulated with the label matching the IPv6 next-hop, but with Arista all three "last P" 

Modes 1 and 2 worked the same.  Again we see the invalid packet with label=2 and payload=IPv4 when explicit null is used, but the egress PE correctly detects the IP version and forwards it to CE.

One interesting node when implicit null is used (for example), we can see "payload autoDecide" after the pop operation on the P router, referring to the fact it needs to inspect the payload to know what EtherType to use (the interface and MAC information it sends on is still static based on the label).
```
p#show mpls lfib route 900003
MPLS forwarding table (Label [metric] Vias) - 1 routes 
MPLS next-hop resolution allow default route: False
...
 IP    900003   [1], 2001:db8:10::3/128
                via M, fe80::a8c1:abff:fec9:1473, pop
                 payload autoDecide, ttlMode uniform, apply egress-acl
                 interface Ethernet2/1
 ```

#### Explicit NULL imposition on prefixes resolving over MPLS tunnels

Arista also has an interesting feature that can be configured which they call "Explicit NULL imposition on prefixes resolving over MPLS tunnels".  This can be configured by applying the following on the PE routers:
```
router general
   route forwarding label explicit-null tunnel af-mismatch
```

This [brief description](https://www.arista.com/en/support/toi/tag/mpls) is all I can find online from Arista about it: _For MPLS forwarded traffic the tunnel destination needs to know the address-family of the payload IP/IPv6 packet to correctly parse the header. On some platforms this address-family is deduced from the address family of the Bottom of stack (BOS) MPLS label seen by the router or by relying on the Ether Type in the Ethernet header._

What this appears to do is detect the case when a route's next-hop is form a different address family, and if that next-hop is bound to an MPLS tunnel add the appropriate "explicit null" label for the packet type before the transport label.

So for our case with IPv4 routes and an IPv6 next-hop / prefix-SID, it first adds label 0 for IPv4, and then adds the label bound to the IPv6 next-hop.  In terms of the data-plane things end up working similar to how the BGP-LU based 4PE modes describe, except we have not communicated the label in BGP, the ingress PE applies it automatically.

We get this on the wire from P to PE2:
```
Frame 2: 106 bytes on wire (848 bits), 106 bytes captured (848 bits)
Ethernet II, Src: aa:c1:ab:cd:28:6e (aa:c1:ab:cd:28:6e), Dst: aa:c1:ab:a5:98:e8 (aa:c1:ab:a5:98:e8)
MultiProtocol Label Switching Header, Label: 900001, Exp: 0, S: 0, TTL: 63
MultiProtocol Label Switching Header, Label: 0 (IPv4 Explicit-Null), Exp: 0, S: 1, TTL: 63
Internet Protocol Version 4, Src: 203.0.113.2, Dst: 203.0.113.1
Internet Control Message Protocol
```

With IPv6 there is no mis-match between the packet type and the next-hop on the ingress PE, so it's sent as before with only the transport label:
```
Frame 1: 122 bytes on wire (976 bits), 122 bytes captured (976 bits)
Ethernet II, Src: aa:c1:ab:a5:98:e8 (aa:c1:ab:a5:98:e8), Dst: aa:c1:ab:cd:28:6e (aa:c1:ab:cd:28:6e)
MultiProtocol Label Switching Header, Label: 900003, Exp: 0, S: 1, TTL: 62
Internet Protocol Version 6, Src: 2001:db8:187::2, Dst: 2001:db8:187::3
Internet Control Message Protocol v6
```
It's quite a neat solution, sounds like Arista added it to get things to work in some inter-op scenario with a platform that expects the incoming label to be enough to determine the destination in all cases.

One interesting case is if it's enabled when explicit-null is signalled, that results in this packet between P and PE2:
```
Frame 1: 106 bytes on wire (848 bits), 106 bytes captured (848 bits)
Ethernet II, Src: aa:c1:ab:a5:98:e8 (aa:c1:ab:a5:98:e8), Dst: aa:c1:ab:cd:28:6e (aa:c1:ab:cd:28:6e)
MultiProtocol Label Switching Header, Label: 2 (IPv6 Explicit-Null), Exp: 0, S: 0, TTL: 62
MultiProtocol Label Switching Header, Label: 0 (IPv4 Explicit-Null), Exp: 0, S: 1, TTL: 63
Internet Protocol Version 4, Src: 203.0.113.1, Dst: 203.0.113.2
Internet Control Message Protocol
```
We have outer label of 2 - because the destination was an IPv6 loopback - and inner label of 0 - due to the IPv4 payload.  While the original RFC 3032 states label 2 should never have another label within it, this constraint was relaxed in [RFC4182](https://www.rfc-editor.org/info/rfc4182/)

#### BGP-LU

Again BGP-LU doesn't seem to be an option, there is no option to configure `ipv6 originate` under `address-family ipv4 labeled-unicast`.  So similar to Juniper RFC8950 and RFC8277 are separately supported, but they can't be combined.

### Cisco xRD

On Cisco xRD we can configure things so they look like they'll work - but they don't.  Everything gets signalled as it should, and IPv6 traffic works just fine between CEs.  It also builds the IPv4 table on the PEs which look like it will forward IPv4, but in fact no packets get transmitted by the PEs.  The control plane suggests they should, but it doesn't happen:
```
RP/0/RP0/CPU0:pe1#show cef ipv4 203.0.113.2/32 internal | inc LABEL_INFO     
Sun Nov 22 01:10:06.640 UTC
          LABEL_INFO => [default [o-label:16003 l-label:16003 type:0 flags:[linked to ipv4, linked to lsw, ipv6, recycle] ext-flags:[none] stats-key:[0x3e8300000000]]] obj-id:[N/A][0x3089344818]]}
              LABEL_INFO => [default [o-label:16003 l-label:16003 type:0 flags:[linked to ipv4, linked to lsw, ipv6, recycle] ext-flags:[none] stats-key:[0x3e8300000000]]] obj-id:[N/A][0x3089344818]]}
```
The debugs are kind of ambiguous it's hard to see exactly what happens, but the control plane appears to be writing cheques the data-plane can't cash.

Whether this is just a problem with the xRD control-plane software based approach I cannot say, it is entirely possibly that on real Cisco hardware it works, or at least does more than we seen here.

### Other vendors

I also tried IOS-XE, with the Cisco c8000v image (v26.2).  It does not seem possible to configure SR-MPLS with IPv6 on this platform so I went no further.  

### Arista + Juniper together

I also built some labs with an Arista and a Juniper PE, to see if they would work together.  For all 3 last-hop behaviours they worked fine together.  

If the Arista 'afmismatch' command is added things still work, though the

So it seems there is some multi-vendor compatibility, at least with these vendors.

## Conclusion

It seems this can work, and even interoperate, at least with some of the vendors.  But without a proper standard every vendor needs to be tested.  Cisco may well work with actual hardware or on one of their other operating systems.

BGP-LU does not seem to work at all.  None of the vendors support using IPv6 next-hops for IPv4 routes with the labelled unicast address family.

### Standards

Of the modes that worked, I would rank them this way in order of compliance:

|Rank|Last P Mode|Description|
|1|1|Arbitary label used between P and PE|This seems to break none of the standards, assuming we accept RFC3032 when it suggests checking the network-layer header to find the protocol is acceptable.|
|2||3|Implicit-null|This seems mostly ok too, we transmit a raw IPv4 packet over the link from P to PE.  What maybe doesn't fit here is that we are supposed to have an "IPv6 only core" yet we are sending raw IPv4 packets (EType 0x800) over it.|
|3|3|Implicit-null with arista nerd hack|
|3|Explicit null|While Arista and Juniper seem fine with this, it definitely looks like a protocol violation to have a packet with MPLS Label=2, S=1, and an IPv4 payload.  "It doesn't matter if it works" I guess, but 


Two more statements from RFC 3031 which will become relevant are:

_"In MPLS, the assignment of a particular packet to a particular FEC is done just once, as the packet enters the network."_

_"In the MPLS forwarding paradigm, once a packet is assigned to a FEC, no further header analysis is done by subsequent routers; all forwarding is driven by the labels."_

RFC3032 - contradictory about having to inspect further into packet?


So is it standards compliant?  No.

Linux?  

Standards don't mention it - but they probably couldn't imagine it.  Time of writing MPLS nobody expected todays scenario - that people would want to try to send IPv4 over an IPv6-only network.  The idea was we would migrate from IPv4 to IPv6 in a few years, and for those few years we would dual-stack everything.  It is only today, with no expiry date for IPv4 on the horizon, that people are trying to do wonky things like v4-over-v6.

## Solutions

### 4PE

 is the name used for the type of network described in this post.  The name clearly alludes to [6PE](https://www.rfc-editor.org/info/rfc4798/) used to transmit IPv6 over an IPv4-only MPLS core.  There is a draft standard, [draft-mishra-idr-v4-islands-v6-core--10](https://datatracker.ietf.org/doc/html/draft-mishra-idr-v4-islands-v6-core-4pe-10)), titled "Connecting IPv4 Islands over IPv6 Core using IPv4 Provider Edge Routers (4PE)" in an attempt to standardise the setup.

It presents various potential ways to solve the problem.  The options in section 8.1, 8.2 and 8.3 mirror 6PE, using [BGP labelled unicast](https://datatracker.ietf.org/doc/html/rfc8277) to send a label with each IPv4 BGP route announced between PEs.  In each case the ingress PE applies two labels to the IPv4 packet, the first from the BGP route, the second from the MPLS LSP.  While that neatly solves the issue I am here more interested in if the problem can be addressed without putting labels in BGP.

Section 8.4 of the 4PE draft describes a scenario that operates without BGP-LU.  PHP is not used on the penultimate P, so the packet arrives at the egress PE with the transport label intact.  The egress PE pops the transport label, then needs to inspect the remaining packet protocol version (IPv4 or IPv6), and then look up the destination IP in the appropriate routing table.  It cannot infer the address family or table for IP route lookup from the label.

Section 8.5 of the 4PE draft describes a similar setup, but with IPv6 explicit-null (2) signalled by the egress PE for the v6 loopback label.  This scenario is similar to what we observed in the Juniper lab with explicit null enabled.  The packet uses the single-label transport across the core, then at the last P router the label is swapped for '2' and it is forwarded to the PE.  This packet is technically invalid, label=2, S(last label)=1, payload=IPv4.  Only IPv6 should be contained within such a packet.  Juniper PEs as we seen fail to process this packet arriving.  Arista we observed does not assume label=2 means IPv6, despite that being in the standards, and instead inspects the packet as it would for the 4PE mode in section 8.4.

### Alternative options?

I believe there are other options beyond those envisioned in the 4PE draft, which may or may not be more practical.

1 - Implicit null signalled for IPv6 loopback by PE, no BGP-LU, with P inspecting IP version

The IPv6 prefix label is signalled with label=3 / implicit null requested and PHP enabled.  With this option the ingress PE applies a single label, of the LSP to the egress PE loopback, and uses it for both v4 and v6 packets.  No inner label is added.

The last P router pops this label as the LSP is built with implicit null.  What remains is an IPv6 or IPv4 packet, the P router cannot know which type based on the ingress label alone as the same label is used for both.  So the P router needs to:

* Use the ingress label to determine the outgoing interface and next-hop MAC address
** It only knows IGP routes so can't use the destination IP to find this
* Inspect the packet to see what IP version it is, and set the Ethertype on the frame based on this

The PE router in this case also needs to be able to deal with a frame arriving on an interface with no IPv4 addressing that has an IPv4 Ethertype value.

2 - Add explicit null labelling on ingress PE based on address fam, no BGP-LU

In this case the LSP can be set up for any mode of operation (no PHP, explicit null, implicit null).  In each of those cases it will operate as described in the 4PE draft sections 8.1.2, 8.2.2 and 8.3.2 respectively.

The difference is that each of those options in the draft use BGP-LU to announce the IPv4 routes to PEs with the label of '0'.  It should be possible, instead of using BGP-LU, to always impose the label of 0 based on the fact the packet is IPv4.

In this mode, for symmetry, I think it would make sense for the ingress PE to do the same and impose an inner label of '2' for all IPv6 packets.  






MAC known from ND.  Etype known from packet inspection.

Conceptually 



### VPNv4

### Standardise Arista's approach

The cleanest way 

- Ingress PE pushes two labels like in 4PE/VPNv4
- We don't exchange labels with MPLS though, the ingress PE always pushes 0 for an IPv4 packet or 2 for IPv6, with the S-bit set to 1.
- The transport label is pushed on top of this by the ingress PE


