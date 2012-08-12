# Installation (Ubuntu)

_Tested on 10.10 Server_.

## Install pre-requirements

    sudo port install python2.7 build-essential mysql-client mysql-server libxml2-dev libxslt-dev
    sudo easy_install -U virtualenv

## Install ponylib

### A. choose parent folder (for example at your home dir)

    cd ~/


### B. Clone repository

    git clone git://github.com/maizy/PonyLib.git ponylib

    
### C. Create & activate virtualenv

    virtualenv --python=/usr/bin/python2.7 --distribute ponylib
    cd ponylib
    source bin/activate

### D. Install requirements
    
    pip install -r requirements.txt
    # (may takes a few minutes)
    
### E. Configure

    cp settings/settings_db.py.example settings/settings_db.py
    nano settings/settings_db.py
    
    cp settings/settings_lang.py.example settings/settings_lang.py
    nano settings/settings_lang.py
    
    cp settings/settings_time_zone.py.example settings/settings_time_zone.py
    nano settings/settings_time_zone.py
    
### F. DB, migration
 
Add database and user.

Migrate:

    src/manage.py syncdb
    src/manage.py migrate

### G. Add Fast-CGI server init.d launcher and nginx host

TODO.

Examples from Worksprint should be helpful: [Nginx host](https://github.com/maizy/WorkSprint/blob/master/src/sys-conf-examples/etc/nginx/sites-available/worksprint), [init.d script](https://github.com/maizy/WorkSprint/blob/master/src/sys-conf-examples/etc/init.d/worksprint), [defaults file](https://github.com/maizy/WorkSprint/blob/master/src/sys-conf-examples/etc/default/worksprint).