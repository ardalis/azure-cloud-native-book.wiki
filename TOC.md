# Architecting Cloud Native .NET applications for Azure (v 0.2)
 
## I.	Introduction to Cloud Native Applications (25 pages)
### A.	Requirements for today's modern application (2 pages)
### B.	Defining cloud native (10 pages)

1.	Building applications in the cloud
2.	Evolving to a Microservices architecture
3.	Leveraging fully-managed, cloud-native services
4.	Cloud-native design principles
*       (Brief coverage of 12-Factor Application principles)
5.	Automation/DevOps
*       (Emphasis on integrating GitHub for SCM and Azure DevOps for CI/CD)

### C.	Candidate apps for Cloud Native (2 pages)

### D.	The Azure Cloud Native Development Stack (10 pages)
1.	Choosing an OS
2.	.NET Core Platform
3.	Tooling: IDE vs. Editor
4.	Source control in GitHub
5.	CI/CD in Azure DevOps
6.	Microservice team development with Azure Dev Spaces
### E.	The CNCF (Cloud Native Computing Foundation) (1 page)

---

## II.	Containerizing Cloud Native .NET applications (11 pages)

### A.	When to use containers and orchestrators  (3 pages)
*       (Include coverage of Docker Desktop and Visual Studio Docker tooling)
*       (Short mention of Kubernetes Minikube and Kubernetes Server from Docker Desktop)
### B.	When to use Serverless Functions  (2 pages)
*       (Briefly cover container support for Azure Functions)
### C.	When to combine both approaches  (1 pages)
*       (Complex Microservice apps deployed in K8s extended by Azure Functions)
### D.	Implementing Containers in Azure (5 pages)
1.	Container registries – ACR Implementation
2.	Container orchestration - AKS Implementaton
3.	Microservice development with Azure Dev Spaces

---
 
## III.	Implementation of a Cloud Native App (10 pages)

### A.	Introducing the eShop reference app

### B.	Mapping eShop to Azure services
*       (Overview of the Azure managed services that are consumed by eShop)

### C.	Hosting the eShop application

1.	Azure Kubernetes Service implementation
2.	Azure Serverless (Functions and Logic Apps) implementation
  
---

## IV.	Communication Patterns (21 pages)

### A.	API Gateway (6 pages)
*       (Explain as "Single Facade for your back-end Microservices)
1.	Azure API Management 
*       (When to use and explore it's feature set, espeically for customers and partners)
2.	Ocelet project 

### B.	Interservice Communication (15 pages)

1.	Request/Response Messaging
*       (Brief coverage of the pattern/anti-pattern characteristics)
*       (Might mention Request/Reply - Sync over Async)
  -	Azure Storage Queue implementation
  -	Azure Service Bus implementation
2.	Pub-Sub Messaging
  -	Patterns
  -	Integration Events
  -	Azure Service Bus – Topics Implementation
  -	Azure Event Grid implementation
  -	Real-time push notification with Azure SignalR Service implementation

---

## V.	Distributed Data (15-20 pages)

### A.	Data storage in the cloud (overview) (5 pages)

### B.	Common data patterns in Cloud-Native (reference eShop books) (5 pages)

1.	Localized read models 
2.	Transactional support
  -	Lack of support for distributed transactions
  -	Saga Pattern discussion (Discussion – no code implantation)
3.	Eventual vs. Immediate consistency
4.	CQRS Pattern

### C.	Relational vs. NoSql Data Stores (5-10 pages)

1.	Azure SQL DB/Managed Instances – Catalog API Service
3.	Cosmos DB
  -	Discussion
  -	Mongo Provider – Marketing API Service
4.	Azure Storage – Catalog API Service
5.	REDIS managed service – Basket API Service

## VI.	Monitoring and Health (20 pages)

### A.	Observability patterns (2 pages)

### B.	Logging – Serilog – Elastic Stack implementation from Azure (5 pages)

### C.	Monitoring in Azure Kubernetes Services (2 pages)

### D.	Application Insights (2 pages)

### E.	Azure Monitor (5 pages)

1.	What is Azure Monitor
2.	What does it collect
3.	Working with dashboard, alerts, views and Power BI
4.	Azure Monitor for Containers

### F.	Log Analytics (4 pages)

## VII.	Resiliency (16 pages)

### A.	Application resiliency patterns (5 pages)

1. Disaster Recovery?

### B.	Cloud resilience - Explore resiliency features built-into various Azure services (3 pages)

### C.	Health monitoring (2 pages)

### D.	Automated Healing (2 pages)

### E.	Service Mesh on the horizon (2 pages)

1.	What is it?
2.	The Sidecar pattern
3.	Implementations
  -	Istio
  -	Envoy
  -	Consul
  -	Linkerd2

### F.	gRPC - Google RPC (2 pages)

## VIII. Scaling and High Availability (22 pages)

### A.	Application scalability patterns (2 pages)

1. Up
1. Out

### B.	X-, Y- and Z-Axis Scaling for Microservice app (2 pages)

### C.	Caching options in Azure (4 pages)

### D.	CDNs in Azure (2 pages)

### E.	Load Balancing In Azure (2 pages)

1. Level 4
1. Level 7 

### F.	Explore scalability features built-into various Azure services (10 pages)

## IX.	Identity (8 pages)

### A.	Identity in the Cloud (2 pages)

### B.	Azure Active Directory (2 pages)

### C.	SAS-Token security – delegated access to Azure resources (4 pages)

## X. Security (15 pages)

### A.	Azure security for Cloud Native apps (5 pages)

### B.	Azure Virtual Networks - Discussion (2 pages)

### C.	Network Security Groups - Discussion (2 pages)

### D.	RBAC for restricting access to Azure resources (2 pages)

### E.	Azure Key Vault for securing secrets (2 pages)

### F.	Encryption in transit/at rest on Azure resources (2 pages)

## XI. Automation (19 pages)

### A.	Azure DevOps (5 pages)

1. Source control
1. Task management

### B.	CI/CD pipelines (5 pages)

### C.	Infrastructure as code (5 pages)

1.	Discussion
2.	Terraform
3.	ARM

### D.	Cloud Native Application Bundle (CNAB) (4 pages)

## XII. Extending Cloud Native Apps (Optional Chapter) (8 pages)

### A.	AI

### B.	ML

### C.	Cognitive Services

### D.	BOTs


