# General Information
The gateways are Web applications working using servlets (HTTP) and UDP sockets (CoAP) to expose RESTful APIs to the clients. The Jetty Web server was used to run the gateways on a Raspberry Pi. The project is composed of several Maven sub-modules.
## Modules
### ws4d-jcoap
It is the implementation of the CoAP server basing on the JCoAP library. It was extended with threading in order to enhance the performances. Moreover, it is now compatible with CoAP draft 18, including observation and group communication.

### KNXLibrary

### EOLibrary

### ga-web

### externalResources

## The WEB-INF/web.xml Configuration