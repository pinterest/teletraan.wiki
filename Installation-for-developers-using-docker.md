This is the instruction for setting up Teletraan for development using docker and docker-compose. By executing docker-compose command, it will bring up teletraan server, deployboard and database (optional) the same time. 

### Clone the Teletraan Repo

  ```
  $ git clone https://github.com/pinterest/teletraan.git
  ```
We assume $TELETRAAN_ROOT points to the teletraan code base in this doc.

### Develop with Docker Compose

- **Install [Java 8] (http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) and [Maven](https://maven.apache.org/download.cgi)**
  Java and Maven are used to compile Teletraan server code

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

 - Run docker-compose
```
  $ cd $TELETRAAN_ROOT/
  $ docker-compose up
```
 Alternatively, you could also start Teletraan without database. Teletraan will use a file-based embedded database in this case. Notice you do not need to provision and upgrade database if you choose to use the embedded database. 
```
  $ cd $TELETRAAN_ROOT/
  $ docker-compose -f docker-compose-no-db.yml up
```
 - (optional) Provision database (Only required on first time)
```
 $ docker exec teletraan_mysql /var/teletraan/tools/deploydb.sh
```
 - (optional) Upgrade database (When there is a DB schema change or pull a new version)
```
 $ docker exec teletraan_mysql /var/teletraan/tools/upgrade.sh
```
Access http://localhost:8888 to start use Teletraan on your local development environment. 
