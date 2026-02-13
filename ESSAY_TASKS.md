# ESSAY_TASKS: Security Posture Ranker

This document describes the key evaluation tasks that the `security-posture-ranker-test1` function must perform to rank candidate libraries by security risk profile. Each task corresponds to one dimension of security evaluation defined in ESSAY.md, plus a holistic integration task.

---

## Task 1: Vulnerability History Assessment

**Purpose:** Evaluate the library's track record with known vulnerabilities and the responsiveness of its maintainers.

**What to Evaluate:**
- Has the library had known CVEs (Common Vulnerabilities and Exposures)?
- What is the severity distribution (critical/high vs. medium/low)?
- How quickly were vulnerabilities patched after disclosure?
- Was there transparent communication about vulnerabilities (security advisories, clear changelogs)?
- Do the same vulnerability classes recur, suggesting systemic weaknesses?
- Does the library have a security policy (SECURITY.md, responsible disclosure process, bug bounty)?

**Philosophy:** The presence of past CVEs is not inherently damning—what matters is the *pattern* of response. A library with ten CVEs all patched within 48 hours with clear advisories is more trustworthy than one with a single CVE that took six months to address silently. Absence of CVEs in widely-used libraries may indicate lack of scrutiny rather than security.

**Key Distinction:** Distinguish between "no known vulnerabilities because nobody is looking" versus "no known vulnerabilities because the library is well-designed and well-maintained."

**Response Scale:** Poor (critical unpatched CVEs or pattern of slow/opaque response) → Weak (CVEs with delayed patching or poor communication) → Moderate (CVEs addressed but with inconsistent speed/transparency) → Strong (few CVEs, all addressed promptly with transparency) → Excellent (robust security policy, rapid response, or genuinely minimal attack surface with evidence of scrutiny)

---

## Task 2: Security Practices Assessment

**Purpose:** Evaluate whether the library follows security best practices in input validation, cryptography, secure coding, and API design.

**What to Evaluate:**
- Input validation rigor: Does the library validate, sanitize, and reject malformed input?
- Cryptographic hygiene: Are standard algorithms used correctly? Are deprecated algorithms avoided? Does it avoid rolling its own crypto?
- Memory safety: Safe memory handling or use of memory-safe languages
- Error handling: Errors don't leak sensitive information (stack traces, internal paths, credentials)
- API design: Does the secure path feel natural and the insecure path difficult or impossible?
- Evidence of security tooling: Static analysis, linters, security-focused CI checks
- Secure defaults: Default configurations are secure; less-secure options require explicit opt-in

**Philosophy:** This dimension captures the *culture* of the codebase. Does it read like developers who think adversarially about inputs, or developers who assume benign usage? Security practices are prophylactic—they prevent vulnerabilities from being introduced in the first place.

**Key Signals:** Look for evidence in documentation, code examples, configuration patterns, and stated architectural principles. Marketing claims without evidence should be discounted.

**Response Scale:** Poor (anti-patterns like hardcoded secrets, rolled crypto, no input validation) → Weak (some security awareness but inconsistent application) → Moderate (decent practices with gaps) → Strong (comprehensive security practices applied systematically) → Excellent (security-first mindset evident throughout; APIs make insecure usage difficult)

---

## Task 3: Dependency Chain Security Assessment

**Purpose:** Evaluate the security of the library's entire dependency tree—its direct dependencies and all transitive dependencies.

**What to Evaluate:**
- Depth and breadth of the dependency tree: Fewer dependencies generally mean less risk
- Are dependencies pinned to specific versions or use risky version ranges?
- Do dependencies themselves have known vulnerabilities?
- Are transitive dependencies actively maintained or abandoned?
- Is the dependency tree auditable and transparent?
- Does the library vendor/bundle dependencies in ways that obscure the tree?
- Are there dependency confusion risks (name-squatting in package registries)?

**Philosophy:** A library is not just its own code—it's the transitive closure of everything it depends on. Log4Shell demonstrated that vulnerability in a deep sub-dependency can compromise thousands of applications. The dependency tree is a multiplicative risk surface.

**Key Consideration:** Context matters. An embedded library with zero dependencies deserves credit; a web framework with many but well-vetted dependencies may still be strong.

**Response Scale:** Poor (deep tree with known vulnerable or abandoned dependencies) → Weak (broad dependencies with poor version discipline or unknown security posture) → Moderate (reasonable dependency count with some concerns) → Strong (minimal, well-maintained dependencies with good version discipline) → Excellent (zero or near-zero dependencies, or exceptionally well-curated tree with strong security evidence)

---

## Task 4: Supply Chain Integrity Assessment

**Purpose:** Evaluate the trustworthiness of the library's publication and distribution mechanisms—assurance that the code you download is what the maintainers intended.

**What to Evaluate:**
- Are releases cryptographically signed (GPG, Sigstore, etc.)?
- Is there reproducible build infrastructure?
- Is the package registry account protected with MFA?
- Are there multiple maintainers (reducing single-point-of-compromise)?
- Is publication automated through CI/CD with audit trails?
- Does the project use provenance attestations (SLSA, in-toto)?
- Is the package name resistant to typosquatting?
- Is it published through official, reputable registries?

**Philosophy:** Supply chain attacks (SolarWinds, ua-parser-js, event-stream) target the *delivery mechanism* rather than the code itself. Supply chain integrity measures are the locks on the front door of software distribution.

**Key Red Flags:** Manual publication by single maintainer, unsigned releases, suspicious package names, publication through unofficial channels.

**Response Scale:** Poor (no signing, single maintainer with manual publish, typosquatting risk) → Weak (minimal supply chain protections, single points of failure) → Moderate (some protections but gaps remain) → Strong (signed releases, MFA, multiple maintainers, CI/CD) → Excellent (comprehensive supply chain security: reproducible builds, provenance attestations, robust process)

---

## Task 5: Privilege Minimization Assessment

**Purpose:** Evaluate whether the library requests only the permissions necessary to perform its stated function—principle of least privilege.

**What to Evaluate:**
- Does the library access network, filesystem, environment variables, or OS-level resources?
- Are those accesses justified by the library's stated purpose?
- Does it follow platform permission models appropriately?
- Can it run in sandboxed or restricted environments?
- Does it access sensitive APIs (crypto random, system clock) appropriately?
- Are permissions granular (specific paths) or broad (entire filesystem)?

**Philosophy:** A JSON parser shouldn't need network access. An image resizer shouldn't read environment variables. Excessive permissions expand the blast radius if compromised and may indicate design overreach or malice.

**Key Distinction:** Distinguish between "requires elevated permissions because of legitimate function" versus "requests permissions beyond stated scope."

**Response Scale:** Poor (broad, unjustified permission requests; cannot run sandboxed) → Weak (excessive permissions for stated function) → Moderate (reasonable permissions with some overly-broad access) → Strong (minimal, justified permissions; well-scoped access) → Excellent (exemplary least-privilege design; granular permissions; sandbox-compatible)

---

## Task 6: Audit History Assessment

**Purpose:** Evaluate whether the library has undergone professional security audits and the quality/recency of those audits.

**What to Evaluate:**
- Has the library been professionally audited?
- By whom? (Reputation matters: Trail of Bits, Cure53, NCC Group vs. unknown entities)
- When? (Recency relative to current version)
- What was the scope? (Full codebase vs. specific components)
- Were findings published? (Transparency)
- Were identified issues addressed? (Responsiveness)
- Is there an ongoing audit relationship or one-time assessment?
- Has critical code undergone formal verification?

**Philosophy:** Professional audits are the gold standard of external validation—dedicated, expert, adversarial examination. Not all audits are equal: recent, reputable, transparent audits with resolved findings carry far more weight.

**Key Nuance:** An audit with published findings and demonstrated fixes is stronger than a "clean bill of health" statement with no details. An old audit of an outdated version provides limited assurance.

**Response Scale:** Poor (no audit history, or audit revealed serious unaddressed issues) → Weak (limited or outdated audit, or unknown auditor reputation) → Moderate (decent audit but gaps in recency, scope, or transparency) → Strong (reputable recent audit with published findings and resolutions) → Excellent (multiple audits by top-tier firms, ongoing relationship, formal verification for critical components)

---

## Task 7: Update Discipline Assessment

**Purpose:** Evaluate the library's approach to security patching, version support policies, and commitment to existing users.

**What to Evaluate:**
- Does the project have a clearly defined version support policy?
- Are security patches backported to currently-supported versions?
- How long are older versions supported?
- Is the release cadence regular enough that security fixes aren't delayed?
- Are security releases distinguished from feature releases?
- Is there a security advisory notification system?
- Do maintainers communicate clearly about which versions receive patches?
- Is there a clear upgrade path when versions reach end-of-life?

**Philosophy:** Software lives in time. Users don't always run the latest version—enterprise environments may take months to upgrade. Update discipline measures the maintainers' commitment to the security of their existing user base, not just bleeding-edge users.

**Key Consideration:** Context matters. A library in active development with rapid updates may have different discipline than a mature, stable library with infrequent releases—both can be strong if appropriate to their lifecycle stage.

**Response Scale:** Poor (no support policy, no backporting, security fixes only in latest version) → Weak (unclear or minimal support policy, inconsistent backporting) → Moderate (defined policy but limited version support or slow patching) → Strong (clear support policy, regular backporting, transparent communication) → Excellent (exemplary version support, rapid security patching across supported versions, proactive notification)

---

## Task 8: Holistic Security Posture Assessment

**Purpose:** Provide an integrative evaluation that considers all seven dimensions simultaneously, weighing their interactions and the specific project context.

**What to Evaluate:**
- How do the seven dimensions interact? Do strengths compound or do weaknesses dominate?
- Are there fatal flaws in any dimension that undermine strengths elsewhere?
- How do the security characteristics align with the project context provided?
- Does the library present a coherent security story or contradictory signals?
- Does evidence outweigh marketing claims?
- Are there dimension-specific concerns raised by the context (e.g., supply chain integrity for financial systems)?

**Philosophy:** The dimensions are not independent. A library with excellent security practices but a compromised supply chain is still compromised. A library with minimal dependencies and strong update discipline but no audit history in a high-stakes context deserves appropriate skepticism. This task integrates across dimensions while applying context-specific weighting.

**Key Interactions to Consider:**
- Vulnerability history × Update discipline: Many CVEs + fast patches may outrank zero CVEs + no patching infrastructure
- Supply chain × Dependency chain: Excellent supply chain but deep risky dependency tree = limited benefit
- Security practices × Privilege minimization: Great practices but excessive permissions = architectural concern
- Audit history × Vulnerability history: Audit + clean history = gold standard; audit + concerning history = red flag

**Contextual Weighting Examples:**
- Financial/crypto applications: Prioritize supply chain integrity, audit history, cryptographic practices
- Embedded systems: Prioritize privilege minimization, dependency chain security (cannot update easily)
- Public-facing web: Prioritize vulnerability history, security practices (especially input validation)
- Internal data pipelines: Prioritize supply chain integrity, dependency chain (elevated privileges common)

**Response Scale:** Poor (fatal flaws or multiple significant weaknesses; unsuitable for stated context) → Weak (significant concerns across multiple dimensions outweigh strengths) → Moderate (mixed signals; some strengths but notable weaknesses) → Strong (solid across most dimensions with minor gaps; appropriate for context) → Excellent (exceptional security posture across all dimensions; strengths compound; ideal for stated context)

---

## Summary

These eight tasks decompose security evaluation into:
- **Seven dimension-specific assessments** (Tasks 1-7) that each focus on one pillar of security
- **One holistic integration** (Task 8) that weighs interactions, applies context, and produces a comprehensive judgment

Each task produces a graded response (Poor/Weak/Moderate/Strong/Excellent) that maps to numerical weights. These weights are normalized across the candidate libraries to produce a probability distribution where higher scores indicate lower security risk and better security practices.

The comparative nature of the evaluation means the function does not declare absolute security—it ranks the candidates relative to each other, given the evidence available and the context in which they will be used.
