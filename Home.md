Welcome to the Upload-Download-PDF-File-Demo wiki!

Required steps before start any projects:<br>
1. Get a hosting - I use [Hostinger](http://api.hostinger.my/redir/12975240).<br>
2. In File Manager (in `public_html`), create a folder for the project (assuming one application = one folder).<br>
3. Create username, password and database name for your MySQL database.<br>
4. Create a php file contain all required info to connect with database - for example, `Config.php` - and add the following code:<br><br>

    <?php
    	define('DB_HOST','');
    	define('DB_USERNAME','');
    	define('DB_PASSWORD','');
    	define('DB_NAME','');
    ?>
<br><br>
**Tips**: You can get the host from list of database in Hostinger.<br><br>

From this point on, the file for required_once is `Config.php` throughout all projects.