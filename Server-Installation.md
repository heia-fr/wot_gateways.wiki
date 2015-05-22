# Server Installation
We here describe the necessary steps to run a gateway on a Linux with the Jetty Web server.

## Packages
You first have to define a password for the root user with the following `sudo passwd root`.

You can then install the required packages
* `apt-get install openjdk-7-jre`
* `apt-get install openjdk-7-jdk`
* `apt-get install mysql-server`
* `apt-get install jetty`
* `apt-get install librxtx-java`

## Configure Jetty
Change following configuration in the `/etc/default/jetty` file
```
NO_START = 0
JAVA_HOME = /usr/lib/jvm/java-7-openjdk-armhf
```
To start the server (if this in not done automatically) `service jetty start`.

Edit the `/etc/init.d/jetty` file and add `/usr/lib/jni` in the path.

In order to accept outcoming connections, it is necessary to edit the `/etc/init.d/jetty` file and to the variable  `JETTY_HOST=0.0.0.0`.

## RXTX Configuration
In the case of EnOcean, RXTX is necessary to have access to the serial port of the USB dongle. Copy the files installed by apt-get in the right directory.
* `cp /lib/librxtxSerial-2.2pre1.so /usr/lib/`
* `cp /lib/librxtxSerial.so /usr/lib/`

Finally, add the user Jetty to the Dialout group to have access to the serial port `sudo usermod -a -G dialout jetty`, and edit the `/etc/sudoers` adding the line `jetty ALL= NOPASSWD: ALL`.

## Application Deployment
To deploy the gateway instance, copy your root.war file that was compiled by Maven (`mvn clean install`) in the `/usr/share/jetty/webapps/` directory.
