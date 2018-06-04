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