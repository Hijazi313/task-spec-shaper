# Security and privacy

Use this guidance only when material to the task. Raise the few risks or decisions that could change its scope, behavior, or verification; keep recommendations distinct from confirmed requirements.

- Where relevant, who may access or change what, and how should unauthorized access or abuse be handled?
- If personal or sensitive data is involved, what is collected, exposed, retained, or deleted, and who can access it? Are audit history or incident handling relevant?
- For authentication or account recovery, what user journeys, failure cases, and abuse risks need decisions? For password recovery, consider account enumeration, recovery-link handling, and user notification where relevant.
- For APIs or mobile apps, what surface-specific access, data exposure, or device risks affect the requested behavior?

For a material concern, ask about the specific unknown rather than listing every risk. If a likely outcome needs validation, propose a testable criterion without assuming a policy, design, or product decision. For example, ask how a recovery request should respond when an account is not found; if appropriate, propose a response that does not reveal account existence and label it as a recommendation pending agreement.

Consult only sources relevant to the question: [NIST SP 800-63 Digital Identity Guidelines](https://pages.nist.gov/800-63-4/), [OWASP ASVS](https://asvs.owasp.org/), [OWASP API Security Top 10](https://api-security.owasp.org/), [OWASP MASVS](https://mas.owasp.org/MASVS/), and the [OWASP Forgot Password Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html). They inform questions and recommendations, not automatic obligations.

Consider applicable SOC 2 commitments, ISO 27001 requirements, and organizational policies when relevant. Do not assume applicability or claim compliance from a task description. If applicability or commitments are unknown and matter, flag the uncertainty and seek the appropriate policy or security owner; consult current authoritative sources when available.
