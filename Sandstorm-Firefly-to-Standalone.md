In progress, not finished.

## 1) Install MySQL, stop it, rename directory
```
sudo su
apt-get install mysql-server zip unzip
systemctl stop mysql
cd /var/lib
mv mysql old-mysql
```
## 2) Copy Sandstorm Firefly files
```
cd /home/user/Downloads
unzip firefly.zip
cp -pR data/lib/mysql /var/lib/
cd /var/lib
chown mysql:mysql mysql
```
Try to install some firefly compatible mysql version. Currently this does not work.
```
docker run -v "/data/lib/mysql":/var/lib/mysql --user 1000:1000 --name my -e MYSQL_ROOT_PASSWORD=secret -d mysql:5.7
```

