Postal is a semi-complex beast but getting it up and running shouldn't take too long. 

## Planning & Prerequisites 

The following prerequisites are required to run Postal. We recommend running Postal on an Ubuntu 16.04 server with at least 8GB of memory and enough disk space to store your repositories.

* Ruby 2.3 or higher
* MySQL or MariaDB database server
* RabbitMQ server

You will need a minimum two static IP addresses to configure the system. IPv6 is optional but highly recommended where possible.

## Preparing the database

Postal has a single main MySQL database that contains all configuration and each mail server you create will have its own database that stores its messages and other mail-server specific content. No configuration is stored in the mail server databases.

Begin by creating your main database. Run the commands below to create a new database. Replace `XXX` with a suitable password.

```sql
CREATE DATABASE `postal` CHARSET utf8mb4 COLLATE utf8mb4_unicode_ci;
GRANT ALL ON `postal`.* TO `postal`@`127.0.0.1` IDENTIFIED BY "XXX";
```

Postal will handle the creation of databases for your mail servers but you need to give it access to do this. Run the following to add a grant that permits a user to manage all databases that are prefixed with `postal-`.

```sql
GRANT ALL PRIVILEGES ON `postal-%` . * to `postal`@`%`  IDENTIFIED BY "XXX";
```

## Setting up RabbitMQ

Postal requires its own RabbitMQ vhost and user to connect with. You can create these using the following commands:

```
sudo rabbitmqctl add_vhost /postal
sudo rabbitmqctl add_user postal XXX
sudo rabbitmqctl set_permissions -p /postal postal ".*" ".*" ".*"
```

## Preparing your operating system

Postal should be executed as its own user on your server. Run the following commands to create a new user with a home directory in `/opt/postal`. 

```
sudo useradd -r -m -d /opt/postal -s /bin/bash postal
```

## Installing Prerequisites

To run Postal, you'll need to have `bundler` and `procodile` installed on your system. Install them both:

```
gem install bundler
gem install procodile
```
