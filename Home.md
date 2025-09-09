
````markdown
# Backup and Restore in Galera Cluster

## Full Backup in Galera Cluster
A full backup in Galera Cluster captures the entire state of the database at a specific point in time.  
Since Galera is a **multi-master, synchronous replication system**, all nodes in the cluster have identical data (assuming they’re in sync).  
➡️ You only need to back up **one node** to effectively back up the cluster.

### How to Perform a Full Backup on Ubuntu
A common tool for full backups is **`mariabackup`** (a fork of Percona XtraBackup).  
It is non-blocking and works well with **InnoDB**, the default storage engine for Galera.

```bash
sudo mariabackup --backup --target-dir=/backup/full_backup --user=root --password=your_password
````

* `--backup`: Initiates the backup process.
* `--target-dir`: Backup storage path (e.g., `/backup/full_backup`).
* `--user` and `--password`: Database credentials.

**Key Points**

* Includes a **Global Transaction ID (GTID)** for replication consistency.
* Run on a node with **low load** to reduce impact.
* Store backup on **separate disk** or **remote location**.

---

## Incremental Backup in Galera Cluster

An incremental backup captures only the changes (write-sets) since the last **full or incremental backup**.
This saves storage and time, making it ideal for frequent backups.

### How to Perform an Incremental Backup

Requires a **full backup** as a base:

```bash
sudo mariabackup --backup --target-dir=/backup/inc_backup1 \
  --incremental-basedir=/backup/full_backup \
  --user=root --password=your_password
```

* `--incremental-basedir`: Previous backup (full/incremental).
* `--target-dir`: Directory for new incremental backup.

**Key Points**

* Uses **Log Sequence Number (LSN)** to track changes.
* Multiple incremental backups can be chained (`inc_backup1`, `inc_backup2`, ...).
* Example cron job for **hourly backups**:

```bash
0 * * * * sudo mariabackup --backup \
  --target-dir=/backup/inc_backup_$(date +\%Y\%m\%d_\%H) \
  --incremental-basedir=/backup/full_backup \
  --user=root --password=your_password
```

---

## Restoring Backups in Galera Cluster

### Step 1: Prepare the Full Backup

```bash
sudo mariabackup --prepare --target-dir=/backup/full_backup
```

### Step 2: Apply Incremental Backups (if any)

```bash
sudo mariabackup --prepare --target-dir=/backup/full_backup \
  --incremental-dir=/backup/inc_backup1
```

➡️ Repeat for additional incrementals.

### Step 3: Restore to Node

```bash
sudo systemctl stop mariadb
sudo rm -rf /var/lib/mysql/*
sudo mariabackup --copy-back --target-dir=/backup/full_backup
sudo chown -R mysql:mysql /var/lib/mysql
sudo systemctl start mariadb
```

**Key Points**

* Restored node may need to sync via **SST** or **IST**.
* Always test in a **non-production** environment first.

---

## State Snapshot Transfer (SST)

SST = transferring a **complete copy** of the database to a new/rejoining node.

### Config Example (`/etc/mysql/mariadb.conf.d/galera.cnf`)

```ini
[mysqld]
wsrep_sst_method=mariabackup
wsrep_sst_auth=sstuser:your_password
```

Create SST user:

```sql
CREATE USER 'sstuser'@'localhost' IDENTIFIED BY 'your_password';
GRANT RELOAD, PROCESS, LOCK TABLES, REPLICATION CLIENT ON *.* TO 'sstuser'@'localhost';
```

**Key Points**

* **Resource-intensive** (large datasets take hours).
* Donor chosen automatically (or specify via `wsrep_sst_donor`).

---

## Incremental State Transfer (IST)

IST transfers only **missing transactions** from donor’s gcache.
➡️ Much faster and less disruptive than SST.

**Key Points**

* Works if donor’s **gcache** has required write-sets.
* Fails if gcache is insufficient → falls back to SST.

---

## GCache Size

Galera Cache (**gcache**) stores recent write-sets for IST.

### Config Example

```ini
[mysqld]
wsrep_provider_options="gcache.size=1G"
```

* Default = `128 MB`. Increase based on workload.
* Restart MariaDB after changes:

```bash
sudo systemctl restart mariadb
```

Check usage:

```sql
SHOW STATUS LIKE 'wsrep_local_cached_downto';
```

---

## Monitoring WSREP Queues

* `wsrep_local_recv_queue_avg`: Write-sets waiting to be applied.
* `wsrep_local_send_queue_avg`: Write-sets waiting to be sent.

### Check

```sql
SHOW STATUS LIKE 'wsrep_local_recv_queue_avg';
SHOW STATUS LIKE 'wsrep_local_send_queue_avg';
```

**Key Points**

* High **recv queue** → Node struggling (overloaded/slow disk).
* High **send queue** → Network bottleneck.

---

## Practical Tips (Ubuntu)

* **Configs** → `/etc/mysql/mariadb.conf.d/`
* **Data** → `/var/lib/mysql/`
* **Service mgmt** → `sudo systemctl restart mariadb`
* **Logs** → `/var/log/mysql/error.log`
* **Security** → Use `chmod 600`, `chown mysql:mysql` on backups/configs

---

```


```
