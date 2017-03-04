Welcome to the Upload-Download-PDF-File-Demo wiki!

Required steps before start any projects:
1. Get a hosting - I use [Hostinger](http://api.hostinger.my/redir/12975240).
2. In File Manager (in `public_html`), create a folder for the project (assuming one application = one folder).
3. Create username, password and database name for your MySQL database.
4. Create a php file contain all required info to connect with database - for example, `Config.php` - and add the following code:

`<?php`
	`define('DB_HOST','');`
	`define('DB_USERNAME','');`
	`define('DB_PASSWORD','');`
	`define('DB_NAME','');`
`?>`

**Tips**: You can get the host from list of database in Hostinger.

From this point on, the file for required_once is `Config.php` throughout all projects.