# MySQL Database Backup Assignment

## Question 1: Creating a Complete Database Backup

**SQL Command:**

```bash
mysqldump -u root -p sales > sales_backup.sql
```

**Explanation:**

- `mysqldump` – Creates a backup of a MySQL database.
- `-u root` – Specifies root as the MySQL username.
- `-p` – Prompts the user to enter the database password.
- `sales` – Specifies the database to back up.
- `>` – Redirects the backup output into a file.
- `sales_backup.sql` – The name of the backup file.

**Importance of Regular Database Backups:**

Regular database backups protect data against accidental deletion, hardware failure, corruption, and system crashes. They allow administrators to restore important information and maintain business continuity when unexpected problems occur.

---

## Question 2: Backing Up All Databases

**SQL Command:**

```bash
mysqldump -u root -p --all-databases > all_databases_backup.sql
```

**Explanation:**

- `mysqldump` – Creates database backups.
- `-u root` – Specifies root as the MySQL username.
- `-p` – Prompts for the database password.
- `--all-databases` – Exports all databases available on the MySQL server.
- `>` – Redirects the backup output into a file.
- `all_databases_backup.sql` – The name of the backup file.

**Importance of Backing Up All Databases Before Migration:**

Backing up all databases ensures that no important information is lost during server migration. It allows the administrator to restore databases on the new server, maintain data integrity, and reduce the risk of data loss or business interruptions.
