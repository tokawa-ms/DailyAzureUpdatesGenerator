# December 03, 2026 - Azure Updates Summary Report (Details Mode)

**Generated on**: December 03, 2026
**Target period**: Within the last 24 hours
**Processing mode**: Details Mode
**Number of updates**: 1 items

## Update List

### 1. Public Preview: Shared capacity in Azure Virtual Network routing appliance 

**Published**: December 02, 2026 17:19:07 UTC
**Link**: [Public Preview: Shared capacity in Azure Virtual Network routing appliance ](https://azure.microsoft.com/updates?id=582395)

**Update ID**: 582395
**Data source**: Azure Updates API

**Categories**: In preview, Networking, Virtual Network, Features

**Summary**:

- What was updated  
Azure Virtual Network routing appliance now supports "shared capacity," available in public preview.

- Key changes or new features  
Customers can now provision a shared pool of network bandwidth for routing appliances within the same Azure region, rather than reserving dedicated bandwidth for each appliance. This allows multiple routing appliances to utilize a common bandwidth allocation, improving flexibility and potentially reducing costs. Shared capacity can be managed and adjusted as network needs change.

- Target audience affected  
This update is relevant for network architects, cloud infrastructure engineers, IT administrators, and developers managing Azure Virtual Networks and routing appliances, especially those deploying network virtual appliances (NVAs) for traffic management, security, or connectivity.

- Important notes if any  
Shared capacity is currently in public preview and only available in select Azure regions. Customers should review regional availability and consider testing in non-production environments. This feature can help optimize bandwidth usage and simplify management for environments with multiple routing appliances. For more details and limitations, refer to the official [Azure Update](https://azure.microsoft.com/updates?id=582395).

**Details**:

**Azure Update Report: Public Preview - Shared Capacity in Azure Virtual Network Routing Appliance**

**Background and Purpose of the Update**  
Traditionally, Azure Virtual Network routing appliances required dedicated bandwidth reservations for each appliance instance within a region. This model often led to inefficient utilization of network resources, especially in environments with multiple routing appliances that did not consistently require their maximum allocated bandwidth. The purpose of this update is to optimize bandwidth allocation and utilization by allowing customers to share provisioned network bandwidth across multiple routing appliances within the same Azure region.

**Specific Features and Detailed Changes**  
The introduction of shared capacity for Azure Virtual Network routing appliances enables customers to provision a single pool of network bandwidth that can be dynamically utilized by multiple routing appliances. Instead of assigning a fixed bandwidth quota to each appliance, the shared capacity model allows appliances to draw from a common bandwidth pool, improving flexibility and reducing over-provisioning. This feature is now available in public preview and can be configured for routing appliances deployed within the same Azure region.

**Technical Mechanisms and Implementation Methods**  
The shared capacity mechanism is implemented at the Azure Virtual Network routing appliance layer. When configuring routing appliances, customers can now select a shared capacity option, specifying a total bandwidth pool for the region. Azure manages the distribution of bandwidth among the appliances, ensuring that aggregate usage does not exceed the provisioned pool. This is achieved through Azure’s network resource management and monitoring capabilities, which dynamically allocate bandwidth based on appliance demand and usage patterns. The shared capacity is enforced at the regional level, and appliances are monitored to prevent exceeding the total provisioned bandwidth.

**Use Cases and Application Scenarios**  
- **Enterprise Network Architectures:** Organizations with multiple routing appliances (such as firewalls, VPN gateways, or custom NVA solutions) in a region can optimize bandwidth allocation, reducing costs and improving resource utilization.
- **Dynamic Workloads:** Environments with fluctuating network traffic across appliances benefit from the flexibility of shared bandwidth, ensuring that appliances can scale usage as needed without manual reconfiguration.
- **Multi-Tenant Solutions:** Managed service providers hosting multiple customer routing appliances in a single region can simplify bandwidth management and improve efficiency.

**Important Considerations and Limitations**  
- The shared capacity feature is currently in public preview, which means it is not recommended for production workloads until general availability.
- Shared capacity is limited to routing appliances within the same Azure region; cross-region bandwidth sharing is not supported.
- Customers must monitor aggregate bandwidth usage to ensure that appliances do not collectively exceed the provisioned pool, which could result in throttling or degraded performance.
- Existing routing appliances with dedicated bandwidth reservations may require reconfiguration to utilize shared capacity.

**Integration with Related Azure Services**  
Shared capacity for routing appliances integrates seamlessly with Azure Virtual Network and its routing appliance ecosystem. It leverages Azure’s network management and monitoring tools for bandwidth allocation and usage tracking. Customers can use Azure Monitor and Network Watcher to observe bandwidth utilization and appliance performance. The feature is compatible with Azure’s standard routing appliance deployment models and can be combined with other network services, such as Azure Firewall, VPN Gateway, and custom network virtual appliances.

**Summary Sentence**  
Shared capacity for Azure Virtual Network routing appliances, now in public preview, enables customers to share provisioned network bandwidth across multiple appliances within the same region, offering improved flexibility, resource utilization, and simplified bandwidth management.

---


*This report was automatically generated - 2026-12-03 03:01:20 UTC*