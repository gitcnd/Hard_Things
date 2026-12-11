# Family B. Authority and delegation: what may it do, who said so, and how fast can that change?

### H08 Authenticated is not authorised
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- Outside sources: OWASP's list of agentic application risks includes "ASI03: Identity & Privilege Abuse" [WEB OWASP].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): they establish identity or find an endpoint; what the caller may do is left to the relying party.
- AIRS: NONE-BY-DESIGN. It gives a stable subject for authorisations to attach to, and says so: "Behavior is the province of relying parties, independent reputation services, certification bodies, and public law" [AIRS governance].
- How a shared test could exercise it: Rover arrives with perfect credentials and is not authorised for this dose.

### H09 Who is the accountable human, and did they really approve?
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- Outside sources: the AAF paper makes the principal behind an agent recoverable through a process (see H29).
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): none of the four discovery or naming standards records who approved an action.
- AIRS: PARTIAL, leaning GAP. Its drafts say "Human operators are accommodated but not required." [AIRS registry-06]. There is a registrar relationship, but no operator binding in the protocol.
- How a shared test could exercise it: who approved the pickup, and can the hospital prove it later.

### H10 Delegation chains across organisations
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- Outside sources: NIST NCCoE summary: "The open challenge is how to preserve who delegated authority, to which agent or workload, for what purpose, under what constraints, across which downstream agents or tools, and with what revocation and audit evidence." [WEB NIST-SOC].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): not in scope of any of them.
- AIRS: PARTIAL. It gives each hop a stable subject; it defines no chain format.
- How a shared test could exercise it: hospital to radiopharmacy to courier to technologist; each hop is a different organisation and stack.

### H11 Revocation is not instant
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- Outside sources: ANS states its own worst case at default settings, "two hours and ten minutes" [WEB ANS2], and that high-assurance deployments shorten it or check the live badge. NIST NCCoE summary: the credential should be "short-lived, bound to the anchor via a confirmation claim, and independently revocable" [WEB NIST-SOC].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): bounded, not instant, by design; they say so.
- AIRS: PARTIAL, same honesty: "Staleness is bounded, not eliminated." [AIRS resolution]. And: "A Relying Party making a consequential decision SHOULD revalidate the authoritative record rather than rely on stale cached values" [AIRS resolution]. A dose handoff is a consequential decision.
- How a shared test could exercise it: revoke the courier and time the first refusal on each stack, drawn against the 109.8 minute decay clock.

### H12 Short-lived credentials versus long-lived history
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- Outside sources: NIST NCCoE comment: "The credential expressing that identity should be short-lived, bound to the anchor via a confirmation claim, and independently revocable." [WEB NIST-SOC].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): each rotates its own keys; none carries history across a rotation.
- AIRS: HELPS by design: a persistent identity with separately issued, short-lived tokens.
- How a shared test could exercise it: key rotation in the middle of a delivery.

### H13 Fail-open defaults and silent passes
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- Outside sources: DNS-AID says "DNSSEC deployment is uneven" and lets clients choose "permissive (default), preferred or strict" [WEB DNSAID]. DAN says "DNSSEC MUST be used" for its records [WEB DAN], while for the service endpoint "DNSSEC MAY be deployed for that endpoint's domain name, but is not mandated by this protocol." [WEB DAN].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): they choose different postures, so the same agent can pass one and fail another.
- AIRS: NONE-BY-DESIGN. Relying-party policy is theirs. The lab can show which pairings fail open.
- How a shared test could exercise it: an agent in an unsigned zone, queried through DAN and through DNS-AID.
