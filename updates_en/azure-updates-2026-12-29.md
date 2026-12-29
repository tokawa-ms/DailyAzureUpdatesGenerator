# December 29, 2026 - Azure Updates Summary Report (Details Mode)

**Generated on**: December 29, 2026
**Target period**: Within the last 24 hours
**Processing mode**: Details Mode
**Number of updates**: 2 items

## Update List

### 1. Generally Available: IPv6 support for Application Gateway WAF 

**Published**: December 28, 2026 17:28:27 UTC
**Link**: [Generally Available: IPv6 support for Application Gateway WAF ](https://azure.microsoft.com/updates?id=573861)

**Update ID**: 573861
**Data source**: Azure Updates API

**Categories**: Launched, Networking, Security, Application Gateway, Web Application Firewall, Features

**Summary**:

- What was updated  
IPv6 support for Azure Application Gateway Web Application Firewall (WAF) is now generally available.

- Key changes or new features  
Application Gateway WAF can now inspect and enforce security policies on IPv6 traffic in dual-stack (IPv4/IPv6) Application Gateway v2 deployments. This allows organizations to secure both IPv4 and IPv6 traffic using the same WAF rules and protections.

- Target audience affected  
Developers and IT professionals managing web applications and infrastructure on Azure, especially those planning to adopt or transition to IPv6 or requiring dual-stack support for their applications.

- Important notes  
This update enables seamless IPv6 adoption without compromising security, as WAF policies apply equally to IPv6 traffic. Existing WAF configurations can be extended to cover IPv6 endpoints, simplifying management and compliance. Ensure your Application Gateway is running on v2 and configured for dual-stack to leverage this feature.  
For more details, visit the official Azure update: [link](https://azure.microsoft.com/updates?id=573861)

**Details**:

**Comprehensive Technical Explanation: Azure Update – Generally Available: IPv6 Support for Application Gateway WAF**

**Background and Purpose of the Update**  
The transition to IPv6 is increasingly important as the availability of IPv4 addresses diminishes and organizations expand their networks globally. Azure Application Gateway, a key component for secure and scalable web application delivery, previously supported IPv4 traffic. With this update, IPv6 support is now generally available for the Web Application Firewall (WAF) feature in dual-stack Application Gateway v2 deployments. The purpose of this update is to enable organizations to adopt IPv6 networking while maintaining the same level of security and policy enforcement for web applications.

**Specific Features and Detailed Changes**  
- **IPv6 Traffic Inspection:** The WAF on Application Gateway v2 can now inspect and enforce security policies on incoming and outgoing IPv6 traffic, in addition to IPv4.
- **Dual-Stack Support:** This feature is available for dual-stack deployments, meaning the gateway can handle both IPv4 and IPv6 traffic simultaneously.
- **General Availability:** The feature is now production-ready and supported for all customers using Application Gateway v2.

**Technical Mechanisms and Implementation Methods**  
- **Deployment Configuration:** To utilize IPv6 support, IT professionals must deploy Application Gateway v2 in dual-stack mode, which involves configuring both IPv4 and IPv6 frontend IP addresses.
- **WAF Policy Enforcement:** The WAF engine applies the same inspection rules and security policies to IPv6 traffic as it does for IPv4, ensuring consistent protection across protocols.
- **Traffic Routing:** The Application Gateway routes and processes traffic based on the protocol (IPv4 or IPv6), leveraging Azure’s underlying networking stack to support both address families.

**Use Cases and Application Scenarios**  
- **Global Reach:** Organizations serving clients in regions where IPv6 adoption is high can now secure their web applications without relying solely on IPv4.
- **Compliance and Future-Proofing:** Enterprises needing to comply with regulatory requirements for IPv6 or preparing for future network expansion can confidently adopt dual-stack deployments.
- **Hybrid Environments:** Businesses operating hybrid or multi-cloud environments can ensure consistent security for applications accessed via both IPv4 and IPv6.

**Important Considerations and Limitations**  
- **Dual-Stack Requirement:** IPv6 support is only available in dual-stack Application Gateway v2 deployments; single-stack (IPv6-only or IPv4-only) is not mentioned as supported.
- **Policy Consistency:** IT professionals must ensure that WAF policies are appropriately configured and tested for both IPv4 and IPv6 traffic.
- **Resource Planning:** Additional frontend IP configurations may be required, potentially impacting resource allocation and network design.

**Integration with Related Azure Services**  
- **Azure Networking:** Application Gateway integrates with Azure Virtual Networks, allowing seamless routing of IPv6 traffic within Azure infrastructure.
- **Azure Security:** WAF policies can be managed alongside other Azure security services, such as Azure Firewall and Azure Security Center, to provide comprehensive protection.
- **Monitoring and Logging:** Standard Azure monitoring tools (e.g., Azure Monitor, Log Analytics) can be used to track and analyze IPv6 traffic processed by Application Gateway WAF.

**Summary Sentence**  
IPv6 support for Azure Application Gateway Web Application Firewall (WAF) is now generally available, enabling dual-stack deployments to inspect and enforce security policies on IPv6 traffic with the same protection as IPv4.

---

### 2. Public Preview: One click upgrade to Hyperscale

**Published**: December 28, 2026 16:59:02 UTC
**Link**: [Public Preview: One click upgrade to Hyperscale](https://azure.microsoft.com/updates?id=583246)

**Update ID**: 583246
**Data source**: Azure Updates API

**Categories**: In preview, Databases, Hybrid + multicloud, Azure SQL Database, Feature

**Summary**:

- What was updated  
Azure SQL Database now offers a public preview of a one-click upgrade to Hyperscale directly within SQL Server Management Studio (SSMS).

- Key changes or new features  
The new experience allows users to assess SQL Server databases for Hyperscale readiness and initiate the upgrade process seamlessly from SSMS. This integrated workflow streamlines modernization efforts, enabling direct migration to Azure SQL Database Hyperscale with minimal steps. The assessment tool checks compatibility and provides guidance, reducing manual intervention and potential errors.

- Target audience affected  
This update is relevant for developers and IT professionals managing SQL Server databases, especially those planning to migrate or modernize workloads to Azure SQL Database Hyperscale. Database administrators (DBAs) and cloud architects will benefit from simplified migration and assessment capabilities.

- Important notes if any  
The feature is currently in public preview, so it may not be suitable for production environments. Users should review assessment results carefully and follow best practices for migration. Hyperscale offers advantages such as rapid scaling, high availability, and support for large databases, making it ideal for demanding workloads. For more information, refer to the official Azure update announcement: https://azure.microsoft.com/updates?id=583246

**Details**:

**Azure Update Report: Public Preview – One Click Upgrade to Hyperscale**

**Background and Purpose of the Update**  
This update introduces a streamlined upgrade experience for SQL Server databases to Azure SQL Database Hyperscale directly within SQL Server Management Studio (SSMS). The primary goal is to simplify and accelerate the modernization process by providing an integrated workflow, reducing manual steps and complexity for IT professionals migrating databases to Azure’s Hyperscale architecture.

**Specific Features and Detailed Changes**  
The new feature enables users to assess their existing SQL Server databases for Hyperscale readiness and initiate the upgrade process with a single click from within SSMS. This enhancement integrates assessment tools and upgrade actions into the SSMS interface, eliminating the need to use multiple tools or manual scripts. The workflow is designed to be end-to-end, covering readiness evaluation and migration initiation in a unified experience.

**Technical Mechanisms and Implementation Methods**  
The implementation leverages SSMS’s extensibility to connect with Azure services. Upon selecting a database, SSMS performs an automated assessment to determine compatibility with Hyperscale, checking schema, features, and workload characteristics. If the database is deemed ready, SSMS initiates the upgrade process, which involves provisioning a Hyperscale instance in Azure SQL Database and migrating data and schema. The process is orchestrated through Azure APIs and integrated tooling, ensuring secure and efficient data transfer. All actions are managed from within SSMS, providing a familiar environment for database administrators.

**Use Cases and Application Scenarios**  
This update is particularly valuable for organizations seeking to modernize legacy SQL Server workloads by leveraging Azure SQL Database Hyperscale’s scalability and performance benefits. Typical scenarios include migrating large, mission-critical databases, consolidating on-premises infrastructure, and enabling cloud-native features such as rapid scaling and high availability. The one-click upgrade is suited for IT teams managing database estates who require a fast, reliable path to Azure without extensive manual intervention.

**Important Considerations and Limitations**  
While the feature offers a simplified upgrade path, IT professionals should ensure that their databases are compatible with Hyperscale prior to migration. The assessment tool within SSMS provides readiness checks, but databases with unsupported features or configurations may require remediation. The upgrade process is currently in public preview, which may imply limited support or evolving functionality. Users should review Azure documentation and validate migration outcomes, especially for production workloads. Additionally, network connectivity and permissions between SSMS and Azure must be properly configured to enable seamless operation.

**Integration with Related Azure Services**  
The upgrade workflow is tightly integrated with Azure SQL Database Hyperscale, leveraging Azure’s provisioning and migration APIs. It also aligns with broader Azure modernization tools, such as Azure Database Migration Service, though the one-click experience is focused within SSMS. This integration allows for consistent management and monitoring of migrated databases using Azure’s native tools, supporting ongoing operations and maintenance.

**Summary Sentence**  
The public preview of one-click upgrade to Azure SQL Database Hyperscale in SSMS delivers an integrated, streamlined workflow for assessing and migrating SQL Server databases to Azure, enabling IT professionals to modernize their database infrastructure efficiently and securely.

---


*This report was automatically generated - 2026-12-29 03:02:00 UTC*