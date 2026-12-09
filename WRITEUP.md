# Write-up

### Analyze, choose, and justify the appropriate resource option for deploying the app.

Option 1: Azure Virtual Machine (VM)

Advantages
- Provides full access to the virtual machine, allowing complete control over the operating system and installed software.
- Supports both Linux and Windows operating systems.
- Offers flexible VM sizes with different CPU, memory, RAM, and storage options.
- Supports custom VM images.
- Multiple VMs can be grouped to provide high availability, reliability, and redundancy.
- Suitable for applications that require full infrastructure control or custom software.

Limitations
- More expensive than Azure App Service.
- The customer is responsible for configuring, updating, maintaining, securing, and scaling the virtual machines.
- Requires more administrative effort and ongoing maintenance.

Option 2: Azure App Service

Advantages
- Platform as a Service (PaaS) for hosting web applications, REST APIs, and mobile backends.
- Supports continuous deployment from GitHub and Azure DevOps.
- Supports vertical scaling (CPU and RAM) and horizontal scaling (multiple application instances).
- Azure manages the operating system, security updates, and infrastructure.
- Simplifies deployment and reduces operational overhead.
- Well suited for web applications developed with frameworks such as Flask.

Limitations
- Limited access to the underlying operating system.
- Cannot install arbitrary software on the host server.
- You pay for the selected App Service Plan even if the application is not actively running.
- Hardware resources depend on the selected App Service Plan (for example, some plans support up to four CPU cores per instance).

Recommendation

Azure App Service is the most appropriate solution for deploying the CMS application.

Justification

The CMS is a Flask web application that integrates with Azure SQL Database, Azure Blob Storage, and Microsoft Entra ID. Since it is a standard web application, it does not require full control over the operating system or custom server software.

Azure App Service provides built-in integration with GitHub for continuous deployment, supports automatic scaling, and reduces operational overhead because Azure manages the infrastructure, operating system, and security updates. These features allow developers to focus on the application rather than server administration.

Although Azure Virtual Machines offer greater flexibility and complete control of the environment, they require significantly more maintenance and administration. For this CMS project, those additional capabilities are unnecessary.

Therefore, Azure App Service is the preferred deployment option because it offers a simpler deployment workflow, easier scalability, lower operational complexity, and seamless integration with other Azure services used by the application.

### Assess app changes that would change your decision.

Changes that would make Azure Virtual Machine the preferred choice
- The application requires full control over the operating system.
- The application depends on custom software, libraries, or drivers that cannot be installed in Azure App Service.
- The application needs direct access to the underlying operating system for monitoring, troubleshooting, or performance tuning.
- The application requires specialized security or compliance configurations that are not supported by Azure App Service.
- The organization has the resources to manage server administration, including operating system updates, security patches, backups, and scaling.
