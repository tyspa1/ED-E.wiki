### Add new package repository:
1. run `nano /etc/opkg/base-feeds.conf`
2. Add these three lines:

`src/gz all http://repo.opkg.net/edison/repo/all`

`src/gz edison http://repo.opkg.net/edison/repo/edison`

`src/gz core2-32 http://repo.opkg.net/edison/repo/core2-32`

### Install required packages
3. run `opkg update`
5. run `opkg install boost`
6. run `opkg install boost-dev`
6. run `opkg install libmysqlclient-dev`
4. run `opkg install mariadb`