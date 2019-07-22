## All users
1. Using your favourite editor, uncomment this line in `config/env/development.js`: 

**db: "mongodb://localhost:27017/nodegoat"**

## For Debian-based users
2. Change export PATH to wherever the `mongodb-src-r4.0.10 folder` is located at 
* Default Location: `/home/$USER/NodeGoat/mongodb-src-r4.0.10`
* Run: `export PATH=/home/$USER/NodeGoat/mongodb-src-r4.0.10/bin:$PATH`

_E.g. if user is vagrant, then: `export PATH=/home/vagrant/NodeGoat/mongodb-src-r4.0.10/bin:$PATH`_

### Note
* To check if mongodb is running normally, run: `cat /var/log/mongodb/mongod.log`.

_Check for this line: `[initandlisten] waiting for connections on port 27017`_

* To reset db to default settings: `grunt db-reset:development`