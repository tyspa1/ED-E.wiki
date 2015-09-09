1. run `nano /etc/opkg/base-feeds.conf`
2. Add these three lines:

`src/gz all http://repo.opkg.net/edison/repo/all
src/gz edison http://repo.opkg.net/edison/repo/edison
src/gz core2-32 http://repo.opkg.net/edison/repo/core2-32`

3. run `opkg update`
4. run `opkg install mariadb`
5. start server with `mysqld -user=mysql &`