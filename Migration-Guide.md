### FCS v1.1.x to FCS v1.2
* **v1.2 will be released around 21.03.2017**
* replace source code => see bottom of page
* the file-based configuration "app.name" and "app.addressForPdf" have moved to database-based configuration and need to be set manually (/admin/configurations)
* execute the database migration script [v1.2.0.sql](../blob/master/Config/sql/migrations/v1.2.0.sql)

### FCS v1.0 to FCS v1.1.x
* replace source code => see bottom of page
* execute the database migration script [v1.1.0.sql](../blob/master/Config/sql/migrations/v1.1.0.sql)

### replacing source code
* replace source code except folders /files_private and /webroot/files
* remove all files in tmp/cache/models/ and tmp/cache/persistent

