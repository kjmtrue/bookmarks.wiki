# Master
`vi /etc/my.cnf`
or
`vi /etc/my.cnf.d/server.cnf`

```
[mariadb]
event-scheduler = on
bind-address = 172.17.0.1
server-id = 1

log-bin
binlog-format=row
binlog-do-db=dwh_prod
binlog-ignore-db=mysql
binlog-ignore-db=test

sync_binlog=0
expire_logs_days=2
```

**Tạo user replication**
```
GRANT REPLICATION SLAVE ON *.* TO 'slave_user'@'172.16.0.2' IDENTIFIED BY 'p@ssword';
FLUSH PRIVILEGES;
```

# Slave
```
event_scheduler=off
bind-address = 172.17.0.2
server-id=2

log-bin
binlog-format=row
binlog-do-db=dwh_prod
binlog-ignore-db=mysql
binlog-ignore-db=test

transaction-isolation=read-committed
sync_binlog=0
expire_logs_days=2
```

```
CHANGE MASTER TO 
MASTER_HOST='172.17.0.1',
MASTER_USER='slave_user', 
MASTER_PASSWORD='p@ssword', 
MASTER_LOG_FILE='m01-bin.000001', 
MASTER_LOG_POS=827;
```

**Start Slave**
```
START SLAVE
```

**View Status**
```
SHOW SLAVE STATUS\G
```

# Multi-Source Replication
Edit my.cnf
```
gtid-domain-id=1
gtid-ignore-duplicates=ON
```

```
CHANGE MASTER 's-102' TO  MASTER_HOST='192.168.56.102', 
 MASTER_USER='repl', MASTER_PASSWORD='repl',
 master_use_gtid=slave_pos;
```

Start Slave
```
START SLAVE 's-102';
```

Show Status
```
SHOW SLAVE 's-102' STATUS\G
```

ALL
```
SHOW ALL SLAVES STATUS\G
STOP ALL SLAVES;
START ALL SLAVES;
```
### Fix error
```
STOP SLAVE 'newshop'; SET @@default_master_connection = 'newshop'; SET GLOBAL SQL_SLAVE_SKIP_COUNTER = 1; START SLAVE 'newshop'; SET @@default_master_connection = '';
```

[How To Skip Certain Errors In MySQL Replication](https://www.howtoforge.com/how-to-skip-certain-errors-in-mysql-replication)