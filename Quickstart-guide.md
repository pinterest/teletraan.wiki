### Quick Start
Teletraan is currently supported on Mac OS X and Linux.

### Vagrant Option
[If you have Vagrant installed](http://www.vagrantup.com/downloads), you can install and run Teletraan quickstart using vagrant. Depending on your system, it may ask for your computer admin password to install virtualbox related dependencies. Once you have vagrant installed, run the following commands:

```
    $ git clone https://github.com/pinterest/teletraan.git
    $ cd teletraan/deploy-sentinel
    $ vagrant up
    $ vagrant ssh
    $ cd ~/teletraan-demo
```
And then jump to [Run Demo](https://github.com/pinterest/teletraan/wiki/Quickstart-Guide#run-demo) section.

### Manual Option

- **Install Python 2.7, Java 8**

- [Set up virtualenv on your machine](http://docs.python-guide.org/en/latest/dev/virtualenvs/)

- **Download and run [quickstart.sh](dfdfdgfdgg)**

```
#!/bin/bash -ex
#
# This script downloads, installs, and runs the needed files for the Teletraan quickstart demo

echo "Download and running Teletraan services..."

RELEASE_VERSION=v1.0.1
DEPLOY_SERVICE_VERSION=fdd68c0
DEPLOY_BOARD_VERSION=fdd68c0
DEPLOY_SENTINEL_VERSION=fdd68c0
AGENT_VERSION=1.2.2

rm -fr ~/teletraan-demo
rm -fr /tmp/teletraan
rm -fr /tmp/deployd
rm -fr /tmp/deploy-board

cd ~
mkdir -p teletraan-demo

cd ~/teletraan-demo
mkdir -p deploy-service
curl -L https://github.com/pinterest/teletraan/releases/download/${RELEASE_VERSION}/teletraan-service-${DEPLOY_SERVICE_VERSION}.tar.gz | tar zxf - -C deploy-service
echo "Teletraan server downloaded"
sed -i '' 's/type: mysql/#type: mysql/' ./deploy-service/bin/server.yaml
sed -i '' 's/host: localhost/#host: localhost/' ./deploy-service/bin/server.yaml
sed -i '' 's/port: 3306/#port: 3306/' ./deploy-service/bin/server.yaml
sed -i '' 's/userName: root/#userName: root/' ./deploy-service/bin/server.yaml
sed -i '' 's/password:/#password:/' ./deploy-service/bin/server.yaml
sed -i '' 's/pool: 10:50:20:5/#pool: 10:50:20:5/' ./deploy-service/bin/server.yaml
sed -i '' 's/#type: embedded/type: embedded/' ./deploy-service/bin/server.yaml
sed -i '' 's/#workDir: \/tmp\/teletraan\/db/workDir: \/tmp\/teletraan\/db/' ./deploy-service/bin/server.yaml
echo "Edited server.yaml to user embedded database"
./deploy-service/bin/run.sh start
echo "Teletraan server is running"

cd ~/teletraan-demo
virtualenv ./venv
source ./venv/bin/activate
mkdir -p deploy-board
curl -L https://github.com/pinterest/teletraan/releases/download/${RELEASE_VERSION}/deploy-board-${DEPLOY_BOARD_VERSION}.tar.gz | tar zxf - -C deploy-board --strip-components=1
echo "Deploy board downloaded"
cd deploy-board
pip install -r requirements.txt
mkdir -p /tmp/deploy_board
./run.sh start
echo "Deploy board is running"

cd ~/teletraan-demo
mkdir -p deploy-sentinel
curl -L https://github.com/pinterest/teletraan/releases/download/${RELEASE_VERSION}/deploy-sentinel-${DEPLOY_SENTINEL_VERSION}.tar.gz | tar zxf - -C deploy-sentinel --strip-components=1
cd ~/teletraan-demo/deploy-sentinel
echo "Deploy sentinel downloaded"

cd ~/teletraan-demo
mkdir -p deploy-agent
curl -L https://github.com/pinterest/teletraan/releases/download/${RELEASE_VERSION}/deploy-agent-${AGENT_VERSION}.zip > ./deploy-agent/deploy-agent-${AGENT_VERSION}.zip
echo "Deploy agent downloaded"
CURRENT_PATH=${PWD}
pip install deploy-agent==${AGENT_VERSION} --find-links=file://${CURRENT_PATH}/deploy-agent/deploy-agent-${AGENT_VERSION}.zip

echo "Completed Teletraan installation. Access http://localhost:8888 to try it out!"
```
----------------------------------------------
### Run Demo

Now that we have Teletraan up and running from the Vagrant or manual setup instructions above, we need to configure it. 

1) Visit your now locally running Teletraan page: [http://localhost:8888/](http://localhost:8888/).

2) [Create a new environment](https://github.com/pinterest/teletraan/wiki/Creating-a-new-environment) setting the Env name to 'deploy-sentinel' and the Stage name to 'canary'.

3) Click the 'Capacity' button.

4) Here we can let Teletraan know some host information. Hosts deployed to by Teletraan require a 'host-info' file with this identifying data. For our quickstart build we are using a group we named 'deploy-sentinel'. Fill in 'deploy-sentinel' in the group field and click the 'Save' button.
![](https://github.com/pinterest/teletraan/blob/master/docs/misc/images/QuickstartCapacity.png)

- **Publish the quickstart build**: publish our local quickstart build to Teletraan. You publish builds to Teletraan with a POST request containing a build object. Our quickstart script publishes our example quickstart build for you:
  ```
  $ cd ~/teletraan-demo
  $ cd deploy-sentinel
  $ make publish
  ```

- **Deploy the quickstart build**: Let's deploy! 

1) Visit you deploy-sentinel environment page [http://localhost:8888/env/deploy-sentinel/](http://localhost:8888/env/deploy-sentinel/).

2) You will notice a new build is available under the 'Builds to Deploy' tab on the left. Click this new build you published and then click 'Deploy It'. Alternatively you can click 'Create Deploy', select your build from the list, and then click the revealed 'Deploy It' button. Accept the deploy confirmation modal. 

- **Run deploy agent**: Your build is ready to deploy! But nothing will happen unless Deploy Agent is running. While in your venv:
```
 $ cd ~/teletraan-demo
 $ source venv/bin/activate
 (venv)$ deploy-agent
```
Returning to your web browser, you can now see the progress of your deploy! The page will refresh automatically every so often (default is 30 seconds). Deploy agent will untar the build in the /tmp/deploy-sentinel directory and run all the deploy scripts found there. The quickstart build contains the default django mysite code. In our example, the POST-RESTART script executes the command to run it. When you use Teletraan on your own, you can set these deploy scripts to execute anything you would like.   

You can follow along in the deploy-agent log to see it execute the contents of each of the script files:
```
(venv)$ tail -f /tmp/deployd/logs/deploy-agent.log
```

- **Visit your Teletraan deployed application**: Visit [http://127.0.0.1:8000/](http://127.0.0.1:8000/)

- **To stop Teletraan server and Deployboard**:
```
    $ cd ~/teletraan-demo
    $ ./deploy-service/bin/run.sh stop
    $ ./deploy-board/run.sh stop
```