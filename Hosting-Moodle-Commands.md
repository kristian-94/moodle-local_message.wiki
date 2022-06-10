Welcome to the moodle-local_message wiki!

Hosting Moodle Commands
```
sudo service --status-all
sudo cat /home/bitnami/bitnami_credentials
mysql -u root -penLPFSP1GdgJ

cd /opt
git clone git://git.moodle.org/moodle.git

cd moodle
git branch -a
git branch --track MOODLE_311_STABLE origin/MOODLE_311_STABLE
git checkout MOODLE_311_STABLE


mkdir /var/moodledata
chmod -R 777 /var/moodledata

sudo /opt/bitnami/apache2/bin/apachectl -M


vim  /opt/bitnami/apache2/conf/bitnami/bitnami.conf
cd /opt/bitnami/apache2/htdocs/

sudo mv /opt/moodle/* /home/bitnami/htdocs
sudo mv /opt/moodle/.* /home/bitnami/htdocs

cp config-dist.php config.php

*/1 * * * * sudo su daemon -s /bin/sh -c "/opt/bitnami/php/bin/php /home/bitnami/htdocs/admin/cli/cron.php > /dev/null"
```