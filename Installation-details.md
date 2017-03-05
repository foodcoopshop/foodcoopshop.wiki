## Installation
This is the installation for using the software "as is". If You want to contribute to this project, please follow the developers installation in the project's [README.md](../blob/master/README.md).

If you have questions please drop me an email: office@foodcoopshop.com (Mario)

### Requirements
* Webserver with root access and cronjobs
* Apache with mod_rewrite
* PHP 5.5 or higher (PHP 7 recommended)
* MySQL 5.4 or higher
* A domain name registered for You
* Basic understanding of webserver configuration and server administration

### Demo installation
There is a [demo installation](https://www.foodcoopshop.com/demo/) already running for You (German only).

### Download latest version to Your server
The latest stable version is available at https://www.foodcoopshop.com/download. Do not clone from Git.

Download and unpack the ZIP file. Upload the content of the versioned folder to Your server (e.g. using FTP). The destination folder must be accessible to Your Apache Server, but not the Document Root (e.g. /var/www/foodshopcoop).

### Document Root / Virtual Host
* If you develop on your local machine, your virutal host should end with ".dev". Then, dev environment and correct debug mode are set automtically.
* The host's document root needs to point to /webroot

## Database configuration
* Rename [database.default.php](../blob/master/Config/database.default.php) to database.php and change the configuration to your database settings
* Use [Cake's database documentation](http://book.cakephp.org/2.0/en/development/configuration.html) for more information

## Importing the database dump
Once the database setup is complete, import [the clean database dump](../blob/master/Config/sql/_installation/clean-db-dump.sql)

## Email configuration
* Rename [email.default.php](../blob/master/Config/email.default.php) to email.php and change the configuration to your email settings
* Use [Cake's email documentation](http://book.cakephp.org/2.0/en/core-utility-libraries/email.html) for more information
* Once you created a user with superadmin privileges, you can test your email configuration by accessing /admin/configurations/sendTestEmail

## Credentials
* Rename [credentials.default.php](../blob/master/Config/credentials.default.php) to credentials.php and change the configuration

## Changing security keys
* Open your domain (e.g. www.yourfoodcoop.com) in a browser and follow the steps to change your security keys:  app.cookieKey, Security.salt and Security.cipherSeed need to be changed in your custom.config.php

## Configuring FoodCoopShop

* the default configuration is found in [app.config.php](../blob/master/Config/app.config.php).
* you can override the default configuration in [custom.config.default.php](../blob/master/Config/custom.config.default.php), rename this file to custom.config.php
* any credentials need to be put in [credentials.php](Config/credentials.default.php), rename the file to credentials.php
* some configuration is already based in the database and can be changed here: /admin/configurations (superadmin privileges required)
* [Detailed configuration information in German](Software-Einstellungen)

## Preparing the first user account
* Open the url www.yourhost.com/anmelden and register with your personal email address (down below at "Mitgliedskonto erstellen")
* After the successful registration go to your database (e.g. phpMyAdmin) and open the table "fcs_customers". There should be one record (with your email address). Change the field "id_default_group" from 3 to 5
* Additionally change the field "active" from 0 to 1, then open www.yourhost.com/neues-passwort-anfordern, type in your email address and press "Senden"
* With the password that was sent to you by email you are able to login as a superadmin.

## Cronjobs
* Your provider should support command-line cronjobs.
* The cronjobs are located in [Console/Command](../blob/master/Console/Command)
* Example command to run the weekly sending of order lists (e.g. Tuesday 4 am)

```
$ bash Console/cake SendOrderLists
```

* There are weekly and monthly cronjobs, the cronjob "SendInvoices" must be called once a month (day 11). Be sure that your provider supports that!

## Unit Tests
* To run the unit tests, create a second database and add a test database configuration to your database.php. Please read [Cake's testing documentation](http://book.cakephp.org/2.0/en/development/testing.html)
* The tests can be run using the console or the web interface: www.yourdomain.com/test.php
* Import [this dump](../blob/develop/Test/test_files/Config/sql/01-test-db-general.sql) into your test database
* When you run tests that require database access, **both default and test database (in your database.php) need to point to the test database!**

## Compress assets
If the debug level is set to 0 (production mode), and you made changes to your assets defined in assets_compress.ini, you can rebuild your compressed assets with

```
$ bash Console/cake asset_compress build
```