1. run `nano /etc/opkg/base-feeds.conf`
2. Add these three lines:

`src/gz all http://repo.opkg.net/edison/repo/all
src/gz edison http://repo.opkg.net/edison/repo/edison
src/gz core2-32 http://repo.opkg.net/edison/repo/core2-32`

3. run `opkg update`
4. run `opkg install mariadb`
5. run `opkg install boost`
5. start server with `mysqld -user=mysql &`

### Installing C++ Connector
1. run `https://dev.mysql.com/get/Downloads/Connector-C++/mysql-connector-c++-1.1.6-linux-glibc2.5-x86-64bit.tar.gz`