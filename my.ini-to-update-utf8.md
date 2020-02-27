[mysqld]
datadir=D:/repos/Maria_DB_10.4/data
port=3306
innodb-page-size=65536
innodb_buffer_pool_size=10000M

init_connect="SET collation_connection = utf8_general_ci"
init_connect="SET NAMES utf8"
character-set-server = utf8

[client]
port=3306
plugin-dir=D:/repos/Maria_DB_10.4/lib/plugin
default-character-set=utf8

[mysql]
default-character-set=utf8

[mysqldump]
default-character-set = utf8