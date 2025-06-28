# Tuning MySQL database

## Access to database
```
docker compose exec db bash

mysql -uuser -ppassword
show databases;
use demo;

show tables;
select * from users;
select count(*) from users;
```

## Use Innodb (Default inMySQL 5.5+ )
```
SHOW TABLE STATUS WHERE Name='users';
```

## Create Proper Indexes

Explain your query !!
```
EXPLAIN SELECT * FROM users WHERE name = 'User_500';
```

Create index
```
CREATE INDEX idx_users_name ON users(name);
```

### Enable Slow Query Log
```
SHOW VARIABLES LIKE 'slow_query%';
```

Config in file `my.cnf`
```
slow_query_log = 1
slow_query_log_file = /var/log/mysql/slow.log
long_query_time = 0.5
```

