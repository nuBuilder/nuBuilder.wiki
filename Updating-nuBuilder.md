To update nuBuilder follow these steps:

- Backup your database (See [here](https://support.managed.com/kb/a2034/how-to-backup-and-or-restore-your-mysql-database-using-phpmyadmin.aspx) for instructions). The Backup consists of a single file containing all nuBuilder tables and data.

- Backup your nuBuilder files (E.g. add them to an archive 202101028_bk_nubuilder.zip)

- Pull the latest nuBuilder files from either [Github](https://github.com/nuBuilder/nuBuilder/archive/refs/heads/master.zip) or [Sourceforge](https://sourceforge.net/projects/nubuilder/files/latest/download). Alternatively, use a subversion client to obtain the latest files.

- Overwrite your nuBuilder files _except for nuconfig.php_ 

- Log in to nuBuilder and select 'Update' from the 'Database' menu. Follow the steps in the wizard.

- If all goes well you should see a message: "_You will need to log in again for the changes to take effect_."

- After updating, test your site carefully to verify there are not any problems.
  The Github commit/change history information is valuable when trying to figure out where something changed.


💡 The recommendation is to have a test environment to test changes before applying them to the production environment.
