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


---------

## Ideas 1: Grafana Data Source Plugin for istSOS4
Large size project - duration 350 hrs

**Mentor**: [Massimiliano Cannata](https://wiki.osgeo.org/wiki/Massimiliano_Cannata), [Daniele Strigaro](https://wiki.osgeo.org/wiki/Daniele_Strigaro), [Claudio Primerano](https://www.supsi.ch/claudio-primerano)  
**Difficulty**: Moderate  
**Pre-requisites**: JavaScript/TypeScript, REST-API, React  

### Synopsis  
This project aims to develop a **[Grafana](https://grafana.com) data source plugin** for **[istSOS4](https://github.com/istSOS/istSOS4)**, implementing the **OGC SensorThings API**. The plugin will allow istSOS users to create rich and interactive Grafana dashboards, leveraging **any type of query or request** supported by istSOS4 and the SensorThings standard.  

### Benefits to the Community  
- **Enhanced Data Visualization**: Users will be able to integrate istSOS4 data directly into Grafana, benefiting from its powerful visualization capabilities.  
- **Flexibility & Customization**: The plugin will support the full range of **SensorThings API queries**, enabling customized and dynamic data representation.  
- **Open & Interoperable**: By aligning with open standards, the solution will foster interoperability with IoT, environmental monitoring, and smart city applications.  

### Deliverables  
- A fully functional **Grafana data source plugin** that connects to istSOS4 using SensorThings API.  
- Support for **real-time data streaming** and **historical data queries**.  
- A user-friendly **configuration UI** for defining data sources and setting up custom queries.  
- Comprehensive **documentation and examples** for easy adoption by the community.  

### Ideal Candidate  
- Experience with **JavaScript/TypeScript** and [**Grafana plugin development**](https://grafana.com/developers/plugin-tools/tutorials/build-a-data-source-plugin).  
- Familiarity with **REST APIs**, **[istSOS4 open API interface](https://istsos.org/v4/v1.1/docs)**, **OGC SensorThings API**, and **IoT data standards**.  
- Interest in **geospatial data, sensor networks, and real-time monitoring**.  

### Why This Matters?  
istSOS is a well-established open-source **Sensor Observation Service (SOS)**, and the istSOS4-Things has been recently released but still doesn't have any specific dashboard to view data and perform visual analytics. This project will bridge the gap between sensor data collection and powerful visualization. Researchers, developers, and IoT enthusiasts will benefit from seamless integration with Grafana, empowering **data-driven decision-making** in environmental monitoring, smart cities, and beyond.


# Ideas 2: Web Administration Interface for istSOS
Large size project - duration 350 hrs

**Mentor**: [Massimiliano Cannata](https://wiki.osgeo.org/wiki/Massimiliano_Cannata), [Daniele Strigaro](https://wiki.osgeo.org/wiki/Daniele_Strigaro), [Claudio Primerano](https://www.supsi.ch/claudio-primerano)   
**Difficulty**: Moderate  
**Pre-requisites**: JavaScript/TypeScript, REST-API, React  

## Synopsis  
This project aims to develop a **web-based administration interface** for **istSOS**, making it easier to manage and monitor SensorThings API components. The interface will provide a user-friendly way to **register**, for example, **new Sensors and Things, set metadata**, and **monitor sensor metrics** such as received data, transmission delays, and overall system health.  

### Benefits to the Community  
- **Simplified Sensor Management**: Users will be able to register, update, and manage SensorThings API components through an intuitive web interface.  
- **Improved Monitoring & Control**: The interface will offer real-time insights into sensor performance, data reception status, and potential transmission delays.  
- **Enhanced Usability**: Eliminates the need for complex API interactions, making istSOS more accessible to researchers, engineers, and IoT enthusiasts.  

### Deliverables  
- A **fully functional web UI** for managing istSOS SensorThings components.  
- Features for **SensrThingsAPI entities (sensor, things, etc.) registration, metadata configuration, and system status monitoring**.  
- **Visual analytics** on sensor data reception, delays, and health status.  
- Comprehensive **documentation and user guides** for easy adoption.  

### Ideal Candidate  
- Experience with **JavaScript/TypeScript**, **React or Vue.js**, and **backend frameworks** (Python/Flask or Node.js).  
- Familiarity with **REST APIs**, **OGC SensorThings API**, and **IoT data management**.  
- Interest in **environmental monitoring, smart cities, and sensor netwo# istSOS-Community @ GSoC with OSGeo

We are floating the project ideas for [istSOS](https://github.com/istSOS/istSOS4) on this wiki. The project ideas are explained in detail below.  
Project sizes are: 90 hour (small); 175 hour (medium); 350 hour (large).
istSOS tutorial: https://istsos.org/foss4g-asia/tutoria
### Ideal Candidate  
- Experience with **JavaScript/TypeScript**, **React or Vue.js**, and **backend frameworks** (Python/Flask or Node.js).  
- Familiarity with **REST APIs**, **OGC SensorThings API**, and **IoT data management**.  
- Interest in **environmental monitoring, smart cities, and sensor netwo# istSOS-Community @ GSoC with OSGeo
l/tutorial_index/

## Ideas 1: Grafana Data Source Plugin for istSOS4
Large size project - duration 350 hrs

**Mentor**: [Massimiliano Cannata](https://wiki.osgeo.org/wiki/Massimiliano_Cannata), [Daniele Strigaro](https://wiki.osgeo.org/wiki/Daniele_Strigaro), [Claudio Primerano](https://www.supsi.ch/claudio-primerano)  
**Difficulty**: Moderate  
**Pre-requisites**: JavaScript/TypeScript, REST-API, React  

### Synopsis  
This project aims to develop a **[Grafana](https://grafana.com) data source plugin** for **[istSOS4](https://github.com/istSOS/istSOS4)**, implementing the **OGC SensorThings API**. The plugin will allow istSOS users to create rich and interactive Grafana dashboards, leveraging **any type of query or request** supported by istSOS4 and the SensorThings standard.  

### Benefits to the Community  
- **Enhanced Data Visualization**: Users will be able to integrate istSOS4 data directly into Grafana, benefiting from its powerful visualization capabilities.  
- **Flexibility & Customization**: The plugin will support the full range of **SensorThings API queries**, enabling customized and dynamic data representation.  
- **Open & Interoperable**: By aligning with open standards, the solution will foster interoperability with IoT, environmental monitoring, and smart city applications.  

### Deliverables  
- A fully functional **Grafana data source plugin** that connects to istSOS4 using SensorThings API.  
- Support for **real-time data streaming** and **historical data queries**.  
- A user-friendly **configuration UI** for defining data sources and setting up custom queries.  
- Comprehensive **documentation and examples** for easy adoption by the community.  

### Ideal Candidate  
- Experience with **JavaScript/TypeScript** and [**Grafana plugin development**](https://grafana.com/developers/plugin-tools/tutorials/build-a-data-source-plugin).  
- Familiarity with **REST APIs**, **[istSOS4 open API interface](https://istsos.org/v4/v1.1/docs)**, **OGC SensorThings API**, and **IoT data standards**.  
- Interest in **geospatial data, sensor networks, and real-time monitoring**.  

### Why This Matters?  
istSOS is a well-established open-source **Sensor Observation Service (SOS)**, and the istSOS4-Things has been recently released but still doesn't have any specific dashboard to view data and perform visual analytics. This project will bridge the gap between sensor data collection and powerful visualization. Researchers, developers, and IoT enthusiasts will benefit from seamless integration with Grafana, empowering **data-driven decision-making** in environmental monitoring, smart cities, and beyond.


# Ideas 2: Web Administration Interface for istSOS
Large size project - duration 350 hrs

**Mentor**: [Massimiliano Cannata](https://wiki.osgeo.org/wiki/Massimiliano_Cannata), [Daniele Strigaro](https://wiki.osgeo.org/wiki/Daniele_Strigaro), [Claudio Primerano](https://www.supsi.ch/claudio-primerano)   
**Difficulty**: Moderate  
**Pre-requisites**: JavaScript/TypeScript, REST-API, React  

## Synopsis  
This project aims to develop a **web-based administration interface** for **istSOS**, making it easier to manage and monitor SensorThings API components. The interface will provide a user-friendly way to **register**, for example, **new Sensors and Things, set metadata**, and **monitor sensor metrics** such as received data, transmission delays, and overall system health.  

### Benefits to the Community  
- **Simplified Sensor Management**: Users will be able to register, update, and manage SensorThings API components through an intuitive web interface.  
- **Improved Monitoring & Control**: The interface will offer real-time insights into sensor performance, data reception status, and potential transmission delays.  
- **Enhanced Usability**: Eliminates the need for complex API interactions, making istSOS more accessible to researchers, engineers, and IoT enthusiasts.  

### Deliverables  
- A **fully functional web UI** for managing istSOS SensorThings components.  
- Features for **SensrThingsAPI entities (sensor, things, etc.) registration, metadata configuration, and system status monitoring**.  
- **Visual analytics** on sensor data reception, delays, and health status.  
- Comprehensive **documentation and user guides** for easy adoption.  

### Ideal Candidate  
- Experience with **JavaScript/TypeScript**, **React or Vue.js**, and **backend frameworks** (Python/Flask or Node.js).  
- Familiarity with **REST APIs**, **OGC SensorThings API**, and **IoT data management**.  
- Interest in **environmental monitoring, smart cities, and sensor networks**.  

### Why This Matters?  
Currently, managing istSOS SensorThings API components requires manual API interactions. This project will provide a **more intuitive and efficient** way to administer istSOS instances, making sensor registration and monitoring more **accessible and user-friendly** for a broader audience.


## Ideas 3: [small] istSOS setup configuration wizard
Small size project - duration 90 hrs

**Mentor**: [Massimiliano Cannata](https://wiki.osgeo.org/wiki/Massimiliano_Cannata), [Daniele Strigaro](https://wiki.osgeo.org/wiki/Daniele_Strigaro), [Claudio Primerano](https://www.supsi.ch/claudio-primerano)  
**Difficulty**: Moderate  
**Pre-requisites**: JavaScript/TypeScript, REST-API, React  


# istSOS Setup Configuration Wizard

### Synopsis  
This project aims to develop a **setup configuration wizard** with a **graphical user interface (GUI)** to simplify the deployment of **istSOS4** in a Docker environment. The wizard will guide users through the configuration process, generating a valid **Docker environment file** (`.env`) to set up the containerized application efficiently.  

### Benefits to the Community  
- **User-Friendly Deployment**: Reduces the complexity of setting up istSOS4 by providing an interactive step-by-step configuration process.  
- **Error Reduction**: Ensures that all required settings are properly defined, minimizing misconfigurations and deployment issues.  
- **Streamlined Docker Integration**: Automates the generation of the `.env` file, making istSOS4 setup more accessible to non-expert users.  

### Deliverables  
- A **web-based or desktop GUI wizard** for configuring istSOS4 settings.  
- Automatic **validation and generation** of the `.env` file for Docker deployment.  
- Support for **common configuration options**, including database settings, API endpoints, and logging preferences.  
- Comprehensive **documentation and tutorials** to assist users in deploying istSOS4.  

### Ideal Candidate  
- Experience with **Python/Flask, JavaScript/React/Vue.js**, or **Electron.js**, **streamlit** or **Tkinter** for UI development.  
- Familiarity with **Docker, environment variables, and containerized applications**.  
- Interest in **automation, environmental monitoring, and open-source GIS solutions**.  

### Why This Matters?  
Setting up istSOS4 in a **Docker-based environment** can be challenging, especially for new users. This project will simplify the process, making istSOS4 more accessible to researchers, engineers, and developers, ultimately improving adoption and usability.

rks**.  

### Why This Matters?  
Currently, managing istSOS SensorThings API components requires manual API interactions. This project will provide a **more intuitive and efficient** way to administer istSOS instances, making sensor registration and monitoring more **accessible and user-friendly** for a broader audience.


## Ideas 3: [small] istSOS setup configuration wizard
Small size project - duration 90 hrs

**Mentor**: [Massimiliano Cannata](https://wiki.osgeo.org/wiki/Massimiliano_Cannata), [Daniele Strigaro](https://wiki.osgeo.org/wiki/Daniele_Strigaro), [Claudio Primerano](https://www.supsi.ch/claudio-primerano)  
**Difficulty**: Moderate  
**Pre-requisites**: JavaScript/TypeScript, REST-API, React  


# istSOS Setup Configuration Wizard

### Synopsis  
This project aims to develop a **setup configuration wizard** with a **graphical user interface (GUI)** to simplify the deployment of **istSOS4** in a Docker environment. The wizard will guide users through the configuration process, generating a valid **Docker environment file** (`.env`) to set up the containerized application efficiently.  

### Benefits to the Community  
- **User-Friendly Deployment**: Reduces the complexity of setting up istSOS4 by providing an interactive step-by-step configuration process.  
- **Error Reduction**: Ensures that all required settings are properly defined, minimizing misconfigurations and deployment issues.  
- **Streamlined Docker Integration**: Automates the generation of the `.env` file, making istSOS4 setup more accessible to non-expert users.  

### Deliverables  
- A **web-based or desktop GUI wizard** for configuring istSOS4 settings.  
- Automatic **validation and generation** of the `.env` file for Docker deployment.  
- Support for **common configuration options**, including database settings, API endpoints, and logging preferences.  
- Comprehensive **documentation and tutorials** to assist users in deploying istSOS4.  

### Ideal Candidate  
- Experience with **Python/Flask, JavaScript/React/Vue.js**, or **Electron.js**, **streamlit** or **Tkinter** for UI development.  
- Familiarity with **Docker, environment variables, and containerized applications**.  
- Interest in **automation, environmental monitoring, and open-source GIS solutions**.  

### Why This Matters?  
Setting up istSOS4 in a **Docker-based environment** can be challenging, especially for new users. This project will simplify the process, making istSOS4 more accessible to researchers, engineers, and developers, ultimately improving adoption and usability.

