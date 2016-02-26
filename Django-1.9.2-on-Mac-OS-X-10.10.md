# Installation

* Clicky install python 2.7.11 pkg from python.org (comes with pip).
* Upgrade pip 0.8.2. `pip install --upgrade pip`
* Install virtualenv 14.0.6. `pip install virtualenv`
* Create a virtualenv.`cd ~ && virtualenv speeltuin`
* Activate the virtualenv. `. ~/speeltuin/bin/activate`
* Install django 1.9.2. `pip install django`
* Clicky install MySQL 5.7.11 dmg from Oracle website. Mark down the temporary root password!
* Start the MySQL service. `sudo launchctl load -F /Library/LaunchDaemons/com.oracle.oss/mysql.mysqld.plist`
* Open a MySQL prompt. `/usr/local/mysql-5.7.11-osx.../bin/mysql`
* Change the temporary MySQL root password into something permanent.
* Add mysql binaries to path. Needed because otherwise Add a line `/usr/local/mysql/bin` to the bottom of `/etc/paths`.
* Install the python mysqlclient package `pip install mysqlclient`.
* This will fail. You will be prompted to install clang from xcode tools. Accept that.
* Try to install the python mysqlclient package again `pip install mysqlclient`. Should work now.
* Install Sequel pro.
* Add user speeltuin/pass speeltuin using Sequel pro. Give it appropriate global privileges.

# Playing with it
* Change to the playground directory. `cd ~/speeltuin`
* Activate the python virtual environment. `. bin/activate`. If successful, your prompt will change to something like `(speeltuin):~$`.
* Follow the django tutorial. Some hints:
  * Remember to use Ctrl-C to stop a running process/test server in the terminal.
  * Database user name and password are speeltuin/speeltuin. `127.0.0.1` should work fine for database host. 