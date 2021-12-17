Congratulations!  You're wanting to **create your own forum** using eso.  You're in luck — it's very easy to do, and if you're new to site administration, this guide will walk you through every step of the process.

### Picking a webserver
This section of the article **assumes that you haven't chosen a server yet** but if you have, you can skip to the next step.  Forums aren't very resource intensive and their requirements shouldn't hold anybody back from starting one.

*The* geteso discussion board uses [DigitalOcean](https://digitalocean.com) for cloud hosting and networking services.  As such, I can vouch for the performance of this software on the configuration provided below.  Others have gotten their forum to work on a Raspberry Pi ([source](https://geteso.org/3143/?start=0#p41578)).

1. You'll need at least *256 MB* of physical memory for your forum.  Production sites should have at least *512 MB* on hand.
2. Command-line access will be required to make some of the necessary changes to your server, along with the authority to create a separate user for your forum.
3. The documentation here is written assuming the latest release of **Ubuntu LTS**—used by the geteso discussion board—as the base operating system.

### What you should install first
Forum software comes with *dependencies* which are libraries (bundles of software) that are necessary for certain functions or features.  This software only has a few.  They're extremely basic.

1. **[Apache](https://apache.org)** or [lighttpd](https://www.lighttpd.net) for serving content.
2. The latest version of **[MySQL](https://www.mysql.com)** as your database management system.
2. **[PHP 5.3-5.6](https://www.php.net/releases/5_6_0.php)** as version seven is not yet supported.
3. **PHP-MySQL and PHP-GD** for connecting to the database and uploading avatars, respectively.

### Example dependency installation
The commands you see below are an example of how you might install the dependencies listed above.  They've been tailored to suit the operating system specified above.

```bash
# Update libraries and install Apache.
sudo apt-get update
sudo apt-get install apache2

# Open a port for encrypted traffic.  Important for production forums.
sudo ufw allow 'Apache Full'

# Enable link rewrite.  Important for production forums.
sudo a2enmod rewrite

# After doing these, you need to reload Apache.
sudo service apache2 restart

# You should now visit your server's address in-browser and see the default page!
# This means that Apache is up and running.  (This is good.)
```

```bash
# Update libraries and install MySQL.
sudo apt-get update
sudo apt-get install mysql-server

# Secure your installation of MySQL.  Important for production forums.
sudo mysql_secure_installation
# ^ This is where you'll create your root password.
# You'll need your root password in the future, so keep hold of it.
# For a production forum, you should answer "y" (yes) to each of the prompts.
```

```bash
# Add the main PPA for stable PHP versions so we can use PHP 5.6...
# (Support for PHP 7 is on the geteso 2.0 roadmap!)
sudo LC_ALL=C.UTF-8 add-apt-repository ppa:ondrej/php

# If you get a "command not found" error message, run this first:
# sudo apt-get install software-properties-common
# And now you can try to add the library again.

# Update libraries and install PHP 5.6.
sudo apt-get update
sudo apt-get install php5.6

# Install PHP-MySQL and PHP-GD.
sudo apt-get install php5.6-mysql php5.6-gd
```

```bash
# Apache needs to be reloaded because we've installed PHP.
sudo service apache2 restart
```

If you don't encounter any errors through this, congratulations!  You have installed the dependencies and now it's time to get the actual forum software installed.

### Configuring Apache
It's assumed that you're setting up a production forum.  As a result, it enables `mod_rewrite` which cleans up URLs (`example.com/index.php/conversation/1` -> `example.com/conversation/1`).  Apache doesn't know this, so you need to modify the default configuration file.  *If you really don't want this, you can change your forum's `config.yml` after installation.*

```bash
# Disable the default configuration, we're not going to be using it.
sudo a2dissite 000-default.conf

# Let's create a new configuration for our forum.
sudo nano /etc/apache2/sites-available/eso.conf

# You should paste the following contents below into your file editor, replacing <domain> with the domain name you plan on using (e.g. "geteso.org").
DocumentRoot "/var/www/eso"
<Directory /var/www/eso>
	Options Indexes FollowSymLinks
	AllowOverride All
	Require all granted
</Directory>

<VirtualHost *:80>
	ServerAdmin webmaster@<domain>
	ServerName <domain>
	DocumentRoot /var/www/eso
	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
# End configuration. (Do not include this line.) #

# Save and exit the document.
CTRL + X;
Y;
ENTER

# Enable the configuration we just created.
sudo a2ensite eso.conf

# Apache needs to be reloaded, putting these changes into effect.
sudo service apache2 restart
```

### Creating a database
Since MySQL has been installed, you can easily create a database.  SQL helps the forum quickly retrieve, store, and maintain information.  It's integral to the "content management" part of the forum software.

```bash
# Access the MySQL shell.
sudo mysql -u root -p
# ^ It'll ask for your MySQL root password.

# Create an account specific to the forum.
# This password will need to satisfy the security requirements you selected earlier.
# You can name your account whatever you want.  For this example, it's named "esoman".
CREATE USER 'esoman'@'localhost' IDENTIFIED BY 'password';
# ^ Replace "password" with the password of your choice.
# You'll need these credentials in the future, so keep hold of them.

# Modify the account you just created to use native authentication.
# This form of authentication is currently used by eso and will be updated in the near future.
# If you are running MySQL 5.7 or earlier, you shouldn't need to do this.  MySQL versions 8.0 or higher will necessitate this.
ALTER USER 'esoman'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password';

# Give that account the ability to do stuff.
GRANT ALL PRIVILEGES ON * . * TO 'esoman'@'localhost';

# Create the database.
# You can name your database whatever you want.  For this example, it's named "esodb".
CREATE DATABASE esodb;

# You can exit the shell now.
# You won't need to access the shell for the rest of this installation.
EXIT;
```

### Installing the forum software
By default, the contents of your forum will go in `/var/www/eso/` — the forum *can* be placed in the Apache webserver directory (`/var/www/html/`) but that's not a great long-term solution.

```bash
# Navigate to the Apache webserver directory.
cd /var/www

# Make a new directory called "eso".
sudo mkdir eso
cd eso

# Download the latest release of eso and unzip it.
sudo git clone https://github.com/geteso/eso.git

# Move the contents of the download up one level.
sudo mv eso/* .
sudo rm -r eso

# Make it so the software can write to specific directories.
sudo chmod 777 avatars plugins skins config install upgrade
cd ..
sudo chmod 777 eso
```

Now, you should be able to navigate to `123.123.12.12/install` and see the installer.  If so, you've properly installed the forum software and it's all downhill from here.  If not, you should [get help on geteso.org](https://geteso.org).