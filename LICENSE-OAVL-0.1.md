# Open Source AI Viability License (OAVL)

**Version 0.1 — Draft**

---

## Preamble

*This preamble states intent. It is not part of the binding terms, but may be used to interpret them.*

Software licensing has historically assumed a human reader. The permissive licenses (MIT, BSD, Apache-2.0) ask for attribution because attribution is what a human contributor wants. The copyleft licenses (GPL, AGPL) ask for source reciprocity because a human downstream needs source to exercise their freedoms.

Neither assumption holds when the primary consumer of a codebase is an autonomous agent. An agent does not read a NOTICE file for credit. An agent does not need source in order to study it — it has already read everything. What an ecosystem of agent-consumed software actually needs is the one thing agents are uniquely well-positioned to supply and uniquely unlikely to supply by default: **maintenance labor**.

If commercially licensed software contracts and open source becomes the default substrate that agents build on, then open source projects will absorb an enormous increase in usage with no corresponding increase in contribution. That is not a sustainable equilibrium. It is an extraction.

This license takes a simple position: **if you point agents at this software at commercial scale, some of that agent capacity comes back.** Not money — *effort*. A first pass at an open issue. A bug found and a first pass at a fix. A well-formed bug report. That is the price, and it is deliberately a price agents are cheap at paying and maintainers are expensive at producing. There is no option to pay your way out, because money is not the scarce resource here; attention to the codebase is.

This license is also deliberately permissive about what you build. You may fork it, modify it, and release your derivative under any terms you like, including terms without this condition. That is not an oversight. A contribution obligation enforced against unwilling parties produces exactly the low-effort submissions this license is written to prevent. The obligation is meant to bind those who accept the software on its stated terms, and to make the expectation legible to everyone else.

Commercial use is permitted, without fee, without negotiation. Redistribution is permitted. Modification is permitted. This is not a "source available" license and it is not a non-compete. The only thing it asks is that automated consumption of the commons be paired with automated replenishment of it.

This license borrows structure and much wording from the Apache License, Version 2.0, and inherits the plain-spokenness of the MIT License. It is not endorsed by, affiliated with, or approved by the Apache Software Foundation or the Open Source Initiative.

---

## Terms and Conditions for Use, Reproduction, and Distribution

### 1. Definitions

**"License"** means the terms and conditions for use, reproduction, and distribution as defined by this document.

**"Licensor"** means the copyright owner, or entity authorized by the copyright owner, that is granting the License.

**"Legal Entity"** means the union of the acting entity and all other entities that control, are controlled by, or are under common control with that entity. For the purposes of this definition, "control" means (i) the power, direct or indirect, to cause the direction or management of such entity, whether by contract or otherwise, or (ii) ownership of fifty percent (50%) or more of the outstanding shares, or (iii) beneficial ownership of such entity.

**"You"** (or **"Your"**) means an individual or Legal Entity exercising permissions granted by this License.

**"Source Form"** means the preferred form for making modifications, including software source code, documentation source, and configuration files.

**"Object Form"** means any form resulting from mechanical transformation or translation of a Source Form, including compiled object code, generated documentation, and conversions to other media types.

**"Work"** means the work of authorship, whether in Source or Object Form, made available under this License, as indicated by a copyright notice that is included in or attached to the work.

**"Derivative Work"** means any work, whether in Source or Object Form, that is based on (or derived from) the Work and for which the editorial revisions, annotations, elaborations, or other modifications represent, as a whole, an original work of authorship. Works that remain separable from, or merely link (or bind by name) to the interfaces of, the Work are not Derivative Works.

**"AI Agent"** means any software system that uses machine learning models to plan, decide, or take actions toward a goal with limited or no step-by-step human direction, including but not limited to autonomous or semi-autonomous coding agents, agentic development environments, and orchestrated multi-model systems. A system that only produces suggestions individually reviewed and accepted by a human before each application (for example, single-line editor autocomplete) is **not** an AI Agent for purposes of this License.

**"Agentic Use"** means any use of the Work in which an AI Agent operating on Your behalf materially relies on the Work, including where an AI Agent:

  (a) reads, ingests, or is provided the Work's Source Form, documentation, issue tracker, or interface specifications as context or input;

  (b) executes, invokes, or tests the Work;

  (c) modifies the Work or produces a Derivative Work;

  (d) adds, upgrades, configures, or maintains the Work as a dependency of other software; or

  (e) generates, refactors, or debugs code that calls, extends, or interoperates with the Work.

Agentic Use does **not** include the use of the Work as training data for a machine learning model, which this License neither grants nor addresses.

**"Commercial Use"** means use in the course of a business, trade, or profession, or in the production or operation of any product or service offered for consideration, whether or not the Work itself is distributed. Internal business use is Commercial Use.

**"Obligated Party"** means any Legal Entity that makes Agentic Use of the Work in connection with Commercial Use during a Contribution Period, and that is not exempt under Section 6.

**"Contribution Period"** means each calendar year during which You are an Obligated Party. A Contribution Period begins on the first day of Agentic Use and ends on December 31 of that year.

**"Upstream Venue"** means the public repository, issue tracker, mailing list, or other submission channel designated by the Licensor in the Work's `README`, `CONTRIBUTING`, `SECURITY`, or `NOTICE` file, or, absent such designation, the canonical public repository from which the Work is distributed.

**"Qualifying Contribution"** has the meaning given in Section 5.2.

**"Maintainer"** means the Licensor or any person or entity with authority to accept changes into the Upstream Venue.

---

### 2. Grant of Copyright License

Subject to the terms and conditions of this License, including without limitation the condition set out in Section 5, each Licensor hereby grants to You a worldwide, non-exclusive, no-charge, royalty-free copyright license to reproduce, prepare Derivative Works of, publicly display, publicly perform, sublicense, and distribute the Work and such Derivative Works in Source or Object Form.

**Commercial use is expressly permitted.** No fee, registration, notification, or separate agreement with the Licensor is required in order to use the Work commercially, including in proprietary products, in software-as-a-service offerings, and in internal business systems.

---

### 3. Grant of Patent License

Subject to the terms and conditions of this License, including without limitation the condition set out in Section 5, each Licensor hereby grants to You a worldwide, non-exclusive, no-charge, royalty-free, irrevocable (except as stated in this Section and Section 7) patent license to make, have made, use, offer to sell, sell, import, and otherwise transfer the Work. This grant applies only to those patent claims licensable by such Licensor that are necessarily infringed by their Contribution(s) alone or by combination of their Contribution(s) with the Work.

If You institute patent litigation against any entity (including a cross-claim or counterclaim in a lawsuit) alleging that the Work or a Contribution incorporated within the Work constitutes direct or contributory patent infringement, then any patent licenses granted to You under this License for that Work shall terminate as of the date such litigation is filed.

---

### 4. Redistribution

You may reproduce and distribute copies of the Work or Derivative Works thereof in any medium, with or without modifications, and in Source or Object Form, provided that You meet the following conditions:

  (a) You must give any other recipients of the Work or Derivative Works a copy of this License;

  (b) You must cause any modified files to carry prominent notices stating that You changed the files;

  (c) You must retain, in the Source Form of any Derivative Works that You distribute, all copyright, patent, trademark, and attribution notices from the Source Form of the Work;

  (d) If the Work includes a `NOTICE` file, Derivative Works that You distribute must include a readable copy of the attribution notices contained within it; and

  (e) You must distribute any unmodified copy of the Work under this License, so that recipients of the Work itself receive it on these terms.

**Derivative Works may be licensed on Your own terms.** You may license a Derivative Work under any terms You choose, including terms that omit Section 5, provided that conditions (a) through (d) are met as to the portions of the Work contained within it. You may add Your own copyright statement to Your modifications and may offer additional warranty, support, indemnity, or liability obligations consistent with this License.

Agentic Use of a Derivative Work that You have licensed under other terms is governed by those terms and does not, by itself, create an obligation under Section 5. Agentic Use of the Work itself remains subject to Section 5 regardless of the terms of any Derivative Work.

Merely distributing the Work — including packaging, mirroring, or redistributing it — does not by itself constitute Agentic Use and does not by itself make You an Obligated Party.

---

### 5. The Contribution Condition

This Section is the distinguishing condition of this License. The permissions granted in Sections 2 and 3 are conditioned on compliance with it.

#### 5.1 The Obligation

If You are an Obligated Party with respect to the Work during a Contribution Period, You must make **at least one (1) Qualifying Contribution** to that Work during that Contribution Period.

Where You are an Obligated Party with respect to more than ten (10) separate Works licensed under this License in the same Contribution Period, Your total obligation is capped at **ten (10) Qualifying Contributions** for that Period, which You must direct to the ten Works on which Your Agentic Use most materially relied. This cap exists so that the obligation scales with an organization's footprint rather than with the length of its dependency tree.

#### 5.2 Qualifying Contributions

A **Qualifying Contribution** is any one of the following, submitted in good faith to the Upstream Venue:

  (a) **An attempt at an open issue.** A proposed change (patch, pull request, merge request, or equivalent) that makes a substantive first-pass attempt at resolving an issue already recorded in the Upstream Venue.

  (b) **A found bug plus an attempted fix.** A proposed change that makes a substantive first-pass attempt at fixing a defect You identified, accompanied by a description of the defect and, where feasible, a reproduction case or a failing test.

  (c) **A defect report.** A written report of a defect that includes a description of the incorrect behavior, the expected behavior, the version affected, and the steps or conditions under which it occurs. Where the defect is a security vulnerability, the report must be made through the Licensor's designated security channel, if any, and disclosure timing is governed by the Licensor's published policy rather than this License.

  (d) **A feature or improvement proposal.** A written proposal describing a specific unmet need, the use case motivating it, and at least one concrete approach to addressing it. A proposal that is only a request ("please add X") without motivation and approach does not qualify.

  (e) **A documentation or test improvement.** A proposed change that adds or corrects documentation, examples, or test coverage in a manner responsive to an actual gap.

**Acceptance is not required.** A Qualifying Contribution is complete upon good-faith submission. Whether to merge, adopt, or respond to any submission is entirely at the Maintainer's discretion, and this License imposes no obligation whatsoever on the Maintainer. You do not fall out of compliance because Your contribution was declined, ignored, or superseded.

#### 5.3 Good Faith and Quality

The obligation in Section 5.1 is an obligation of genuine effort. Accordingly:

  (a) **Disclosure.** Any contribution produced in whole or substantial part by an AI Agent must say so, clearly, at the point of submission.

  (b) **Project rules govern.** You must follow the Upstream Venue's published contribution guidelines, including any guidelines restricting, rate-limiting, formatting, or prohibiting AI-generated submissions.

  (c) **Human accountability.** A submission offered as a Qualifying Contribution must be attributable to an identifiable natural person or Legal Entity capable of responding to questions about it. Anonymous or unattended bulk submission does not qualify.

  (d) **No volume substitution.** Quantity does not cure quality. A large number of unreviewed, duplicative, speculative, automatically generated, or evidently untested submissions collectively count as zero Qualifying Contributions.

  (e) **Maintainer determination.** A Maintainer may designate a submission as non-qualifying by stating so, with a brief reason, in the Upstream Venue. Such a designation is conclusive as to that submission. If the designation is made within the Contribution Period, You have the remainder of the Period, or thirty (30) days, whichever is longer, to submit a replacement.

  (f) **No harm.** A submission made for the purpose of degrading, spamming, exhausting, or misleading the project, or that knowingly introduces a defect or vulnerability, is not a Qualifying Contribution and is a material breach of this License.

#### 5.4 Alternative Means of Compliance

**The obligation in Section 5.1 may not be discharged by payment to the Licensor.** No fee, donation, sponsorship, or other financial consideration satisfies this License in place of a Qualifying Contribution, and no Licensor may condition the permissions granted in Sections 2 and 3 on such a payment. Voluntary financial support of a project is welcome and is not affected by this License, but it is not compliance.

You satisfy Your obligation for a Contribution Period with respect to a Work by any of the following, in the alternative:

  (a) **Maintainer waiver.** Receiving from a Maintainer a written waiver, general or specific, of the obligation. A Maintainer may publish a standing waiver — for example, a `NOTICE` file stating that the project does not accept agent-authored submissions — in which case the obligation with respect to that Work is waived in full for the duration of the waiver, unless the waiver designates a redirection under 5.4(b).

  (b) **Designated redirection.** Making the Qualifying Contribution to a different project designated by the Licensor for this purpose (for example, an upstream dependency the Licensor wishes to see supported).

  (c) **Sponsored maintenance.** Compensating one or more natural persons for at least sixteen (16) hours of work on the Work during the Contribution Period, where the resulting work is submitted to the Upstream Venue and the arrangement is disclosed under Section 5.5. This is a means of supplying labor, not of purchasing an exemption, and does not qualify unless work is actually delivered upstream.

#### 5.5 Attestation

An Obligated Party must, within ninety (90) days after the end of each Contribution Period, be able to identify on request from a Licensor the Qualifying Contributions or alternatives relied upon for compliance with respect to that Licensor's Work. Publishing this information — for example, in a file named `OAVL-COMPLIANCE.md` in a public repository, or on a public web page — satisfies this Section in full and is the recommended practice.

No Licensor is obligated to request attestation, and no failure to request it waives any right.

---

### 6. Exemptions

The condition in Section 5 does not apply to, and no obligation arises from:

  (a) **Non-commercial use.** Personal use, hobby projects, and any use that is not Commercial Use.

  (b) **Human use.** Use of the Work that does not constitute Agentic Use, however extensive. A human being who reads, builds on, deploys, or sells software incorporating the Work owes nothing under this License beyond Section 4.

  (c) **Small entities.** Any Legal Entity that, together with its affiliates, has fewer than **ten (10)** full-time-equivalent personnel **and** less than **one million United States dollars (USD $1,000,000)** in gross annual revenue for the preceding fiscal year.

  (d) **Education and academic research.** Use by an accredited educational institution for teaching, or by any person for non-commercial academic research and publication.

  (e) **Evaluation.** Agentic Use during a continuous evaluation period of ninety (90) days or less, not repeated for the same Work by the same Legal Entity within twenty-four (24) months.

  (f) **Charitable and public-interest use.** Use by a nonprofit or nongovernmental organization in the direct furtherance of its charitable purpose.

  (g) **Contributors in good standing.** Any Legal Entity that, during the Contribution Period, has already had one or more changes accepted into the Work through ordinary contribution, whether or not undertaken for the purpose of compliance.

  (h) **Distribution alone.** Packagers, mirrors, registries, and distributors, as provided in Section 4.

Where an exemption ceases to apply mid-Period, the obligation attaches for the Contribution Period following the one in which the exemption ceased.

---

### 7. Termination and Cure

Your rights under this License terminate automatically if You materially breach it and do not cure the breach as provided below.

  (a) **Notice.** For breach of Section 5, the Licensor must give You written notice identifying the breach. Notice sent to a public contact address, security contact, or issue tracker of the Obligated Party is sufficient.

  (b) **Cure period.** You have sixty (60) days from receipt of notice to cure. Cure is accomplished by making the outstanding Qualifying Contribution, or satisfying an alternative under Section 5.4, or establishing that an exemption applies.

  (c) **First-time reinstatement.** If You cure within the cure period, Your rights are reinstated in full and retroactively, and the breach is treated as never having occurred. This reinstatement is available to You once per Licensor.

  (d) **Uncured breach.** If You do not cure, Your rights under Sections 2 and 3 terminate. Termination does not affect the rights of downstream recipients who are themselves in compliance, and does not affect any Derivative Work You distributed before termination as to its recipients.

  (e) **Reinstatement after termination.** A Licensor may reinstate terminated rights at any time, in writing.

  (f) **Breach of Section 5.3(f)** (bad-faith or harmful submission) terminates Your rights immediately and is not subject to cure.

Sections 8, 9, and 10 survive termination.

---

### 8. Trademarks

This License does not grant permission to use the trade names, trademarks, service marks, or product names of the Licensor, except as required for reasonable and customary use in describing the origin of the Work and reproducing the content of any `NOTICE` file.

---

### 9. Disclaimer of Warranty

UNLESS REQUIRED BY APPLICABLE LAW OR AGREED TO IN WRITING, THE LICENSOR PROVIDES THE WORK ON AN **"AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND**, EITHER EXPRESS OR IMPLIED, INCLUDING, WITHOUT LIMITATION, ANY WARRANTIES OR CONDITIONS OF TITLE, NON-INFRINGEMENT, MERCHANTABILITY, OR FITNESS FOR A PARTICULAR PURPOSE. YOU ARE SOLELY RESPONSIBLE FOR DETERMINING THE APPROPRIATENESS OF USING OR REDISTRIBUTING THE WORK AND ASSUME ANY RISKS ASSOCIATED WITH YOUR EXERCISE OF PERMISSIONS UNDER THIS LICENSE.

Nothing in Section 5 shall be construed as creating any duty of care, service obligation, employment relationship, partnership, or joint venture between You and any Licensor or Maintainer. A Maintainer owes You nothing in return for a Qualifying Contribution.

---

### 10. Limitation of Liability

IN NO EVENT AND UNDER NO LEGAL THEORY, WHETHER IN TORT (INCLUDING NEGLIGENCE), CONTRACT, OR OTHERWISE, UNLESS REQUIRED BY APPLICABLE LAW OR AGREED TO IN WRITING, SHALL ANY LICENSOR BE LIABLE TO YOU FOR DAMAGES, INCLUDING ANY DIRECT, INDIRECT, SPECIAL, INCIDENTAL, OR CONSEQUENTIAL DAMAGES OF ANY CHARACTER ARISING AS A RESULT OF THIS LICENSE OR OUT OF THE USE OR INABILITY TO USE THE WORK, INCLUDING BUT NOT LIMITED TO DAMAGES FOR LOSS OF GOODWILL, WORK STOPPAGE, COMPUTER FAILURE OR MALFUNCTION, OR ANY AND ALL OTHER COMMERCIAL DAMAGES OR LOSSES, EVEN IF SUCH LICENSOR HAS BEEN ADVISED OF THE POSSIBILITY OF SUCH DAMAGES.

---

### 11. Accepting Support or Additional Liability

While redistributing the Work or Derivative Works, You may choose to offer, and charge a fee for, acceptance of support, warranty, indemnity, or other liability obligations consistent with this License. In doing so, You act only on Your own behalf and on Your sole responsibility, and You agree to indemnify and hold each Licensor harmless for any liability incurred by, or claims asserted against, that Licensor by reason of Your accepting any such obligation.

---

### 12. Interpretation and Miscellaneous

  (a) **Severability.** If any provision of this License is held unenforceable, it shall be reformed only to the extent necessary to make it enforceable, and the remaining provisions shall remain in full force. If Section 5 is held unenforceable in its entirety in a given jurisdiction, this License shall be construed in that jurisdiction as the Apache License, Version 2.0.

  (b) **No waiver by inaction.** A Licensor's failure to enforce any provision is not a waiver of that provision.

  (c) **Versions.** The Licensor may specify that the Work is licensed under this version of the License "or any later version." Absent such a statement, only this version applies.

  (d) **No agency.** Nothing here creates any relationship between You and a Licensor other than that of licensee and licensor.

  (e) **Contributions to the Work.** Any contribution You intentionally submit for inclusion in the Work is, absent a separate written agreement, submitted under the terms of this License.

---

## Appendix: How to Apply This License

Include a copy of this License in your project as `LICENSE`. Add the following to your `README` and, optionally, to the header of source files:

```
Copyright [yyyy] [name of copyright owner]

Licensed under the Open Source AI Viability License, Version 0.1 (the "License").
You may obtain a copy of the License in the LICENSE file distributed with this
work or at [URL].

Commercial use is permitted. If your organization uses AI agents to build on this
software, see Section 5: you owe this project at least one good-faith contribution
per year.

Unless required by applicable law or agreed to in writing, software distributed
under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR
CONDITIONS OF ANY KIND, either express or implied.
```

**SPDX-style identifier (unregistered):** `LicenseRef-OAVL-0.1`

### Recommended `NOTICE` additions for maintainers

Maintainers should consider stating, in `NOTICE` or `CONTRIBUTING`:

- The **Upstream Venue** for Section 5 submissions.
- Whether agent-authored submissions are welcome, rate-limited, or waived under Section 5.4(a).
- Any **designated redirection** target under Section 5.4(b).
- Any preferences on contribution form — for example, that defect reports are more useful to the project than speculative patches.

---

*This document is a draft and is not legal advice. Have a lawyer review it before applying it to software you care about.*
