Teletraan could be run on environment support Java and Python. For development, one could set up Teletraan in Docker, Vagrant, or directly on a physical/virtual host.

### Clone the Teletraan Repo

  ```
  $ git clone https://github.com/pinterest/teletraan.git
  ```
We assume $TELETRAAN_ROOT points to the teletraan code base in this doc.

### Setup Teletraan service and Deploy board 
- [Setup Teletraan in Docker] (https://github.com/pinterest/teletraan/wiki/Setup-Teletraan-using-Docker-and-Docker-compose)
- [Setup Teletraan in Vagrant] (https://github.com/pinterest/teletraan/wiki/Setup-Teletraan-using-Vagrant)
- [Setup Teletraan directly on host] (https://github.com/pinterest/teletraan/wiki/Setup-Teletraan-directly-on-host)

### Setup deploy Agent (optional)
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
