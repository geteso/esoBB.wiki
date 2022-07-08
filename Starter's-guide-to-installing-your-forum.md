esoBB is a fork of esoTalk that is lightweight, extensible and easy to set up.  It is designed to work with Apache out of the box but can work with nginx or your own web server while falling back to non-rewrite URLs, though anybody can change this behavior by modifying the software.  One drawback that currently exists with the software is that it relies on PHP ^5.6, and it is on our roadmap to migrate however for the time being no distribution should run into an issue with version 5.

Over the years I have simplified the documentation for this forum software so that it has become easier to install for novice users, and in theory the process of creating your forum should be a matter of copying the instructions laid out in this page.  That being said, one should *not* get in the habit of "copying and pasting" commands that they read on the Internet for reasons I hope are obvious, and it is equally important that you understand the purpose of each command you are executing.

If you have any questions about the documentation offered about this software then you are more than welcome to join the [support forum](https://forum.geteso.org/) where I, if not others, will be happy to provide support regarding this software.  Perhaps you are reading this at some later date when my forum no longer exists in which case you may contact me using the address [contact@geteso.org](mailto:contact@geteso.org).

### Picking an operating system
This documentation assumes that you are starting from nothing and picking your server for the purpose of hosting a forum.  It is somewhat egotistical of me to think this however there is no real way to write radio instructions from another point of view.

| Operating system | Version | Has it been tested? |
| --- | --- | --- |
| *Ubuntu* | 20.04 (focal) | ✓ |
| *Ubuntu* | 18.04 (bionic) | ✓ |
| *Ubuntu* | 16.04 (xenial) | ✓ |
| *Debian* | 11 (bullseye) | ✓ |
| *Debian* | 10 (buster) | ✓ |
| *Raspbian* | ? | ✓ - [see tutorial!](https://archive.geteso.org/6842/) |
| *CentOS* | 8 | ☓ |

### Dependencies
Forum software comes with *dependencies* which are libraries (bundles of software) that are necessary for certain functions or features.  This software only has a few.  They're extremely basic.
* PHP `5.6` with the following extensions: `gd`, `mysql`, and `mbstring`
* MySQL `5.7` or greater (the latest version is recommended) or MariaDB `10` or higher.
* Apache or your own web server, though additional configuration is required.
* `curl`
* `unzip`

#### Example dependency installation
The commands you see below are an example of how you might install the dependencies listed above.  Your operating system might require a different set of packages.

```bash
# Add "add-apt-repository" command.
apt -y install software-properties-common curl

# Add the main PPA for stable PHP versions so we can use PHP 5.6 and MariaDB.
LC_ALL=C.UTF-8 add-apt-repository -y ppa:ondrej/php
curl -sS https://downloads.mariadb.com/MariaDB/mariadb_repo_setup | sudo bash

# Update repositories...
apt update

# Add universe repository if you are on Ubuntu 18.04.
apt-add-repository universe

# Install the dependencies we need.
apt -y install php5.6 php5.6-{gd,mysql,mbstring} mariadb-server apache2 unzip
```

### Installing the software
The first step in installing your forum is to create a folder where the files will be stored and then move them into that folder.  Below is an example of how to perform this operation.

```bash
mkdir -p /var/www/eso
cd /var/www/eso
```

As such, the contents of your forum will go in `/var/www/eso/` — the forum *can* be placed in the Apache webserver directory (`/var/www/html/`) but that's not a great long-term solution.

```bash
# Download the latest release of eso and unzip it.
wget https://github.com/geteso/eso/releases/download/1.0.0d1/1.0.0d1.tar.gz
unzip 1.0.0d1.tar.gz

# Set permissions so that the webserver can read/write to the forum.
chown www-data:www-data avatars plugins skins config install upgrade
chmod 755 avatars plugins skins config install upgrade
cd ..
chown www-data:www-data eso
chmod 755 eso
```

### Database configuration
You will need a database to store conversations, posts, and users on your forum. All you have to do is configure your database management system and create the database to be used by your forum.

The user and database created for your forum should be unique to this installation. If you are setting up a production forum, it would be wise to choose a [strong password](https://www.grc.com/passwords.htm) and save it for the time being as you will need to provide the credentials of this user in order to set up your forum.
```bash
mysql_secure_installation

mysql -u root -p

# MySQL expects our password to be hashed.
# You'll get a hash that begins with '*' and you can use this to create the user.
select password('myStrongPassword');

# You can name your account whatever you want.  For this example, it's named "esoman".
CREATE USER 'esoman'@'localhost' IDENTIFIED WITH mysql_native_password USING 'myHashedPassword';

# Create the database.
# You can name your database whatever you want.  For this example, it's named "esodb".
CREATE DATABASE esodb;

# Give the account you just created database privileges.
GRANT ALL PRIVILEGES ON esodb.* TO 'esoman'@'localhost';

# You can exit the shell now.
# You won't need to access the shell for the rest of this installation.
EXIT;
```

### Web server configuration

The default Apache configuration needs to be disabled because we're not going to be using it.
```bash
a2dissite 000-default.conf
```

The configuration below should be pasted in a file called `eso.conf` and placed in `/etc/apache2/sites-available` replacing `<domain>` with your domain name or IP address.  If your forum has been installed in another directory than the example provided in this tutorial, you will need to modify parts of this configuration that reference `/var/www/eso`.

#### Apache without SSL
This configuration assumes that you have not yet created SSL certificates.  For a production forum, it is recommended that you follow the tutorial on [creating SSL certificates](https://github.com/geteso/eso/wiki/Setting-up-your-forum-for-HTTPS) which includes a modified Apache configuration.  If you are using another web server, you will have to consult the documentation of your software of choice.

```bash
<VirtualHost *:80>
	ServerName <domain>
	DocumentRoot "/var/www/eso"
	<Directory "/var/www/eso">
		Options Indexes FollowSymLinks MultiViews
		AllowOverride All
		Require all granted
	</Directory>
	<IfModule mod_rewrite.c>
		RewriteEngine On
		RewriteCond %{REQUEST_FILENAME} !-f
		RewriteRule ^(.*)$ index.php/$1 [QSA,L]
	</IfModule>
</VirtualHost>
```

Once you've created the file above, you may run the commands below in order to enable the configuration.

```bash
ln -s /etc/apache2/sites-available/eso.conf /etc/apache2/sites-enabled/eso.conf
a2enmod rewrite
systemctl restart apache2
```

Now, you should be able to navigate to `<domain>/install` and see the installer.  If so, you've properly installed the forum software and it's all downhill from here.  If not, you should [get help on geteso.org](https://forum.geteso.org).