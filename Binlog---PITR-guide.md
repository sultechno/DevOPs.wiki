
---

## 1. What is a Binlog?
Think of **MySQL’s binlog** as a **flight recorder** for your database.  
It records **every change** made to data (INSERT, UPDATE, DELETE), so you can **replay events later**.

---

## 2. Why Binlog Matters
- **Replication** → Copy data to another server (like a backup buddy).  
- **Crash Recovery** → Restore lost data after a crash.  
- **Audit Trail** → Track who did what (like a detective’s notebook).  

---

## 3. Types of Binlog Formats

| Format           | What It Records               | Example                                   |
|------------------|--------------------------------|-------------------------------------------|
| Statement-Based  | SQL commands                  | `DELETE FROM users WHERE id=5;`           |
| Row-Based        | Actual row changes            | `"Row 5 in users was deleted."`           |
| Mixed            | Uses both, depending on query | Simple queries → Statement, complex → Row |

---

## 4. How Binlog Works
1. **Write Changes** → MySQL writes actions to the binlog.  
2. **Store Logs** → Saved as files (`mysql-bin.000001`, `mysql-bin.000002`, etc.).  
3. **Replicate/Recover** → Reapply changes on another server or restore after crash.  

---

## 5. Real-World Use Cases
1. **Database Replication**  
   - Master → Slave setup.  
   - Example: Instagram uses binlogs to replicate millions of changes.  
2. **Point-in-Time Recovery (PITR)**  
   - Restore DB to a specific moment before data loss.  
3. **Auditing**  
   - Track critical actions (e.g., who deleted a record).  

---

## 6. Key Binlog Commands

### Enable Binlog
Edit `/etc/mysql/mysql.conf.d/mysqld.cnf`:
```ini
[mysqld]
log-bin = /var/log/mysql/mysql-bin.log
server-id = 1
</code></pre>
<h3>Check Binlog Status</h3>
<pre><code class="language-sql">SHOW MASTER STATUS;
</code></pre>
<h3>View Binlog Content</h3>
<pre><code class="language-bash">mysqlbinlog /var/log/mysql/mysql-bin.000001
</code></pre>
<h3>Purge Old Logs</h3>
<pre><code class="language-sql">PURGE BINARY LOGS BEFORE '2023-10-01 00:00:00';
</code></pre>
<hr>
<h2>7. Example Scenario</h2>
<p><strong>Problem</strong>: Game database crashed after power outage.<br>
<strong>Solution with Binlog</strong>:</p>
<ol>
<li>
<p>Restore yesterday’s backup.</p>
</li>
<li>
<p>Replay binlogs with <code inline="">mysqlbinlog</code>.</p>
</li>
<li>
<p>Database restored to the <strong>second before crash</strong>.</p>
</li>
</ol>
<hr>
<h2>8. Exam / Paper Questions</h2>
<p><strong>Short Answer</strong></p>
<ol>
<li>
<p>Purpose of binlog? → Record all data changes for replication, recovery, auditing.</p>
</li>
<li>
<p>Why Row-Based safer than Statement-Based? → Logs <strong>actual changes</strong>, avoids issues with functions like <code inline="">RAND()</code> or <code inline="">NOW()</code>.</p>
</li>
</ol>
<p><strong>Problem-Solving</strong><br>
Q: Restore database to specific time?<br>
A:</p>
<pre><code class="language-bash">mysqlbinlog --start-datetime="2023-10-05 14:00:00" \
            --stop-datetime="2023-10-05 15:00:00" \
            | mysql -u root -p
</code></pre>
<p><strong>Long Answer</strong><br>
Compare <strong>Statement vs Row-Based</strong> formats.</p>
<hr>
<h2>9. Pros &amp; Cons of Binlog</h2>

Pros | Cons
-- | --
Enables replication & recovery | Can consume disk space
Works with most MySQL setups | Row-Based logs are larger
Audits user actions | Config may be complex for beginners


<hr>
<h2>10. Security Tips</h2>
<ul>
<li>
<p><strong>Encrypt Binlogs</strong> → Protect sensitive data.</p>
</li>
<li>
<p><strong>Restrict Access</strong> → Only DB admins should read logs.</p>
</li>
<li>
<p><strong>Purge Regularly</strong> → Save space.</p>
</li>
</ul>
<hr>
<h2>11. Moving Data Directory &amp; Binlogs to New Locations</h2>
<h3>1. Create New Directories</h3>
<pre><code class="language-bash">sudo mkdir -p /data/mysql
sudo chown -R mysql:mysql /data/mysql

sudo mkdir -p /data/mysql-binlogs
sudo chown -R mysql:mysql /data/mysql-binlogs
</code></pre>
<h3>2. Update MySQL Config</h3>
<p>Edit <code inline="">/etc/mysql/mysql.conf.d/mysqld.cnf</code>:</p>
<pre><code class="language-ini">[mysqld]
datadir = /data/mysql
log_bin = /data/mysql-binlogs/mysql-bin.log
</code></pre>
<h3>3. Move Data</h3>
<pre><code class="language-bash">sudo systemctl stop mysql
sudo rsync -av /var/lib/mysql/ /data/mysql/
sudo chown -R mysql:mysql /data/mysql
</code></pre>
<h3>4. Restart &amp; Verify</h3>
<pre><code class="language-bash">sudo systemctl start mysql
</code></pre>
<p>Check:</p>
<pre><code class="language-sql">SHOW VARIABLES LIKE 'datadir';
SHOW MASTER STATUS;
</code></pre>
<hr>
<h2>12. Point-In-Time Recovery (PITR) Using Binlogs</h2>
<h3>Step 1: Verify Binary Logging</h3>
<pre><code class="language-sql">SHOW VARIABLES LIKE 'log_bin';
</code></pre>
<h3>Step 2: Create Backup</h3>
<pre><code class="language-bash">mysqldump -u root -p --all-databases \
  --single-transaction --flush-logs --master-data=2 &gt; full_backup.sql
</code></pre>
<p>Inside <code inline="">full_backup.sql</code> you’ll find:</p>
<pre><code class="language-sql">-- CHANGE MASTER TO MASTER_LOG_FILE='binlog.000002', MASTER_LOG_POS=154;
</code></pre>
<h3>Step 3: Simulate Data Loss</h3>
<pre><code class="language-sql">DROP TABLE employees;
</code></pre>
<h3>Step 4: Restore Backup</h3>
<pre><code class="language-bash">mysql -u root -p &lt; full_backup.sql
</code></pre>
<h3>Step 5: Apply Binlogs (Up to Specific Time)</h3>
<pre><code class="language-bash">mysqlbinlog --start-datetime="2025-02-24 10:00:00" \
            --stop-datetime="2025-02-24 11:00:00" \
            /var/lib/mysql/binlog.000002 &gt; recover.sql

mysql -u root -p &lt; recover.sql
</code></pre>
<hr>
<h2>13. Summary</h2>
<ul>
<li>
<p><strong>Binlog = MySQL’s flight recorder</strong>.</p>
</li>
<li>
<p>Used for replication, crash recovery, auditing.</p>
</li>
<li>
<p>Supports <strong>Statement, Row, Mixed</strong> formats.</p>
</li>
<li>
<p>Helps in <strong>PITR (Point-In-Time Recovery)</strong>.</p>
</li>
<li>
<p>Keep binlogs secure &amp; manage them properly.</p>
</li>
</ul>
<pre><code>
👉 Do you also want me to **merge this Binlog + PITR guide** with your earlier **Galera + GTID/XID Markdown handbook**, so you’ll have **one ultimate MySQL HA &amp; Recovery manual**?
</code></pre></body></html><!--EndFragment-->
</body>
</html>