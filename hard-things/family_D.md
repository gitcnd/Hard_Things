# Family D. Privacy of the humans behind agents

### H22 A persistent identifier is a correlator, and it points at people
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- Outside sources: RFC 6973 (privacy considerations for Internet protocols): "Correlation is the combination of various pieces of information" [WEB RFC6973].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): DNS-AID, DAN and DNSid publish stable names. DNSid's answer is many domains: "The governance and pseudonymity properties are strongest when each agent is registered as a dedicated registrable domain" [WEB DNSID].
- AIRS: PARTIAL. It states the problem: "A persistent aid identifier is intentionally a strong correlator for the autonomous entity. It can also indirectly expose information about a human operator, customer, or user, so implementations MUST minimize operator-linked data and keep mutable attributes outside identity0." [AIRS registry-06]. It offers data separation, not unlinkability.
- How a shared test could exercise it: Carol's phone agent must not hand her persistent identifier to every step in the chain.

### H23 Minimum disclosure: an agent must reveal less than it knows
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- Outside sources: HIPAA: a covered entity "must make reasonable efforts to limit protected health information to the minimum necessary" [WEB HIPAA]. GDPR data minimisation: personal data must be limited "in relation to the purposes for which they are processed" [WEB GDPR].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): none say what a stranger may be told.
- AIRS: NONE-BY-DESIGN at the identity layer; this is application-layer privacy. How to carry it in discovery records is an open proposal, not agreed with anyone.
- How a shared test could exercise it: the courier learns that the dose is for the right patient without learning the diagnosis.

### H24 Selective disclosure is not unlinkability
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): not addressed.
- AIRS: PARTIAL, and only a proposal. A zero-knowledge proof layer over AIRS identifiers is intended to give unlinkable presentations. No concrete mechanism is specified in the drafts, and some proof systems need a trusted setup specific to the circuit. Selective disclosure (revealing only some attributes) and unlinkability (two presentations cannot be tied to one holder) are separate properties: selective disclosure alone does not give the second.
- How a shared test could exercise it: a scoped identity that the hospital recognises and the courier cannot link to the radiopharmacy's records.

### H25 Existence privacy: some agents should not be findable at all
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- Outside sources: none needed. Inference: the listing of a radiopharmacy's delivery agent and its endpoints is exactly what a malicious party would like to have.
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): they publish by design (DAWN: discovery, for cooperating parties). ANS says so plainly: "The RA and the TL publish every registration: anyone can read an agent's ANSName, endpoints, certificate fingerprints, and lifecycle history from DNS and the TL." [WEB ANS2].
- AIRS: PARTIAL, with an honest limit: lookup is exact only, but "an exact identifier or handle can still be tested for existence" [AIRS resolution].
- How a shared test could exercise it: some participants are discoverable only to named counterparties.

### H26 Lookup privacy: the query tells the registry who is checking whom
- Raised in the group: not by name (the author's addition).
- Outside sources: DNSid's own privacy section: "The _dnsid. query reveals agent-to-agent interaction patterns that may be privacy-sensitive." [WEB DNSID]. RFC 9076: "These are cases where user identification, fingerprinting, or correlations may be possible" [WEB RFC9076].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): DNS queries leak by default; encrypted transport is a SHOULD in DNSid. ANS says the same of its own lookups: "A verifier's lookups reveal which agents it intends to call." [WEB ANS2].
- AIRS: PARTIAL, and the AIRS drafts already say it: "A lookup also tells the RDAP server which identifier a Relying Party is verifying, and when." [AIRS resolution]; caching reduces the exposure, it does not remove it.
- How a shared test could exercise it: the lab measures what each stack's lookup reveals to an observer.

### H27 A registry must not become a map of people
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- Outside sources: the AAF paper on directories: "data breaches, insider misuse, commercial exploitation, or overreaching government surveillance" are risks that safeguards "can reduce but not eliminate" [WEB AAF].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): ANS has a public log; DNS is public by nature.
- AIRS: HELPS by design: "This document defines no wildcard, partial-match, bulk, or search endpoint." [AIRS resolution]; "Randomized canonical identifiers make population enumeration impractical" [AIRS resolution]; public resolution "intentionally excludes anchor fingerprints, operational proof public keys, raw attestation evidence, and operator contact information" [AIRS resolution].
- How a shared test could exercise it: try to enumerate the registry from outside; record what you can and cannot get.

### H28 The right to erasure versus permanent, tamper-evident records
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- Outside sources: GDPR Article 17: "The data subject shall have the right to obtain from the controller the erasure of personal data concerning him or her without undue delay" [WEB GDPR].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): ANS's log is append-only by design ("the log only appended entries between two checkpoints" [WEB ANS2]).
- AIRS: PARTIAL. Personal data is kept out of the identity: "keep mutable attributes outside identity0" [AIRS registry-06]; decommissioning "does not erase or recycle identity history" [AIRS registry-06]. Whether that is enough in law needs a privacy lawyer; this list does not settle it.
- How a shared test could exercise it: delete Carol's data from the radiopharmacy's system and show what survives in the shared record.

### H29 Who may lift the veil, and by what process
- Raised in the group: not by name (the author's addition).
- Outside sources: the AAF paper: identity escrow is "an arrangement that lets the directory recover those records according to an established process, such as with the principal's consent (e.g., for dispute resolution or audits) or in response to a lawful request." [WEB AAF]. DNSid: "Resolving the accountable entity behind an agent FQDN may require registrar, registry, or legal process" [WEB DNSID].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): DNSid defers to registrar, registry or legal process; the others do not address it.
- AIRS: PARTIAL. Its Authority's only law-enforcement role is "responding to lawful process under a published policy" [AIRS governance]. The AIRS drafts already make Registrars accountable; the published policy for disclosure is not yet written (inference).
- How a shared test could exercise it: a court order for the identity behind one agent; show which party answers and what it can and cannot release.
