### Installation

Teletraan can be run on Mac OS X and Linux. 

This is the installation guide for setting up Teletraan for development. The guide is modularized into Teletraan server, deploy board, and deploy agent.

### Clone the Teletraan Repo

  ```
  $ git clone https://github.com/pinterest/teletraan.git
  ```
We assume $TELETRAAN_ROOT points to the teletraan code base in this doc.

### Develop with Docker

https://github.com/pinterest/teletraan/wiki/Setup-Teletraan-using-Docker-and-Docker-compose

### Develop with Vagrant

https://github.com/pinterest/teletraan/wiki/Setup-Teletraan-using-Vagrant

### Develop directly on host

https://github.com/pinterest/teletraan/wiki/Setup-Teletraan-directly-on-host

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
