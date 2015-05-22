# General Information
The gateways are Web applications working using servlets (HTTP) and UDP sockets (CoAP) to expose RESTful APIs to the clients. The Jetty Web server was used to run the gateways on a Raspberry Pi. The project is composed of several Maven sub-modules.
## Modules
### ws4d-jcoap
It is the implementation of the CoAP server basing on the JCoAP library. It was extended with threading in order to enhance the performances. Moreover, it is now compatible with CoAP draft 18, including observation and group communication.

### KNXLibrary
Offers access to the functionalities of KNX field devices. For this purpose, a KNXnet/IP bridge is required. This module bases on the Calimero library modeling KNX datapoints. Calimero implements the KNXnet/IP protocol and formats the telegrams according to the datapoint type.

### EOLibrary
USB dongle like the EnOcean USB 300

### ga-web
Main application containing the resful apis for the interaction with the devices functionalities and the configuration GUIs

### externalResources
SQL and Calimero library

## The WEB-INF/web.xml Configuration