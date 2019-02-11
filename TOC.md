# Architecting Cloud Native .NET applications for Azure (v 0.2)
 
## I.	Introduction to Cloud Native Applications (40-50 pages)
 

!NOTE: Break this up into 2-3 chapters.

### A.	Requirements for today's modern application (2 pages)
### B.	Defining cloud native (20-30 pages)

1.	Container orchestration – AKS Implementation
1.	Container registries – ACR Implementation


1.	Evolving to microservices
2.      Leveraging fully-managed, cloud-native services

2.      
3.      Cloud-native design principles
4.      Automation/DevOps
	
12-Factor Application methodology (10 pages?)
  -	Leveraging fully-managed, cloud-native services
  -	
1.	
1.	

### C.	Tradeoffs: Benefits, challenges and candidate apps for Cloud Native (5 pages)

### D.	The Cloud Native Development Stack (Developer Toolbox) (10 pages)
1.	Choosing an OS
2.	.NET Core Platform
3.	Tooling: IDE vs. Editor
4.	Azure DevOps vs. GitHub
5.	Team development with Azure Dev Spaces
### E.	The CNCF (Cloud Native Computing Foundation) (2 pages)

## II.	Cloud Infrastructure for Containers (10 pages)

### A.	Development: Containerized vs. native (5 pages)

1.	Kubernetes MiniKube
1.	Kubernetes server from Docker for Windows Desktop

### B.	Production: Containerized vs. native (5 pages)

1.	Container orchestration – AKS Implementation
1.	Container registries – ACR Implementation
 
## III.	Implementation of a Cloud Native App (10 pages)

### A.	Introducing the eShop reference app

### B.	Mapping eShop to Azure services

### C.	Hosting the eShop application

1.	Azure Kubernetes Service implementation
1.	Azure Serverless (Functions and Logic Apps) implementation
  
## IV.	Communication Patterns (25 pages)

### A.	Client Communication

1.	API Gateway patterns and frameworks
1.	Azure API Mgmt/API Serverless Mgmt implementation

### B.	Interservice Communication

1.	Request/Response
  -	Patterns/Anti-patterns
  -	Request/Reply – Sync over Async (Discussion – no code implantation)
  -	Azure Service Bus/Azure Storage Queue implementation
2.	Pub-Sub Messaging
  -	Patterns
  -	Integration Events
  -	Azure Service Bus – Topics Implementation
  -	Azure Event Grid implementation
  -	Real-time push notification with Azure SignalR Service implementation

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


