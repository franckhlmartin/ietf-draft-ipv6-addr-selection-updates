# Changelog

Significant content changes to `draft-martin-ipv6-addr-selection-updates.md` are recorded here.
Formatting-only edits are omitted unless they affect published semantics.

## Unreleased

- **Date:** Set the document date to 5 December 2026.
- **Happy Eyeballs:** Cite Happy Eyeballs Version 3
  [draft-ietf-happy-happyeyeballs-v3-06](https://datatracker.ietf.org/doc/draft-ietf-happy-happyeyeballs-v3/)
  ([HAPPY-HEV3], in Working Group Last Call) as the update to [RFC8305].
- **RFC 10076:** Replace the informative [RFC6724-UPDATE] Internet-Draft
  citation with normative [RFC10076]. With no applicable recent-failure
  state, destination selection follows [RFC6724] and [RFC10076]. Drop the
  "once published" hedge, because [RFC10076] is published.
- **Build/nits:** Mark the Section 3.1 requirement keywords as BCP 14.
  Drop the deprecated `status` attribute mmark copies onto the document
  `seriesInfo`; `category="std"` already carries it.

## -01 (2026-11-02)

Prepared for Datatracker submission as
`draft-martin-ipv6-addr-selection-updates-01`.

- **Revision -01:** Bump Internet-Draft version to
  `draft-martin-ipv6-addr-selection-updates-01` and document date to
  2 November 2026; build outputs renamed to match.

- **Related Work / 6man positioning:** Cite
  [draft-ietf-6man-rfc6724-update](https://datatracker.ietf.org/doc/draft-ietf-6man-rfc6724-update/)
  as informative [RFC6724-UPDATE]; add a Related Work subsection distinguishing
  that draft's policy-table and known-local ULA defaults from this document's
  optional destination-selection enhancements; align the address-pair section
  with that draft's Section 9 deferred-gap language; note composability with
  the updated policy table in Implementation and Deployment Considerations.

- **Address pairs:** Replace the TODO placeholder with normative guidance:
  determine the source address per candidate via an OS-dependent mechanism;
  allow ordering based on cached prior outcomes and techniques similar to
  [RFC8305]; cite the end-of-section notes in [RFC6724] Sections 5 and 6.
  Pair-based re-ordering **SHOULD** run after all Section 6 destination
  selection rules of [RFC6724], and **MUST NOT** override Rules 1, 2, 3, or 8.

- **Connection-informed destination selection:** Reposition the
  mechanism from an update to Rule 6 to a specific implementation
  method for Rule 1 of RFC 6724. 
  
- **IETF 127 v6ops feedback:** Clarify existing Rule 1 behavior,
  failure-state applicability, limitations, the relationship with
  Happy Eyeballs, and applicability to dual-stack environments.
  Strengthen operational diagnostics from MAY to SHOULD.
  
- **EDS reference:** Update the reference to
  `draft-xiao-v6ops-eds-03`.

- **Abstract / Introduction / Motivation / Security:** Align wording with
  connection-establishment (not service) failures; security privacy text covers
  source addresses or prefixes and transport protocols/ports.

## -00 (2026-09-15)

Submitted to the IETF Datatracker as
`draft-martin-ipv6-addr-selection-updates-00`.

- **Build:** Stop committing generated `.xml`, `.txt`, and `.html`. Those files
  are produced locally by `make` and published to GitHub Pages from `main`.
  Point "About This Document" at the HTML editor's copy.

- **Build/nits:** Replace leftover `{{anchor}}` xrefs with mmark `(#anchor)` links;
  cite syslog as informative [RFC5424]; set document date to 12 September 2026;
  bold remaining RFC 2119 keywords (`MUST`/`SHOULD`/`MAY`) so they render as
  `<bcp14>`.

- **getaddrinfo() / POSIX:** Restore `getaddrinfo()` in the Abstract, Motivation,
  Design Principle, address-pair section, and Implementation Considerations as the
  standard host API (with "or equivalent"), and add informative [POSIX]
  (IEEE Std 1003.1-2024) alongside [RFC3493].

- **Connectivity-informed selection (§3.1):** Replace performance-aware placeholder with
  normative update to Rule 6 ("Prefer higher precedence unless recently failed"); define
  recent-failure records (network context, destination, source, service), 10-minute
  expiry aligned with [RFC6555], and clearance on success or network-context change.
- **Terminology:** Add recent-failure state, network context, and service; cite Happy
  Eyeballs Version 3 [HAPPY-HEV3] for service-binding examples.
- **Abstract / Introduction / Motivation:** Reframe around recent IPv6 connection or
  service failures and [RFC6724] Section 10.3.1 timeouts rather than generic performance
  sorting or Rules 9/10 supersession.
- **Design principle:** Enhancements are independent and individually configurable;
  implementable within existing host networking mechanisms without API changes.
- **DNS load balancing (§3.3):** Clarify interaction with updated Rule 6 when
  connectivity-informed selection is enabled.
- **Operational diagnostics:** New subsection for aggregating recent-failure records for
  network management.
- **Security Considerations:** Rewrite for recent-failure state poisoning, lifetime, and
  privacy of exported diagnostics.
- **References:** Add [RFC6555], [HAPPY-HEV3], and proper citation for [RFC3493].

- **Abstract:** Clarify that the DNS load-balancing update is for ISP and enterprise
  operators, not only ISPs.
- **Acknowledgements:** Remove co-authors XiPeng Xiao and Brian Carpenter; keep thanks
  to the v6ops mailing list.

- **Introduction:** Frame the draft against [RFC6724] Section 6 (Rules 9 and 10 MAY be
  superseded); qualify scope based on operational experience; clarify that operators are
  not limited to the mechanisms defined here; note expected benefit for IPv6 deployment
  and IPv4 retirement.
- **Performance motivation:** Cite Happy Eyeballs [RFC8305] as application-layer
  mitigation for performance-based ordering gaps.
- **Design principle:** All three enhancements are OPTIONAL and off by default until
  explicitly configured by an operator.
- **DNS load balancing (§3.3):** Rename from data-center framing; cite [RFC1794]; describe
  DNS versus routing guidance conflict; require configurable IPv4/IPv6 prefix ranges where
  Rule 9 is skipped; preserve same-family DNS response order without changing Rules 1--8
  (including IPv6-over-IPv4 preference).
- **References:** Add informative references for [RFC1794] and [RFC8305].
- **Repository:** Add Cursor `/commit` workflow (`.cursor/commands/commit.md`) and
  `scripts/commit-check-changes.sh`.

- **Initial skeleton (-00):** Repository scaffold, mmark/xml2rfc toolchain, and
  placeholder sections for performance-aware selection, source/destination pair
  consideration, and data-center Rule 9 behavior.
- **Authors:** Franck Martin, XiPeng Xiao, Brian E. Carpenter.
- **Stream/WG:** Individual submission; working group assignment TBD.
