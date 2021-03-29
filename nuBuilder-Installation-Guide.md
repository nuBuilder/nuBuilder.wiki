**nuBuilder requirements**

In order to run nuBuilder, you will need to have MySQL (Version 5.5 and newer) or MariaDB installed, along with a web server (e.g. Apache or Nginx) that supports PHP (Version 7.1 and newer)

Advice:
With the help of a local server (one that is hosted on your own machine or local computer), you can test your website as many times you want before updating it to the web server. It saves your time as well as it is easy to use. There are packages for different platforms, e.g:
[XAMPP](https://www.apachefriends.org/index.html), [WAMP](https://www.wampserver.com/en/), [LAMP](https://en.wikipedia.org/wiki/LAMP_(software_bundle)), [MAMP](https://en.wikipedia.org/wiki/MAMP), [Uniform Server](https://www.uniformserver.com/) etc.

If you would like your nuBuilder site to send emails, you will also need access to an SMTP server. 

**1. Download**

Download the nuBuilder 4 files from either [Github](https://github.com/nuBuilder/nuBuilder-4.5) or [Sourceforge](https://sourceforge.net/projects/nubuilder/files/latest/download).

**2. Unpack**

Unpack the files into a directory on your server. E.g _\nubuilder4_

**3. Create a database**

Create a new MySQL or Maria DB database:

Using a tool like ‘phpMyAdmin’, or some other application provided by your hosting provider, create a database and assign it a user-name and password. The name of the database can be whatever you need it to be. (e.g. nubuilder4)
(For detailed instructions, see [here](http://webvaultwiki.com.au/Default.aspx?Page=Create-Mysql-Database-User-Phpmyadmin&NS=&AspxAutoDetectCookieSupport=1))

**4. Settings in nuconfig**

Update the following variables in nuconfig.php:

* nuConfigDBHost
* nuConfigDBName
* nuConfigDBUser
* nuConfigDBPassword
* nuConfigDBGlobeadminUsername 
* nuConfigDBGlobeadminPassword 

e.g.

```
$nuConfigDBHost                 = "127.0.0.1";      //-- Use an IP address or server name e.g., 127.0.0.1  or  localhost
$nuConfigDBName                 = "nubuilder4";     //-- Database name
$nuConfigDBUser                 = "root";           //-- Database username
$nuConfigDBPassword             = "";               //-- Database password
$nuConfigDBGlobeadminUsername   = "globeadmin";     //-- globeadmin username
$nuConfigDBGlobeadminPassword   = "notpassword";    //-- globeadmin password
$nuConfigTitle                  = "nuBuilder 4";    //-- String Will be displayed in the browser's tab title
$nuConfigIsDemo                 = false;            //-- Demo modus
```
As a best practice, please create a new MySQL user and do not use root!
 
**5. (Optional) Settings under Linux (sometimes also under Windows)**

Edit the file */etc/alternatives/my.cnf* and add this configuration at the bottom:

```
[client]
port=3306
socket=/tmp/mysql.sock

[mysqld]
port=3306
socket=/tmp/mysql.sock
key_buffer_size=16M
max_allowed_packet=8M
sql-mode=NO_ENGINE_SUBSTITUTION

[mysqldump]
quick
```

**6. Log in**

After you have completed these steps you should be able to go to a url that will look something like the following:
http://yoursitename.com/nubuilder4/index.php

Log in using globeadmin as the user-name and the password you specified.

**7.  Setup inside nuBuilder**

Click the Setup Button on the Setup Tab of the Home Form to edit the following...

**Timeout**
**Time Zone**

**Language**: Set the language for the globeadmin user.

**Email Settings**
**Header**
The Header is placed in the HTML5 header of nuBuilder Forte and can be used for adding...

* Javascript libraries
* Javascript functions
* Style Sheets
* CSS Styles


**8.  Next steps**

Read the nuBuilder Forte User Guide (see link below), join the [Forums](https://forums.nubuilder.com/) to search for answers or ask questions.

**Useful links:**

* [nuBuilder Forte User Guide 1](https://sourceforge.net/projects/nubuilder/files/nuBuilderForte_UserGuide_OLD.pdf/download)
* [nuBuilder Forte User Guide 2](https://sourceforge.net/projects/nubuilder/files/nuBuilderForte_UserGuide.pdf/download)
* [Wiki Documentation](https://wiki.nubuilder.net/nubuilderforte/index.php/Main_Page)
* [Forums](https://forums.nubuilder.com/viewforum.php?f=18)
* [Installing nuBuilder on Windows using XAMPP](https://youtu.be/nHlmZJpv8LU)
* [Installing nuBuilder on Windows Using WAMP](https://github.com/smalos/nuBuilder4-Code-Library/wiki/Installing-nuBuilder-on-Windows-Using-WAMP)
* [Installing nuBuilder on Ubuntu](https://forums.nubuilder.com/viewtopic.php?f=19&t=9751&p=18406&hilit=ubuntu#p18405)
* [Installing nuBuilder in an LXD container](https://andyblight.wordpress.com/2020/04/10/installing-nubuilder-forte/)
* [Installing nuBuilder on bluehost.com (1)](https://youtu.be/kyKiH4C5xK4)
* [Installing nuBuilder on bluehost.com (2)](https://www.youtube.com/watch?v=ZKHFxlkEHik)
* [Installation of nuBuilder through CPANEL](https://cloudydatablog.net/?p=3236)
* [Updating nuBuilder](https://github.com/smalos/nuBuilder4-Code-Library/wiki/Updating-nuBuilder)