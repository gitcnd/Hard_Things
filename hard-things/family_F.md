# Family F. Real-world machines, and the physical world

### H42 Chain of custody across many hands
- Raised in the group: not by name (the author's addition).
- Outside sources: the standard FDG chain: "the 18 F-FDG passes through numerous hands including the production staff at the cyclotron, a private courier at the origin and destination sites, an airline TDG officer, cargo personnel at the source and destination" [WEB JNMT]. The US drug-tracing law excludes the product (Part 0, fact 3) [WEB DSCSA]. The NRC rule: "The licensee shall control and maintain constant surveillance of licensed material that is in a controlled or unrestricted area and that is not in storage." [WEB NRC].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): none model custody.
- AIRS: PARTIAL. Each custodian can have a stable subject; custody records are an application-layer matter.
- How a shared test could exercise it: every handoff in the chain is signed by a named subject.

### H43 Machines with no person present
- Raised in the group: not by name (the author's addition).
- Outside sources: Canada's regulator was "Considering adding a licensing requirement" for "when transporting nuclear substances in conveyances where no person is physically present" [WEB CNSC]. A UK trial: "Coventry drone trial aims to speed up radioactive drug travel" [WEB BBC]; IPEM's news item of 8 Apr 2024 on a West Midlands drone project says the CAA "does not have a certification process in place" [WEB IPEM] (I have not checked whether that has changed since). A 2026 paper: "However, actual flights have yet to be realized." [WEB DRONES].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): none were written for a machine that carries the thing.
- AIRS: HELPS. A machine identity with a hardware root; the registry draft already imagines machine authorities (H21).
- How a shared test could exercise it: Rover is a machine, with no person present on the leg.

### H44 Decay clocks: identity decisions must finish in physical time
- Raised in the group: not by name (the author's addition).
- Outside sources: "The 109.8 min half-life of 18F is near ideal for clinical studies" [WEB IAEA]; ANS's own default worst case for a revoked agent is "two hours and ten minutes" [WEB ANS2], about 1.2 half-lives.
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): freshness windows are set by IT convenience, not by physics.
- AIRS: PARTIAL. Revalidation by consequential relying parties is a SHOULD (H11).
- How a shared test could exercise it: the decay curve drawn under the revocation timeline.

### H45 No connectivity: offline and degraded operation
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): ANS has a stapled-receipt path; DNS-based discovery needs the network.
- AIRS: PARTIAL. The resolution draft says "A Relying Party that cannot reach the Registry decides for itself whether to accept cached state, and for how long; this document defines no offline mode." [AIRS resolution]. The AIRS position: signed cached bundles, as CA bundles are cached today, carry lookups through an outage, and checking a proof is a local computation that needs no network. What cannot be learned offline is that something was revoked a minute ago, so freshness stays bounded (H11).
- How a shared test could exercise it: take Rover into a shielded room; see what each stack lets it do.

### H46 Face-to-face verification: a human checking a machine
- Raised in the group: not by name (the author's addition).
- Outside sources: the hospital rule that bedside identification uses two identifiers: "Use at least two patient identifiers when providing care, treatment, and services." [WEB JC].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): none address a human verifying a machine in front of them.
- AIRS: PARTIAL, a proposal. Presenting a machine's identity to a person nearby (by sound, QR code or Bluetooth) is easy; the hard part is proving that the attestation is fresh and that the box in front of the person is the box attested.
- How a shared test could exercise it: appendix A2; optional.

### H47 Physical tamper, theft, repair, and software state of the machine
- Raised in the group: not by name (the author's addition).
- Outside sources: NIST NCCoE comments: attach "such as the model family, software bill of materials (SBOM), and organizational ownership boundaries" [WEB NIST-SOC].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): they say which key; not which software, or whether the box was opened.
- AIRS: PARTIAL. A hardware-locked identity cannot migrate, and an optional lifecycle-approvers list can require co-approval of binding changes, tier changes, hardware lock and decommission (Registry draft). Honest limit from the AIRS attestation draft: "Hardware binding does not prevent a compromised agent from sending bad mail as itself." [AIRS attestation].
- How a shared test could exercise it: Rover is repaired and its board swapped; the swap needs its approver to sign.

### H48 No certified path exists yet: the rules are being written now
- Raised in the group: not by name (the author's addition).
- Outside sources: "The transportation of radiopharmaceuticals via drone has not been performed in the UK before, so the Civil Aviation Authority (CAA) does not have a certification process in place" [WEB IPEM]; Canada's consultation (H43).
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): they cannot supply what the regulators have not asked for yet.
- AIRS: NONE-BY-DESIGN for certification itself, which is a regulator's job. It can only be the stable subject a rule would name. The practical argument (inference): whatever identity layer exists when a rule is drafted is the one it is most likely to cite.
- How a shared test could exercise it: a mock regulator's checklist at the end of the demo.

### H49 Existing bureaucratic identifiers for drugs and devices must map to agent identities
- Raised in the group: not by name (the author's addition).
- Outside sources: US medical devices already carry a mandatory identifier: "Unique device identifier (UDI) means an identifier that adequately identifies a device through its distribution and use" [WEB UDI]. The US drug tracing law excludes the radiopharmaceutical itself [WEB DSCSA].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): none mention them.
- AIRS: NONE-BY-DESIGN, with an obvious higher layer: a credential that binds a UDI or a licence number to the AIRS subject (inference).
- How a shared test could exercise it: Rover's device identifier and Bob's licence number appear in the scorecard next to the agent identity.
