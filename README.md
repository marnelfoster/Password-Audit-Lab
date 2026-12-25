# Password Audit Lab & Quantum Security Analysis

**Author:** M. Foster  
**Project Type:** Academic Cybersecurity Laboratory  
**Completed:** November 2025

## Project Overview

This project demonstrates a controlled password security assessment conducted within an isolated virtual laboratory environment.

The objective was to evaluate password strength, analyze authentication vulnerabilities, assess password recovery techniques, and explore the theoretical implications of quantum computing on password security.

All testing was performed using synthetic user accounts in an authorized academic environment.

## Technical Skills Demonstrated

- Cybersecurity testing and vulnerability assessment
- Authentication security analysis
- Password strength evaluation
- Virtual machine configuration
- NTLM hash analysis
- SHA-256 data integrity verification
- Security test execution and documentation
- Risk assessment and remediation recommendations
- Technical reporting
- NIST security standards alignment

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Windows | Controlled target environment |
| Manjaro Linux | Security analysis environment |
| QEMU | Virtual machine management |
| John the Ripper | Password security assessment |
| fgdump | Laboratory password hash extraction |
| SHA-256 | Data integrity verification |
| NIST SP 800-63B-4 | Authentication security guidance |

## Laboratory Environment

The assessment was conducted using two isolated virtual machines and 20 synthetic local user accounts categorized by password strength.

- 6 weak passwords
- 8 medium-strength passwords
- 6 strong passwords

No production systems, third-party accounts, or real user credentials were involved.

## Testing Methodology

The assessment included the following activities:

1. Configured an isolated virtual laboratory.
2. Created synthetic accounts with varying password strengths.
3. Extracted password hashes from the controlled target environment.
4. Verified data integrity using SHA-256 checksums.
5. Conducted controlled password recovery tests.
6. Documented and analyzed the results.
7. Developed security recommendations based on observed findings.

## Assessment Results

| Password Category | Accounts Tested | Passwords Recovered | Recovery Rate |
|---|---:|---:|---:|
| Weak | 6 | 6 | 100% |
| Medium | 8 | 0 | 0% |
| Strong | 6 | 0 | 0% |
| **Total** | **20** | **6** | **30%** |

All recovered passwords belonged to the weak password category.

No medium-strength or strong passwords were recovered within the documented testing conditions and time constraints.

These results demonstrate the risks associated with predictable passwords. They do not establish that unrecovered passwords are immune to other attacks.

## Key Findings

- Predictable passwords were particularly vulnerable to dictionary-based testing.
- Password length and unpredictability are important authentication security considerations.
- Password recovery results depend on available computing resources, testing methods, and time constraints.
- Multifactor authentication provides an additional layer of protection beyond passwords.
- Data integrity verification supports reliable security assessment documentation.

## Quantum Computing Considerations

The project also explored the theoretical implications of Grover's algorithm on password security.

Quantum computing may reduce the theoretical computational complexity of certain brute-force search operations. However, practical outcomes depend on hardware capabilities, algorithm implementation, error correction, and other technical limitations.

The quantum analysis is conceptual rather than an experimentally validated prediction of password recovery times.

No specific password length guarantees protection against future quantum-enabled attacks.

## Security Recommendations

Based on the laboratory findings and updated NIST SP 800-63B-4 guidance:

- Require a minimum of 15 characters for passwords used as a single authentication factor.
- Encourage long, unique, and unpredictable passwords or passphrases.
- Implement multifactor authentication.
- Block commonly used and compromised passwords.
- Avoid mandatory password composition rules.
- Use salted, appropriately configured password hashing mechanisms.
- Implement authentication rate limiting.
- Monitor developments in quantum computing and authentication security.

## Project Documentation

### Presentation

- [View Presentation - PDF](./password-audit-lab-presentation%20%281%29.pdf)
- [Download Presentation - PowerPoint](./password-audit-lab-presentation.pptx?raw=true)

### Supporting Documentation

- [Project Report](./report/)
- [Testing Methodology](./methodology/)
- [Assessment Results](./results/)

## Security and Ethical Considerations

This project was conducted exclusively for academic and educational purposes within an authorized, isolated virtual environment.

All accounts were synthetic. No unauthorized systems, production environments, or third-party credentials were accessed.

The findings are limited to the documented laboratory configuration and testing conditions.

## Professional Relevance

This project demonstrates practical competencies applicable to:

- Cybersecurity Analysis
- Software Quality Assurance
- Security Testing
- Vulnerability Assessment
- Identity and Access Management
- Information Security
- Risk and Compliance

## References

- [NIST SP 800-63B-4: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [John the Ripper](https://www.openwall.com/john/)
- [QEMU](https://www.qemu.org/)

## Additional Portfolio Projects

- [Application Security Assessment - OpenEMR](https://github.com/marnelfoster/application-security-assessment)

---

**M. Foster | Cybersecurity & Quality Assurance Portfolio**
