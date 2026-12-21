# Capsicum Pitch Deck Content

## Evidence and presentation rules

This deck uses the integrated Business Logic v1.1, approved Business Requirements, Use Case Model, Sense Making, and Feasibility Analysis. It treats proposed pilot scope and financial model values as assumptions, not commitments or validated results. It does not claim implementation, customer traction, market size, or team qualifications.

## Slide 1 - Capsicum

**Tagline:** Offline-first community health records and referral support for BHWs in GIDA communities.

**On-slide:** Team Fructose. Contact: **capsicum.team@gmail.com** (provided for this deck by the project team).

**Visual:** A simple Android-to-RHU handoff motif with an offline-to-sync indicator. This is a concept diagram, not a product screenshot.

**Supporting artifact:** [Business Logic v1.1](business-logic-v1.1.md).

## Slide 2 - The problem

**Headline:** Distance, affordability, and infrastructure can make formal care harder to reach.

**On-slide points:**
- Rural communities face geographic, financial, and infrastructure barriers to formal care. [1]
- BHWs are frontline mediators; policy emphasizes community health education, training, and organizing. [2]
- Philippine eHealth policy support is growing, while implementation and regulatory gaps remain. [3]

**Visual:** Three evidence-backed challenge blocks leading to a "frontline community care" node. Avoid depicting a measured outcome or implying that Capsicum has solved these barriers.

**Sources from approved Sense Making:**
1. Quinitip, T. R. R. (2025). Strengthening community health workers in the Philippines through lessons from rural health access studies in Guyana and Peru [Letter to the editor]. *Rural and Remote Health, 25*(4), 10100. https://doi.org/10.22605/RRH10100
2. Republic Act No. 7883. (1995). *Barangay Health Workers' Benefits and Incentives Act of 1995*. https://lawphil.net/statutes/repacts/ra1995/ra_7883_1995.html
3. Lu, J. L., & Marcelo, P. G. F. (2026). Evaluation of policy domains of eHealth and telehealth in the Philippines: A discourse on policy analysis. *Acta Medica Philippina, 60*(18), 106-118. https://doi.org/10.47895/amp.v60i18.6268

**Supporting artifact:** [Sense Making](../planning/sense-making.md).

## Slide 3 - The solution

**Headline:** Capture once. Work offline. Make the handoff visible.

**On-slide flow:**
1. **Record safely:** consent, minimal resident record, and one RHU-approved pilot encounter.
2. **Work offline:** Android saves locally; sync status, retry, and conflict handling are explicit.
3. **Close the loop:** assign follow-up/referrals; Moderators review and record acknowledgment or disposition.

**Supporting MVP:** Scoped accounts; structured hazard reports and review; approved health information on Web and offline Android; privacy-protected barangay summaries.

**Boundary:** Recordkeeping, referral support, and health education - not diagnosis, prescribing, or emergency response. Clinical fields and prompts require clinician approval before real-data use.

**Visual:** Three-step flow from Android encounter to sync to RHU review, with privacy and consent as a guardrail.

**Supporting artifacts:** [Business Logic v1.1](business-logic-v1.1.md), [Business Requirements](business-requirements.md), [Use Case Model](use-case-model.md).

## Slide 4 - Market opportunity

**Headline:** Start with a defined pilot wedge, not an unsupported market-size claim.

**On-slide:** Proposed initial scope: **one barangay + its partner RHU**. Intended users include BHWs/community volunteers, RHU Moderators, and local health or NGO Administrators.

**Evidence gap:** The approved artifacts provide no TAM/SAM/SOM, buyer count, demand study, validated willingness-to-pay, or named pilot location/partner. Do not present the proposed pilot scope as a signed partnership.

**Visual:** One proposed barangay-RHU pilot node, with expansion shown only after co-design and pilot validation.

**Supporting artifact:** [Business Logic v1.1](business-logic-v1.1.md).

## Slide 5 - Business model

**Headline:** Subscription is a feasibility hypothesis; viability is not established.

**On-slide scenario:** One RHU/NGO x 50 BHW seats x PHP 100 per seat/month = **PHP 60,000 Year 1 revenue**. The model assumes 5% annual seat growth and no Year 0 sales.

**Caveat:** These are unvalidated planning assumptions, not an approved price, contract, or actual revenue. The feasibility base case reports **NPV PHP -8,140,578 at 10%** and **no payback by Year 10**.

**Visual:** Show the multiplication as a simple equation, with an "unvalidated scenario" label and the negative NPV/payback caveat equally visible.

**Supporting artifact:** [Feasibility Analysis](../planning/feasibility-analysis.md).

## Slide 6 - Team

**On-slide:** **Team Fructose**. The Feasibility Analysis models a Business Lead and Technical Lead as a two-founder financial assumption; it is not an approved delivery roster.

**Evidence gap:** Approved artifacts do not document named team members, qualifications, prior products, or delivery capacity. Do not imply those capabilities.

**Visual:** Two role cards marked "financial-model assumption," plus a clear "delivery roster and credentials not documented" note.

**Supporting artifacts:** [Business Logic v1.1](business-logic-v1.1.md), [Feasibility Analysis](../planning/feasibility-analysis.md).

## Slide 7 - Call to action

**Headline:** Co-design a safe, testable pilot with us.

**On-slide ask:** Work with Team Fructose and a prospective barangay/RHU partner to select one workflow, agree consent and referral handoff, and define pilot measures. Test readiness with synthetic data before any real resident data is used.

**Contact:** capsicum.team@gmail.com (provided for this deck by the project team; not listed in the approved repository artifacts).

**Visual:** Four checkpoints: co-design -> approve workflow and safeguards -> test with synthetic data -> decide whether to pilot.

**Supporting artifacts:** [Business Logic v1.1](business-logic-v1.1.md), [Business Requirements](business-requirements.md), [Use Case Model](use-case-model.md).

## Typography recommendation

- **Primary sans-serif:** Aptos Display for slide titles.
- **Secondary font:** Aptos for body copy, labels, and citations.
- Use large headlines and short labels; keep citations and caveats readable. Do not shrink evidence gaps into fine print.

## Source inventory by slide

| Slide | Supporting approved artifacts |
|---|---|
| 1. Project | [Business Logic v1.1](business-logic-v1.1.md) |
| 2. Problem | [Sense Making](../planning/sense-making.md); cited findings from Quinitip (2025), Republic Act No. 7883 (1995), and Lu & Marcelo (2026) |
| 3. Solution | [Business Logic v1.1](business-logic-v1.1.md); [Business Requirements](business-requirements.md); [Use Case Model](use-case-model.md) |
| 4. Market opportunity | [Business Logic v1.1](business-logic-v1.1.md) |
| 5. Business model | [Feasibility Analysis](../planning/feasibility-analysis.md) |
| 6. Team | [Business Logic v1.1](business-logic-v1.1.md); [Feasibility Analysis](../planning/feasibility-analysis.md) |
| 7. Call to action | [Business Logic v1.1](business-logic-v1.1.md); [Business Requirements](business-requirements.md); [Use Case Model](use-case-model.md) |
