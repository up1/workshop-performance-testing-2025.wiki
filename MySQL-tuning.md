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

## Analyze and optimize tables
* Keeps MySQL’s query planner smart

```
ANALYZE TABLE users;
OPTIMIZE TABLE users;


# Optimize after deleted data !!
```

## Create Proper Indexes

Query data
```
SELECT count(*) FROM users;

SELECT * FROM users WHERE name = 'User_500';
```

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

### Limit max connections
```
max_connections = 100
```

### Use connection pool in Go code 
```
db.SetMaxOpenConns(20)
db.SetMaxIdleConns(10)
db.SetConnMaxLifetime(5 * time.Minute)
```

