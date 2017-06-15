# Backup
docker exec CONTAINER /usr/bin/mysqldump -u root --password=root DATABASE > backup.sql

# Restore
cat backup.sql | docker exec -i CONTAINER /usr/bin/mysql -u root --password=root DATABASE

参考：
https://gist.github.com/spalladino/6d981f7b33f6e0afe6bb

定时执行：
http://www.cnblogs.com/feichexia/p/MysqlDataBackup.html

定时参考：
http://www.cnblogs.com/maybo/p/5183753.html