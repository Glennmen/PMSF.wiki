## Contents
* [[Install php|getting-started#install-php]]
* [[Php.ini|getting-started#phpini]]
* [[Nginx|getting-started#nginx]]
* [[Apache|getting-started#apache]]
* [[Get Project Code|getting-started#get-project-code]]
* [[Setup Config.php|getting-started#setup-configphp]]
* [[Build Static Files|getting-started#build-static-files]]
* [[Updating PMSF|getting-started#updating-pmsf]]
* [[More Info|getting-started#more-info]]
## Install php
### CentOS
#### MySQL/MariaDB
`yum -y install php php-mysql php-fpm`
#### PostgreSQL
`yum -y install php php-pgsql php-fpm`
### Ubuntu
#### MySQL/MariaDB
`apt-get -y install php php-mysql php-fpm`
#### PostgreSQL
`apt-get -y install php php-pgsql php-fpm`
## Php.ini
* [How to find your php.ini file.](https://www.ostraining.com/blog/coding/phpini-file/)

Change default timezone to your local time zone in this format:
```php
date.timezone=Europe/Brussels
```
Restart your webserver.
## Nginx
Setup Nginx: [[Nginx|nginx]]

**Use Nginx or Apache, not both**
## Apache
Make sure you have `mod_rewrite` enabled, [how to check if enabled](https://stackoverflow.com/a/14294970/7446162)

Make sure you AllowOverride in your apache config file, [how to check](https://stackoverflow.com/a/22526144/7446162)

**Use Nginx or Apache, not both**
## Get Project Code
### Install via ZIP
Download the Source Zip and Extract the Files to your Web Host
### Install via Git
Navigate to your Web Host and `git clone https://github.com/Glennmen/PMSF.git`
## Setup Config.php
Creat a config.php file in the config folder, look at example.config.php for all the settings.

Go to the config file wiki page for more info: [[Config file|config-file]]
## Build Static Files
In order to run from a git clone, you must compile the front-end assets with node. Make sure you have node installed for your platform:
 * [Windows/OSX](https://nodejs.org/en/download/) (Click the Windows or Macintosh Installer respectively)
 * Linux - refer to the [package installation](https://nodejs.org/en/download/package-manager/) for your flavor of OS

Once node/npm is installed, open a command window and validation your install:
```bash
node --version
npm --version
```
The output should look something like:
```bash
$ node --version
v4.7.0
$ npm --version
3.8.9
```
Once node/npm is installed, you can install the node dependencies and build the front-end assets:
```bash
npm install

# The assets should automatically build (you'd see something about "grunt build")
# If that doesn't happen, you can directly run the build process:
npm run build
```
## Updating PMSF
Because PMSF is being actively updated it is often needed to update your frontend.

You can update with only 2 commands:
```bash
git pull
npm run build
```
## More Info
### CentOS
https://www.digitalocean.com/community/tutorials/how-to-install-linux-nginx-mysql-php-lemp-stack-on-centos-7
### Ubuntu
https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-16-04