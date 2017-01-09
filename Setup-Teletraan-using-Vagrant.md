This is the instructions for setting up Teletraan for development in Vagrant environment.

- **Setup vagrant environment** (only required for the first time):
  ```
  $ cd $TELETRAAN_ROOT/vagrant
  $ vagrant up
  ```
With Vagrant, you do not need to install java, mysql, python; you do not need to configure mysql, virtualenv or install requirement.txt. All you need is to build and start all the services.

- **Log in vagrant box**:
  ```
  $ cd $TELETRAAN_ROOT/vagrant
  $ vagrant ssh
  ```

- **Compile the Teletraan server code**:
  ```
  $ cd teletraan/deploy-service
  $ mvn clean package -DskipTests
  ```

- **Run Teletraan server**:
  ```
  $ cd teletraan/deploy-service
  $ ./teletraanservice/bin/run.sh start
  ```

- **Run Deploy Board**:
  ```
  $ cd teletraan/deploy-board
  $ ./run.sh start
  ```

With Teletraan server and Deploy Board running, you can now checkout the Teletraan UI [at the default local address](http://127.0.0.1:8888/).
