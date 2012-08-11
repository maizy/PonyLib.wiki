# Installation (Mac OS X 10.7, Macports)

## Install pre-requirements

    sudo port install python-27 py27-virtualenv mysql55 mysql55-server
    sudo easy_install-2.7 -U virtualenv

## Install ponylib

### A. choose parent folder (for example at your home dir)

    cd ~/


### B. Clone repository

    git clone git://github.com/maizy/PonyLib.git ponylib

    
### C. Create & activate virtualenv

    virtualenv-2.7 --distribute --python=/opt/local/bin/python2.7 ponylib
    cd ponylib
    source bin/activate

### D. Add mysql_config
Add symlink to mysql_config

    ln -s /opt/local/lib/mysql55/bin/mysql_config bin/mysql_config

Check that mysql_config in your PATH

    which mysql_config


### E. Install requirements
    
    pip install -r requirements.txt
    
### F. Configure

    cp settings/settings_db.py.example settings/settings_db.py
    nano settings/settings_db.py
    
    cp settings/settings_lang.py.example settings/settings_lang.py
    nano settings/settings_lang.py
    
    cp settings/settings_time_zone.py.example settings/settings_time_zone.py
    nano settings/settings_time_zone.py
    
### G. DB, migration
 
Add database and user.

Migrate:

    src/manage.py syncdb
    src/manage.py migrate