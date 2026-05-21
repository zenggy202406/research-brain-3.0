# IRB Terminology Glossary

> **Origin:** Adapted from academic-research-skills `shared/references/irb_terminology_glossary.md`  
> **Consumers:** method-writer (when paper involves human subjects), paper-writer (methodology sections), grant-writer (ethics/compliance sections)

## Why This Exists

Four IRB terms look adjacent in everyday English but carry distinct operational commitments. Conflating them creates legal-effect drift in consent language and can make the instrument unenforceable as informed consent. Any skill drafting consent, privacy, or data-handling language must pass through these distinctions.

---

## The Four Terms

They differ along two axes: (1) what is hidden — identity vs. content — and (2) whether re-identification is technically possible.

### Anonymity

**Definition:** The respondent's identity cannot be linked to their response by anyone, including the researcher. No identity key is created or stored.

**Necessary conditions:**
- No name, email, IP, device fingerprint, or directly-identifying field is collected
- No code or token is created that could be matched back to the respondent
- Demographic combinations are coarse enough that no respondent is uniquely identifiable (k-anonymity ≥ 5)

**Correct consent phrasing:**
> "Your responses are anonymous. We do not collect your name, email, or any identifier that could link this survey to you. We cannot contact you about your responses, and we cannot remove your responses after submission because we cannot identify which are yours."

**Common drift to flag:**
- Claiming "anonymous" while collecting email "for follow-up" → that is **confidential**
- Claiming "anonymous" while assigning a respondent code the researcher holds → that is **pseudonymous**

### Confidentiality

**Definition:** The respondent's identity IS known to the researcher, but the researcher commits not to disclose it.

**Necessary conditions:**
- Written commitment specifies who can see identified data, for what purpose, and for how long
- Storage and access controls match the commitment
- Reporting layer aggregates or de-identifies before external disclosure

**Correct consent phrasing:**
> "Your responses are confidential. We will know your identity from the email you provide. Your name will not appear in any report. Only the named research team will see identified data, and identified data will be deleted within 12 months of project close."

**Common drift to flag:**
- Promising "confidentiality" without a retention boundary
- Promising "confidentiality" while planning to publish identifiable case-study quotes

### De-identification

**Definition:** Direct identifiers have been removed and the link key has been destroyed. The remaining record cannot be re-linked to the respondent.

**Necessary conditions:**
- Direct identifiers (HIPAA Safe Harbor's 18 fields or equivalent) removed or transformed
- Quasi-identifiers evaluated for re-identification risk and reduced to acceptable threshold
- The link key is **destroyed** — any retained key falls under pseudonymization

**Common drift to flag:**
- Claiming "de-identified" while keeping the link key "for potential follow-up" → that is **pseudonymized**
- Claiming "de-identified" without a quasi-identifier risk evaluation

### Pseudonymization

**Definition:** Direct identifiers replaced by a pseudonym (code, token, hash). Reversible because the link key is preserved.

**Necessary conditions:**
- Documented substitution method and link-key custodian
- Link key held separately from pseudonymized dataset with separate access controls
- Use cases for re-identification pre-specified

**Common drift to flag:**
- Calling pseudonymized data "anonymized" — under GDPR and most modern IRB guidance, pseudonymized data remains personal data

---

## Quick Distinction Table

| Term | Identity-response link exists? | Held by whom? | Reversible? |
|---|---|---|---|
| **Anonymity** | No | N/A | No |
| **Confidentiality** | Yes | Researcher | Yes (within team) |
| **De-identification** | No (key destroyed) | N/A | No |
| **Pseudonymization** | Yes (via key) | Researcher / controller | Yes |

---

## When to Consult This Glossary

- **method-writer:** When drafting any Methods section that mentions data collection from human participants, consent procedures, or data handling
- **grant-writer:** When writing ethics/compliance sections or describing data management plans
- **paper-writer:** When orchestrating methodology sections involving surveys, interviews, or clinical data
