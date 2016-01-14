### Quick Start
Teletraan is currently supported on Mac OS X and Linux.

### Vagrant Option
[If you have Vagrant installed](http://www.vagrantup.com/downloads), you can install and run Teletraan quickstart using vagrant. Depending on your system, it may ask for your computer admin password to install virtualbox related dependencies:

```
    $ git clone https://github.com/pinterest/teletraan.git
    $ cd teletraan/deploy-sentinel
    $ vagrant up
```

### Manual Option

- [Set up virtualenv on your machine](http://docs.python-guide.org/en/latest/dev/virtualenvs/)

- **Install Python 2.7, Java 8**

- **Download and run [quickstart.sh](dfdfdgfdgg)**

### Run Demo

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
(agent_venv)$ deploy-agent

```
Returning to your web browser, you can now see the progress of your deploy! The page will refresh automatically every so often (default is 30 seconds). Deploy agent will untar the build in the /tmp/deploy-sentinel directory and run all the deploy scripts found there. The quickstart build contains the default django mysite code. In our example, the POST-RESTART script executes the command to run it. When you use Teletraan on your own, you can set these deploy scripts to execute anything you would like.   

You can follow along in the deploy-agent log to see it execute the contents of each of the script files:
```
(agent_venv)$ tail -f /tmp/deployd/logs/deploy-agent.log
```

- **Visit your Teletraan deployed application**: Visit [http://127.0.0.1:8000/](http://127.0.0.1:8000/)