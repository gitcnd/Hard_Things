# Family G. Interoperating many standards

### H50 Which mechanism does this agent use? (discovering the discovery)
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- Outside sources: the new IETF DAWN charter scopes discovery "between cooperating parties with trust relationships over the public Internet" [WEB DAWN]. Strangers are not the case it was written for.
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): each assumes the caller already knows to ask it.
- AIRS: PARTIAL, a proposal of yours: an AIRS lookup can list which discovery mechanisms an agent supports. Not reviewed by anyone yet.
- How a shared test could exercise it: Alice starts with only an AIRS identifier and has to find Bob.

### H51 Several records for one agent drift apart
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): no single place says which record is the truth.
- AIRS: PARTIAL. One stable subject that all the records can point at; it does not hold the endpoints.
- How a shared test could exercise it: Bob's ANS and DNS-AID records are made to disagree on purpose; what does Alice do?

### H52 DNSSEC reality and mismatched strictness
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- Outside sources: DNS-AID: "DNSSEC deployment is uneven" and the client posture is "permissive (default), preferred or strict" [WEB DNSAID]. DAN: DNSSEC is a MUST for its two new record types, and for the endpoint's own domain "DNSSEC MAY be deployed for that endpoint's domain name, but is not mandated by this protocol." [WEB DAN].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): a strict DAN verifier meets a permissive DNS-AID publisher; the weakest link sets the real security.
- AIRS: NONE-BY-DESIGN. The AIRS identifier does not depend on the zone being signed.
- How a shared test could exercise it: the pairing test in the talk (DAN-MUST against DNS-AID-permissive).

### H53 A registry in the middle versus none: the group's sharpest open disagreement
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- Outside sources: NIST: "no consensus on the exact means" [WEB NIST-SOC] with "splits on technical approaches, standards, trust models, and concepts (e.g., centralized vs. decentralized models)" [WEB NIST-SOC]. Douceur's Sybil result (H30) is the technical reason a central authority keeps coming back.
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): DNS-based discovery avoids a central index by design (and so has no answer to H30); ANS's draft allows a single operator to run both of its roles (H39).
- AIRS: PARTIAL. It is the one central piece, kept as small as it can be: exact lookup only, no search, no listing. Lead with this one yourself; it is the objection they will raise first.
- How a shared test could exercise it: the registry is a named, tested component, including the registry-unavailable case.

### H54 Scope gaps between standards, and trust meaning different things
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- Outside sources: the DAWN charter lists as out of scope: "Identity management of AI agents, tools, and skills. Trust management and trust evaluation methods beyond secure content exchange between DAWN parties." [WEB DAWN]. ANS: "ANS identifies an agent; whether to trust it is the relying party's decision, which a separate scoring service can inform." [WEB ANS2].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): every layer hands the hard part to another layer.
- AIRS: NONE-BY-DESIGN for trust scoring. It offers one of the layers they point at.
- How a shared test could exercise it: the scorecard lists, for each hard thing, which layer owns it.
