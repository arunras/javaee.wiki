# Multitiered Applications 
* **Client tier**
* **Middle tier** : Web tire and Business tier
* **Data tier**

# Client Tier
**Clients** can be a web browser, a standalone application, or other servers, and they run on a different machine from the Java EE server.

# Web Tier
**Web tier** consists of components that handle the interaction between clients and the business tier.

**Web Tier Technologies**
* JavaServer Faces (JSF)
* Expression Language (EL)
* Servlets
* Contexts and Dependency Injection (CDI)

# Business Tier
The **business tier** consists of components that provide the business logic for an application. Business logic is code that provides functionality to a particular business domain, like the financial industry, or an e-commerce site.

**Business Tier Technologies**
* Enterprise JavaBeans (EJB)
* JAX-RS RESTful web services
* Java Persistence API entities (JPA)

# Data Tier (Enterprise Information System Tier)
The enterprise information systems (EIS) tier consists of database servers, enterprise resource planning systems, and other legacy data sources, like mainframes. These resources typically are located on a separate machine from the Java EE server, and are accessed by components on the business tier.

**Java EE technologies used to access the EIS tier**
* Java Database Connectivity API (JDBC)
* Java Persistence API (JPA)
* Java EE Connector Architecture (JCA)
* Java Transaction API (JTA)