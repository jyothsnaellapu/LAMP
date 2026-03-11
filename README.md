# LAMP
Linux, Apache, MariaDB, Php

# Introduction
-----------------------------------------------------------------------------
This is a simple ecommerce application to built for learning purposes.

How to deploy centOS system:

# Deploy Pre-requistes:

Install Firewall:
sudo yum install firewalld -y   # or dnf install firewalld -y
sudo systemctl enable firewalld
sudo systemctl start firewalld

# Deploy and configure Database:

1. Install MariaDB
sudo yum update -y
sudo yum install mariadb-server mariadb -y
sudo systemctl enable mariadb
sudo systemctl start mariadb
systemctl status mariadb


2. configure firewall for database

sudo firewall-cmd --permanent --add-service=mysql
sudo firewall-cmd --reload

3.configure Database
$mysql
MARIADB > CREATE DATABASE myappdb;
MARIADB > CREATE USER 'myuser'@'%' IDENTIFIED BY 'mypassword';
MARIADB > GRANT ALL PRIVILEGES ON myappdb.* TO 'myuser'@'%';
MARIADB > FLUSH PRIVILEGES;

4. Load product inventory information to database
mysql < db-load-script.sql

# Deploy and configure Web

1. install php packages
sudo yum install httpd -y
sudo firewall-cmd --permanent --zone=public --add-port=80/tcp
sudo firewall-cmd --reload

2.configure httpd
sudo vi /etc/httpd/conf/httpd.conf

3.start httpd
sudo systemctl start httpd






