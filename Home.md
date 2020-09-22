This application is a web application that hosts 3 tools: the Activage Ontology Explorer, the Device Semantics Editor and the Service Semantics Editor. It is a portal that was created using [Liferay 6.1.1-ce-ga2](https://www.liferay.com/), Java 7 and Tomcat 7. The back-end of the application is implemented in Java and for the manipulation of the Activage ontologies it utilises [Apache Jena](https://jena.apache.org/). For the user interface the application uses [JSF](https://en.wikipedia.org/wiki/JavaServer_Faces) + [Primefaces](https://www.primefaces.org/) + JavaScript.

**Activage Ontology Explorer**

The Activage Ontology Explorer provides an interface for visualising the [Activage Ontologies](http://srvgal106.deri.ie:8013/ontology/). Specifically, it loads the following ontologies: Activage Core Ontology, AHA Ontology, Big IoT Ontology, Fiesta IoT Ontologies, GoIoTP Ontologies and HL7 Ontology. Detailed information about these ontologies can be found in the following link: http://data-pack.activageproject.eu/. 

All the classes are visualised using an interactive entity-relation diagram. The user can navigate through the diagram using pan and zoom, and on entity selection, more information regarding the selected entity are displayed in a dedicated panel. The implementation of the graph was based on the [D3 Javascript library](https://d3js.org/). Moreover, it provides a user-friendly way for the user to navigate through the properties (datatype - object- annotation) and the instances of the ontologies

**Device Semantics Editor**

The Device Semantics Editor is a tool that enables the specification or modification of semantics related to the devices. It supports the extension of the device classes by adding new subclasses, the definition of restrictions for these new device classes and the creation of properties related to them. Any modification made is saved on the ontology instance loaded by the application, which can be exported by the user at anytime.


**Service Semantics Editor**

The Service Semantics Editor is a tool that supports more or less the same functionalities with the Device Semantics Editor. Its main difference is that it targets semantic information related to services. That means that the user is able to add or modify semantic information related to service classes/properties.


**How to deploy it**
* Use an operating system with Java 7
* Download and install the following Liferay Portal version: liferay-portal-tomcat-6.1
* Download Liferay SDK and the provided source code. Import the project and create the corresponding WAR file
* Copy the created WAR file in the deploy folder of Liferay Portal and initialise the Tomcat

**Docker image use**

You can use this application by running the corresponding docker image available on the [Activage Docker Registry](https://docker-registry-activage.satrd.es/). You can run it using the following command: **docker run -p 8080:8080 docker-activage.satrd.es/ont-explorer_dev-semantic_serv-semantics:0.2.0** (after first you have logged in). The application will be available at the following URL: [http://localhost:8080/web/activage/menu](http://localhost:8080/web/activage/menu). In case you use a Windows machine, replace *localhost* with *192.168.99.100*. 

Further instructions about deploying the tools through Docker can be found at the following link: https://git.activageproject.eu/Deployment/DT-AIOTES_docker/src/master/Ontology%20Explorer-Device%20Semantics%20Editor%20-%20%20Service%20Semantics%20Editor