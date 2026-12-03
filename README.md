<h1 align="center">Navicat Postgresql 18 - PostgreSQL Database Management on Windows 10/11</h1>

<p align="center"><i>Navicat Postgresql 18 is a desktop database administration and development tool built around PostgreSQL. It is used by database administrators, SQL developers and analysts who want to inspect schemas, write and run queries, move data between systems and keep backups on a schedule without living inside a command line.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-7e57c2?style=flat&labelColor=24292e" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Navicat Postgresql 18 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://sneha-soft-5.github.io/navicat-postgresql-18/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Navicat Postgresql 18

Navicat Postgresql 18 is a database management and administration application from PremiumSoft CyberTech, the company behind the Navicat family of database clients. Unlike bare command-line clients such as psql, it presents connections, tables, schemas and query results in a graphical workspace, and unlike general SQL editors it is built specifically around PostgreSQL server behavior and its object types. It runs as a native Windows desktop program and stores its connection profiles and settings locally.

The program was built for people who work with PostgreSQL servers all day and need to move between several of them. It handles connections to local and remote PostgreSQL instances, SQL script files, table and view definitions, CSV and other delimited data for import and export, and scheduled backup jobs. On a Windows machine it sits alongside a running PostgreSQL server, pgAdmin or a terminal, and acts as the main window for day-to-day schema work, query writing and data transfer.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU or network | 1280x800 display, network access to the PostgreSQL host | 1920x1080 display, stable low-latency link to the server |
| Storage | 500 MB free for the application | 2 GB free, plus space for backups and exports |
| PostgreSQL server | PostgreSQL 10 or later | PostgreSQL 18 with a direct TCP connection |

## What It Does

* Connects to one or more PostgreSQL servers and lists their databases, schemas, tables, views and functions in a single tree.
* Opens a query editor where you write SQL, run it, and read results in a grid you can sort, filter and export.
* Builds queries visually with a query builder that lets you drag tables and columns instead of typing every join.
* Imports CSV, TXT and other delimited files into existing tables and exports query results or whole tables back out to disk.
* Compares two schemas and generates the SQL needed to bring one in line with the other.
* Schedules recurring backup and synchronization jobs that run even when you are not watching the screen.
* Shows server activity, running sessions and locks so you can see what the database is doing right now.

## Why It's Useful

When you inherit a database with dozens of schemas and no documentation, the first real task is usually looking around. A tree view that lets you expand a table and see its columns, indexes, constraints and triggers in one place turns that from an afternoon of catalog queries into a few minutes of clicking.

Writing SQL against a live server is faster when results come back in a grid you can sort and filter without rerunning the query. If a join returns a thousand rows and one column looks wrong, you can inspect it in place, copy a value, or export the result set to CSV for someone else, all from the same window.

Moving data between two PostgreSQL servers, or between a server and a spreadsheet, is where graphical tools earn their keep. Schema comparison shows the exact differences before anything changes, and scheduled backups mean the nightly dump does not depend on remembering to run it.

## Getting Started

1. Run the installer, accept the license terms, and choose an install folder on a drive with free space.
2. Launch Navicat Postgresql 18 and click Connection > PostgreSQL in the toolbar.
3. Enter the host, port, database name, username and password for your server, then click Test Connection and Save.
4. Double-click the new connection in the left panel to open it, then right-click a database and choose Open Database.
5. Click New Query, type `SELECT * FROM pg_catalog.pg_tables;`, and press Run to confirm results come back.

## Common Tasks

**Compare two schemas before a release.** Open Tools > Schema Compare, pick the source and target connections, and run the comparison. Navicat lists every difference and lets you generate the SQL script that reconciles them.

**Import a CSV into a table.** Right-click the target table, choose Import Wizard, select the CSV file and map its columns to the table's fields. The wizard previews the rows before anything is written.

**Schedule a nightly backup.** Open the Backup tool for a database, click New Backup, then set a schedule under the job's properties. The job runs at the time you set and writes the backup file to the configured folder.

**Find and kill a blocking session.** Open the server's Activity monitor, sort by state or duration, and locate the session holding the lock. Right-click it and choose Kill Session to release it.

## FAQ

### Can Navicat Postgresql 18 connect to a server on a different machine?
Yes, as long as the server accepts TCP connections from your machine. Enter the remote host name or IP in the connection dialog and make sure the server's `pg_hba.conf` allows your client address.

### Does it keep my queries after I close it?
Saved queries are stored in the connection's query files if you save them explicitly with File > Save. Unsaved editor tabs are kept for the session but are not guaranteed to persist after the program closes.

### Can I work with more than one PostgreSQL version at the same time?
Yes. Each connection is independent, so you can keep a PostgreSQL 14 server and a PostgreSQL 18 server open side by side and move between them from the same window.

### What happens to a scheduled job if the computer is off?
Scheduled jobs run through the Navicat scheduler, which needs the application or its scheduling service to be running. If the machine is powered off at the scheduled time, the job waits for the next scheduled run rather than firing on startup.

## Notes

Navicat is a registered trademark of PremiumSoft CyberTech Ltd. PostgreSQL is a trademark of the PostgreSQL Global Development Group. This page describes Navicat Postgresql 18 for Windows and is not affiliated with or endorsed by either company.