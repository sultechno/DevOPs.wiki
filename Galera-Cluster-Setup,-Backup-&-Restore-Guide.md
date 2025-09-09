
````markdown
# 

---

## 1. Error Handling
If the cluster does not start after shutdown:

```bash
sudo nano /var/lib/mysql/grastate.dat
````

Set the state to **safe**.

---

## 2. Install MariaDB on All Servers

Install MariaDB with Galera support on **Server A, B, and C**.

```bash
sudo apt update
sudo apt install mariadb-server mariadb-client
sudo mysql_secure_installation
```

---

## 3. Galera Cluster Architecture

```
          ┌────────────┐
          │  Server A  │ (192.168.19.167)
          │   Node 1   │
          └─────┬──────┘
                │
        ┌───────┴────────┐
        │ Galera Replication │
        └───────┬────────┘
          ┌─────┴──────┐
          │  Server B  │ (192.168.19.168)
          │   Node 2   │
          └─────┬──────┘
                │
          ┌─────┴──────┐
          │  Server C  │ (192.168.19.169)
          │   Node 3   │
          └────────────┘
```

* **Multi-master replication**: Any node can accept reads/writes.
* **Consistency**: Transactions replicate synchronously across all nodes.

---

## 4. Configure Galera

Example config for Server A:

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

Repeat for Server B & C with unique IP & node name.

---

## 5. Backup in Galera Cluster

### Full Backup Flow

```
 ┌──────────────┐        ┌─────────────┐
 │   Node (A)   │  --->  │ Full Backup │
 │   Database   │        │   Storage   │ (/backup/full_backup)
 └──────────────┘        └─────────────┘
```

```bash
sudo mariabackup --backup \
  --target-dir=/backup/full_backup \
  --user=root --password=your_password
```

Prepare:

```bash
sudo mariabackup --prepare --target-dir=/backup/full_backup
```

---

### Incremental Backup Flow

```
 ┌──────────────┐        ┌───────────────────┐
 │   Node (A)   │  --->  │ Incremental Backup│
 │   Database   │        │   Storage         │ (/backup/inc_backup1)
 └──────────────┘        └───────────────────┘
         ↑
         │
 Uses base: /backup/full_backup
```

```bash
sudo mariabackup --backup \
  --target-dir=/backup/inc_backup1 \
  --incremental-basedir=/backup/full_backup \
  --user=root --password=your_password
```

---

## 6. Restore Process

### Restore Flow

```
 [Backups]                [MariaDB Data Dir]
   Full Backup   --->      /var/lib/mysql
   Incrementals  --->     (overwrite old data)
```

Steps:

1. Prepare full + incrementals:

   ```bash
   sudo mariabackup --prepare --target-dir=/backup/full_backup
   sudo mariabackup --prepare \
     --target-dir=/backup/full_backup \
     --incremental-dir=/backup/inc_backup1
   ```
2. Stop MariaDB & clear data:

   ```bash
   sudo systemctl stop mariadb
   sudo rm -rf /var/lib/mysql/*
   ```
3. Copy back:

   ```bash
   sudo mariabackup --copy-back --target-dir=/backup/full_backup
   sudo chown -R mysql:mysql /var/lib/mysql
   sudo systemctl start mariadb
   ```

---

## 7. SST vs IST (Node Sync Methods)

```
   ┌───────────────┐
   │   Donor Node  │
   └───────┬───────┘
           │
   ┌───────┴────────┐
   │ Joining Node   │
   └────────────────┘
```

* **SST (State Snapshot Transfer)**:

  * Full copy of DB from donor → joining node.
  * Slower, heavy resource use.
  * Used when joining node is too far behind.

* **IST (Incremental State Transfer)**:

  * Only missing transactions sent.
  * Faster, uses **gcache**.
  * Used when downtime is short.

---

## 8. GCache Role in IST

```
 ┌──────────────┐
 │   Donor Node │
 │   (gcache)   │
 └──────┬───────┘
        │  Missing transactions
        ▼
 ┌──────────────┐
 │ Joining Node │
 └──────────────┘
```

Configure:

```ini
[mysqld]
wsrep_provider_options="gcache.size=1G"
```

---

## 9. Monitoring Galera

Check cluster size:

```sql
SHOW STATUS LIKE 'wsrep_cluster_size';
```

Check queues:

```sql
SHOW STATUS LIKE 'wsrep_local_recv_queue_avg';
SHOW STATUS LIKE 'wsrep_local_send_queue_avg';
```

* **Recv queue high** → Node slow or overloaded.
* **Send queue high** → Network bottleneck.

---

## 10. Best Practices

* Always back up from **one low-load node**.
* Store backups on **remote/offsite** storage.
* Automate with **cron jobs**.
* Monitor replication regularly.
* Secure configs & backups:

  ```bash
  chmod 600 /backup/*
  chown mysql:mysql /backup/*
  ```

---

# ✅ Conclusion

This guide covers:

* **Cluster setup & verification**
* **Backup/restore (full + incremental)**
* **SST vs IST synchronization**
* **GCache tuning**
* **Monitoring & best practices**

With this, you can build a **resilient, production-ready Galera Cluster** with proper backup & recovery strategy.

```
```
