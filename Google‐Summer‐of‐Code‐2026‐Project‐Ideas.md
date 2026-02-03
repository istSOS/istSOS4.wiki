# istSOS-Community @ GSoC with OSGeo

We are floating the project ideas for [istSOS](https://github.com/istSOS/istSOS4) on this wiki. The project ideas are explained in detail below.  
Project sizes are: 90 hour (small); 175 hour (medium); 350 hour (large).
istSOS tutorial: https://istsos.org/foss4g-asia/tutorial/tutorial_index/

---------------

## Ideas 2026-D: istSOS metadata conncetor for Data Spaces and STAC
Large size project - duration 350 hrs
 
**Mentor**: [Massimiliano Cannata](https://wiki.osgeo.org/wiki/Massimiliano_Cannata), [Daniele Strigaro](https://wiki.osgeo.org/wiki/Daniele_Strigaro), [Claudio Primerano](https://www.supsi.ch/claudio-primerano)  
**Difficulty**: Moderate
**Pre-requisites**: JavaScript/TypeScript, REST-API, React
 
### Synopsis
This project aims to develop a metadata-only connector for istSOS4things, enabling resources exposed through the OGC SensorThings API to be discovered within Data Space catalogs and STAC-based spatio-temporal catalogs.
The connector will harvest metadata from SensorThings entities (e.g. Things, Datastreams, ObservedProperties, Locations) and transform them into standardized, machine-readable metadata formats such as DCAT / DCAT-AP and STAC (taking also insights from previous GSoC projects).
It provides a foundational building block for integrating IoT and environmental sensor platforms into emerging data space ecosystems.
 
### Benefits to the Community
 
* **Improved Discoverability**: Sensor data managed by istSOS4things becomes discoverable through Data Space and STAC catalogs.
* **Standards-Based Interoperability**: Adoption of open standards (OGC SensorThings, DCAT, STAC) facilitates integration with geospatial, environmental, and climate services.
* **Foundation for Data Spaces**: The connector establishes the discovery layer required for future data space services such as controlled access and contract negotiation.
* **Reuse Beyond istSOS**: The approach and implementation can be adapted to other SensorThings-compliant platforms.
 
### Deliverables
 
* A working metadata connector for istSOS4things.
* Automated harvesting of SensorThings metadata (Things, Datastreams, ObservedProperties, Locations).
* Mapping of SensorThings entities to:
* DCAT / DCAT-AP–compatible metadata for Data Spaces
* STAC Collections and Items for spatio-temporal discovery
* A lightweight catalog service exposing harvested metadata via REST APIs.
* Dockerized deployment and comprehensive documentation with examples.
 
### Ideal Candidate
 
Experience with Python or JavaScript and REST API development.
Familiarity with OGC SensorThings API, geospatial data, or IoT platforms.
Interest in metadata standards (DCAT, STAC, JSON-LD).
Basic knowledge of Docker and web services is a plus.
Motivation to work on open-source software for environmental and climate-related applications.
 
### Why This Matters?
 
Environmental and IoT data are essential for addressing challenges such as climate change, risk management, and smart infrastructure, yet they often remain difficult to discover across institutional boundaries.
By connecting istSOS4things to Data Space catalogs and STAC ecosystems, this project improves the visibility and reuse of sensor data while preserving organizational autonomy.
 
The resulting connector supports the principles of open standards, interoperability, and data sovereignty, and provides a practical, incremental step toward fully operational data spaces for environmental and geospatial data.

## Idea 2: User Management and Role-Based Access Control (RBAC) for istSOS Web Administration  
Medium size project – duration 175 hrs  
 
**Mentor**: Massimiliano Cannata, Daniele Strigaro, Claudio Primerano  
**Difficulty**: Moderate  
**Pre-requisites**: JavaScript/TypeScript, Web UI development, REST APIs, basic authentication concepts, Python  
 
### Synopsis  
This project aims to extend the **istSOS web administration interface** to support **multi-user environments** by introducing a complete **user management system with role-based access control (RBAC)**.
 
The extension will enable administrators to create, update, and remove users, define multiple roles, and assign fine-grained permissions that regulate access to the different functionalities of the administrative interface.
 
Permissions will control both the **visibility of interface components** and the **ability to perform specific operations**, such as sensor registration, metadata management, system monitoring, and access to configuration settings.
 
The graphical interface will dynamically adapt according to the authenticated user’s role, ensuring that users interact only with features relevant to their responsibilities. This approach improves usability for non-privileged users while strengthening security and preventing unintended modifications.
 
### Benefits to the Community  
- Enables secure multi-user deployments of istSOS.  
- Improves governance and separation of responsibilities.  
- Reduces risk of accidental or unauthorized changes.  
- Makes istSOS suitable for institutional and collaborative scenarios.  
 
### Deliverables  
- User management subsystem (create, update, delete users).  
- Role and permission model.  
- Authentication and authorization layer for admin interface.  
- Role-aware dynamic UI.  
- Documentation and usage examples.  
 
### Technical Tasks (Indicative)  
- Analyze current authentication mechanisms in istSOS.  
- Design RBAC data model.  
- Implement backend APIs for users, roles, and permissions.  
- Integrate authorization checks in backend services.  
- Modify frontend to adapt dynamically to user roles.  
- Write documentation.  
 
### Ideal Candidate  
- Experience with JavaScript/TypeScript.  
- Familiarity with REST APIs.  
- Basic knowledge of authentication and authorization concepts.  
- Interest in open-source platforms and data infrastructures.  
 
### Why This Matters?  
istSOS is increasingly deployed in contexts where multiple actors interact with the same system. Without user and role management, it is difficult to enforce governance and security policies.
 
This project provides the foundation for controlled, collaborative, and professional use of istSOS in research institutions, environmental agencies, and operational monitoring infrastructures.
 
 
## Idea 3: Time-Travel Data Access and Versioning UI for istSOS  
Medium size project – duration 175 hrs  
 
**Mentor**: Massimiliano Cannata, Daniele Strigaro, Claudio Primerano  
**Difficulty**: Moderate  
**Pre-requisites**: JavaScript/TypeScript, Web UI development, REST APIs, basic knowledge of SensorThings API, Python  
 
### Synopsis  
This project aims to extend the **istSOS web administration interface** by integrating graphical support for the **SensorThings API Time-Travel extension**, enabling intuitive access to historical versions of data and metadata.
 
The time-travel extension allows users to retrieve resources as they existed at a specific point in time or within a time interval using parameters such as `as_of` and `from_to`.
 
By exposing this functionality through the GUI, users will be able to explore, query, and visualize historical states of Things, Sensors, Datastreams, and Observations without manually crafting complex API requests.
 
The interface will also expose the **Commit entity** introduced by the time-travel extension, allowing users to inspect data lineage and track how entities have evolved over time, including author, timestamp, action type, and commit message.
 
### Benefits to the Community  
- Improves transparency and traceability of sensor data.  
- Enables reproducible data access.  
- Makes advanced temporal queries accessible to non-expert users.  
- Strengthens scientific usability of istSOS.  
 
### Deliverables  
- UI components for selecting time instants and time intervals.  
- Mapping of UI selections to time-travel query parameters.  
- Visualization of historical versions of entities.  
- Commit history and data lineage viewer.  
- Documentation and examples.  
 
### Technical Tasks (Indicative)  
- Study SensorThings API Time-Travel extension in istSOS.  
- Design temporal query UI components.  
- Implement frontend integration.  
- Implement backend support if missing.  
- Expose Commit entity in UI.  
- Write documentation.  
 
### Ideal Candidate  
- Experience with JavaScript/TypeScript.  
- Familiarity with REST APIs.  
- Interest in data versioning, provenance, and reproducibility.  
 
### Why This Matters?  
Scientific and institutional users must be able to reference and reproduce datasets exactly as they existed at a given time.
 
By bringing time-travel queries and version history into the graphical interface, this project greatly enhances the long-term usability, transparency, and scientific value of istSOS.