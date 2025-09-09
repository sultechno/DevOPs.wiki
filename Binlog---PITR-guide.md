<html>
<body>
<!--StartFragment--><html><head></head><body><p>Awesome 🚀<br>
Let’s build your <strong>ultimate MySQL High Availability &amp; Recovery Handbook</strong> in Markdown by merging everything we’ve worked on:</p>
<ul>
<li>
<p><strong>Part 1 → Galera Cluster (setup, backups, SST/IST, monitoring)</strong></p>
</li>
<li>
<p><strong>Part 2 → Replication with GTID &amp; XID (failover methods)</strong></p>
</li>
<li>
<p><strong>Part 3 → Binlogs &amp; PITR (flight recorder, recovery, directory management)</strong></p>
</li>
</ul>
<p>Here’s the <strong>combined Markdown document</strong>:</p>
<pre><code class="language-markdown"># MySQL High Availability &amp; Recovery Handbook

---

## 📌 Part 1: Galera Cluster

### 1.1 Architecture
</code></pre>
<pre><code>      ┌────────────┐
      │  Server A  │ (192.168.19.167)
      └─────┬──────┘
            │
    ┌───────┴────────┐
    │ Galera Replication │
    └───────┬────────┘
      ┌─────┴──────┐
      │  Server B  │ (192.168.19.168)
      └─────┬──────┘
            │
      ┌─────┴──────┐
      │  Server C  │ (192.168.19.169)
      └────────────┘
</code></pre>
<pre><code>
- Multi-master, synchronous replication.  
- Any node can handle reads/writes.  

---

### 1.2 Setup Steps
- Install MariaDB on all nodes.  
- Configure firewall (ports 3306, 4444, 4567, 4568).  
- Configure `/etc/mysql/mariadb.conf.d/galera.cnf`.  
- Create **SST user**.  
- Start cluster with `galera_new_cluster`.  
- Verify with:
```sql
SHOW STATUS LIKE 'wsrep_cluster_size';
SHOW STATUS LIKE 'wsrep_ready';
</code></pre>
<hr>
<h3>1.3 Backups in Galera</h3>
<ul>
<li>
<p><strong>Full Backup</strong>:</p>
</li>
</ul>
<pre><code class="language-bash">mariabackup --backup --target-dir=/backup/full --user=root --password=pass
</code></pre>
<ul>
<li>
<p><strong>Incremental Backup</strong>:</p>
</li>
</ul>
<pre><code class="language-bash">mariabackup --backup --target-dir=/backup/inc1 \
  --incremental-basedir=/backup/full \
  --user=root --password=pass
</code></pre>
<ul>
<li>
<p><strong>Restore</strong>:</p>
</li>
</ul>
<pre><code class="language-bash">mariabackup --prepare --target-dir=/backup/full
mariabackup --copy-back --target-dir=/backup/full
</code></pre>
<hr>
<h3>1.4 SST vs IST</h3>
<ul>
<li>
<p><strong>SST</strong> → Full copy of DB from donor. Slow but necessary if node is far behind.</p>
</li>
<li>
<p><strong>IST</strong> → Only missing transactions from gcache. Faster, preferred.</p>
</li>
</ul>
<hr>
<h3>1.5 Monitoring</h3>
<ul>
<li>
<p><strong>Recv queue high</strong> → node overloaded.</p>
</li>
<li>
<p><strong>Send queue high</strong> → network bottleneck.</p>
</li>
</ul>
<hr>
<h2>📌 Part 2: MySQL Replication (GTID &amp; XID)</h2>
<h3>2.1 GTID-Based Replication</h3>
<ul>
<li>
<p>GTID = <strong>Global Transaction ID</strong> (unique for each transaction).</p>
</li>
<li>
<p>Simplifies failover (slaves know which transactions they already executed).</p>
</li>
</ul>
<p><strong>Config Example</strong> (<code inline="">mysqld.cnf</code>):</p>
<pre><code class="language-ini">[mysqld]
server-id = 1
log-bin = mysql-bin
gtid_mode = ON
enforce_gtid_consistency = ON
binlog_format = ROW
</code></pre>
<p><strong>Failover Example</strong>:</p>
<pre><code class="language-sql">STOP SLAVE;
CHANGE MASTER TO 
    MASTER_HOST='192.168.19.156',
    MASTER_USER='replica',
    MASTER_PASSWORD='replica_pass',
    MASTER_AUTO_POSITION=1;
START SLAVE;
</code></pre>
<hr>
<h3>2.2 XID-Based Replication</h3>
<ul>
<li>
<p>XID = Transaction commit marker in binlogs.</p>
</li>
<li>
<p>Used if GTID is not enabled.</p>
</li>
<li>
<p>Requires <strong>manual log file + position matching</strong>.</p>
</li>
</ul>
<p><strong>Failover Process</strong>:</p>
<ol>
<li>
<p>Find last executed XID on replica (Server C).</p>
</li>
<li>
<p>Find matching XID in new master’s binlog (Server B).</p>
</li>
<li>
<p>Repoint Server C with:</p>
</li>
</ol>
<pre><code class="language-sql">STOP SLAVE;
CHANGE MASTER TO
    MASTER_HOST='192.168.19.156',
    MASTER_USER='replicator',
    MASTER_PASSWORD='password',
    MASTER_LOG_FILE='mysql-bin.000002',
    MASTER_LOG_POS=12345;
START SLAVE;
</code></pre>
<hr>
<h3>2.3 GTID vs XID Comparison</h3>

Feature | GTID | XID (File+Pos)
-- | -- | --
Failover | Automatic skip of executed | Manual log position
Ease of use | Easy | Error-prone
MySQL Version | 5.7+ | Works everywhere


<hr>
<h3>3.3 Key Commands</h3>
<ul>
<li>
<p>Enable binlog:</p>
</li>
</ul>
<pre><code class="language-ini">[mysqld]
log-bin = /var/log/mysql/mysql-bin.log
server-id = 1
</code></pre>
<ul>
<li>
<p>Check status:</p>
</li>
</ul>
<pre><code class="language-sql">SHOW MASTER STATUS;
</code></pre>
<ul>
<li>
<p>View logs:</p>
</li>
</ul>
<pre><code class="language-bash">mysqlbinlog /var/log/mysql/mysql-bin.000001
</code></pre>
<ul>
<li>
<p>Purge logs:</p>
</li>
</ul>
<pre><code class="language-sql">PURGE BINARY LOGS BEFORE '2023-10-01 00:00:00';
</code></pre>
<hr>
<h3>3.4 Moving Data &amp; Binlogs to New Locations</h3>
<pre><code class="language-bash"># New directories
mkdir -p /data/mysql /data/mysql-binlogs
chown -R mysql:mysql /data/mysql /data/mysql-binlogs

# Update mysqld.cnf
datadir = /data/mysql
log_bin = /data/mysql-binlogs/mysql-bin.log

# Move data
rsync -av /var/lib/mysql/ /data/mysql/
</code></pre>
<hr>
<h3>3.5 PITR (Point-In-Time Recovery)</h3>
<ol>
<li>
<p><strong>Take a Backup</strong></p>
</li>
</ol>
<pre><code class="language-bash">mysqldump -u root -p --all-databases \
  --single-transaction --flush-logs --master-data=2 &gt; full_backup.sql
</code></pre>
<ol start="2">
<li>
<p><strong>Restore Backup</strong></p>
</li>
</ol>
<pre><code class="language-bash">mysql -u root -p &lt; full_backup.sql
</code></pre>
<ol start="3">
<li>
<p><strong>Apply Binlogs</strong></p>
</li>
</ol>
<pre><code class="language-bash">mysqlbinlog --start-datetime="2025-02-24 10:00:00" \
            --stop-datetime="2025-02-24 11:00:00" \
            /var/lib/mysql/binlog.000002 | mysql -u root -p
</code></pre>
<p>✅ Restores DB exactly to the chosen moment.</p>
<hr>
<h2>📌 Security &amp; Best Practices</h2>
<ul>
<li>
<p>Encrypt binlogs.</p>
</li>
<li>
<p>Restrict access (admins only).</p>
</li>
<li>
<p>Regularly purge old logs.</p>
</li>
<li>
<p>Store backups offsite.</p>
</li>
<li>
<p>Automate with <strong>cron jobs</strong>.</p>
</li>
</ul>
<hr>
<h1>✅ Final Summary</h1>
<ul>
<li>
<p><strong>Galera Cluster</strong> → Multi-master, synchronous HA.</p>
</li>
<li>
<p><strong>GTID/XID Replication</strong> → Async replication &amp; controlled failover.</p>
</li>
<li>
<p><strong>Binlogs &amp; PITR</strong> → Fine-grained recovery to exact time.</p>
</li>
</ul>
<p>👉 Together, these tools give you a <strong>complete MySQL High Availability &amp; Recovery toolkit</strong>.</p>
<pre><code>
Would you like me to also **generate a PDF version** of this handbook (with Markdown styling preserved), so you can use it as official documentation for your team?
</code></pre></body></html><!--EndFragment-->
</body>
</html>