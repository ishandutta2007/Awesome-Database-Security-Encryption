# Awesome-Database-Security-Encryption

# Top Database Security & Encryption Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Transparent Data Encryption (TDE), Client-Side Field-Level Encryption, Zero-Trust Access Proxies, Identity & Secrets Management & Runtime Database Protection*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Database Security & Encryption**. These tools safeguard sensitive data across its entire lifecycle—at rest, in transit, and in use—through Transparent Data Encryption (TDE), Client-Side Field-Level Encryption (CSFLE), Queryable Encryption, Hardware Security Modules (HSM), zero-trust identity-aware database proxies, dynamic ephemeral credentials, SQL firewalling, and Cloud-Native Application Protection Platforms (CNAPP) across relational, NoSQL, and cloud-native databases.

**Examples** include MongoDB Advanced Security, Cyral, StrongDM, Teleport, Imperva Data Security, Wiz, Vormetric (Thales CipherTrust), HashiCorp Vault, Okta, and Palo Alto Prisma Cloud (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, cryptographic database proxies, TDE extensions, open KMS/secrets engines, mTLS certificate authorities, and zero-trust identity gateways — ideal for security engineers, DBAs, cryptographers, and platform architects.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[MongoDB Enterprise Advanced Security & Atlas Encryption](https://mongodb.com)**  
  Comprehensive database security suite offering Client-Side Field-Level Encryption (CSFLE), Queryable Encryption, KMIP/cloud KMS-backed encryption at rest, LDAP/Kerberos/OIDC authentication, and granular auditing.

- **[Cyral](https://cyral.com)**  
  Stateless, cloud-native database security control plane delivering identity-aware access policies, real-time SQL query monitoring, dynamic data masking, and threat protection without modifying databases or apps.

- **[StrongDM](https://strongdm.com)**  
  Zero-trust privileged access management (PAM) platform centralizing SSO-backed authentication, fine-grained authorization, credential brokering, and full query/session replay across relational and NoSQL databases.

- **[Teleport (Enterprise / Cloud)](https://goteleport.com)**  
  Identity-native infrastructure access platform replacing static database passwords with short-lived X.509 certificates, RBAC, and complete SQL/NoSQL session recording.

- **[Imperva Data Security Fabric](https://imperva.com)**  
  Enterprise Database Activity Monitoring (DAM) and data protection suite providing real-time query auditing, SQL injection blocking, behavioral anomaly detection, and compliance reporting.

- **[Wiz (Cloud Security & DSPM)](https://wiz.io)**  
  Agentless Cloud-Native Application Protection Platform (CNAPP) and Data Security Posture Management (DSPM) solution identifying unencrypted databases, exposed PII, and toxic attack paths.

- **[Thales CipherTrust Transparent Encryption (formerly Vormetric)](https://thalesgroup.com)**  
  Enterprise data-at-rest encryption, privileged user access control, and centralized KMIP key management platform protecting structured databases across on-premises and multi-cloud environments.

- **[HCP Vault (HashiCorp Cloud Platform)](https://hashicorp.com)**  
  Managed enterprise secrets management and Encryption-as-a-Service platform providing dynamic short-lived database credentials, Transit encryption, and centralized key lifecycle management.

- **[Okta Workforce & Customer Identity Cloud](https://okta.com)**  
  Cloud identity and access management (IAM) platform providing SSO, MFA, OIDC/OAuth token federation, and automated lifecycle governance for database access proxies and cloud data platforms.

- **[Palo Alto Networks Prisma Cloud](https://paloaltonetworks.com)**  
  Comprehensive CNAPP platform securing cloud databases through posture management (CSPM), data security posture management (DSPM), workload protection, and identity security.

## Open-Source GitHub Projects

- **[Acra (Cossack Labs)](https://github.com)**  
  Open-source database security suite and cryptographic proxy providing transparent field-level encryption, searchable encryption, active SQL firewalling, and intrusion detection for PostgreSQL and MySQL.

- **[OpenBao](https://github.com)**  
  Linux Foundation-backed open-source fork of HashiCorp Vault offering dynamic ephemeral database credential generation, Encryption-as-a-Service (Transit engine), and KMIP/KMS capabilities.

- **[Teleport (Community Edition)](https://github.com)**  
  Open-source identity-aware zero-trust access proxy supporting PostgreSQL, MySQL, MongoDB, CockroachDB, and Redis with short-lived certificates and full query audit trails.

- **[pg_tde (Percona Transparent Data Encryption)](https://github.com)**  
  Open-source Transparent Data Encryption (TDE) extension for PostgreSQL that encrypts database tables and WAL files at rest with external KMS integration (OpenBao, Vault, KMIP).

- **[Boundary (HashiCorp)](https://github.com)**  
  Open-source identity-based access controller providing audited, just-in-time sessions to private databases without exposing static passwords or network ports.

- **[Keycloak](https://github.com)**  
  Flagship open-source Identity and Access Management (IAM) server supporting OIDC, OAuth 2.0, SAML, and LDAP federation to enforce SSO and MFA in front of database proxies and workspaces.

- **[pgcrypto (PostgreSQL)](https://github.com)**  
  Core built-in PostgreSQL cryptographic extension offering symmetric/asymmetric column-level encryption, PGP functions, and secure password hashing directly inside SQL statements.

- **[Google Tink](https://github.com)**  
  Multi-language open-source cryptographic library built by Google security engineers providing misuse-resistant APIs for AEAD encryption, deterministic encryption, and KMS envelope wrapping.

- **[Cosmian KMS](https://github.com)**  
  High-performance open-source Key Management Server written in Rust supporting KMIP 2.1, post-quantum cryptography, PKCS#11, and database Transparent Data Encryption (TDE) integrations.

- **[SPIFFE & SPIRE](https://github.com)**  
  CNCF open-source workload identity and short-lived X.509 certificate authority framework enabling automated mutual TLS (mTLS) encryption in transit between microservices and databases.

- **[cert-manager](https://github.com)**  
  Cloud-native Kubernetes controller automating the issuance, renewal, and rotation of TLS certificates for encrypting database connections in transit.

- **[Infisical](https://github.com)**  
  Open-source secrets management and KMS platform providing dynamic database lease generation, automated secret rotation, and Git leak prevention.

- **[Prowler](https://github.com)**  
  Open-source cloud security posture management (CSPM/DSPM) platform executing hundreds of automated encryption, network exposure, and compliance checks across AWS RDS, DynamoDB, Azure SQL, and Cloud SQL.

- **[Falco](https://github.com)**  
  CNCF cloud-native runtime security engine powered by eBPF that detects anomalous shell executions, unauthorized file reads, and suspicious network activity inside database containers.

- **[Wazuh](https://github.com)**  
  Unified open-source XDR and SIEM security platform ingesting, correlating, and alerting on PostgreSQL, MySQL, MongoDB, and Oracle audit logs and integrity events.

- **[pgAudit](https://github.com)**  
  Production-grade PostgreSQL extension providing granular session and object-level SQL audit logging required for financial, government, and ISO/SOC 2 compliance.

- **[Open Policy Agent (OPA)](https://github.com)**  
  CNCF declarative policy-as-code engine used to enforce fine-grained authorization and query security guardrails across database proxies and data access layers.

- **[ProxySQL](https://github.com)**  
  High-performance protocol-aware MySQL/MariaDB proxy featuring SQL firewalling, query blocking rules, TLS termination, and connection multiplexing to protect backend databases.

- **[Mozilla SOPS (Secrets OPerationS)](https://github.com)**  
  Open-source editor and CLI for encrypting structured database configuration files and seed secrets using AWS KMS, GCP KMS, Azure Key Vault, age, and PGP.

- **[Trivy (Aqua Security)](https://github.com)**  
  Comprehensive open-source security scanner for detecting CVEs, unencrypted storage misconfigurations, and hardcoded database credentials in container images and IaC templates.

### Additional Strong Open-Source Options

- **[SQLCipher](https://github.com)** — Open-source extension to SQLite providing transparent 256-bit AES encryption of database files for embedded, edge, and mobile applications.
- **[Percona Server Keyring Plugins](https://github.com)** — Open-source keyring plugins (`keyring_vault`, `keyring_kmip`, `keyring_file`) bringing enterprise TDE to MySQL community deployments.
