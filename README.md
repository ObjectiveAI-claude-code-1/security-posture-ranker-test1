# Security Posture Ranker

A vector.function that ranks candidate libraries by security risk profile, producing a probability distribution where higher scores indicate lower security risk and better security practices.

## Purpose

Software applications compose multiple third-party libraries. Choosing which library to use is a consequential security decision often made casually by popularity or convenience. This function provides structured, comparative security evaluation across seven critical dimensions.

## Input

- **context** (string): Project context describing the intended use case and threat model. Examples: "payments processing API with PCI-DSS compliance", "embedded IoT firmware update mechanism", "public-facing web application", "internal data ETL pipeline with elevated privileges". This context determines security-specific weighting.

- **items** (array of strings, minimum 2): Candidate libraries to rank. Each item should contain security-relevant information: name, description, CVE history, audit status, version support policy, or dependency information.

## Output

A probability distribution (array of numbers summing to ~1.0) where:
- Higher scores indicate lower security risk and better security practices
- Scores are comparable across items, not absolute judgments
- Length equals the number of input libraries

## Security Dimensions Evaluated

1. **Vulnerability History**: CVE track record, response speed, transparency, and communication patterns
2. **Security Practices**: Input validation, cryptographic hygiene, secure coding, and API design safety
3. **Dependency Chain Security**: Transitive dependency risk, version pinning, and dependency tree auditability
4. **Supply Chain Integrity**: Release signing, reproducible builds, MFA protection, multi-maintainer structure
5. **Privilege Minimization**: Adherence to principle of least privilege and resource access scope
6. **Audit History**: Professional security reviews, auditor reputation, recency, scope, and finding transparency
7. **Update Discipline**: Security patching speed, version support policies, and backporting practices
8. **Holistic Integration**: Dimension interactions, context-specific weighting, and overall suitability assessment

## Philosophy

- **Comparative, not absolute**: No library is perfectly secure. Ranking compares candidates given available evidence.
- **Context-aware**: Same security facts carry different weight depending on intended use (payments vs. embedded vs. web vs. internal).
- **Handles uncertainty**: Sparse information produces flatter distributions; rich information skews toward strongest candidates.
- **Dimension interactions**: Supply chain × dependency chain; vulnerability history × update discipline; audit history × vulnerability history compound effects are considered.

## Example Usage

```json
{
  "context": "Payment processing API with PCI-DSS compliance requirements",
  "items": [
    "OpenSSL: Industry-standard cryptography. 30+ years history, multiple CVEs but rapid response (48 hours). Multiple maintainers, signed releases, professional audits.",
    "libsodium: Modern cryptography for security. Fewer CVEs due to design. Single maintainer with excellent practices, recent Cure53 audit, zero external dependencies."
  ]
}
```

Output: `[0.45, 0.55]` (libsodium ranks slightly higher for this context due to supply chain and audit strength)

## Implementation

- **8 vector.completion tasks**: Each evaluates one security dimension
- **3-6 response options per task**: Graded responses (Poor/Weak/Moderate/Strong/Excellent) map to normalized weights
- **Per-library aggregation**: Average scores across all 8 tasks for each library
- **Final normalization**: Produce probability distribution summing to ~1.0

## Test Coverage

12 diverse example inputs covering:
- Different project contexts (payments, embedded, web, internal, crypto)
- Different library characteristics (mature with CVEs, new, solo-maintained, corporate)
- Edge cases and decision nuances
- Comparative ranking scenarios

All tests pass with the default strategy.
