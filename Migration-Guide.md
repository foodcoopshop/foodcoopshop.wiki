### FCS v1.1 to FCS v1.2
* the file-based configuration "app.name" and "app.addressForPdf" have moved to database-based configuration and need to be set manually (/admin/configurations)
* apply all tasks of the migration "FCS v1.0 to FCS v1.1" down below

### FCS v1.0 to FCS v1.1
* replace source code except folders /files_private and /webroot/files
* execute the database migration script /Config/sql/migrations/v1.1.0.sql
* remove all files in tmp/cache/models/ and tmp/cache/persistent

