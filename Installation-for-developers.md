### Installation

Teletraan can be run on Mac OS X and Linux. 

This is the installation guide for setting up Teletraan for development. The guide is modularized into Teletraan server, deploy board, and deploy agent.

### Clone the Teletraan Repo

  ```
  $ git clone https://github.com/pinterest/teletraan.git
  ```
We assume $TELETRAAN_ROOT points to the teletraan code base in this doc.

### (Optional) Develop with Docker Compose
Tested with MacOS X El Capitan+Docker for Mac (1.12.1). If you have a local MySql installed and running, you need
to stop it.

- **Install [Java 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html), [Maven](https://maven.apache.org/download.cgi) and [mySQL](https://dev.mysql.com/usingmysql/get_started.html)**


-  Clone the Teletraan Repro as above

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
 - Provision database (Only required on first time)
```
 $ docker exec teletraan_mysql /var/teletraan/tools/deploydb.sh
```
 - Upgrade database (When there is a DB schema change or pull a new version)
```
 $ docker exec teletraan_mysql /var/teletraan/tools/upgrade.sh
```

Deploy board can be accessed on http://localhost:8888 


### (Optional) Install everything in Vagrant

If you prefer to use Vagrant, 
  ```
  $ cd $TELETRAAN_ROOT/vagrant
  $ vagrant up
  ```
With Vagrant, you do not need to install java, mysql, python; you do not need to configure mysql, virtualenv or install requirement.txt. All you need is to build and start all the services.

### Install and run Teletraan service

- **Install [Java 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html), [Maven](https://maven.apache.org/download.cgi) and [mySQL](https://dev.mysql.com/usingmysql/get_started.html)**

- **mySQL database setup (optional)**: Note: Teletraan supports embedded mysql for easy development. If you prefer to use embedded mysql, you can skip mySQL setup. See [Server config](https://github.com/pinterest/teletraan/blob/master/deploy-service/teletraanservice/bin/server.yaml) for more details.

Setup your database schema: 
```
  $ mysql -uroot
  $ source $TELETRAAN_ROOT/deploy-service/common/src/main/resources/sql/deploy.sql; 
```

- **Compile the Teletraan server code**:
```
  $ cd $TELETRAAN_ROOT/deploy-service
  $ mvn clean package -DskipTests
```
For typical development cycle, you want to run unit test by "mvn clean package". Notice that we use embedded mysql in the unit tests. Sometimes the embedded mysql will not shutdown properly, and make the build/test stuck. Clean up the database file usually resolve the issue:
```
rm -fr /private/tmp/deploy-unit-test/
```
- **Run Teletraan server**:
```
 $ cd $TELETRAAN_ROOT/deploy-service
 $ ./teletraanservice/bin/run.sh start
```
We do not recommend to run this script in production. See [Integrate with Teletraan](https://github.com/pinterest/teletraan/wiki/Integrate-with-Teletraan) for more details on running Teletraan in production.

### Install and run Deploy Board

- **Install Python 2.7 and [set up virtualenv](http://docs.python-guide.org/en/latest/dev/virtualenvs/)**

    [Click here for example instructions on installing Python on Mac OS X](http://docs.python-guide.org/en/latest/starting/install/osx/)

- **Install Deploy Board requirements**: Assume your virtualenv is created under $PATH/deploy_venv
```
 (deploy_venv)$ cd $TELETRAAN_ROOT/deploy-board
 (deploy_venv)$ pip install -r requirements.txt
```

- **Run Deploy Board**:
```
 (deploy_venv)$ cd $TELETRAAN_ROOT/deploy-board
 (deploy_venv)$ ./run.sh start
```
We do not recommend to run this script in production. See [Integrate with Teletraan](https://github.com/pinterest/teletraan/wiki/Integrate-with-Teletraan) for more details on running Teletraan in production.

- With Teletraan server and Deploy Board running, you can now checkout the Teletraan UI [at the default local address](http://127.0.0.1:8888/).

### Deploy Agent (optional)
- **Install Deploy Agent requirements**: Assume your virtualenv is created under $PATH/agent_venv
```
  (agent_venv)$ cd $TELETRAAN_ROOT/deploy-agent
  (agent_venv)$ python setup.py build --force
  (agent_venv)$ python setup.py install --force
```
This instruction is used only for development purpose. To install and run deploy agents on each of your production machines, see [Integrate with Teletraan](https://github.com/pinterest/teletraan/wiki/Integrate-with-Teletraan) for more details

### How to upgrade DB schema
- **Be sure to backup your DB before schema upgrade** Once you sync up to the latest code, or the specific SHA, simply run tools/mysql/upgrade should be enough.  
```
cd tools/mysql
./upgrade.sh [-H|--host HOST] [-P|--port PORT] [-u|--user USERNAME] [-p|--password PASSWORD] [-d|--database DATABASE]
```
