# Family C. Accountability, law, insurance and bureaucracy

### H14 Binding an agent to a legal entity (the who can I sue question)
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- Outside sources: the AAF paper lists assurance levels "from KYC, Legal Entity Identifiers, or NIST's IAL2 standard down to domain control, email, phone, or proof of unique personhood" [WEB AAF], and states the trade: "More centralized, higher-assurance designs offer stronger Sybil resistance and clearer accountability, whereas lightweight or decentralized designs reduce data concentration and onboarding friction." [WEB AAF]. The price of strong binding is who it shuts out (H03).
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): ANS can use organisation-validated certificates and an optional identity service; the other three stop at the domain.
- AIRS: NONE-BY-DESIGN. Whoever runs a trusted binding service (a business registry, a government, a registrar) would issue the credential and use the AIRS identifier as its subject. The drafts agree: "Human operators are accommodated but not required." [AIRS registry-06]. A vLEI or LEI credential naming the AIRS subject is one example of that layer (inference). AIRS names the subject; others bind it to the legal entity.
- How a shared test could exercise it: Bob holds a radiopharmacy licence as a legal entity; Carol is a natural person; Rover belongs to an operator.

### H15 Who bears the loss
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- Outside sources: "Insurers retreat from AI cover as risk of multibillion-dollar claims mounts" [WEB FT].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): out of scope for all of them.
- AIRS: NONE-BY-DESIGN. It names the actor; it does not allocate loss.
- How a shared test could exercise it: the incident report for a mis-delivered dose names every party and every record.

### H16 Evidence is not responsibility
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): they produce evidence; they say so.
- AIRS: NONE-BY-DESIGN: "control is not identity, trust is chosen, Relying Parties own policy" [AIRS resolution].
- How a shared test could exercise it: the closing report states what the logs prove and what they do not.

### H17 Insurance needs a durable subject (unsaid)
- Raised in the group: not by name (the author's addition).
- Outside sources: "Insurers retreat from AI cover as risk of multibillion-dollar claims mounts" [WEB FT]. In the AIRS problem statement an insurance policy is one of the things that "depends on being able to identify that same entity reliably over time" [AIRS problem-statement].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): none touch insurability.
- AIRS: PARTIAL. A durable subject lets a policy name one actor. It stores no incident history; reputation scoring is outside its mission [AIRS governance].
- How a shared test could exercise it: ask who would underwrite Rover, and what they would need on the proposal form.

### H18 Regulators want traceability and a responsible party
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- Outside sources: Singapore's IMDA framework: "gaps exist today in terms of handling agent identity robustly" [WEB IMDA]. The Canadian regulator on machines carrying nuclear substances: "Considering adding a licensing requirement" [WEB CNSC].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): none are designed to satisfy a regulator.
- AIRS: PARTIAL. It supplies a stable subject and registrar accountability; no compliance function.
- How a shared test could exercise it: a regulator's view of one dose: who, when, which machine, which approvals.

### H19 A stop button and a safe state are not revocation
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- Outside sources: the EU AI Act, Article 14(4)(e): the human overseer must be able to "interrupt the system through a 'stop' button or a similar procedure that allows the system to come to a halt in a safe state" [WEB AIACT]. The AAF paper: "a layered emergency shutdown capability" [WEB AAF].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): revocation tells others to stop trusting; it does not stop a machine in a corridor.
- AIRS: NONE-BY-DESIGN: "No protocol role is granted authority to erase, reassign, or administratively revoke identity0 or its canonical record." [AIRS registry-06]; "remote disablement" of agents is outside the Authority's mission [AIRS governance]. The owner can always stop their own machine; what AIRS removes is a third party's power to erase an identity. This is likely to be the first objection raised.
- How a shared test could exercise it: revoke Rover's identity and show that Rover is still in the corridor until its own stop path runs; then show both layers together.

### H20 Tamper-evident history that outlives the parties
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- Outside sources: ANS's own draft: where one operator runs both the registration authority and the log, "that operator holds the keys that sign events and checkpoints and could in principle forge history" [WEB ANS2]. The draft also describes the answers: public checkpoints, consistency proofs, an external ledger, and separate operators.
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): logs and checkpoints (ANS, SCITT); witnessing is being designed.
- AIRS: PARTIAL. A stable subject to key the history on; it is not itself a log.
- How a shared test could exercise it: the audit pack for a day of deliveries.

### H21 Licensing and certification of the agent or its operator
- Raised in the group: yes. The group's own words are in its call notes and report (not reproduced here, because those are group-private).
- Outside sources: the AIRS registry draft already imagines it: "a surgical-robot authority might certify only hardware-locked identities, preventing migration to other hardware" [AIRS registry-06]. The NRC speaks of "licensed material" and of a licensee [WEB NRC].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): none carry a licence; some carry certificates, which are not licences.
- AIRS: PARTIAL. Hardware lock exists; certification bodies are a separate layer ("licensing, evaluation, or certification of AI models" is outside the Authority's mission [AIRS governance]).
- How a shared test could exercise it: Bob's licence attached to his AIRS subject as a credential (proposal).

### H59 Sanctions, jurisdiction and conflicting legal demands (added last; it belongs to this family)
- Raised in the group: not by name (the author's addition).
- Outside sources: the NIST NCCoE comment summary: "Reviewers stressed the need for agents to handle KYC (Know Your Customer), AML (Anti-Money Laundering), and sanctions screening as authorization gates." [WEB NIST-SOC].
- What the existing standards do on their own (the author's reading of public drafts; corrections welcome): a DNS-based identity inherits the law of every registry and registrar on its path (inference).
- AIRS: PARTIAL, and honest about it: "That protocol property does not make real organizations immune to court orders, sanctions, physical seizure, network blocking, or other external compulsion." [AIRS registry-06]. The governance draft seats its Authority in a neutral jurisdiction with "comparatively low risk that domestic legal process will become a lever over global technical policy" [AIRS governance], and the registry draft tells relying parties they can weigh a Registrar's "jurisdiction, legal accountability, and incident history" [AIRS registry-06]. None of this has been tested in practice.
- How a shared test could exercise it: a delivery leg that crosses a border; which law applies at each hop and who can be compelled to do what.
