
# Database Pilot

#### This repository contains the public source code. 


The PRO Version are Available in Extra just BuymeCoffee for get it

> [Get PRO VERSION NOW !](https://www.patreon.com/posts/vscode-database-152095473?utm_medium=clipboard_copy&utm_source=copyLink&utm_campaign=postshare_creator&utm_content=join_link)



<a href="https://www.buymeacoffee.com/exaland" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/default-orange.png" alt="Buy Me A Coffee" height="41" width="174"></a>



---

This project is a database client for Visual Studio Code, supporting the management **MySQL/MariaDB, PostgreSQL, SQLite, Redis, ClickHouse, 达梦**, and **ElasticSearch**, and works as an **SSH** client, boost your maximum productivity!

Experimental: Firestore (Firebase) browsing support has been added to the NoSQL view (collections and first 50 documents).

[![Logo](./public/logo_new.png)](https://database-client.com)

## Installation

Install from the [Visual Studio Code Marketplace](https://marketplace.visualstudio.com/items?itemName=cweijan.vscode-mysql-client2) or [Open VSX](https://open-vsx.org/extension/cweijan/vscode-mysql-client2).

## Telemetry Reporting

The Database Client extension will collects and sends anonymous usage data to the Database Client server to help improve our products and services. Read our [Privacy Statement](https://database-client.com/#/privacyPolicy) to learn more.

Telemetry reporting follows the [telemetry settings](https://code.visualstudio.com/docs/getstarted/telemetry) of VS Code. Additionally, you can independently disable it by setting `"database-client.telemetry.usesOnlineServices": false`.

## Connect

1. Open Database Explorer panel, then click the `+` button.
2. Select your database type, input connection config then click the connect button.

![connection](./public/tutorial/screen1.jpg)

## Table

1. Click table to open table view.
2. Click button beside table to open new table view.
3. Then you can do data modification on the table view.

![query](./public/tutorial/screen2.jpg)

## Execute SQL Query

In the Database Explorer panel, click the `Open Query` button.

![newquery](./public/tutorial/screen3.jpg)

That will open a SQL editor bind of database, it provider:

1. IntelliSense SQL edit.
2. snippets:`sel、del、ins、upd、joi`...
3. Run selected or current cursor SQL (Shortcut : Ctrl+Enter).
4. Run all SQL (Shortcut : Ctrl+Shift+Enter, Command ID: `mysql.runSQL`).

![run](./public/tutorial/screen4.jpg)

The database can be searched by clicking the search button to the right of "Tables".

![1708594027208](image/README/1708594027208.png)

## Firestore (Firebase) – Experimental

You can add a Firestore connection to the NoSQL pane. Until the connection form is updated, please add it via the generated `config.json` (Command: Connection Config) or manually.

Example entry under `nosql.global` or `nosql.workspace`:

```
{
  "<your-key>": {
    "key": "<your-key>",
    "name": "Firestore Dev",
    "dbType": "Firestore",
    "host": "your-project-id",             // projectId
    "dbPath": "/absolute/path/service-account.json", // service account JSON
    "disable": false
  }
}
```

Notes:
- `host` is used for `projectId`.
- `dbPath` points to the service account JSON file.
- The connection appears in the NoSQL container with a cloud icon. Expanding it lists top-level collections, then the first 50 documents per collection.

Install dependency:

```
npm install @google-cloud/firestore@^5.11.0
```

This pinned version keeps compatibility with the extension runtime.

## Cache

In order to improve performance, the database information is cached. If your database structure changes externally, you need to click the refresh button to refresh the cache。

![](./images/1638342622208.png)

## Backup/Import

Move to ant DatabaseNode or TableNode. The export/import options are listed in the context menu (right click to open).

The extension implements the backup function, but it is not stable enough. You can add mysql_dump or pg_dump to the environment variable, and the extension will use these tools for backup.

![bakcup](./images/Backup.jpg)

## Setting

The extension provides some settings, you can refer to the following operations to go to the console settings.

![1708593458624](image/README_CN/1708593458624.png)

## Generate Mock Data

You can easily generate test data.

![mockData](./images/mockData.jpg)

## History

Click the history button to open the list of recently executed query history records.

![history](images/history.jpg)

## Credits

- [ssh2](https://github.com/mscdex/ssh2): SSH client.
- [sql-formatter](https://github.com/zeroturnaround/sql-formatter) SQL format lib.
- Client Lib:
  - [node-mysql2](https://github.com/sidorares/node-mysql2) : MySQL client.
  - [node-postgres](https://github.com/brianc/node-postgres): PostgreSQL client.
  - [tedious](https://github.com/tediousjs/tedious): SqlServer client.
  - [ioredis](https://github.com/luin/ioredis): Redis client.
  - [vscode-sqlite](https://github.com/AlexCovizzi/vscode-sqlite): SQLite client code reference.
