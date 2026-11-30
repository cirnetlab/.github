# Security Policy

CIRNETLAB is committed to protecting the security, privacy, integrity, and safety of its software, hardware, services, and engineering ecosystem.

This policy applies to all repositories, products, and services maintained by CIRNETLAB. Repository-specific security policies may provide additional requirements.

## Supported Versions

Security reports are accepted for actively maintained repositories, development branches, and supported releases.

Experimental, archived, superseded, and unsupported versions are not guaranteed to receive security updates. Development releases should not be considered production-ready unless explicitly designated as such.

## Reporting a Vulnerability

Please report security vulnerabilities privately.

- For repositories with GitHub Private Vulnerability Reporting enabled, use the **Report a vulnerability** option under the repository's **Security** tab.
- Otherwise, contact the CIRNETLAB maintainers through an authorized private communication channel. If no private channel is available, open a public issue requesting security contact information without disclosing the vulnerability.

A vulnerability report should include:

- Affected repository, version, revision, or artifact.
- Description of the vulnerability and its potential impact.
- Minimal, safe reproduction steps and relevant sanitized evidence.
- Proposed mitigation or remediation, if available.

Do not disclose vulnerabilities, exploit code, credentials, confidential information, or sensitive user data through public issues, pull requests, or discussion channels.

## Security Scope

Security reports may include, but are not limited to:

- Authentication, authorization, and access control vulnerabilities.
- Data exposure, privacy violations, and integrity failures.
- Application, API, protocol, and execution vulnerabilities.
- Hardware, firmware, embedded systems, and physical safety vulnerabilities.
- Dependency, software supply chain, infrastructure, and artifact integrity vulnerabilities.

Issues without security or safety implications should be reported through the appropriate repository issue tracker.

## Responsible Security Research

Security research must be conducted lawfully and within explicitly authorized boundaries. Access to source code, repositories, services, or proprietary materials does not constitute authorization to test or compromise systems.

Researchers must avoid service disruption, unauthorized data access, disclosure of confidential information, and damage to software or physical equipment.

For hardware and laboratory systems, security research must not compromise electrical protection, safety interlocks, or emergency shutdown mechanisms. Do not reproduce hazardous conditions on energized equipment. Report suspected physical hazards privately and follow approved safety procedures.

Software correctness, simulation results, and successful verification do not independently establish physical safety.

## Coordinated Vulnerability Disclosure

CIRNETLAB follows a coordinated approach to vulnerability disclosure.

Maintainers aim to acknowledge reports, assess their impact, investigate affected components, and coordinate appropriate remediation. Response and resolution times depend on severity, complexity, and available resources.

Reporters are encouraged to coordinate public disclosure with the maintainers. Security advisories, mitigation guidance, and reporter acknowledgment may be provided where appropriate.

This policy does not establish a bug bounty program, guaranteed response time, or authorization for unrestricted security testing.

## Security Governance

CIRNETLAB prioritizes security-by-design, least privilege, data protection, dependency and artifact integrity, reproducible verification, and fail-safe operation.

Maintainers should review access controls, workflow permissions, branch protection, dependency risks, secret exposure, and vulnerability reporting mechanisms. Suspected credential exposure must be contained and handled securely by authorized owners.

Security controls and physical safety claims must be supported by appropriate verification evidence. This policy does not certify the security or safety of any individual product, release, or deployment.

---

For security inquiries, please contact the maintainers of the [CIRNETLAB organization](https://github.com/cirnetlab).
