## Setting up MySQL
On Ubuntu 18.04

### Install
This will allow you to login to the root with `sudo mysql`

```
sudo apt-get install mysql-server
sudo service mysql start
mysql_secure_installation
sudo mysql
```

To stop the service use
```
sudo service mysql stop
```

### Create a database for GoDBLedger
While logged in as root
```
CREATE DATABASE ledger;
```

### Create User for GoDBLedger
Login to the mysql prompt
```
CREATE USER 'godbledger'@'localhost' IDENTIFIED BY 'password';
```
This will create the following user:
**User:** godbledger
**Pass:** password

Grant the GoDBLedger user rights to databases & logins etc
```
GRANT ALL PRIVILEGES ON * . * TO 'godbledger'@'localhost';
FLUSH PRIVILEGES;
```
Please note that in this example we are granting godbledger full root access to everything in our database. While this is helpful for explaining some concepts, it may be impractical for most use cases and could put your database’s security at high risk.

### Login to the ledger database with your GoDBLedger user
```
mysql -u godbledger -ppassword ledger
```

### Delete the User (Optional)
From within MySQL prompt
```
DROP USER ‘godbledger’@‘localhost’;
```