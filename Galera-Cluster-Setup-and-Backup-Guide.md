
````markdown

---

## Error Handling: Cluster Won’t Start After Shutdown
If the cluster does not start after shutdown:

```
sudo nano /var/lib/mysql/grastate.dat
````

Set the state to **safe**.

---

## Step 1: Install MariaDB on All Servers

Galera Cluster comes bundled with MariaDB. Install it on **Server A, B, and C**.

### Commands

```bash
sudo apt update
sudo apt install mariadb-server mariadb-client
sudo mysql_secure_installation
```

### Explanation

* `apt update`: Refreshes package lists.
* `apt install`: Installs MariaDB server (includes Galera) and client.
* `mysql_secure_installation`: Secures MariaDB. Recommended responses:

  * Root password → Set strong one (e.g., `MyRootPass123`).
  * Remove anonymous users → Yes
  * Disallow root remote login → No
  * Remove test DB → Yes
  * Reload privileges → Yes

---

## Step 2: Configure Firewall (If Enabled)

Allow Galera and MariaDB ports:

```bash
sudo ufw allow 3306/tcp   # MariaDB client connections
sudo ufw allow 4444/tcp   # State Snapshot Transfer (SST)
sudo ufw allow 4567/tcp   # Replication traffic
sudo ufw allow 4568/tcp   # Incremental State Transfer (IST)
```

---

## Step 3: Configure Galera on Server A (192.168.19.167)

### Stop MariaDB

```bash
sudo systemctl stop mariadb
```

### Edit Configuration

```bash
sudo nano /etc/mysql/mariadb.conf.d/galera.cnf
```

Add:

```ini
[mysqld]
binlog_format=ROW
default-storage-engine=InnoDB
innodb_autoinc_lock_mode=2
bind-address=0.0.0.0

# Galera Provider
wsrep_on=ON
wsrep_provider=/usr/lib/galera/libgalera_smm.so

# Cluster
wsrep_cluster_name="my_galera_cluster"
wsrep_cluster_address="gcomm://192.168.19.167,192.168.19.168,192.168.19.169"

# Synchronization
wsrep_sst_method=mariabackup
wsrep_sst_auth=sstuser:your_sst_password

# Node
wsrep_node_address="192.168.19.167"
wsrep_node_name="ServerA"
```

### Create SST User

```sql
CREATE USER 'sstuser'@'localhost' IDENTIFIED BY 'your_sst_password';
GRANT RELOAD, PROCESS, LOCK TABLES, REPLICATION CLIENT ON *.* TO 'sstuser'@'localhost';
FLUSH PRIVILEGES;
```

### Initialize Cluster

```bash
sudo galera_new_cluster
```

---

## Step 4: Configure Galera on Server B & C

Repeat Step 3 with adjustments:

* **Server B**

  ```ini
  wsrep_node_address="192.168.19.168"
  wsrep_node_name="ServerB"
  ```

* **Server C**

  ```ini
  wsrep_node_address="192.168.19.169"
  wsrep_node_name="ServerC"
  ```

Start MariaDB:

```bash
sudo systemctl start mariadb
```

---

## Step 5: Verify the Cluster

Check cluster size:

```bash
sudo mysql -u root -p -e "SHOW STATUS LIKE 'wsrep_cluster_size';"
```

Expected: `3`

Check node readiness:

```bash
sudo mysql -u root -p -e "SHOW STATUS LIKE 'wsrep_ready';"
```

Expected: `ON`

---

## Step 6: Take Backups

### Full Backup

```bash
sudo mkdir /backup
sudo chown mysql:mysql /backup
sudo mariabackup --backup --target-dir=/backup/full_backup --user=root --password=your_root_password
sudo mariabackup --prepare --target-dir=/backup/full_backup
```

### Incremental Backup

```bash
sudo mariabackup --backup \
  --target-dir=/backup/inc_backup1 \
  --incremental-basedir=/backup/full_backup \
  --user=root --password=your_root_password
```

---

## Step 7: Restore a Backup

1. **Prepare Backup**

   ```bash
   sudo mariabackup --prepare --target-dir=/backup/full_backup --incremental-dir=/backup/inc_backup1
   ```

2. **Stop MariaDB**

   ```bash
   sudo systemctl stop mariadb
   ```

3. **Clear Data Directory**

   ```bash
   sudo rm -rf /var/lib/mysql/*
   ```

4. **Copy Back Data**

   ```bash
   sudo mariabackup --copy-back --target-dir=/backup/full_backup
   sudo chown -R mysql:mysql /var/lib/mysql
   ```

5. **Restart MariaDB**

   ```bash
   sudo systemctl start mariadb
   ```

---

## Step 8: Incremental Backup Workflow Example

1. Take full backup (with `--apply-log-only`).
2. Insert new data into DB.
3. Take incremental backup.
4. Merge incremental into full backup.
5. Finalize with `--prepare`.
6. Restore by `--copy-back`.
7. Verify restored data.

---

## Verification After Restore

```bash
sudo systemctl status mariadb
mysql -u root -p
SHOW DATABASES;
```

Check that the **testdb** and data are intact.

---

## Best Practices

* Store backups **off-site**.
* Automate with **cron jobs**.
* Monitor cluster with:

  ```sql
  SHOW STATUS LIKE 'wsrep_cluster_size';
  SHOW STATUS LIKE 'wsrep_ready';
  ```

---


