# Architecting Cloud Native .NET applications for Azure (v 0.2)
 
**NOTE: Where do we talk about Azure Container Registry and Microsoft Container Registry (MCR)**

## I.	Introduction to Cloud Native Applications (16 pages)
### A.	Defining cloud native (10 pages max)

1.	Thinking in terms of the cloud
1.	Thinking in terms of microservices
1.	Thinking in terms of containers
1.	Thinking in terms of cloud-hosted services
1.	Thinking in terms of modern system design
*       (Brief coverage of 12-Factor Application principles)
*       (Cover needs that cloud native addresses: resiliency, scalability, HR)       
1.	Thinking in terms of Automation
*       (Emphasis on integrating GitHub for SCM and Azure DevOps for CI/CD)

*Note: Mention The CNCF (Cloud Native Computing Foundation) (1 page)*

### B.	Candidate apps for Cloud Native (2 pages)

### C.	The Azure Cloud Native Development Stack (3 pages)
*These should link out to resources to get more info - this should just be a map not details*
1.	Choosing an OS
2.	.NET Core Platform
3.	Tooling: IDE vs. Editor
4.	Source control in GitHub
5.	CI/CD in Azure DevOps
---

## II.	Scaling Cloud Native .NET applications (12 pages)

**Note: Discuss containers, orchestrators, and load balancers (and any other scaling tech)**

### A.	When to use containers and orchestrators  (3 pages)
*       (Include coverage of Docker Desktop and Visual Studio Docker tooling)
*       (Short mention of Kubernetes Minikube and Kubernetes Server from Docker Desktop)
### B.	When to use Serverless Functions  (2 pages)
*       (Briefly cover container support for Azure Functions)
### C.	When to combine both approaches  (1 pages)
*       (Complex Microservice apps deployed in K8s extended by Azure Functions)
*       (Can wrap an Azure Function in a container)
### D.	Deploying Containers in Azure (6 pages)
1.	Container registries – ACR Implementation
2.	Container orchestration - AKS Implementaton
3.	Microservice development with Azure Dev Spaces
### E.  Other Deployment options (not ideal for microservices)
1.	App Service
1.	ACI for testing containers; not for multi-container or scalable scenarios

### B.	Load Balancing In Azure (3 pages)

1. Level 4 vs. Level 7 Load Balancing
2. Azure Load Balancer
2. Azure Application Gateway

### C.	Explore scalability features built-into various Azure services (5 pages)
*       (Scalibility in Azure Functions)
*       (Scalibility in AKS) - this can call forward to orchestrator chapter which should be next.


*No need to mention service fabric*

---
 
## III.	Implementing a Cloud Native App (10 pages)

### A.	Introducing the eShopOnContainers reference app

### B.	Mapping eShop to Azure services
*       (Overview of the Azure managed services that are consumed by eShop)
*There are slides in the eBook and Cesar's Ignite session that can demonstrate this*

### C.	Hosting the eShop application

1.	Kubernetes: Azure Kubernetes Service implementation, Helm deployment
*	Development process using DevSpaces for Kubernetes (high level)
2.	Azure Serverless (Functions and Logic Apps) implementation

### D.  Central Configuration
** Look for other points specific to developing cloud native apps / microservices and make sure we're covering concerns here - review against 12 factors**

---

## IV.	Microservice Communication Patterns (20 pages)
### A.	Communication Patterns Discussion
### B.	Front-End Communication API Gateway 
*       (Explain as "Single Facade" for your back-end Microservices)
1.	Azure API Management as an API Gateway
*       (When to use and explore its feature set, especially for customers and partners)
2.	Ocelet project 
*       (Open-source gateway for simple microservice applications)
*       (Maybe better for single app)

### C.	Cross-Service Communication (10-15 pages) - probably a lot of diagrams in this section

1.	Queries - Request/Response Messaging
*       Request/Responsey Messaging
*       Materialized View Pattern
*       Service Aggregator Pattern
*       Request/Reply Pattern
*       SignalR Services
*       gRpc
2.	Notification and Request/Async Response Messaging
*       (Include Request/Reply - Sync over Async)
  -	Azure Storage Queue implementation
  -	Azure Service Bus implementation
3.	Pub-Sub Messaging
*       (Pattern and Integration Events)
  -	Azure Service Bus – Topics Implementation
  -	Azure Event Grid implementation
  -	Real-time push notification with Azure SignalR Service implementation

---

## V.	Distributed Data (15 pages)

### A.	Cloud Native Data Patterns (reference eShopOnContainers book) (8 pages)

*Be sure to cover - who owns the data? Data per microservice, or ?*

1.	Cross-service queries 
2.	Localized read models 
3.	Transactional support
*       (Emulating distributed transactions with Saga Pattern discussion)
4.	Eventual vs. Immediate consistency
5.	CQRS Pattern

### B.	Data Storage in Azure (5 pages) - more of a map and just point to docs for details
1.	Discussion: Relational vs. NoSql Stores
2.	Azure SQL DB/Managed Instances – Catalog API Service
3.	Cosmos DB
*       (Consistency models and providers)
*       (Mongo Provider – Marketing API Service)
4.	Azure Storage – Catalog API Service

### C.	Caching In Azure(2 pages)
1.	REDIS managed service – Basket API Service
2.	CDNs in Azure 

---

## VI. Scaling and High Availability (10 pages)
**Move to Chapter II**

*Provide a high level discussion of scalability and HA as a primary driver/benefit for cloud native apps*

### A.	Application Scalability patterns (2 pages)

1. Scaling up
2. Scaling out
3. X-, Y- and Z-Axis Scaling
4. Load Balancing (theory)



---

## VII.	Resiliency (16 pages)

### A.	Application resiliency patterns (5 pages)
1.	Discussion of application resiliency
2.	Polly framework - point out (IHttpClientFactory) 2.1 support - refer to eShop book
3.	Retry logic in Ocelet (Circuit Breaker and Retry(??))
4.	Retry logic in EF Core
5.	Automated Healing

### B.	Cloud Infrastructure resilience with Azure (4 pages)
1.	Azure API Management
2.	Azure Service Bus
3.	Azure Event Grid
4.	Azure Storage

### C.	Resilient Communications (5 pages)
1.	What is Service Mesh?
*       (Briefly mention Envoy, Consul, Linkerd2)

2.	Istio 
*       (Include Sidecar pattern)

### D.	gRPC - Google RPC (2 pages)

---

## VIII. Monitoring and Health (12 pages)

### A.	Observability patterns (2 pages)

1. Logging
1. Monitoring
1. Alerts

### B.	Logging – Serilog – Elastic Stack implementation from Azure (2 pages)

### C.	Monitoring in Azure Kubernetes Services (2 pages)

### D.	Azure Monitor (2 pages)

1.	What is Azure Monitor
2.	What does it collect (mention Application Insights)
3.	Working with dashboard, alerts, views and Power BI
4.	Azure Monitor for Containers
*Point to docs for most coverage; focus on what is important to consider for microservices/cloud native, like how to trace flow of a particular request through several microservices, for example*
5.	Log Analytics

---

## IX.	Identity (8 pages)

*Map, short paragraph, point to docs, and discuss microservice/cloudnative specifics*

**How to propagate auth across several services?**
**Mention Identity Server and when/how to use/deploy it**

### A.	Authz in Cloud Native and Microservices (2 pages)

### B.	Azure Active Directory (1 page)
- use more for internal users

### C.  Identity Server (1 page)
- use more for public applications

### D.	SAS-Token security – delegated access to Azure resources (1 page)
*Research; remove if it's more about Azure management than application use; if it's used within the app keep it*

---

## X. Security (15 pages)

### A.	Azure security for Cloud Native apps (5 pages)

### B.	Azure Network Infrastructure (1-2 pages)
-	Azure Virtual Networks
-	Network Security Groups
*Maybe add something on e.g. using virtual networks with K8s and other application infrastructure*

### C.	RBAC for restricting access to Azure resources (2 pages)
*Remove if not related to the application itself, as opposed to Azure mgmt*

### D.	Securing Secrets (2 pages)
-       Azure Key Vault
-       Docker Secrets
-       Kubernetes

### E.	Encryption in transit/at rest on Azure resources (2 pages)

---

## XI. Cloud Native DevOps (17 pages)
**Go deep on anything related to microservices + devops**

### A.	Azure DevOps (5 pages)
*How to use with microservices*
1. Source control
2. Task management

### B.	CI/CD pipelines (5 pages)
*One per microservice?*

### C.	Infrastructure as code (5 pages)

1.	Discussion
2.	Terraform
3.	ARM

### D.	Cloud Native Application Bundle (CNAB) (2 pages)

