Create a vector.function that ranks candidate libraries by security risk profile.

Input Schema:
- context: string describing the project
- items: array of candidate libraries (can be text, image, video, or composite)

Purpose: Evaluate the security characteristics of each library:
- Vulnerability history: Has it had known CVEs? Were they addressed promptly?
- Security practices: Does it follow security best practices in input validation and cryptography?
- Dependency chain security: Is the library's own dependency tree secure?
- Supply chain integrity: Is it published through secure channels? Are releases signed?
- Privilege minimization: Does it request only necessary permissions?
- Audit history: Has it been professionally audited?
- Update discipline for security: Are security patches backported to supported versions?

Output: A probability distribution where higher scores indicate lower security risk and better security practices. Scores should sum to approximately 1.0.

Evaluation should be comparative and emphasize security concerns mentioned in the context.