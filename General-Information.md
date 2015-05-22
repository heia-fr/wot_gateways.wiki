# General Information
The gateways are Web applications working using servlets (HTTP) and UDP sockets (CoAP) to expose RESTful APIs to the clients. The Jetty Web server was used to run the gateways on a Raspberry Pi. Each field device is accessible through its own virtual domain name. A DNS server is therefore required as the gateway will manage the name entries.

The general concepts of the gateways (architecture and naming) are explained in the following papers:
* https://hal.inria.fr/file/index/docid/872191/filename/wot07-bovet.pdf
* https://hal.archives-ouvertes.fr/hal-00824735/document
* http://www.hennebert.org/download/publications/cisbat-2013-web-of-things-gateways-for-knx-and-enocean-networks.pdf

## Modules
The project is composed of several Maven sub-modules.
### ws4d-jcoap
It is the implementation of the CoAP server basing on the JCoAP library. It was extended with threading in order to enhance the performances. Moreover, it is now compatible with CoAP draft 18, including observation and group communication.

### KNXLibrary
Offers access to the functionalities of KNX field devices. For this purpose, a KNXnet/IP bridge is required. This module bases on the Calimero library modeling KNX datapoints. Calimero implements the KNXnet/IP protocol and formats the telegrams according to the datapoint type.

### EOLibrary
This module is comparable to the KNXLibrary, but offers access to the EnOcean radio network. It implements methods to build and parse/decode EnOcean telegrams according to the EEP (EnOcean Equipment Profile). In order to have access to the radio network, an USB dongle has to be plugged into the gateway. The EnOcean USB 300 is recommended. As the dongle is recognized as a serial port, the library makes use of RXTX to have access to the port.

### ga-web
It is the main application containing the RESTful APIs implementing the interactions with the devices functionalities and the configuration GUIs. It makes use of the functionalities offered by the other modules.

### externalResources
Contains the SQL dumps to create the KNX and EnOcean associated databases. MySQL is recommended. It also contains the Calimero library JAR not accessible through Maven. Calimero has to be added in the local Maven repository with the `mvn install:install-file` command.

## The WEB-INF/web.xml Configuration
Due to architectural decisions (not necessarily the best ones), the Web application can only run one gateway at a time (should be modified to run both). The servlet (KNX or EnOcean) that will be executed by the Web server has to be configured in the `target/root/WEB-INF/web.xml` configuration file before compiling the ga-web project using Maven.

Several configuration values have to be changed in order to select the gateway that will be executed. Here are listed the possible values.

### Parameters for KNX
```
<listener>
    <listener-class>ch.eiafr.web.KNXStartListener</listener-class>
</listener>

<servlet>
    <servlet-name>GatewayServlet</servlet-name>
    <servlet-class>ch.eiafr.web.knx.KNXServlet</servlet-class>
</servlet>

<servlet-mapping>
    <servlet-name>staticAssets</servlet-name>
    <url-pattern>/knx/*</url-pattern>
</servlet-mapping>
```

### Parameters for EnOcean
```
<listener>
    <listener-class>ch.eiafr.web.EnOceanStartListener</listener-class>
</listener>

<servlet>
    <servlet-name>GatewayServlet</servlet-name>
    <servlet-class>ch.eiafr.web.enocean.EnOceanServlet</servlet-class>
</servlet>

<servlet-mapping>
    <servlet-name>staticAssets</servlet-name>
    <url-pattern>/enocean/*</url-pattern>
</servlet-mapping>
```