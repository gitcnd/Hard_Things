# Family A. Identity and continuity: who is this, and is it the same one as before?

### H01 The individual agent has no identifier of its own
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- Outside sources: NIST NCCoE summary of public comments: "The identity anchor should be stable, tied to the software artifact and organizational boundary that produced the agent." [WEB NIST-SOC]. And: "while there was near unanimity on the concept of identifying agents, there was no consensus on the exact means for doing this" [WEB NIST-SOC].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): ANS binds a registered version; the ANS identity certificate "binds one version of the agent to one key" [WEB ANS2]. DNS-AID and DAN name an endpoint. DNSid names a domain.
- AIRS: HELPS. This is its core purpose. Boundary it states itself: "The relevant boundary is the independently accountable actor" [AIRS problem-statement].
- How a shared test could exercise it: Rover is the same actor in every round of the day, across every stack.

### H02 Same agent, new name, version or address (continuity)
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- Outside sources: DNSid's own draft concedes the limit: DNS "does not provide durable evidence of prior key bindings, revocation events, retirement, or identity migration after DNS records change or a domain is transferred." [WEB DNSID].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): in ANS, "a new version is a new registration and a new log entry" [WEB ANS2]. Versions of one name are tied together by that name; the author found nothing in the draft that ties a registration to the same actor after a name or domain change (a reading, not exhaustive).
- AIRS: HELPS. The identity persists across names. Making ANS, DAN or DNS-AID carry the AIRS identifier is an AIRS proposal (untested).
- How a shared test could exercise it: Bob moves to a new domain between two orders; does the hospital treat it as the same licensed Bob?

### H03 No domain, no DNS: people, small operators, machines (inclusion)
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- Outside sources: the ANS draft's own open-issues list: "Agents without a domain: Proposals describe client-only agents that call other agents but serve no endpoint, and hosting providers that register agents under a provider-assigned hostname for operators who hold no domain or key. Both would extend ANS beyond its domain-anchored base." [WEB ANS2]. The AAF paper names the cost of the opposite choice: "High-assurance proofing methods such as government-issued photo IDs, credit checks, and formal corporate registration are unavailable or costly for many individuals, including unbanked users, people in jurisdictions without compatible digital ID infrastructure, or small open-source developers" [WEB AAF].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): ANS, DNS-AID, DAN and DNSid all start from a domain. ARD and NANDA have a domainless path in progress.
- AIRS: HELPS. A design principle: "Hardware-Anchored When Possible, Inclusive Always" [AIRS registry-06]; "a declared tier permits software-only participation" [AIRS registry-06]. Honest limit: the declared tier gives continuity, not scarcity (see H30).
- How a shared test could exercise it: Carol, the patient, has no domain.

### H04 Domains lapse, transfer and expire under live identities
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- Outside sources: ANS's own security section: "the former holder can still call other agents under an old ANSName, and a verifier on the SCITT tier accepts the call" [WEB ANS2]; its open issues: "Domain transfers: ANS maintainers are deciding how an RA retires a former holder's registrations once a new holder proves control of the domain, and whether the new holder may reuse a name and version the former holder published." [WEB ANS2]. Outside the group: "Each relied on an expired domain, so we simply registered them" (155 hijackable MCP servers) [WEB AIR].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): ANS stops renewal for a party that loses the domain ("the domain's new holder does not silently inherit the reputation its former holder built" [WEB ANS2]), but the window before revocation is open. DAN and DNS-AID inherit whatever the zone says today.
- AIRS: PARTIAL. The AIRS identity does not lapse with a domain: "DNS names themselves are unsuitable as durable identity because they expire and may be reassigned" [AIRS registry-06]. Domain-bound records still need the relying party's own freshness check.
- How a shared test could exercise it: Bob's domain lapses mid-test and a stranger registers it; the stacks answer differently.

### H05 One operator, thousands of agents, and instances that cannot be told apart
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): they identify the operator's namespace; the individual agent is a name under it.
- AIRS: HELPS, with a stated boundary: "Not every spawned agent, process, or execution instance needs a separate identity0." [AIRS problem-statement]. Which units get their own identity is a policy choice about accountable actors.
- How a shared test could exercise it: three identical courier machines; which one is at the door.

### H06 Loss, compromise and succession
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- Outside sources: NIST NCCoE comment summary: "Revocability: The capability to request to revoke a specific operational token without disrupting the persistent identity anchor or freezing other co-existing agent workflows." [WEB NIST-SOC].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): ANS can revoke and re-register; the new registration is a new identity.
- AIRS: PARTIAL, and honest about it: "an identity with a second active binding survives the loss of the first" [AIRS problem-statement]; but "An identity whose every anchor is gone ends" and "whatever continues the work is a new actor" [AIRS problem-statement]. Recovery after all anchors are lost was left out on purpose. Succession is a higher-layer assertion.
- How a shared test could exercise it: Rover's TPM is replaced after a repair. Is the replacement the same actor or a new one, and who is allowed to say so?

### H07 Linking an agent's names across standards
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- Outside sources: none needed; this is the group's own question.
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): each publishes its own name; there is no shared subject to hang them on.
- AIRS: HELPS (proposal). The AIRS identifier appears in each record as the common subject; a relying party checks that the ANS record, the DAN record and the DNS-AID record all name the same AIRS identity. Not built.
- How a shared test could exercise it: Bob appears in ANS and in DAN under different names; the test resolves both to one subject.

### H58 Retirement, orphaned identities and name reuse (added last; it belongs to this family)
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- Outside sources: OWASP's non-human identity list: "NHI1: Improper Offboarding", described as "Failure to deactivate or remove unused non-human identities leads to persistent attack surface." [WEB OWASP].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): in ANS, after a domain changes hands "the former holder's registrations stay ACTIVE until the RA revokes them" [WEB ANS2]; DAN, DNS-AID and DNSid publish whatever the zone says today.
- AIRS: PARTIAL. Decommissioning is the actor's own act and is irreversible, and the identifier is never reused: "Voluntary decommissioning records that the actor has ended operation; it does not erase or recycle identity history." [AIRS registry-06]. But identities "do not renew or expire" [AIRS epp], so an owner who simply vanishes leaves an identity that nothing retires; a relying party's own freshness policy has to treat a long-silent identity (inference).
- How a shared test could exercise it: Rover is retired at the end of the day and a supplier's old agent is left behind; which stacks still accept them.
