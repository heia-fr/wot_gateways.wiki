# KNX Gateway

## Before deployment

## Configuration
We here outline the different steps necessary before the KNX gateway can be used.

### Generating the datapoint file
The first step is to generate the XML file containing all the datapoints descriptions of the KNX network. We assume that you are in possession of the knxproj export archive of the ETS 4 software.

Launch the DatapointGenerator.jar Java executable (provided in the externalResources directory) on your local machine. Then select the knxproj archive on your computer and also the output folder where the datapoints.xml file will be written, as visible in the **figure** below. When this is done, press the Generate button.

### Configure the gateway
Once the XML file generated, you can upload it on the gateway. This is done by accessing the Web interface located on the Raspberry Pi with following URL: http://<IP>:8080/knx/index.html where <IP> represents the IP of the Raspberry Pi (**figure** below). Log into the application with the password defined in the knx.properties file (default knxwot).

You then have to put some information necessary for proper working of the gateway as shown in the **figure** below:
* The first one is to indicate the IP of the KNX IP Gateway. You can either select discovered gateways from the list or put manually an IP address.
* The KNX local address is the physical KNX address that will be used by the KNX IP Gateway
* The DNS configuration requires the IP address of the DNS server used and also the main zone of this server
* Check data storage if you want to offer the possibility to clients for saving data onto the gateway. A login to the local database must be provided.
* You can load a knxproj or a XML file onto the gateway. We suggest loading a XML file in order to avoid long processing of the knxproj file. After the XML being loaded, it can take a few minutes until the gateway is fully operable.