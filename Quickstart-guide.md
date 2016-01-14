### Quick Start
Teletraan is currently supported on Mac OS X and Linux.

### Quickstart Installation

### Vagrant Option
[If you have Vagrant installed](http://www.vagrantup.com/downloads), you can install and run Teletraan quickstart with a few short commands. Depending on your system, it may ask for your computer admin password to install virtualbox related dependencies:

```
    $ cd teletraan/Vagrant
    $ vagrant up
```
Teletraan is currently supported on Mac OS X and Linux.

- [Set up virtualenv on your machine](http://docs.python-guide.org/en/latest/dev/virtualenvs/)

- **Install Python 2.7, Java 8, Maven**

- **Clone the Teletraan Repo** :
  ```
  $ git clone https://github.com/pinterest/teletraan.git
  ```
- **In memory database setup:** only used for quickstart

For the quickstart guide, it is fine to use an in memory database. If you would like to use your real mySQL database as you would in production, check out the mySQL installation instruction in the [production installation guide](https://github.com/pinterest/teletraan/wiki/Installation). Note you will lose your database every time you restart your Teletraan server. Uncomment the first two items under the db section in deploy-service/teletraan/bin/server.yaml and comment out the rest of the items like so:
```
#===============================
# Mysql connection config
#===============================
db:
  # Embedded Mysql is for demo or development purpose only. Use the official
  # Mysql backend for production usage.
  type: embedded

  # If reload is true, will recreate database from scratch everytime server starts
  reload: true

  # Use the following directives for Mysql backend
  #type: mysql
  #host: localhost
  #port: 3306
  #userName: root
  #password:
  #pool: 10:50:20:5
```

- **Compile the and run Teletraan server**:
```
  $ cd deploy-service
  $ mvn clean package -DskipTests
  $ ./teletraanservice/bin/run_server.sh
```

- **Install and run Deploy Board**: Use your virtualenv
```
 (venv)$ cd deploy-board
 (venv)$ pip install -r requirements.txt
 (venv)$ ./run.sh
```

- **Install Deploy Agent requirements**: Use your virtualenv:
```
  (venv)$ cd deploy-agent
  (venv)$ python setup.py build --force
  (venv)$ python setup.py install --force
```

- **Configure Teletraan**: 
Now that we have Teletraan up and running, we need to configure it. 

1) Visit your now locally running Teletraan page: [http://127.0.0.1:8888/](http://127.0.0.1:8888/).

2) [Create a new environment](https://github.com/pinterest/teletraan/wiki/Creating-a-new-environment) setting the Env name to 'deploy-sentinel' and the Stage name to 'canary'.

3) Click the 'Configure' button in the left action menu. Then click the 'Capacity' button.

4) Here we can let Teletraan know some host information. Hosts deployed to by Teletraan require a 'host-info' file with this identifying data. For our quickstart build we are using a group we named 'deploy-sentinel'. Fill in 'deploy-sentinel' in the group field and click the 'Save' button.
![](https://github.com/pinterest/teletraan/blob/master/docs/misc/images/QuickstartCapacity.png)

- **Publish the quickstart build**: publish our local quickstart build to Teletraan. You publish builds to Teletraan with a POST request containing a build object. Our quickstart script publishes our example quickstart build for you:
  ```
  $ cd deploy-sentinel
  $ make quickstart
  ```

- **Deploy the quickstart build**: Let's deploy! 

1) Visit you deploy-sentinel environment page [http://127.0.0.1:8888/env/deploy-sentinel/](http://127.0.0.1:8888/env/deploy-sentinel/).

2) You will notice a new build is available under the 'Builds to Deploy' tab on the left. Click this new build you published and then click 'Deploy It'. Alternatively you can click 'Create Deploy', select your build from the list, and then click the revealed 'Deploy It' button. Accept the deploy confirmation modal. 

- **Run deploy agent**: Your build is ready to deploy! But nothing will happen unless Deploy Agent is running. The -f flag here is specifying a custom local quickstart agent.conf file.

```
(venv)$ cd deploy-agent
(venv)$ python setup.py build --force
(venv)$ python setup.py install --force
(venv)$ deploy-agent -f ../deploy-sentinel/agent.conf &

```
Returning to your web browser, you can now see the progress of your deploy! The page will refresh automatically every so often (default is 30 seconds). Deploy agent will untar the build in the /tmp/deploy-sentinel directory and run all the deploy scripts found there. The quickstart build contains the default django mysite code. In our example, the POST-RESTART script executes the command to run it. When you use Teletraan on your own, you can set these deploy scripts to execute anything you would like.   

You can follow along in the deploy-agent log to see it execute the contents of each of the script files:
```
(venv)$ tail -f deploy-agent.log
```

- **Visit your Teletraan deployed webapp**: Visit [http://127.0.0.1:8000/](http://127.0.0.1:8000/)