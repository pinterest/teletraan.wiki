### Installation

Teletraan can be run on Mac OS X and Linux. 

This is the installation guide for setting up Teletraan for development. The guide is modularized into Teletraan server, deploy board, and deploy agent.

### Clone the Teletraan Repo

  ```
  $ git clone https://github.com/pinterest/teletraan.git
  ```

### (Optional) Setup everything in Vagrant

If you prefer to use Vagrant, 
  ```
  $ cd vagrant
  $ vagrant up
  ```
You can stop here if you choose to run in Vagrant host.

### Teletraan server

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
  $ mvn clean package
```

- **Run Teletraan server**:
```
 $ cd $TELETRAAN_ROOT/deploy-service
 $ ./teletraanservice/bin/run_server.sh
```
asdfdsafsadffdsfasdfsdafdsfds

### Deploy Board

- **Install Python 2.7 and [set up virtualenv](http://docs.python-guide.org/en/latest/dev/virtualenvs/)**

    [Click here for example instructions on installing Python on Mac OS X](http://docs.python-guide.org/en/latest/starting/install/osx/)

- **Install Deploy Board requirements**: Assume your virtualenv is created under $PATH/deploy_venv
```
 (deploy_venv)$ cd $TELETRAAN_ROOT/deploy-board
 (deploy_venv)$ pip install -r requirements.txt
```

- **Run Deploy Board**:
```
 (venv)$ cd $TELETRAAN_ROOT/deploy-board
 (venv)$ ./run.sh
```
asdfdasfdsafdsfdsafs

- With Teletraan server and Deploy Board running, you can now checkout the Teletraan UI [at the default local address](http://127.0.0.1:8888/).

### Deploy Agent
- **Install Deploy Agent requirements**: Assume your virtualenv is created under $PATH/agent_venv
```
  (agent_venv)$ cd $TELETRAAN_ROOT/deploy-agent
  (agent_venv)$ python setup.py build --force
  (agent_venv)$ python setup.py install --force
```
sdfdsdsfsdfdsafdsafdafdsfd
asfdsaf
