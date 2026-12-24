# Risk Assessment

Risk scores use:

Likelihood: 1 = Low, 2 = Medium, 3 = High

Impact: 1 = Low, 2 = Medium, 3 = High

Risk Score = Likelihood × Impact

| ID | Threat | Likelihood | Impact | Score | Priority |
|----|--------|------------|--------|-------|----------|
| R1 | Secret key exposure | 2 | 3 | 6 | High |
| R2 | Cross-site request forgery | 2 | 3 | 6 | High |
| R3 | Cross-site scripting | 2 | 3 | 6 | High |
| R4 | Denial of service | 2 | 2 | 4 | Medium |
| R5 | Information disclosure | 2 | 3 | 6 | High |
| R6 | Unauthorized access | 2 | 3 | 6 | High |

## Mitigation Plan

- R1: Store secrets in environment variables.
- R2: Enable CSRF protection.
- R3: Use template escaping and validate input.
- R4: Add request limits and rate limiting.
- R5: Disable debug mode and protect sensitive data.
- R6: Add authentication and authorization.

## Conclusion

High-priority risks should be addressed before deployment.
