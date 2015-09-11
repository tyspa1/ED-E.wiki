### Add new package repository:
1. run `nano /etc/opkg/base-feeds.conf`
2. Add these three lines:

`src/gz all http://repo.opkg.net/edison/repo/all`

`src/gz edison http://repo.opkg.net/edison/repo/edison`

`src/gz core2-32 http://repo.opkg.net/edison/repo/core2-32`

### Install required packages
3. run `opkg update`
4. run `opkg install mariadb`
5. run `opkg install boost`
6. run `opkg install boost-dev`
6. run `opkg install libmysqlclient-dev`

### Install C++ Connector
1. run `wget http://dev.mysql.com/get/Downloads/Connector-C++/mysql-connector-c++-1.1.6.tar.gz`
2. extract with `tar -zxvf mysql-connector-c++-1.1.6.tar.gz`
3. Switch directories `cd mysql-connector-c++-1.1.6`
4. `cmake .`
5. `make`
6. `make install`