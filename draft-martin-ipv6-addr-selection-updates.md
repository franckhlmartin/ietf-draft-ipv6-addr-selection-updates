%%%
title = "Updates to IPv6 Default Address Selection"
abbrev = "ipv6-addr-selection-updates"
ipr = "trust200902"
updates = [6724]
keyword = ["IPv6", "RFC6724", "address selection", "getaddrinfo", "DNS load balancing"]

date = 2026-12-05

[seriesInfo]
name = "Internet-Draft"
value = "draft-martin-ipv6-addr-selection-updates-01"
status = "standard"
[[author]]
initials = "F."
surname = "Martin"
fullname = "Franck Martin"
organization = "Peachymango.org"
  [author.address]
  email = "franck@peachymango.org"

[[author]]
initials = "X."
surname = "Xiao"
fullname = "XiPeng Xiao"
organization = "Huawei Technologies Dusseldorf"
  [author.address]
  email = "xipengxiao@gmail.com"
[[author]]
initials = "B."
surname = "Carpenter"
fullname = "Brian E. Carpenter"
organization = "University of Auckland"
  [author.address]
  email = "brian.e.carpenter@gmail.com"
%%%

.# Abstract
This document updates RFC 6724 with three improvements to IPv6 destination
address selection. The updates allow recent IPv6 connection 
failures to influence IPv6/IPv4 ordering, incorporate likely
source/destination address pairs when sorting candidates, and let ISP and
enterprise operators preserve DNS load-balancing order where Rule 9 would
otherwise override it. The updates are intended to be implementable inside
`getaddrinfo()` or an equivalent system mechanism and, for Connection-Informed destination selection, in transport connection-establishment mechanisms such as connect() for TCP and the corresponding mechanism for QUIC, without requiring changes to existing application-facing socket APIs.

.# About This Document
 
This note is to be removed before publishing as an RFC.

The latest revision of this draft can be found at
https://github.com/franckhlmartin/ietf-draft-ipv6-addr-selection-updates/.
An HTML editor's copy is at
https://franckhlmartin.github.io/ietf-draft-ipv6-addr-selection-updates/draft-martin-ipv6-addr-selection-updates.html.
Status information for this document may be found at
https://datatracker.ietf.org/doc/draft-martin-ipv6-addr-selection-updates/.
Discussion of this document takes place on the v6ops Working Group
mailing list (mailto:v6ops@ietf.org), which is archived at
https://mailarchive.ietf.org/arch/browse/v6ops/. Subscribe at
https://www.ietf.org/mailman/listinfo/v6ops/. Working group assignment
(v6ops versus 6man) is to be determined at adoption time.

Source for this draft and an issue tracker can be found at
https://github.com/franckhlmartin/ietf-draft-ipv6-addr-selection-updates.

{mainmatter}
# Introduction

[@!RFC6724] defines default source and destination address selection for IPv6
and dual-stack hosts. Operational experience has identified cases where
additional information available to a host or operator can improve destination
ordering. In particular, Section 10.3.1 of [@!RFC6724] notes that a host with
working IPv4 connectivity but broken IPv6 connectivity can experience unwanted
timeouts because the default policy normally prefers IPv6.

This document specifies three updates addressing recent IPv6 connection failures, source/destination address-pair considerations, and DNS-based
load balancing. The implementations described in this document are believed to
benefit operators in their IPv6 deployments and IPv4 retirement.

## Requirements Language

The key words "**MUST**", "**MUST NOT**", "**REQUIRED**", "**SHALL**",
"**SHALL NOT**", "**SHOULD**", "**SHOULD NOT**", "**RECOMMENDED**",
"**NOT RECOMMENDED**", "**MAY**", and "**OPTIONAL**" in this document are to be
interpreted as described in BCP 14 [@!RFC2119] [@!RFC8174] when, and only when,
they appear in all capitals, as shown here.

## Motivation

Applications commonly use `getaddrinfo()` [@?POSIX] [@?RFC3493] to obtain an
ordered list of destination addresses. [@!RFC6724] defines the default
destination address selection algorithm that implementations apply when sorting
that list. The rules provide useful interoperability and policy control on the
global Internet, but three operational gaps have emerged:

* **Connectivity:** Existing implementations of Rule 1 of [@!RFC6724]
  can identify unusable destinations using information such as routing
  and source address availability. However, the presence of a route and
  a suitable source address does not necessarily imply that a transport
  connection can be established. Recent connection-establishment outcomes
  can provide additional information for identifying unusable destinations.
  Happy Eyeballs [@?RFC8305], as updated by [@?HAPPY-HEV3], reduces the impact
  of connectivity failures for applications that implement it, while
  connection-informed destination selection can reduce repeated exposure to
  previously observed failures.
* **Address pairs:** Sorting destinations without considering the likely
  source/destination pair can yield suboptimal or incorrect connectivity,
  especially when multiple source addresses are available.
* **DNS load balancing:** Operators commonly spread load by returning
  multiple address records and varying their order---DNS-based load
  balancing as described in [@?RFC1794]. Rule 9 ("Use longest matching
  prefix") can collapse that intentionally varied order to a single
  preferred destination, defeating the operator's intent. DNS and routing
  communities have offered conflicting advice on whether resolver ordering
  or DNS response order should prevail; this document closes that gap for
  configured deployments.

## Scope

This document is a focused update to destination address selection
(Section 6 of [@!RFC6724]). Source address selection (Section 5) is out
of scope except where needed to evaluate source/destination pairs for
destination ordering.

## Design Principle

The three enhancements are **OPTIONAL**, independent, and individually
configurable. Implementations **MUST NOT** enable any of them by default, and
enabling one enhancement **MUST NOT** implicitly enable another, so current
[@!RFC6724] behavior is preserved without deliberate administrative input.

The enhancements **SHOULD** be implementable inside `getaddrinfo()` or an
equivalent system resolver mechanism and, for Connection-Informed destination selection, in transport connection-establishment mechanisms such as connect() for TCP and the corresponding mechanism for QUIC. This document does not require changes to existing application-facing socket APIs or application source code. Experimental
evidence for address-pair-aware ordering appears in [@?GET-ADDR-PAIRS].

## Related Work

[@!RFC10076] updates [@!RFC6724] by revising the default address
selection policy table, elevating preference for known-local Unique Local
Addresses (ULAs), and making Rule 5.5 a requirement. That work addresses
static policy and local ULA preference for common dual-stack deployments.

This document does not change ULA policy-table defaults or Rule 5.5. It
specifies optional destination-selection enhancements---a connection-informed implementation of Rule 1, source/destination pair consideration, and an operator-
controlled exception to Rule 9 for DNS-based load balancing---that are
independent of, and complementary to, the policy-table and known-local ULA
updates in [@!RFC10076].

# Terminology

**Destination address selection:** The process by which a host orders
candidate destination addresses before returning them to an application,
as defined in [@!RFC6724].

**Address pair:** A combination of a selected or likely source address
and a candidate destination address used to evaluate connectivity or
ordering for a given communication attempt.

**Recent-failure state:** Host-local state recording a recent IPv6 connection
failure that can be consulted by destination address selection.

**Network context:** Information identifying the network environment in which
a connection attempt is made, such as the outgoing interface, network
attachment, VPN, or equivalent implementation-specific context.

# Updates to RFC6724

This section specifies updates to destination address selection in
[@!RFC6724].

## Connection-Informed Destination Selection {#connection-informed}

Rule 1 of Section 6 of [@!RFC6724], "Avoid unusable destinations",
leaves the determination of destination unreachability to the
implementation. Section 10.3.1 of [@!RFC6724] also identifies Rule 1
as a possible means of handling broken IPv6 connectivity.

Existing implementations of Rule 1 may use routing information
and source address availability to identify unusable destinations.
However, the availability of a route and a suitable source address
does not necessarily imply that a transport connection can be
established successfully.

This section specifies a connection-informed method of implementing
Rule 1 using recent IPv6 connection-establishment failures.

When this enhancement is enabled, an IPv6 destination with applicable
recent-failure state **MUST** be treated as unusable for the purposes of
Rule 1. This supplements the implementation's existing determination
of destination unreachability.

This enhancement does not change the definition of Rule 1, the order
in which the destination address selection rules are applied, or the
policy table. 

When this enhancement is enabled, the OS or platform transport connection-establishment implementations, such as connect() for TCP and the corresponding mechanism for QUIC, **MUST** create or refresh records in a Recent IPv6 Failure Table, or equivalent host-local state, for applicable IPv6 connection-establishment failures that they directly observe.

| Field | Example |
|---|---|
| Network context | Corp-WiFi-A |
| IPv6 destination address| 2001:db8:1234:5678::42 |
| IPv6 source prefix or address| 2001:db8:1111:1200::/64 |
| Transport protocol and port | TCP/443 |
| Failure type | timeout |
| Timestamp | 2026-09-07T14:32:18+02:00 |

The IPv6 destination field contains the IPv6 destination address selected for the failed attempt. The IPv6 source field **SHOULD** contain the locally known prefix associated with the IPv6 source address selected for that attempt. The associated prefix length can be obtained from the host's interface-address configuration for the selected source address. If no applicable source prefix is known, the complete IPv6 source address **SHOULD** be used instead. An implementation **MUST NOT** infer a prefix length solely from the IPv6 address value.

The asymmetry is intentional. A failure may be specific to an individual destination, so the destination is recorded as an address. On the source side, multiple source addresses, including temporary addresses, can belong to the same locally known prefix. Recording the source prefix when available keeps the failure state applicable across such source-address changes without unnecessarily creating separate state for each source address.

The first four fields identify the scope to which the observation applies. An entry is applicable when its network context, IPv6 destination address, IPv6 source prefix or address, and transport protocol and port match the current candidate. For an IPv6 source prefix, the selected source address for the current candidate **MUST** belong to that prefix; for an IPv6 source address, it **MUST** match that address. If insufficient information is available to establish the applicability of a record, the implementation **MUST NOT** use that record to demote a destination.

Applicable failure types include timeout, unreachable, refusal, or reset. 

Recent-failure state **SHOULD** expire 10 minutes after the most recent
applicable failure. This interval follows the stateful Happy Eyeballs guidance
in Section 4.2 of [@?RFC6555], which recommends retrying a failed preferred
address family every 10 minutes and notes that this can be implemented by
flushing state every 10 minutes. Implementations **MAY** make the interval
configurable. A subsequent successful establishment of the same connection over
the same applicable IPv6 context **SHOULD** clear the state, and a relevant
network-context change **SHOULD** make the state inapplicable.

In the absence of applicable recent-failure state, destination
selection proceeds normally according to [@!RFC6724] and [@!RFC10076], so IPv6
retains its normal default preference where applicable. This enhancement
changes destination ordering only; it does not remove IPv6 addresses from the
candidate list. Happy Eyeballs and other connection-racing mechanisms can
therefore continue to attempt both address families.

This mechanism cannot prevent the first encounter with a
previously unknown connectivity failure. Its benefit depends on
the recurrence of failures within the scope and lifetime of the
recent-failure state.

Connection-informed destination selection is complementary to
Happy Eyeballs. It uses the outcomes of previous connection
attempts to influence subsequent destination ordering and
neither requires nor replaces Happy Eyeballs.

## Source/Destination Pair Consideration {#address-pairs}

When sorting destination addresses, implementations **SHOULD** determine the
source address that would be used for each candidate destination,
not only the destination in isolation. This will require an operating system
dependent mechanism. Destination address ordering **SHOULD** then prefer
source/destination pairs that are more likely to succeed or perform well.
This ordering may depend on cached information from previous network
operations and on techniques similar to those described in [@?RFC8305].
This aligns with the implementation architecture described in
[@!RFC6724], in particular the note at the end of Section 5
that an implementation may know 'which source address will result in
the "best" communications performance' and a similar note at the end
of Section 6.
Thus `getaddrinfo()` may benefit from source-address information when
sorting destinations. [@?GET-ADDR-PAIRS] demonstrates a prototype approach.

Section 9 of [@!RFC10076] notes that the destination-first sorting
model of [@!RFC6724] is fundamentally limited and that ranking address pairs
directly would be preferable, but treats that approach as beyond its scope.
This enhancement addresses that deferred gap. It is orthogonal to known-local
ULA insertion and to the updated default policy table in [@!RFC10076];
pair evaluation does not replace or require those policy-table changes.

When this enhancement is enabled, any re-ordering based on
source/destination pairs **SHOULD** be performed after all destination
address selection rules in Section 6 of [@!RFC6724] have been applied.
However, any such re-ordering **MUST NOT** override Rules 1, 2, 3, or 8
(i.e., must not cause scope mismatches or choose an unreachable or
deprecated address).

## Preserving DNS Load-Balancing Order {#dns-load-balancing}

Operators who use DNS-based load balancing [@?RFC1794]---for example,
multiple A or AAAA records whose order is rotated by the authoritative
server---expect clients to try addresses in the order returned by DNS.
Rule 9 reorders those candidates by longest matching prefix, which can
concentrate traffic on one backend and undermine the operator's
load-spreading intent. DNS operators and routing-oriented guidance have
historically given conflicting advice on this point; this section
standardizes operator-controlled behavior.

Implementations **MUST** support administrative configuration of one or more
IPv4 and IPv6 prefix ranges for which Rule 9 does not apply. This update
does not itself change ordering across address families: Rules 1--8 continue
to apply before Rule 9. If the enhancement in (#connection-informed) is
enabled, applicable recent-failure state is taken into account
when implementing Rule 1. When Rule 9 would otherwise reorder candidates of
the same address family, and a candidate destination address falls within a
configured range, the implementation **MUST** preserve the order received from
the name-resolution step (for example, the order of A or AAAA records in the
DNS response) among those same-family candidates, rather than reordering them
by longest matching prefix. This section does not introduce a new within-family
sort order; it only prevents Rule 9 from overriding DNS response
order for configured destinations. Configuration mechanisms **MAY** include a
policy table, `/etc/gai.conf`, or an equivalent system resolver setting; no
application changes are required.

# Implementation and Deployment Considerations

Implementations that apply these updates inside getaddrinfo() [@?POSIX] [@?RFC3493] or an equivalent system mechanism preserve compatibility with existing applications that use the returned address ordering. For Connection-Informed selection, the implementation needs a mechanism to retain recent connection-establishment failures for later use by destination selection; no new application-facing API is required.

Operators **MAY** use existing policy mechanisms such as `/etc/gai.conf` on
glibc-based systems to influence precedence; however, such files alone do not
fully disable Rule 9 today. The Connection-Informed enhancement does not
require dynamic modification of the RFC 6724 policy table; the existing policy
table continues to express address preference, while recent-failure state
provides additional information for implementing Rule 1.

Backward compatibility on the global Internet **MUST** be preserved: with no
operator configuration of this document's enhancements, implementations
**MUST** behave as [@!RFC6724] as updated by [@!RFC10076].

Hosts that implement both this document and [@!RFC10076] apply the
updated policy table, including known-local ULA rows, as the baseline. When
enabled, this document's enhancements further qualify destination ordering
---for example, temporary IPv4 preference after a recent IPv6 failure, skipping
Rule 9 for configured prefixes, or pair-aware sorting---without replacing
those policy-table defaults.

This document is related to, but distinct from, the Enhanced Dual Stack
(EDS) framework [@?EDS]. EDS describes a broader host-side deployment
model; this document specifies destination address selection enhancements, including a specific implementation method for Rule 1.

Connection-informed destination selection is intended for
environments where dual-stack operation is preferred.
It is not intended to discourage or delay migration toward
IPv6-mostly or IPv6-only operation.

## Operational Diagnostics {#operational-diagnostics}

Implementations **SHOULD** emit recent-failure records defined in (#connection-informed) to a system logging or telemetry facility (for example, syslog [@?RFC5424]) as an aid to operational diagnosis. Such records **SHOULD** preserve the per-event fields defined in (#connection-informed). Logging is independent of the recent-failure state used by Rule 1; expiration or clearing of that state does not require deletion of corresponding log messages.

Retention, forwarding, filtering, and aggregation of these messages are matters of local policy and are outside the scope of this document. Operators **MAY** use existing log-management or network-management systems to collect and analyze them across hosts and time.

# Security Considerations

Recent-failure state influences address ordering and could temporarily cause
IPv4 to be preferred over IPv6. Implementations **SHOULD** derive this state from
connection-establishment outcomes observed locally by the host or a
trusted host networking component, and **SHOULD** resist poisoning of ordering
decisions from unauthenticated off-path input. The bounded lifetime specified
in (#connection-informed) prevents a transient failure from suppressing the
normal IPv6 preference indefinitely.

Recent-failure records and aggregated diagnostics can reveal destinations,
source addresses or prefixes, transport protocols and ports, network attachments and traffic patterns. Access
to such information **SHOULD** be restricted to authorized entities, and exported
information **SHOULD** be minimized according to operational need and protected
according to local security and privacy policy.

# IANA Considerations

This document has no IANA actions.

# Acknowledgements

Discussion on the v6ops mailing list, including threads around Enhanced
Dual Stack, helped shape the scope.

<reference anchor="EDS" target="https://datatracker.ietf.org/doc/html/draft-xiao-v6ops-eds-03">
  <front>
    <title>Enhanced Dual Stack: Connection-Informed IPv6/IPv4 Selection</title>
    <author initials="X." surname="Xiao" fullname="XiPeng Xiao">
      <organization>Huawei Technologies Dusseldorf</organization>
    </author>
    <date year="2026" month="Nov" day="15"/>
  </front>
</reference>
<reference anchor="POSIX" target="https://pubs.opengroup.org/onlinepubs/9799919799/functions/getaddrinfo.html">
  <front>
    <title>IEEE/Open Group Standard for Information Technology -- Portable Operating System Interface (POSIX(TM)) Base Specifications, Issue 8</title>
    <author>
      <organization>IEEE and The Open Group</organization>
    </author>
    <date year="2024"/>
  </front>
  <seriesInfo name="IEEE Std" value="1003.1-2024"/>
</reference>
<reference anchor="RFC1794" target="https://www.rfc-editor.org/info/rfc1794">
  <front>
    <title>DNS Support for Load Balancing</title>
    <author initials="T." surname="Brisco" fullname="T. Brisco">
    </author>
    <date year="1995" month="April"/>
  </front>
</reference>
<reference anchor="RFC6555" target="https://www.rfc-editor.org/info/rfc6555">
  <front>
    <title>Happy Eyeballs: Success with Dual-Stack Hosts</title>
    <author initials="D." surname="Wing" fullname="D. Wing">
    </author>
    <author initials="A." surname="Yourtchenko" fullname="A. Yourtchenko">
    </author>
    <date year="2012" month="April"/>
  </front>
</reference>
<reference anchor="RFC8305" target="https://www.rfc-editor.org/info/rfc8305">
  <front>
    <title>Happy Eyeballs Version 2: Better Connectivity Using Concurrency</title>
    <author initials="D." surname="Schinazi" fullname="D. Schinazi">
    </author>
    <author initials="T." surname="Pauly" fullname="T. Pauly">
    </author>
    <date year="2017" month="December"/>
  </front>
</reference>
<reference anchor="HAPPY-HEV3" target="https://datatracker.ietf.org/doc/html/draft-ietf-happy-happyeyeballs-v3-06">
  <front>
    <title>Happy Eyeballs Version 3: Better Connectivity Using Concurrency</title>
    <author initials="T." surname="Pauly" fullname="Tommy Pauly">
      <organization>Apple Inc</organization>
    </author>
    <author initials="D." surname="Schinazi" fullname="David Schinazi">
      <organization>Google LLC</organization>
    </author>
    <author initials="N." surname="Jaju" fullname="Nidhi Jaju">
      <organization>Google LLC</organization>
    </author>
    <author initials="K." surname="Ishibashi" fullname="Kenichi Ishibashi">
      <organization>Google LLC</organization>
    </author>
    <date year="2026" month="November" day="27"/>
  </front>
  <seriesInfo name="Internet-Draft" value="draft-ietf-happy-happyeyeballs-v3-06"/>
</reference>
<reference anchor="GET-ADDR-PAIRS" target="https://github.com/becarpenter/getapr">
  <front>
    <title>Get Address Pairs for Socket Programming in Python</title>
    <author initials="B." surname="Carpenter" fullname="Brian E. Carpenter">
      <organization>University of Auckland</organization>
    </author>
  </front>
</reference>

{backmatter}

