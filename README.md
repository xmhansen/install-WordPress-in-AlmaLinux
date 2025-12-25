# install-WordPress-in-AlmaLinux
in this repository, i will introduce how to install wordpress in AlmaLinux

[Install Nginx]
yum install nginx
systemctl enable nginx
systemctl start nginx
firewall-cmd –zone=public –add-service=http –permanent
firewall-cmd –zone=public –add-service=https –permanent
firewall-cmd –reload


[Install MariaDB]
First, create a file: nano /etc/yum.repos.d/mariadb.repo
[mariadb]
name = MariaDB
baseurl = https://mirrors.gigenet.com/mariadb/yum/11.7.1/rhel9-amd64
module_hotfixes=1
gpgkey=https://mirrors.gigenet.com/mariadb/yum/RPM-GPG-KEY-MariaDB
gpgcheck=1


yum update
yum install mariadb-server
systemctl enable mariadb
systemctl start mariadb
Run the following script to secure your MariaDB:
mariadb-secure-installation


[Create a database]
mariadb
select version();
11.7.1-MariaDB
CREATE DATABASE wordpress;
CREATE USER ‘wordpressuser’@’localhost’ IDENTIFIED BY ‘*’;

GRANT ALL PRIVILEGES ON wordpress. TO ‘wordpressuser’@’localhost’;
FLUSH PRIVILEGES;
quit;


[Install and configure PHP]
yum install epel-release
epel-release是EPEL（Extra Packages for Enterprise Linux）仓库的官方安装包，它为企业级Linux发行版（如CentOS、RHEL等）提供额外的软件包。通过安装epel-release，用户可以将EPEL仓库源配置到系统中，使用yum或dnf命令来安装EPEL仓库中的软件包。Upgraded: epel-release-9-9.el9.noarch. We’ll need to use the Remi repositories to install PHP 8.1
add the remi repo:
yum install https://rpms.remirepo.net/enterprise/remi-release-9.5.rpm
yum update
enable the remi PHP 8.1 module:
yum module enable php:remi-8.4
install PHP 8.1 and a few needed extensions with the following command:
yum install php php-mysqlnd php-fpm php-curl php-soap php-intl php-gd php-common php-mbstring php-xml php-json php-zip php-xmlrpc php-cli php-opcache
systemctl enable php-fpm
systemctl start php-fpm
php -v: PHP 8.4.2 (cli) (built: Dec 17 2024 15:31:31) (NTS gcc x86_64)
edit the following file:
nano /etc/php-fpm.d/www.conf
user = nginx
group = nginx
listen.owner = nginx
listen.group = nginx
listen.mode = 0660
listen.acl_users = nginx
systemctl restart php-fpm
systemctl restart nginx
o echo ‘’ | sudo tee /usr/share/nginx/html/phpinfo2025.php
o chmod +x phpinfo2025.php
o chown nginx:nginx phpinfo2025.php
o http://172.17.17.117/phpinfo2025.php—success display


[Configure Nginx]
mkdir -p /var/www/html/mywordpress/public_html
chown -R $USER:$USER /var/www/html/mywordpress/public_html
nano /etc/nginx/nginx.conf
server_name _;
root /var/www/html/mywordpress/public_html;
nano /etc/nginx/conf.d/mywordpress.conf
listen 80;
listen [::]:80;
server_name 172.17.17.117;
root /var/www/html/mywordpress/public_html;
index index.html,index.php;
systemctl restart nginx
nginx -t


[Download WordPress]
cd /var/www/html/mywordpress
curl -L -O http://wordpress.org/latest.tar.gz
tar -xvf latest.tar.gz
mv wordpress/* /var/www/html/mywordpress/public_html/
rm latest.tar.gz
rm -r wordpress/
chown -R nginx:nginx /var/www/html/mywordpress


[Finish the installation]
The final step is to finish the WP installation by visiting your domain name and entering the database info
