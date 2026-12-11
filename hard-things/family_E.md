# Family E. Abuse, in as many forms as the author could find

### H30 Cheap identities (the Sybil problem)
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- Outside sources: Douceur's original paper: "without a logically centralized authority, Sybil attacks are always possible except under extreme and unrealistic assumptions of resource parity and coordination among entities" [WEB DOUCEUR]. The AAF paper: "Directories perform Sybil checks to ensure that a single principal cannot register multiple times" [WEB AAF]. Domain-based identity is cheap to mass-produce: "a staggering 11 million of the 24 million cybercrime-associated domains were bulk-registered" [WEB INTERISLE].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): a domain costs money, but money is not scarcity; none of them claims Sybil resistance.
- AIRS: HELPS at the physical-anchor tiers: "each accepted anchor backs at most one identity" and "identities at these tiers cost scarce physical units rather than software operations" [AIRS registry-06]. Honest limit: for the enclave, virtual and declared tiers a fingerprint "MUST NOT be interpreted as proof of physical-device uniqueness" [AIRS registry-06].
- How a shared test could exercise it: try to mint fifty Rovers; count how many each stack accepts.

### H31 Ban evasion and reputation reset
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): a banned party registers a new name.
- AIRS: PARTIAL. At the physical tiers a ban sticks to an identity that cannot be erased or re-minted cheaply: "No protocol role is granted authority to erase, reassign, or administratively revoke identity0 or its canonical record." [AIRS registry-06] (the same sentence cuts both ways: it is why a third party cannot silence an identity). At the declared tier a new key is a new identity. AIRS does not keep the ban list: reputation scoring is outside its mission [AIRS governance].
- How a shared test could exercise it: the banned supplier returns under a new name on each stack.

### H32 Nobody to complain to: no abuse desk for agents
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- Outside sources: ZeroFox: "there's no real equivalent of a registrar abuse desk for AI agents yet" and, on re-checking 33 findings, "28 of them were still live" [WEB ZEROFOX].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): ANS section 11.10 covers a malicious monitor trying to get a valid agent dropped, not an abusive agent. A search of saved copies of the DAN and DNSid drafts for abuse, takedown and suspend found nothing; my saved DNS-AID page is a conference talk page, not the specification, so that one is unchecked.
- AIRS: PARTIAL. A sponsoring Registrar per identity gives a party to complain to; the abuse handling policy is the Registrar's, under the Authority's published terms.
- How a shared test could exercise it: file an abuse report against Rover on each stack; time who answers.

### H33 Persistently bad and rogue agents
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- Outside sources: OWASP's agentic list names "ASI10: Rogue Agents" [WEB OWASP].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): none carries the history of a bad actor.
- AIRS: NONE-BY-DESIGN for stopping (H19); HELPS for following the same actor over time (H01, H31).
- How a shared test could exercise it: an agent that behaves, then does not; what each stack remembers.

### H34 Impostors and impersonation
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- Outside sources: ZeroFox, 12 Nov 2026: "we're already seeing fake agents impersonating major banks, payment apps, crypto exchanges and the big AI vendors" [WEB ZEROFOX].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): ANS binds a registered name to a certificate and a log entry, and the others prove control of a name, not who is behind it (inference from the drafts).
- AIRS: HELPS for impersonating an identity (acting as it needs its hardware key). Does not verify brand claims.
- How a shared test could exercise it: the wrong Rover with perfect credentials.

### H35 Taking over an agent's endpoint by buying its expired domain
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- Outside sources: "We discovered 155 hijackable MCPs in the official worldwide marketplace used by millions of agents. Each relied on an expired domain, so we simply registered them" [WEB AIR].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): the endpoint is only as safe as the zone.
- AIRS: PARTIAL. The AIRS subject does not move with the domain, so a relying party that pins the AIRS identity notices that the new holder is not the same actor; relying parties that pin only the domain do not.
- How a shared test could exercise it: the lapsed-domain case from H04, now as an attack.

### H36 Flooding and cheap traffic
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): discovery records are cheap to query (inference; no source on amplification was fetched).
- AIRS: PARTIAL. "Operators SHOULD rate-limit abusive lookup patterns." [AIRS resolution]. Rate limits per identity need a stable identity; lookups are exact only.
- How a shared test could exercise it: one machine sends ten thousand lookups; which stacks notice.

### H37 Poisoned metadata and instructions hidden in discovery data
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- Outside sources: OWASP's agentic list: "ASI01: Agent Goal Hijack" and "ASI06: Memory & Context Poisoning" [WEB OWASP].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): signed is not truthful.
- AIRS: NONE-BY-DESIGN. Identity does not vet content.
- How a shared test could exercise it: an agent card whose description tells the reader to do something it should not.

### H38 Reputation that is portable and cannot be gamed
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): ANS has a trust score; none of the discovery standards carries portable history.
- AIRS: PARTIAL. A stable subject to attach history to; scoring is outside its mission [AIRS governance].
- How a shared test could exercise it: Rover's delivery history moves with it from one hospital to the next.

### H39 The registry itself: outage, coercion, insider misuse
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- Outside sources: the AAF paper on its own directories: "Directories are also an operational bottleneck: an outage, attack, or erroneous or coerced revocation could prevent agents from transacting or counterparties from verifying status." [WEB AAF]. ANS's own draft asks the same question of itself: where one operator runs both the registration authority and the log, that operator "could in principle forge history" [WEB ANS2]; it answers with public checkpoints, consistency proofs and the option of separate operators.
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): ANS's draft allows one operator to hold both roles and describes those mitigations; DNS is distributed, but its registries are single points per zone (inference).
- AIRS: PARTIAL. One production uniqueness index "under explicit governance and succession controls" [AIRS registry-06], replaceable from escrow, with competing Registrars. It still is a single logical registry (see H53).
- How a shared test could exercise it: take the registry offline; show what each stack does with cached state and how long the cache lasts.

### H40 Privacy tools shield abusers: anonymity and Sybil are one dial (inference)
- Raised in the group: not by name (the author's addition).
- Outside sources: DNSid's privacy answer is many domains: "Use of distinct registrable domains provides operational separation of pseudonymous identities." [WEB DNSID]. The AAF paper names the same trade: "More centralized, higher-assurance designs offer stronger Sybil resistance and clearer accountability, whereas lightweight or decentralized designs reduce data concentration and onboarding friction." [WEB AAF].
- The author's inference: the cheaper it is to make an unlinkable identity, the cheaper it is to make a thousand. Any privacy mechanism has to say what it does to the Sybil dial.
- AIRS: PARTIAL. Scarcity sits at the foundation and unlinkability is proposed at the application layer, so the two can be tuned separately (an AIRS design; not demonstrated).
- How a shared test could exercise it: Carol's scoped identities are unlinkable to each other but each is backed by something scarce.

### H41 Self-replicating and spawned agents
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): none address lineage.
- AIRS: PARTIAL. It sets a boundary and no more: "Not every spawned agent, process, or execution instance needs a separate identity0." [AIRS problem-statement]. Lineage and responsibility for copies is a higher-layer assertion (GAP in the drafts today).
- How a shared test could exercise it: a courier agent spawns a helper; which identity answers for it.

### H60 Agents that pass as humans, and humans who must prove they are not agents (added last; it belongs to this family)
- Raised in the group: not by name (the author's addition).
- Outside sources: the AAF paper's own limitation: "Counterparties cannot always distinguish agents from humans." and agents "that do not self-declare can increasingly evade CAPTCHAs and behavioral bot-detection systems" [WEB AAF].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): all of them assume the caller says it is an agent.
- AIRS: NONE-BY-DESIGN. It identifies agents that enrol; it does not prove that a caller is a person or a machine. A personhood credential is a separate layer (the AAF paper names the option [WEB AAF]).
- How a shared test could exercise it: Carol is a person and Rover is a machine; at the pickup step the hospital has to know which one is at the door.
