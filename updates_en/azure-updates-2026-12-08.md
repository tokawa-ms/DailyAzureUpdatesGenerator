# December 08, 2026 - Azure Updates Summary Report (Details Mode)

**Generated on**: December 08, 2026
**Target period**: Within the last 24 hours
**Processing mode**: Details Mode
**Number of updates**: 3 items

## Update List

### 1. Generally Available: Post-quantum TLS key exchange for Azure App Service and Azure Functions

**Published**: December 07, 2026 18:20:41 UTC
**Link**: [Generally Available: Post-quantum TLS key exchange for Azure App Service and Azure Functions](https://azure.microsoft.com/updates?id=582748)

**Update ID**: 582748
**Data source**: Azure Updates API

**Categories**: Launched, Compute, Mobile, Web, Containers, Internet of Things, App Service, Azure Functions, Feature, Post Quantum Crypto

**Summary**:

**What was updated:**  
Azure App Service and Azure Functions now support post-quantum TLS key exchange, generally available in public Azure.

**Key changes or new features:**  
- TLS 1.3 connections to Azure App Service and Azure Functions will automatically negotiate a hybrid key exchange: X25519MLKEM768.
- This hybrid approach combines the classical X25519 algorithm with the post-quantum ML-KEM-768 algorithm, enhancing security against both classical and quantum attacks.
- No manual configuration is required for compatible clients; negotiation happens transparently.

**Target audience affected:**  
- Developers deploying web apps or serverless functions on Azure App Service and Azure Functions.
- IT professionals managing security and compliance for Azure-hosted applications.

**Important notes:**  
- Only TLS 1.3 clients that support the hybrid X25519MLKEM768 key exchange will benefit from post-quantum protection.
- This update is part of Azure’s ongoing commitment to quantum-safe cryptography, helping organizations future-proof their applications against emerging threats.
- Ensure client libraries and tools are updated to support TLS 1.3 and the new hybrid key exchange for maximum security benefits.

[Read more](https://azure.microsoft.com/updates?id=582748)

**Details**:

**Azure Update Report: Post-quantum TLS Key Exchange for Azure App Service and Azure Functions**

**Background and Purpose of the Update**  
The update introduces post-quantum TLS protection for Azure App Service and Azure Functions in public Azure. The primary purpose is to enhance security against potential threats posed by quantum computers, which may eventually compromise classical cryptographic algorithms. By adopting post-quantum cryptography, Azure aims to future-proof its services and protect customer data from advanced cryptographic attacks.

**Specific Features and Detailed Changes**  
This update enables a hybrid key exchange mechanism for TLS 1.3 connections. Compatible clients will automatically negotiate the hybrid X25519MLKEM768 key exchange. This mechanism combines the classical X25519 elliptic curve Diffie-Hellman (ECDH) algorithm with the post-quantum ML-KEM-768 algorithm. The hybrid approach ensures backward compatibility while providing additional security against quantum attacks. The rollout is currently for public Azure environments, specifically for Azure App Service and Azure Functions.

**Technical Mechanisms and Implementation Methods**  
- **TLS 1.3 Negotiation:** When a compatible client connects to Azure App Service or Azure Functions, the TLS handshake will attempt to negotiate the hybrid X25519MLKEM768 key exchange.
- **Hybrid Key Exchange:** The hybrid scheme combines X25519 (classical ECDH) and ML-KEM-768 (a post-quantum algorithm based on lattice cryptography). Both keys are generated and exchanged, and the resulting session key is derived from both components. This ensures that even if one algorithm is compromised, the session remains secure if the other remains robust.
- **Automatic Negotiation:** No manual configuration is required for clients that support the hybrid key exchange. The negotiation is transparent and automatic, simplifying adoption for end users and developers.

**Use Cases and Application Scenarios**  
- **Web Applications:** Any web application hosted on Azure App Service benefits from enhanced TLS protection, especially those handling sensitive data or requiring compliance with future security standards.
- **Serverless Workloads:** Azure Functions, often used for event-driven and microservice architectures, gain improved security for API endpoints and function triggers.
- **Regulated Industries:** Organizations in finance, healthcare, and government sectors can leverage this update to meet emerging regulatory requirements for post-quantum cryptography.

**Important Considerations and Limitations**  
- **Client Compatibility:** Only TLS 1.3 clients that support the hybrid X25519MLKEM768 key exchange will benefit from post-quantum protection. Legacy clients or those using older TLS versions will not utilize the hybrid scheme.
- **Scope:** The update is currently available for public Azure environments and limited to Azure App Service and Azure Functions.
- **Performance:** While not explicitly stated, hybrid key exchanges may introduce additional computational overhead compared to classical schemes.

**Integration with Related Azure Services**  
- **Azure App Service and Azure Functions:** The update is natively integrated, requiring no additional configuration for supported clients.
- **Security Ecosystem:** This enhancement complements Azure’s broader security offerings, such as Azure Key Vault and Azure Security Center, by providing advanced cryptographic protection at the transport layer.

**Summary Sentence**  
Azure App Service and Azure Functions now support post-quantum TLS protection with hybrid X25519MLKEM768 key exchange for compatible TLS 1.3 clients, providing enhanced security against quantum threats through automatic negotiation in public Azure environments.

---

### 2. Public Preview: Submit Databricks support cases directly from Azure Databricks workspaces

**Published**: December 07, 2026 17:34:29 UTC
**Link**: [Public Preview: Submit Databricks support cases directly from Azure Databricks workspaces](https://azure.microsoft.com/updates?id=582502)

**Update ID**: 582502
**Data source**: Azure Updates API

**Categories**: In preview, AI + machine learning, Analytics, Azure Databricks, Feature

**Summary**:

- What was updated  
Azure Databricks now allows users to submit Databricks support cases directly from within their Azure Databricks workspace.

- Key changes or new features  
A new “Get support” form is available in the Azure Databricks workspace, enabling customers to open support cases with Databricks without leaving the workspace. This streamlines the support process and improves accessibility for troubleshooting and issue resolution.

- Target audience affected  
This update is relevant to developers, data engineers, and IT professionals who use Azure Databricks and require technical support for their Databricks environments.

- Important notes  
The feature is currently in Public Preview and is only available in global Azure public regions. Customers must meet specific prerequisites to use this functionality. It is not yet available in other Azure regions or for all customers. For full details and eligibility, refer to the official Azure Update link.

**Details**:

**Azure Update Technical Report**

**Title:** Public Preview: Submit Databricks support cases directly from Azure Databricks workspaces  
**Link:** [Azure Update](https://azure.microsoft.com/updates?id=582502)

---

**Background and Purpose of the Update**  
Azure Databricks is a collaborative analytics platform built on Apache Spark, widely used for big data processing and machine learning workloads. Traditionally, submitting support cases for Databricks required navigating away from the workspace to external portals or interfaces. The purpose of this update is to streamline the support process by allowing eligible customers to submit Databricks support cases directly from within their Azure Databricks workspace, thereby improving operational efficiency and reducing friction in issue resolution.

**Specific Features and Detailed Changes**  
This update introduces a new feature in Public Preview that enables users to open Databricks support cases directly from the Azure Databricks workspace interface. The submission is facilitated via the "Get support" form, which is now accessible within the workspace UI. This eliminates the need to switch contexts or use external support channels, providing a more integrated and seamless experience for users requiring technical assistance.

**Technical Mechanisms and Implementation Methods**  
The implementation leverages the Azure Databricks workspace’s built-in UI components to expose the "Get support" form. When a user initiates a support request, the form captures relevant information and submits it directly to Databricks support systems. The mechanism ensures that support cases are linked to the specific workspace context, potentially including metadata such as workspace ID, region, and user information, thereby facilitating more accurate and efficient troubleshooting by support engineers.

**Use Cases and Application Scenarios**  
- **Operational Incident Response:** Data engineers and administrators encountering issues with clusters, jobs, or notebooks can quickly submit support cases without leaving their workspace, accelerating response times.
- **Platform Troubleshooting:** When facing errors related to workspace configuration, authentication, or integration with other Azure services, users can provide contextual information directly from the workspace.
- **User Experience Enhancement:** The feature is particularly beneficial for teams with high operational workloads, as it reduces the steps required to engage with Databricks support.

**Important Considerations and Limitations**  
- **Prerequisites:** Only customers who meet specific prerequisites can access this feature. The exact prerequisites are not detailed in the update, so users must verify eligibility before attempting to use the new support submission method.
- **Availability:** The feature is currently in Public Preview and is only available in global Azure public regions. It is not accessible in sovereign or government cloud regions.
- **Preview Limitations:** As a Public Preview feature, it may be subject to changes, limited support, or incomplete integration with all workspace functionalities. Users should exercise caution and monitor for updates regarding general availability.

**Integration with Related Azure Services**  
The new support submission feature is tightly integrated with the Azure Databricks workspace. It complements existing Azure support mechanisms by providing a Databricks-specific channel directly within the workspace environment. While the update does not specify integration with other Azure services, it is designed to fit within the broader Azure ecosystem, ensuring that support cases are contextualized within the Azure Databricks environment.

---

**Summary Sentence:**  
Eligible customers can now submit Databricks support cases directly from their Azure Databricks workspace using the integrated Get support form, available in global Azure public regions as a Public Preview feature.

---

### 3. Generally Available: Terraform support for Azure HorizonDB 

**Published**: December 07, 2026 16:52:26 UTC
**Link**: [Generally Available: Terraform support for Azure HorizonDB ](https://azure.microsoft.com/updates?id=578291)

**Update ID**: 578291
**Data source**: Azure Updates API

**Categories**: Launched, Databases, Azure HorizonDB, Microsoft Ignite, Feature

**Summary**:

- What was updated  
Azure HorizonDB now has native support in the Azure Provider for Terraform, and this feature is generally available.

- Key changes or new features  
Developers and IT professionals can now use Terraform to provision and manage Azure HorizonDB resources through declarative infrastructure-as-code workflows. This includes the ability to define supported HorizonDB resources directly within Terraform configurations, enabling automated deployment, management, and scaling of HorizonDB instances.

- Target audience affected  
This update is relevant for DevOps engineers, cloud architects, developers, and IT professionals who use Terraform for Azure infrastructure management and are working with HorizonDB.

- Important notes  
Native Terraform support streamlines HorizonDB resource management, improving automation, repeatability, and integration with CI/CD pipelines. Users should review the Azure Provider documentation for details on supported HorizonDB resource types and configuration options. This update enhances infrastructure-as-code capabilities for Azure HorizonDB, making it easier to adopt best practices for cloud resource management.

**Details**:

**Azure Update Report: Terraform Support for Azure HorizonDB (Generally Available)**

**Background and Purpose of the Update**  
Azure HorizonDB is a managed database service within the Azure ecosystem. The update introduces native support for Azure HorizonDB in the Azure Provider for Terraform. The primary purpose is to enable IT professionals and DevOps teams to provision and manage HorizonDB resources using declarative infrastructure-as-code (IaC) workflows, thereby improving automation, repeatability, and consistency in resource management.

**Specific Features and Detailed Changes**  
With this update, the Azure Provider for Terraform now includes resource definitions for Azure HorizonDB. Users can define supported HorizonDB resources directly in Terraform configuration files (.tf), enabling automated creation, modification, and deletion of HorizonDB instances and related components. The update provides resource blocks, attributes, and parameters specific to HorizonDB, allowing granular control over its configuration and lifecycle management within Terraform scripts.

**Technical Mechanisms and Implementation Methods**  
Terraform operates by using providers that interface with cloud APIs. The Azure Provider for Terraform has been extended to recognize and interact with HorizonDB endpoints. When a Terraform plan is executed, the provider translates the declarative resource definitions into API calls to Azure, provisioning HorizonDB resources as specified. The implementation leverages Terraform’s state management to track resource changes and ensure idempotency, allowing for safe updates and rollbacks.

**Use Cases and Application Scenarios**  
This update is particularly valuable for organizations adopting DevOps practices and seeking to manage Azure HorizonDB resources as part of their CI/CD pipelines. Typical scenarios include:
- Automated deployment of HorizonDB instances for development, testing, or production environments.
- Version-controlled infrastructure definitions for HorizonDB, enabling reproducible environments.
- Integration of HorizonDB provisioning into broader Terraform-based Azure infrastructure workflows, such as virtual networks, compute, and security resources.

**Important Considerations and Limitations**  
IT professionals should ensure that they are using the latest version of the Azure Provider for Terraform to access HorizonDB support. Only supported HorizonDB resource types and attributes can be managed; unsupported features must be handled outside Terraform. Proper permissions are required for Terraform to interact with HorizonDB APIs. Users should review the official documentation for resource-specific limitations, such as quota constraints, regional availability, and required configuration parameters.

**Integration with Related Azure Services**  
Terraform’s support for HorizonDB enables seamless integration with other Azure services managed via Terraform. For example, HorizonDB instances can be provisioned alongside Azure networking, security, and monitoring resources within a single Terraform workflow. This facilitates end-to-end infrastructure automation and ensures that HorizonDB resources are consistently configured in relation to other Azure components.

**Summary Sentence**  
Azure HorizonDB is now natively supported in the Azure Provider for Terraform, allowing IT professionals to provision and manage HorizonDB resources through declarative infrastructure-as-code workflows for enhanced automation and integration within Azure environments.

---


*This report was automatically generated - 2026-12-08 03:02:24 UTC*