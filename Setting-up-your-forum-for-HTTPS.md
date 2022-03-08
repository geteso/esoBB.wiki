To preface this tutorial, much of what I am discussing involves the creation and automatic renewal of certificates. The forum software does not need any additional configuration to be served over the HTTPS protocol and has a configuration setting to force it.

In my experience I have found Certbot to make the process of obtaining and deploying certificates a much easier process for novice users. Regardless, the client or CA decided upon should not make a difference as long as you properly configure your web server to use SSL. It's just that Certbot's Apache plugin will apply the certificate for you.

### Installing Certbot and the Apache plugin
The following instructions are in line with the starter's guide that also exists on this wiki.  The EFF has a [website](https://certbot.eff.org) with instructions on how to install Certbot on other distributions.

```bash
sudo apt update
sudo apt install -y certbot
sudo apt install -y python3-certbot-apache
```

### Obtaining a certificate
Now that you have installed a client for the Let's Encrypt CA you can "obtain" a certificate. You'll want to a) ensure that you can connect to your forum with the domain you're using (forum.example.com) and b) use the Apache plugin so that you don't have to disrupt access to your forum.

```bash
certbot certonly --apache -d forum.example.com
```

### Automated renewals
Most Certbot installations now come with automatic renewals preconfigured.  You'll probably want to check and see if this is the case by looking for the command below in your system's crontab (typically `/etc/crontab` or `/etc/cron.*/*` or systemd timers: `systemctl list-timers`).

```bash
certbot renew
```

If it's not there, you can set up automated renewal by [following the steps here](https://eff-certbot.readthedocs.io/en/stable/using.html#setting-up-automated-renewal) under "setting up automated renewal." I would care to lay them out however I'd rather link to the docs than risk giving away instructions that may be outdated in two years.

### Web server configuration
The configuration below should either replace a file called `eso.conf` that was previously created for your forum (see [Apache without SSL](https://github.com/geteso/eso/wiki/Starter%27s-guide-to-installing-your-forum/_edit#apache-without-ssl)) or pasted in a new file and pasted in `/etc/apache2/sites-available` replacing `<domain>` with your domain name or IP address. If your forum has been installed in another directory than the example provided in this tutorial, you will need to modify parts of this configuration that reference `/var/www/eso`.

#### Apache with SSL
This configuration assumes that you have obtained certificates from the Let's Encrypt CA using Certbot.  If you are using another web server, you will have to consult the documentation of your software of choice.

```bash
<VirtualHost *:80>
	ServerName <domain>

	RewriteEngine On
	RewriteCond %{HTTPS} !=on
	RewriteRule ^/?(.*) https://%{SERVER_NAME}/$1 [R,L] 
</VirtualHost>

<VirtualHost *:443>
	ServerName <domain>
	DocumentRoot "/var/www/eso"

	php_value upload_max_filesize 10M
	php_value post_max_size 10M

	<Directory "/var/www/eso">
		AllowOverride all
		Require all granted
	</Directory>

	SSLEngine on
	SSLCertificateFile /etc/letsencrypt/live/<domain>/fullchain.pem
	SSLCertificateKeyFile /etc/letsencrypt/live/<domain>/privkey.pem
</VirtualHost>
```

Once you've created the file above, you may run the commands below in order to enable the configuration.

```bash
ln -s /etc/apache2/sites-available/eso.conf /etc/apache2/sites-enabled/eso.conf
a2enmod rewrite
systemctl restart apache2
```

### Forcing HTTPS
The HTTPS protocol can be forced by setting `$config["https"]` to true, preventing insecure connections from being made to your forum.

To make this change, add the following to `config/config.php`...

```bash
"https" => true, // Force HTTPS
```

You should now be able to visit your forum over the HTTPS protocol without issue. If your browser returns with an "insecure connection" or similar error when trying to browse your forum, particularly if you've never been able to access it over HTTPS, you should try restarting Apache (`sudo service apache2 restart`).  If you encounter that same error in about six months to one year after setting up your certificate, it's probably expired and needs to be renewed.  Trying to manually run `certbot renew` may give an error because Apache is running, so it needs to be stopped until the certificate has been renewed and then you can start it again.