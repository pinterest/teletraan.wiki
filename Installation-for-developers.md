### Installation

This is the installation guide for running Teletraan in production. The guide is modularized into Teletraan server, deploy board, and deploy agent.

Teletraan is currently supported on Mac OS X and Linux.

- **Clone the Teletraan Repo** :
  ```
  $ git clone https://github.com/pinterest/teletraan.git
  ```

### Teletraan server

- **Install [Java 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) and [mySQL](https://dev.mysql.com/usingmysql/get_started.html)**

- **mySQL database setup**:

Setup your database schema (Note: if you followed the [quickstart guide](https://github.com/pinterest/teletraan/wiki/Quickstart-guide), undo the comments/comment out config changes you did to get the embedded database working): 
```
  $ mysql -uroot
  $ create database deploy;
  $ source deploy-service/common/src/main/resources/sql/deploy.sql; 
```

- **Compile the Teletraan server code**:
```
  $ cd deploy-service
  $ mvn clean package -DskipTests
```

- **Run Teletraan server**:
```
 $ cd deploy-service
 $ ./teletraanservice/bin/run_server.sh
```

### Deploy Board

- **Install Python 2.7 and [set up virtualenv](http://docs.python-guide.org/en/latest/dev/virtualenvs/)**

    [Click here for example instructions on installing Python on Mac OS X](http://docs.python-guide.org/en/latest/starting/install/osx/)

- **Install Deploy Board requirements**: Use your virtualenv
```
 (venv)$ cd deploy-board
 (venv)$ pip install -r requirements.txt
```

- **Run Deploy Board**:
```
 (venv)$ cd deploy-board
 (venv)$ ./run.sh
```

- With Teletraan server and Deploy Board running, you can now checkout the Teletraan webapp [at the default local address](http://127.0.0.1:8888/).

### Deploy Agent
- **Install Deploy Agent requirements**: Use your virtualenv
```
  (venv)$ cd deploy-agent
  (venv)$ python setup.py build --force
  (venv)$ python setup.py install --force
```