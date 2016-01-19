To plugin Teletraan into your existing release workflow, you would need to
* [Run Teletraan Services and DeployBoard](https://github.com/pinterest/teletraan/wiki/Integrate-with-Teletraan/_edit#run-teletraan-services-and-deployboard)
* [Run DeployBoard](https://github.com/pinterest/teletraan/wiki/Integrate-with-Teletraan/_edit#run-deployboard)
* How do we run Teletraan at Pinterest (optional)
* Make service deployable
* Run Deploy Agent on every host
* Provide host_info on every host (optional)
* Publish builds

## Run Teletraan Services and DeployBoard

The [Installation](https://github.com/pinterest/teletraan/wiki/Installation-for-developers) section explains how to setup Teletraan for development. These out-of-box Teletraan service [Start Script](https://github.com/pinterest/teletraan/blob/master/deploy-service/teletraanservice/bin/run_server.sh) and [Config](https://github.com/pinterest/teletraan/blob/master/deploy-service/teletraanservice/bin/server.yaml), and, DeployBoard [Start Script](https://github.com/pinterest/teletraan/blob/master/deploy-board/run.sh) and [manage.py](https://github.com/pinterest/teletraan/blob/master/deploy-board/manage.py), are for development purpose. You are recommended to create new config files and start scripts for production. Refer to the comments in config yaml file and manage.py for more details. 

## How do we run Teletraan at Pinterest

We use Teletraan to deploy Teletraan at Pinterest. Basically we use Production Teletraan to deploy Teletraan code changes to Integration Teletraan. And then we test the new code and make sure everything is expected, and then deploy the changes to Production Teletraan using the Integration Teletraan.

As you can see in the next [Make your service application deployable](), 

## Make your service application deployable

#### Add Deploy Scripts
Teletraan can deploy services written in any programming language, as long as any of the following deploy scripts packaged into your service build artifacts:
* **PRE_DOWNLOAD**  
Before deploy agent download the build. If build download might affect your service in anyway, you might want to use this opportunity to shutdown your service first. In general this script is seldom used.
* **POST_DOWNLOAD**  
After deploy agent download the build. This script is also seldom used.
* **PRE_RESTART**  
Before deploy agent restart the service. Usually this is the time to unregister with load-balancer or service discovery, drain traffic, basically anything needs to be done before shutdown your service.
* **RESTARTING**  
Deploy agent is restarting the service. Could be just start, if service has already been stopped previously
* **POST_RESTART**   
After deploy agent restart the service. Usually this is the time to warm up cache, run smoke tests or any sanity check, register back load-balancer or service discovery, and start to receive traffic etc.     
  
Although being referred as Deploy Scripts, they can be written in any programming language, as long as they are executable. Also, even though we provided some recommendations above regard what each script should do, but you are free to use them to do just about anything you need. Sky is the limit when it comes to these Deploy Scripts. 
  
It is important that these scripts use the exact same names as above, and they are put under a specific directory _teletraan_ directly. The _teletraan_ directory will have to be top-level directory in the artifact tar ball. For example:
```
>tar tvf servicex-adb87dc.tar.gz
lib/servicex.jar
teletraan/RESTARTING
teletraan/POST_RESTART
```
Sometimes the same artifact could be used to run different services with different configurations. In this case, create different directories under the top-level _teletraan_ with the deploy environment names, and put the corresponding deploy scripts under the proper environment directories separately. For example:
```
>tar tvf service-adb87dc.tar.gz
lib/service.jar
teletraan/serverx/RESTARTING
teletraan/serverx/POST_RESTART
teletraan/servery/RESTARTING
```
#### Host level deploy cycle
```
UNKNOWN->PRE_DOWNLOAD->[DOWNLOADING]->POST_DOWNLOAD->[STAGING]->PRE_RESTART->RESTARTING->POST_RESTART->SERVING_BUILD
```
As you might have already guessed, deploy agent executes the corresponding deploy scripts (exact match) in each of the steps except DOWNLOADING and STAGING, which are reserved by Teletraan to download the build artifacts, untar, create symbolic links and change permissions etc. It is generally not recommended to mess with these build artifacts, directories, links manually on host. 

#### Pass Environment Variables to Deploy Scripts

Deploy agent passes the following environment variables to Deploy Scripts when invoking them:
* Environment Related
  * ENV_NAME
  * STAGE_NAME
* Deploy Related
  * DEPLOY_ID
  * DEPLOY_STEP
  * OPCODE
  * DEPLOY_TYPE
* Build Related
  * BUILD_COMMIT
  * BUILD_NAME
  * BUILD_REPO
  * BUILD_BRANCH
  * BUILD_ID
  * BUILD_URL
* Deploy Agent Config Related
  * TARGET
  * BUILDS_DIR

#### Customized Environment Variables  
You can also define a set of Environment Variables through [Script Config](https://github.com/pinterest/teletraan/wiki/Script-configs) in the deployboard UI. They will be passed to all the Deploy Scripts when executing them. It gives Teletraan server extra power to control deploy agents and the services. For example, one can define _LOG_LEVEL_ in the Script Config section on deployboard. Without creating a new build and deploy, one can simply change the _LOG_LEVEL_ on deployboard, restart the current deploy, and the service will start to generate different level logging.

#### Use Script Templates
Any scripts or config files with .tmpl suffix under _teletraan_ directory will be examined by Deploy Agent in STAGING step. Any variables in these files in the form of {$TELETRAAN_VALUE1:default} will either be replaced by [Script Config](https://github.com/pinterest/teletraan/wiki/Script-configs) in the deployboard UI, or if missing in the UI it will use the default value. This feature is important when these .tmpl files will be used outside Deploy Agent scripts scope. Once transformed, the .tmpl suffix will be dropped. 

## Run Deploy Agents

Deploy Agent can be run either in a long-running daemon mode or a command mode, which will exit for each run. It is up to you to decide which way to use to best fit your infrastructure. At Pinterest we use cronjob to run it every minute:
```
* * * * * /mnt/deployd_venv/bin/deploy-agent -f /etc/deployagent.conf >/var/log/deployd/deploy-start.log 2>&1
```

#### Customize Deploy Agent

Deploy Agent uses config file to customize. A sample config file could be found at [here](https://github.com/pinterest/teletraan/blob/master/deploy-agent/deployd/conf/agent.conf). In particular the following directives are worth to reiterate:
* deploy_agent_dir  
This is the directory Deploy Agent put its important deploy status files. In particular:
  * env_status
  * host_info
  * builds_dir  
This is where Deploy Agent stores every build artifacts and staging area. It will keep up to [num_builds_to_retain]() builds. More importantly, it will maintain a symbolic link /mnt/<ENV_NAME> points to the latest build. As you might have guessed, rollback to the version still on the host will simply switch the symbolic link to point to the older build bypassing the DOWNLOADING and STAGING steps.
* log_directory  
This is where Deploy Agent keeps all its logs. Particularly, _deploy-agent.log_ is the Deploy Agent's own log, and _<ENV_NAME>.log_ is the log of executing service Deploy Scripts.
* target_default_dir  
This is where Deploy Agent stores every installed builds.
* teletraan_service_url  
The URL to connect to backend deploy-service
* min_running_time  
This is the frequency when Deploy Agent talks to server every X seconds. Default is 60 seconds.
* max_sleep_interval  
The maximum number of seconds to sleep before proceeding to the next Deploy step. Default is 60 seconds.
* user_role  
This is the user name to execute the Deploy Agent to give itself correct system permission. Default is the user who executes the Deploy Agent.
* max_retry  
The maximum number of times to retry deploy steps. Default is 3 times.
* num_builds_to_retain  
The number of packages to retain under the <builds_dir> directory. Default is 2 builds.
* max_tail_bytes  
The maximum number of bytes to store the script error message. Default is 10240 bytes.

## Provide Host Info File (optional)

Deploy Agent prefers to run with a host_info file on host. Without host_info file, Deploy Agent will still be able to communicate with Teletraan server. But in this case, Deploy Agent will only provide server its hostname. One can certainly associate individual host with a particular Deploy Environment, but the real power of Teletraan comes when associating a cluster of, or a group of, hosts with a particular environment. Whenever new hosts are provisioned to be part of certain group, Teletraan will make sure these new hosts running on the same version of code as the rest of the existing members in that group. See [Capacity Config](https://github.com/pinterest/teletraan/wiki/Capacity-config) for more details on how to associate hosts and groups with certain deploy environment.   

We could make Teletraan itself to have the ability managing group membership, but we decided to have the host provisioning process to provide a host_info file on each host instead. Not only we think this is something the provisioning process should provide or should easily provide (Puppet group?), but also it simplifies Teletraan. That said, we are open to any future support of managing group membership directly through Teletraan, either through Teletraan server side tagging, or other means.

A host_info file could look like:  
```
>cat /mnt/deployd/host_info 
groups=prod,servicex
id=i-dcbcee23
host=service-x-001
```
Notice that there could be multiple groups for a host, which basically makes a group hierarchy. Teletraan supports deploying multiple services onto the same host. Combining with the group hierarchy, Teletraan provides a powerful way to deploy services to different scope of hosts. In the above example, a more basic service could be deployed to all prod hosts, including all the hosts belong to servicex. 

The location of this host_info File can be customized through Deploy Agent config file.

## Publish Builds

Add [Publish Build](https://github.com/pinterest/teletraan/wiki/Publishing-a-build) as the last step of your build pipeline. Once published, the build is available for deploys. 