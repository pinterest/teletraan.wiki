### Installation

This is the installation guide for setting up Teletraan for development using docker and docker-compose

### Clone the Teletraan Repo

  ```
  $ git clone https://github.com/pinterest/teletraan.git
  ```
We assume $TELETRAAN_ROOT points to the teletraan code base in this doc.

### Develop with Docker Compose
Tested with MacOS X El Capitan+Docker for Mac (1.12.1). If you have a local MySql installed and running, you need
to stop it as the MySQL container will use the same port.

- **Install [Java 8] (http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) and [Maven](https://maven.apache.org/download.cgi)**

-  Compile Teletraan Server Code.
```
  $ cd $TELETRAAN_ROOT/deploy-service
  $ mvn clean package -DskipTests  
```
 - Run docker-compose
```
  $ cd $TELETRAAN_ROOT/
  $ docker-compose up
```
 - Run docker-compose without mysql database
```
  $ cd $TELETRAAN_ROOT/
  $ docker-compose up
```
 - Provision database (Only required on first time)
```
 $ docker exec teletraan_mysql /var/teletraan/tools/deploydb.sh
```
 - Upgrade database (When there is a DB schema change or pull a new version)
```
 $ docker exec teletraan_mysql /var/teletraan/tools/upgrade.sh
```
Access http://localhost:8888 to start use Teletraan on your local development environment. 
