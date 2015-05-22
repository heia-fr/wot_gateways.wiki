# General Information
The gateways are Web applications working using servlets (HTTP) and UDP sockets (CoAP) to expose RESTful APIs to the clients. The Jetty Web server was used to run the gateways on a Raspberry Pi. Each field device is accessible through its own virtual domain name. A DNS server is therefore required as the gateway will manage the name entries.

Some information are available on the following papers:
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
Main application containing the restful apis for the interaction with the devices functionalities and the configuration GUIs

### externalResources
SQL and Calimero library

## The WEB-INF/web.xml Configuration