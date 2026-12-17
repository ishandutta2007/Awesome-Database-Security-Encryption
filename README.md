<p align="center">
  <img src="assets/banner.svg" alt="Awesome Database Security &amp; Encryption Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🔐 Awesome Database Security & Encryption

## 🛡️ Top Database Security & Encryption Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Transparent Data Encryption (TDE), Client-Side Field-Level Encryption (CSFLE), Zero-Trust Access Proxies, Identity & Secrets Management & Runtime Database Protection*  

**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Database Security & Encryption**. These tools safeguard sensitive data across its entire lifecycle—at rest, in transit, and in use—through Transparent Data Encryption (TDE), Client-Side Field-Level Encryption (CSFLE), Queryable Encryption, Hardware Security Modules (HSM), zero-trust identity-aware database proxies, dynamic ephemeral credentials, SQL firewalling, and Cloud-Native Application Protection Platforms (CNAPP) across relational, NoSQL, and cloud-native databases.

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, cryptographic database proxies, TDE extensions, open KMS/secrets engines, mTLS certificate authorities, and zero-trust identity gateways — ideal for security engineers, DBAs, cryptographers, and platform architects.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#saashosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#-disclaimer)

## 📊 Sector Overview & Market Dynamics

The global **database security and encryption market** is estimated at **$10B–$12B+ in 2026**, driven by strict regulatory mandates (GDPR, HIPAA, PCI-DSS, SOC 2), cloud-native data sprawl, and zero-trust adoption. The sector is **moderately fragmented**: hyperscale cybersecurity and cloud platforms (e.g., Palo Alto Networks, Google/Wiz, Thales) compete alongside specialized, best-of-breed point solutions for privileged database access, secrets management, and field-level encryption rather than a single winner-take-all vendor.

## SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Palo Alto Networks Prisma Cloud](https://paloaltonetworks.com)** | Comprehensive CNAPP platform securing cloud databases through posture management (CSPM), data security posture management (DSPM), workload protection, and identity security. | Starts at ~\,000–\,000+/year (Business Edition baseline) | **30-day free trial** (full CNAPP/CSPM evaluation via AWS Marketplace or sales PoC) | ~\+ market cap (~\.5B–\.5B annual revenue) |
| **[Thales CipherTrust Transparent Encryption (formerly Vormetric)](https://thalesgroup.com)** | Enterprise data-at-rest encryption, privileged user access control, and centralized KMIP key management platform protecting structured databases across on-premises and multi-cloud environments. | Starts at €165/month (via Data Protection on Demand cloud tier) | **30-day free trial** (DPoD) / **90-day trial** (CipherTrust Manager) + free-forever Community Edition | ~\ market cap (~\–\ annual revenue) |
| **[Okta Workforce & Customer Identity Cloud](https://okta.com)** | Cloud identity and access management (IAM) platform providing SSO, MFA, OIDC/OAuth token federation, and automated lifecycle governance for database access proxies and cloud data platforms. | Starts at \/user/month (Starter plan, \,500 annual minimum) | **30-day free trial** (full Workforce Identity SSO/MFA evaluation) | ~\.7B market cap (~\.9B–\.2B annual revenue) |
| **[Wiz (Cloud Security & DSPM)](https://wiz.io)** | Agentless Cloud-Native Application Protection Platform (CNAPP) and Data Security Posture Management (DSPM) solution identifying unencrypted databases, exposed PII, and toxic attack paths. | Starts at ~\,000+/year (asset-based SaaS subscription) | **Free Risk Assessment / PoC trial** (agentless API scan across AWS, Azure, GCP, or OCI) | \ acquisition by Google (>\ ARR) |
| **[MongoDB Enterprise Advanced Security & Atlas Encryption](https://mongodb.com)** | Comprehensive database security suite offering Client-Side Field-Level Encryption (CSFLE), Queryable Encryption, KMIP/cloud KMS-backed encryption at rest, LDAP/Kerberos/OIDC authentication, and granular auditing. | Starts at \.011/hour (Flex) or ~\/month (dedicated cluster) | **Free forever (M0):** 512 MB storage, shared vCPU/RAM, ~100 ops/sec, 1 cluster/project | ~\–\ market cap (~\.5B–\.9B annual revenue) |
| **[HCP Vault (HashiCorp Cloud Platform)](https://hashicorp.com)** | Managed enterprise secrets management and Encryption-as-a-Service platform providing dynamic short-lived database credentials, Transit encryption, and centralized key lifecycle management. | Starts at \.62/hour (~\–\/month Dev tier); Production from \.58/hour + \/client/month | **\ introductory trial credit** for new HCP sign-ups (Dev tier capped at 25 clients) | \.4B acquisition by IBM (~\ annual revenue) |
| **[Imperva Data Security Fabric](https://imperva.com)** | Enterprise Database Activity Monitoring (DAM) and data protection suite providing real-time query auditing, SQL injection blocking, behavioral anomaly detection, and compliance reporting. | Enterprise quote-based (typically ~\,000+/year depending on monitored data stores) | **Guided PoC / Live Demo** (no self-serve trial; scoped enterprise sandbox evaluation) | \.6B acquisition by Thales (~\ annual revenue) |
| **[Teleport (Enterprise / Cloud)](https://goteleport.com)** | Identity-native infrastructure access platform replacing static database passwords with short-lived X.509 certificates, RBAC, and complete SQL/NoSQL session recording. | Starts at ~\–\/resource/month (Enterprise minimums ~\,000/year) | **Free trial** (Cloud-hosted evaluation) + free Community Edition (with commercial usage caps) | \.1B valuation (~\–\+ ARR) |
| **[StrongDM](https://strongdm.com)** | Zero-trust privileged access management (PAM) platform centralizing SSO-backed authentication, fine-grained authorization, credential brokering, and full query/session replay across relational and NoSQL databases. | Starts at ~\/user/month (typically 10–20 user minimum) | **14-day free trial** (or guided enterprise PoC) | \ valuation (acquired by Delinea; ~\–\ est. revenue) |
| **[Cyral](https://cyral.com)** | Stateless, cloud-native database security control plane delivering identity-aware access policies, real-time SQL query monitoring, dynamic data masking, and threat protection without modifying databases or apps. | Starts at ~\/identity/month (tier-based/consumption model) | **Free trial / guided PoC** (sidecar deployment evaluation; now part of Varonis DAM) | \.1M total funding (acquired by Varonis; ~\–\ est. revenue) |

## 🔓 Open-Source GitHub Projects

- **[Trivy (Aqua Security)](https://github.com/aquasecurity/trivy)** [![GitHub Repo stars](https://img.shields.io/github/stars/aquasecurity/trivy?style=social&color=white)](https://github.com/aquasecurity/trivy/stargazers)  
  Comprehensive open-source security scanner for detecting CVEs, unencrypted storage misconfigurations, and hardcoded database credentials in container images and IaC templates.

- **[Keycloak](https://github.com/keycloak/keycloak)** [![GitHub Repo stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers)  
  Flagship open-source Identity and Access Management (IAM) server supporting OIDC, OAuth 2.0, SAML, and LDAP federation to enforce SSO and MFA in front of database proxies and workspaces.

- **[HashiCorp Vault](https://github.com/hashicorp/vault)** [![GitHub Repo stars](https://img.shields.io/github/stars/hashicorp/vault?style=social&color=white)](https://github.com/hashicorp/vault/stargazers)  
  Industry-standard open-source secrets management and encryption engine providing dynamic ephemeral database credentials, Transit Encryption-as-a-Service, and PKI.

- **[Infisical](https://github.com/Infisical/infisical)** [![GitHub Repo stars](https://img.shields.io/github/stars/Infisical/infisical?style=social&color=white)](https://github.com/Infisical/infisical/stargazers)  
  Open-source secrets management and KMS platform providing dynamic database lease generation, automated secret rotation, and Git leak prevention.

- **[age (File Encryption)](https://github.com/FiloSottile/age)** [![GitHub Repo stars](https://img.shields.io/github/stars/FiloSottile/age?style=social&color=white)](https://github.com/FiloSottile/age/stargazers)  
  Simple, modern, and secure open-source file encryption tool and library with small explicit keys, no config options, and native integration with SOPS for database backups and secrets.

- **[Mozilla SOPS (Secrets OPerationS)](https://github.com/getsops/sops)** [![GitHub Repo stars](https://img.shields.io/github/stars/getsops/sops?style=social&color=white)](https://github.com/getsops/sops/stargazers)  
  Open-source editor and CLI for encrypting structured database configuration files and seed secrets using AWS KMS, GCP KMS, Azure Key Vault, age, and PGP.

- **[pgcrypto (PostgreSQL)](https://github.com/postgres/postgres)** [![GitHub Repo stars](https://img.shields.io/github/stars/postgres/postgres?style=social&color=white)](https://github.com/postgres/postgres/stargazers)  
  Core built-in PostgreSQL cryptographic extension offering symmetric/asymmetric column-level encryption, PGP functions, and secure password hashing directly inside SQL statements.

- **[Teleport (Community Edition)](https://github.com/gravitational/teleport)** [![GitHub Repo stars](https://img.shields.io/github/stars/gravitational/teleport?style=social&color=white)](https://github.com/gravitational/teleport/stargazers)  
  Open-source identity-aware zero-trust access proxy supporting PostgreSQL, MySQL, MongoDB, CockroachDB, and Redis with short-lived certificates and full query audit trails.

- **[Wazuh](https://github.com/wazuh/wazuh)** [![GitHub Repo stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers)  
  Unified open-source XDR and SIEM security platform ingesting, correlating, and alerting on PostgreSQL, MySQL, MongoDB, and Oracle audit logs and integrity events.

- **[Prowler](https://github.com/prowler-cloud/prowler)** [![GitHub Repo stars](https://img.shields.io/github/stars/prowler-cloud/prowler?style=social&color=white)](https://github.com/prowler-cloud/prowler/stargazers)  
  Open-source cloud security posture management (CSPM/DSPM) platform executing hundreds of automated encryption, network exposure, and compliance checks across AWS RDS, DynamoDB, Azure SQL, and Cloud SQL.

- **[cert-manager](https://github.com/cert-manager/cert-manager)** [![GitHub Repo stars](https://img.shields.io/github/stars/cert-manager/cert-manager?style=social&color=white)](https://github.com/cert-manager/cert-manager/stargazers)  
  Cloud-native Kubernetes controller automating the issuance, renewal, and rotation of TLS certificates for encrypting database connections in transit.

- **[Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa)** [![GitHub Repo stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers)  
  CNCF declarative policy-as-code engine used to enforce fine-grained authorization and query security guardrails across database proxies and data access layers.

- **[Falco](https://github.com/falcosecurity/falco)** [![GitHub Repo stars](https://img.shields.io/github/stars/falcosecurity/falco?style=social&color=white)](https://github.com/falcosecurity/falco/stargazers)  
  CNCF cloud-native runtime security engine powered by eBPF that detects anomalous shell executions, unauthorized file reads, and suspicious network activity inside database containers.

- **[OpenBao](https://github.com/openbao/openbao)** [![GitHub Repo stars](https://img.shields.io/github/stars/openbao/openbao?style=social&color=white)](https://github.com/openbao/openbao/stargazers)  
  Linux Foundation-backed open-source fork of HashiCorp Vault offering dynamic ephemeral database credential generation, Encryption-as-a-Service (Transit engine), and KMIP/KMS capabilities.

- **[SQLCipher](https://github.com/sqlcipher/sqlcipher)** [![GitHub Repo stars](https://img.shields.io/github/stars/sqlcipher/sqlcipher?style=social&color=white)](https://github.com/sqlcipher/sqlcipher/stargazers)  
  Open-source extension to SQLite providing transparent 256-bit AES encryption of database files for embedded, edge, and mobile applications.

- **[External Secrets Operator](https://github.com/external-secrets/external-secrets)** [![GitHub Repo stars](https://img.shields.io/github/stars/external-secrets/external-secrets?style=social&color=white)](https://github.com/external-secrets/external-secrets/stargazers)  
  Kubernetes operator that integrates external secret management systems (Vault, AWS Secrets Manager, GCP Secret Manager) to securely sync database credentials into clusters.

- **[ProxySQL](https://github.com/sysown/proxysql)** [![GitHub Repo stars](https://img.shields.io/github/stars/sysown/proxysql?style=social&color=white)](https://github.com/sysown/proxysql/stargazers)  
  High-performance protocol-aware MySQL/MariaDB proxy featuring SQL firewalling, query blocking rules, TLS termination, and connection multiplexing to protect backend databases.

- **[Boundary (HashiCorp)](https://github.com/hashicorp/boundary)** [![GitHub Repo stars](https://img.shields.io/github/stars/hashicorp/boundary?style=social&color=white)](https://github.com/hashicorp/boundary/stargazers)  
  Open-source identity-based access controller providing audited, just-in-time sessions to private databases without exposing static passwords or network ports.

- **[SPIFFE & SPIRE](https://github.com/spiffe/spire)** [![GitHub Repo stars](https://img.shields.io/github/stars/spiffe/spire?style=social&color=white)](https://github.com/spiffe/spire/stargazers)  
  CNCF open-source workload identity and short-lived X.509 certificate authority framework enabling automated mutual TLS (mTLS) encryption in transit between microservices and databases.

- **[pgAudit](https://github.com/pgaudit/pgaudit)** [![GitHub Repo stars](https://img.shields.io/github/stars/pgaudit/pgaudit?style=social&color=white)](https://github.com/pgaudit/pgaudit/stargazers)  
  Production-grade PostgreSQL extension providing granular session and object-level SQL audit logging required for financial, government, and ISO/SOC 2 compliance.

- **[Acra (Cossack Labs)](https://github.com/cossacklabs/acra)** [![GitHub Repo stars](https://img.shields.io/github/stars/cossacklabs/acra?style=social&color=white)](https://github.com/cossacklabs/acra/stargazers)  
  Open-source database security suite and cryptographic proxy providing transparent field-level encryption, searchable encryption, active SQL firewalling, and intrusion detection for PostgreSQL and MySQL.

- **[Percona Server Keyring Plugins](https://github.com/percona/percona-server)** [![GitHub Repo stars](https://img.shields.io/github/stars/percona/percona-server?style=social&color=white)](https://github.com/percona/percona-server/stargazers)  
  Open-source keyring plugins (`keyring_vault`, `keyring_kmip`, `keyring_file`) bringing enterprise Transparent Data Encryption (TDE) to MySQL community deployments.

- **[Apache Ranger](https://github.com/apache/ranger)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/ranger?style=social&color=white)](https://github.com/apache/ranger/stargazers)  
  Open-source framework to enable, monitor, and manage comprehensive data security, fine-grained access control, and auditing across Hadoop, Hive, Trino, and big data stores.

- **[Cosmian KMS](https://github.com/Cosmian/kms)** [![GitHub Repo stars](https://img.shields.io/github/stars/Cosmian/kms?style=social&color=white)](https://github.com/Cosmian/kms/stargazers)  
  High-performance open-source Key Management Server written in Rust supporting KMIP 2.1, post-quantum cryptography, PKCS#11, and database Transparent Data Encryption (TDE) integrations.

- **[Google Tink](https://github.com/tink-crypto/tink-go)** [![GitHub Repo stars](https://img.shields.io/github/stars/tink-crypto/tink-go?style=social&color=white)](https://github.com/tink-crypto/tink-go/stargazers)  
  Multi-language open-source cryptographic library built by Google security engineers providing misuse-resistant APIs for AEAD encryption, deterministic encryption, and KMS envelope wrapping.

- **[pg_tde (Percona Transparent Data Encryption)](https://github.com/percona/pg_tde)** [![GitHub Repo stars](https://img.shields.io/github/stars/percona/pg_tde?style=social&color=white)](https://github.com/percona/pg_tde/stargazers)  
  Open-source Transparent Data Encryption (TDE) extension for PostgreSQL that encrypts database tables and WAL files at rest with external KMS integration (OpenBao, Vault, KMIP).

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Database-Security-Encryption&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Database-Security-Encryption&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Database Security & Encryption**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository to help others discover it
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your security, DevOps, and DBA teams

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**


