## Install required packages

**Install Python 3 devevelopment package**

`$ sudo apt-get install python3-dev`

**Install required packages for building python libraries from requirements.txt file**

` $ sudo apt-get install -y libmysqlclient-dev libsasl2-dev libldap2-dev libssl-dev libxml2-dev libxslt1-dev libxmlsec1-dev libffi-dev pkg-config apt-transport-https virtualenv build-essential`

_**Note:**_ I am using MySQL Comunity server as the database backend. So `libmysqlclient-dev` is required. For MariaDB, and PostgreSQL the required package will be difference.

** Install Node JS 4.0 for dependecies **
Yarn requires NodeJS 4.0. Note that NodeJS 4.0 is end of life, so you may want to test with a more recent version for production setups

```
$ wget -qO- https://deb.nodesource.com/setup_4.x | sudo bash -
$ sudo apt-get install nodejs
```
**Install yarn to build asset files**
```
$ curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
$ echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
$ sudo apt-get update -y
$ sudo apt-get install -y yarn
```

## Checkout source code and create virtualenv

```
$ git clone https://github.com/ngoduykhanh/PowerDNS-Admin.git /opt/web/powerdns-admin
$ cd /opt/web/powerdns-admin
$ virtualenv -p python3 flask
```

Activate your python3 environment and install libraries:
```
$ source ./flask/bin/activate
(flask) [khanh@localhost powerdns-admin] pip install -r requirements.txt
```

_**Note:**_ Please adjust `/opt/web/powerdns-admin` to your local web application directory

## Running PowerDNS-Admin

Before running PowerDNS-Admin, make sure you have `config.py` available. You can clone it from `config_template.py` and adjust the database connection string.

Once you your `config.py` is ready. Create the database schema by running commands:

`(flask) [khanh@localhost powerdns-admin] export FLASK_APP=app/__init__.py`

`(flask) [khanh@localhost powerdns-admin] flask db upgrade`


Also, we should generate asset files:

`(flask) [khanh@localhost powerdns-admin] yarn install --pure-lockfile`

`(flask) [khanh@localhost powerdns-admin] flask assets build`

Now you can run PowerDNS-Admin by command

`(flask) [khanh@localhost powerdns-admin] ./run.py`

Open your web browser and access to `http://localhost:9191` to visit PowerDNS-Admin web interface. Register an user. The first user will be in Administrator role.

At the first time you login into the PDA UI, you will be redirected to setting page to configure the PDNS API information.

_**Note:**_ For production environment, i would recommend you to run PowerDNS-Admin with gunicorn or uwsgi instead of flask's built-in web server, take a look at WIKI page to see how to configure them.