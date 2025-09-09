````markdown
## Part 1: Master → Slave Replication

### 1. Install MySQL on Both Servers
- **Master (192.168.19.145)**
```bash
sudo apt update
sudo apt install mysql-server -y
````

* **Slave (192.168.19.144)**

```bash
sudo apt update
sudo apt install mysql-server -y
```

---

### 2. Configure Master Server (192.168.19.145)

#### 2.1 Edit MySQL Configuration

File: `/etc/mysql/mysql.conf.d/mysqld.cnf`

```ini
bind-address = 0.0.0.0
server-id = 1
log_bin = /var/log/mysql/mysql-bin.log
binlog_do_db = database_name   # optional
```

#### 2.2 Restart MySQL

```bash
sudo systemctl restart mysql
```

#### 2.3 Create Replication User

```sql
CREATE USER 'replicator'@'%' IDENTIFIED BY 'password';
GRANT REPLICATION SLAVE ON *.* TO 'replicator'@'%';
FLUSH PRIVILEGES;
```

#### 2.4 Get Master Status

```sql
SHOW MASTER STATUS;
```

> Note the **File** and **Position** values.

---

### 3. Configure Slave Server (192.168.19.144)

#### 3.1 Edit MySQL Configuration

File: `/etc/mysql/mysql.conf.d/mysqld.cnf`

```ini
server-id = 2
relay_log = /var/log/mysql/mysql-relay.log
log_bin = /var/log/mysql/mysql-bin.log
read_only = 1
super_read_only = 1

# Replicate specific table
replicate-do-table = your_db.table

# Or replicate only a database
replicate-do-db = your_db
```

#### 3.2 Restart MySQL

```bash
sudo systemctl restart mysql
```

#### 3.3 Configure Replication

```sql
CHANGE MASTER TO
    MASTER_HOST='192.168.19.145',
    MASTER_USER='replicator',
    MASTER_PASSWORD='password',
    MASTER_LOG_FILE='mysql-bin.000001',
    MASTER_LOG_POS=154;

START SLAVE;
```

#### 3.4 Check Slave Status

```sql
SHOW SLAVE STATUS\G
```

Look for:

* `Slave_IO_Running: Yes`
* `Slave_SQL_Running: Yes`

---

### 4. Test Replication

On **Master**:

```sql
CREATE DATABASE test_db;
USE test_db;
CREATE TABLE test_table (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(255));
INSERT INTO test_table (name) VALUES ('Replication Test');
```

On **Slave**:

```sql
SHOW DATABASES;
USE test_db;
SHOW TABLES;
SELECT * FROM test_table;
```

---

## Part 2: Master ↔ Master Replication

### Assumptions

* **Master 1**: 192.168.19.145 (already master in master-slave setup)
* **Master 2**: 192.168.19.147 (new)

---

### 1. Configure Master 1 (192.168.19.145)

Edit `/etc/mysql/mysql.conf.d/mysqld.cnf`:

```ini
server-id = 1
log_bin = /var/log/mysql/mysql-bin.log
binlog_do_db = database_name   # optional
auto_increment_increment = 2
auto_increment_offset = 1
```

Restart:

```bash
sudo systemctl restart mysql
```

Create replication user:

```sql
CREATE USER 'replicator2'@'%' IDENTIFIED BY 'password';
GRANT REPLICATION SLAVE ON *.* TO 'replicator2'@'%';
FLUSH PRIVILEGES;
```

---

### 2. Configure Master 2 (192.168.19.147)

Edit `/etc/mysql/mysql.conf.d/mysqld.cnf`:

```ini
server-id = 2
log_bin = /var/log/mysql/mysql-bin.log
binlog_do_db = database_name   # optional
auto_increment_increment = 2
auto_increment_offset = 2

# Optional filters
replicate-do-table = your_db.table
replicate-do-db = your_db
```

Restart:

```bash
sudo systemctl restart mysql
```

Create replication user:

```sql
CREATE USER 'replicator1'@'%' IDENTIFIED BY 'password';
GRANT REPLICATION SLAVE ON *.* TO 'replicator1'@'%';
FLUSH PRIVILEGES;
```

---

### 3. Configure Master 2 as Slave of Master 1

Use `SHOW MASTER STATUS;` from Master 1.

```sql
CHANGE MASTER TO
    MASTER_HOST='192.168.19.145',
    MASTER_USER='replicator2',
    MASTER_PASSWORD='password',
    MASTER_LOG_FILE='mysql-bin.000001',
    MASTER_LOG_POS=154;

START SLAVE;
```

Check:

```sql
SHOW SLAVE STATUS\G
```

---

### 4. Configure Master 1 as Slave of Master 2

Use `SHOW MASTER STATUS;` from Master 2.

```sql
CHANGE MASTER TO
    MASTER_HOST='192.168.19.147',
    MASTER_USER='replicator1',
    MASTER_PASSWORD='password',
    MASTER_LOG_FILE='mysql-bin.000001',
    MASTER_LOG_POS=154;

START SLAVE;
```

Check:

```sql
SHOW SLAVE STATUS\G
```

---

### 5. Test Replication

On **Master 1**:

```sql
CREATE DATABASE test_db_master1;
USE test_db_master1;
CREATE TABLE test_table (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(255));
INSERT INTO test_table (name) VALUES ('Master 1 Data');
```

Verify on **Master 2**:

```sql
SHOW DATABASES;
USE test_db_master1;
SHOW TABLES;
SELECT * FROM test_table;
```

On **Master 2**:

```sql
CREATE DATABASE test_db_master2;
USE test_db_master2;
CREATE TABLE test_table (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(255));
INSERT INTO test_table (name) VALUES ('Master 2 Data');
```

Verify on **Master 1**:

```sql
SHOW DATABASES;
USE test_db_master2;
SHOW TABLES;
SELECT * FROM test_table;
```

✅ Now both masters replicate each other, while Master-Slave replication remains intact.

---

## Part 3: Database Name Rewrite

### 1. Ensure Target Database Exists

On the slave:

```sql
CREATE DATABASE dbname;
```

---

### 2. Update Slave Configuration

Edit `/etc/mysql/mysql.conf.d/mysqld.cnf`:

```ini
# Rewrite database name from source_db (master) → dbname (slave)
replicate-rewrite-db = source_db->dbname

# Optional: filter only this database
replicate-do-db = dbname
```

Restart:

```bash
sudo systemctl restart mysql
```

---

### 3. Configure Slave Replication

After restart, configure slave to connect to master as usual:

```sql
CHANGE MASTER TO ...;
START SLAVE;
```

---

### 4. Verify Replication

Make changes in `source_db` on master, then check on slave:

```sql
USE dbname;
SHOW TABLES;
SELECT * FROM your_table;
```

---

### Additional Considerations

* **Replication Mode**: works when default database context is set. Fully-qualified names may bypass rewrite.
* **Row-Based vs Statement-Based**: works with both, but test carefully.

---

### 5. Dump & Restore with Rewrite

Take backup from source and restore with renamed DB.

**Dump source DB**:

```bash
mysqldump -u root -p --databases source_db > source_dump.sql
```

**Optional: rewrite DB name in dump**:

```bash
sed -i 's/`source_db`/`target_db`/g' source_dump.sql
```

**Restore on target**:

```bash
mysql -u root -p < source_dump.sql
```

---

# ✅ Summary

* **Master-Slave Replication** keeps a copy of data on another server.
* **Master-Master Replication** provides two-way replication.
* **Database Name Rewrite** allows replicating into a different schema name on slave.

```

```
