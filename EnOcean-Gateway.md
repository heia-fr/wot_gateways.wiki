# EnOcean Gateway
## Configuration
We here outline the different steps necessary before the EnOceam gateway can be used.

### Application configuration file
Before compiling and deploying the application, several properties can be configured in the `/src/main/resources/enocean.properties` file of the ga-web project. Contrarily to the KNX gateway, no default password for the Web GUI has to be configured as multiple accounts can be created and stored in the database. You will need to set up a database instance where the historical data, accounts and groups will be stored (SQL is furnished in the externalResources directory). The `serialPort` property contains the path of the EnOcean USB dongle. Finally, the `eepFile` points to the path where the eep2.5.xml file is located. This file contains the descriptions of all the EEP (EnOcean Equipment Profile). It is furnished in the `src/main/resources folder` and has to be copied before deployment in a folder accessible by the Web application.
```
# Database parameters
db.url=jdbc:mysql://localhost/enocean?autoreconnect=true
db.user=root
db.password=greenpc

#DNS Parameters (Web GUI)
dns.ip=192.168.1.34
dns.zone=eia-fr.ch

serialPort=/dev/ttyUSB0
eepFile=/usr/share/jetty/webapps/eep2.5.xml
```

### Configure the gateway
The gateway can be configured through the Web GUI accessible with following URL: http://:8080/enocean/index.html where represents the IP your gateway device. The default account is admin/admin. It is recommended to change the  default password. The Web interface is decomposed in three sections.

#### Default properties and groups
This first section allows to configure the DNS properties. More useful, EnOcean devices can be managed (add, update and delete). Contrarily to KNX, EnOcean is not configured by a professional tool but through the pairing of devices. This means that no central knowledge of the network configuration is available. To overcome this limitation, users have to manually configure the devices that should be accessible through the gateway. For this purpose, they first have to create groups, that are logical entities grouping devices of the same type or sharing the same location.

Once groups are defined, you create new devices or modify/delete existing ones (figure ??). Several ways are offered to create new ones:
1. Copy an existing one
2. Fill all the information manually
3. Discover available devices (send a learn telegram on the device)
Note that for the methods 1 and two, you will need to know the ID (physical address) of the device, as well as the EEP number. According to the EEP number, the application will list the functionalities offered by the device. You can then select which ones have to be offered as RESTful API by the gateway.

Each device has to be localized indoor by indicating in which room it is placed. You need to define the structure of the building during the creation of the device if not already done (figure ??).

The URL to read an EnOcean device functionality is defined by the information given during the registration of a new device and follows this scheme <protocol<://<device_name>.<location>.<domain>/<measure>.

#### Data visualization
The application allows to visualize historical data with charts. You can either select a single device or an entire group for visualization. Once you have specified the date interval of your choice, the application will render the a chart for each EEP. EEPs of the same type (even from different devices) will be shown on the same chart for comparison purposes.

#### User management
The administrators can define new accounts for several users, allowing them to manage the groups or devices according to their profile. Passwords can be changed and accounts deleted (figure ??).

## Usage
The gateway offers RESTful APIs (Web services) for manipulating EnOcean devices or data, considered as resources. Every interaction is done via a HTTP or CoAP request so that the gateway is platform and language independent, meaning you can interact from Java, .net, JavaScript, C/C++ or any other language able to perform these kinds of requests.
It is also possible to use the gateway by installing a REST plugin for your browser, like the RESTClient for Firefox.

### Discovery
The gateway reflects the building’s structure inside the URLs generated for interacting with endpoints. The KNX specification describes datapoints as communication endpoints offering some functionalities, like reading or changing a state.

The first step would be to discover device or more specifically the EEP to interact with. To do so, you can perform HTTP/CoAP GET on parts of the building’s hierarchical structure. The gateway will respond with a JSON structured data informing about all the child nodes, e.g. calling http://2emeetage.leso.epfl.ch:8080.
The resulting data is of following type:

`{"name":"C02","isDevice":true,"url":"co2.2emeetage.leso.epfl.ch"}`
* name is the name of the child location or device
* isDevice indicates if the child is a device or a sub-location.
* url is a link for accessing detailed information

Once a group is found, you can ask about the datapoints it contains by following its URL, e.g. http://co2.bureau205.2emeetage.leso.epfl.ch:8080/*.
The resulting data is of following type:

`{"eep_shortcut":"tmp","unit":"°C","scale_max":50,"scale_min":-20,"url":"c02.bureau205.2emeetage.leso.epfl.ch/tmp"}`
* eep_shortcut is the shortcut of the measure in the EEP
* unit is the unit of the measure
* scale_max indicates the maximal allowed number
* scale_min indicate the minimal allowed number
* url is a link for interacting with the measure

### Interactions
Once you have discovered the measured of an EEP you are interested in, you can retrieve the actual value or change its state. This is achieved by calling the URL that was indicated previously, e.g. http://co2.bureau205.2emeetage.leso.epfl.ch:8080/tmp. If you want to read the actual value, you will have to perform a HTTP/CoAP GET.

### Notifications
If you want to be notified as soon as a value of a measure changes, you can ask the gateway to act this way. This is achieved by registering yourself on the measure you want to watch. The keywords register and unregister placed after the name of the measure are used for this purpose. When registering or unregistering, you have to put your callback URL inside the payload. This is an example of an URL for registration (only HTTP POST requests) http://co2.bureau205.2emeetage.leso.epfl.ch:8080/tmp/register.

The gateway also supports CoAP observation to watch measures.

### Storage
By default the gateway will store no data. In order for it to act as logger, it is necessary to announce storage needs. This is achieved by sending an HTTP PUT request to the storage sub-resource of a measure, e.g. http://co2.bureau205.2emeetage.leso.epfl.ch:8080/tmp/storage.
The number of days data should be stored has to be indicated inside the payload data. Additionally, the request must contain a HTTP/CoAP header called Referer where you have to put an ID of your choice. This ID will be used when removing the storage with an HTTP/CoAP DELETE request also containing the Referer header.
 
Once you have announced your storage needs, you are now able to retrieve stored data. There are two different ways for it. The first one is by specifying the numbers of days one wants to go back in the past, e.g. HTTP/CoAP GET to http://co2.bureau205.2emeetage.leso.epfl.ch:8080/tmp/storage?days=X.
The second way is by specifying an interval with a start and an end date in format yyyy-MM-dd, e.g. HTTP/CoAP GET to http://co2.bureau205.2emeetage.leso.epfl.ch:8080/tmp/storage?from=X&to=Y.
The returned JSON data is of following format:
```
{
“storage”:[
{”value”:”22.5”,
”timestamp”:”2013-01-10 08:12:34”},
{”value”:”22.1”,
”timestamp”:”2013-01-10 09:05:57”},
{”value”:”22”,
”timestamp”:”2013-01-10 13:40:03”},
{”value”:”22.2”,
”timestamp”:”2013-01-10 17:33:11”}]
}
```
## Classes
We here describe the purpose of the various classes in the ga-web project.

Package ch.eiafr.web.enocean:
* **EnOceanServlet** - Is the Web entry point of the gateway. It implements the do*() methods of the Servlet interface. It exposes this way the RESTful API.
* **TypeRequest** - Enumeration listing the possible types of requests. Means what the client wants to perform.
* **EnOceanRequest** - Parses the request HTTP request in order to determine what type of action should be performed.
* **EnOceanCoapServer ** - Exposes the RESTful API over CoAP. Identical functionalities as for the EnOcean servlet implemented with do*() methods.
* **Utils** - Shared class for the HTTP and CoAP RESTful APIs. It actually implements the functionalities.
* **ChildDescription** - Bean containing the data of a node (device or location) inside the building.
* **MeasureDescription** - Bean containing the description data of a measure.
* **SensorEEP** - Bean containing the EEP number information for a given device.
* **StorageData** - Bean containing a historical data composed of the value and the timestamp.
* **EnOceanRegisters** - Manages the various observers that register or unregister on a resource.
* **EnOceanClientNotifier** - Watches the various resources and notifies observers in the case of a change.
* **EnOceanDispatcher** -  Uses the EnOcean Library to send and read radio telegrams.


Package ch.eiafr.web.knx.admin (related HTML pages are placed in src/main/webapp/knx):
* **RestInterface** - It exposes the RESTful API used by the HTML pages to configure the gateway. This interface relies on the Jersey library to define the resources.
* **EnOceanConfig** - Allows to retrieve and update the properties set in the configuration file enocean.properties.
* **Data** - Bean containing the actual value of a measure.
* **Group** - Bean containing the information of group.
* **Location** - Bean containing all the related data for a location in the building.
* **Manufacturer** - Bean containing the information of a device manufacturer.
* **Measure** - Bean containing all the data related to a measure (EEP, unit, etc.).
* **Sensor** - Bean describing a sensor (all its related data).
* **User** - Bean containing the information of an user.