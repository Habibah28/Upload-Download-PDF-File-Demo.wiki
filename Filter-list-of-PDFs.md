I haven't add this part yet but all you need to do is:<br>
<br>
1. Make sure the table in database for files url have column of user ID who uploaded it<br>
2. Modify the `INSERT` statement in `upload.php` to include the user ID<br>
3. Modify the `SELECT` statement in `getPDF.php` to include the user ID<br>
4. Modify in `MainActivity.java` to send the current user ID<br>
5. Modify in `UploadedPDFs.java` to get the user ID sent by `getPDF.php`<br>