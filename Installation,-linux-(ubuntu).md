# Installation (Ubuntu)

_Tested on 12.04 Ubuntu Server_.

## Install pre-requirements

    sudo apt-get install python2.7 python-setuptools build-essential libxml2-dev libxslt-dev
    sudo easy_install -U virtualenv
    
    #for PostgreSQL
    sudo apt-get install postgresql-server-dev-9.1

## Install ponylib

### A. choose project folder (for example at your home dir)

    cd ~/


### B. Clone repository

    git clone git://github.com/maizy/PonyLib.git ponylib

    
### C. Create & activate virtualenv

    virtualenv --python=/usr/bin/python2.7 --distribute ponylib
    cd ponylib
    source bin/activate

### D. Install requirements
    
    #simple
    pip install -r requirements.txt
    
    #or with PostgreSQL
    pip install -r requirements_postgre.txt
    
    #or with MySQL
    pip install -r requirements_mysql.txt
    
    # (may takes a few minutes)
    
### E. Configure

    cp settings/settings.json.example settings/settings.json
    nano settings/settings.json
    
### F. DB, migration, search engine
 
Add database and user at yout RDBMS.
Then run:

    fab install

Then setup search engine:

    fab search.setup_engine

### G. Add Fast-CGI server init.d launcher and nginx host

TODO.

Examples from Worksprint should be helpful: [Nginx host](https://github.com/maizy/WorkSprint/blob/master/src/sys-conf-examples/etc/nginx/sites-available/worksprint), [init.d script](https://github.com/maizy/WorkSprint/blob/master/src/sys-conf-examples/etc/init.d/worksprint), [defaults file](https://github.com/maizy/WorkSprint/blob/master/src/sys-conf-examples/etc/default/worksprint).