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

## Thinking about domains and DNS

To work properly, you'll need to configure a number of DNS records for your Postal installation. Review the table below and create appropriate DNS records on your DNS server. You will need to enter the record names you choose in your `postal.yml` configuration file.

* **MX Records** - these are the MX records that domains should use be configured to use if Postal should be handling incoming mail. You should set up two A/AAAA records which point to your mail server. For example, `mx1.mail.yourdomain.com` and `mx2.mail.yourdomain.com`. The names you choose should be entered as `mx_records` in the config file.

  ```
  mx1.mail.yourdomain.com      IN    A     192.168.1.3
  mx1.mail.yourdomain.com      IN    AAAA  2a00:1234:abcd:1::3
  ```

* **SPF Record** - you can configure a global SPF record for your mail server which means domains don't need to each individually reference your server IPs. This allows you to make changes in the future.

  ```
  spf.mail.yourdomain.com      IN    TXT   "v=spf1 ip4:192.168.0.0/28 ip6:2a00:1234:abcd:1::/64 ~all"
  ```

* **Return Path** - the return path domain is the default domain that is used as the `MAIL FROM` for all messages sent through a mail server. You should add DNS records as below.

  ```
  rp.mail.yourdomain.com       IN    MX    10 mx1.mail.yourdomain.com
  rp.mail.yourdomain.com       IN    TXT   "v=spf1 a mx include:spf.mail.yourdomain.com ~all"
  ```

  In addition to these, you'll need to enter a DKIM record. This differs depending on your installation. When the installation is initialised a key will be generated automatically. You can see the appropriate value for this record by running `postal rp-dkim-record` on the host.

  ```
  postal._domainkey.rp.mail.yourdomain.com       IN    TXT   "v=DKIM1; t=s; h=sha256; p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAzipajyThkwNmZs0cBjghowttXe1FhxplkBljpk90tzCfkFWJ+QHsUCNGmsFXhRALBol8cC4YHks5R9cjvGsphEM8C4jV2Nef5TxofAXuOpV5tbI0H3pBQY1cmP6I82VDAchsmfADCW/3XIFCPpYvnRFVlDnEQcuk4Ghl9LarhCZQqP8x7b38sPV6fcTrWL0HnNxEGAxRDiNWzGD1nEkp/m1o4STC7H8NvDbuZGkopmciDEE8cDxTbHGv7KRd72W5JewEx43nbtFUOEiv6D/otwT1xN2XF3JkOBtD3VcH+KB/zB6wwxJptNamw5kunskUoWwZwN488CpxxRF5tKPhCwIDAQAB;"
  ```

* **SMTP Server Hostname** - this is the hostname that will outgoing clients will connect to in order to send messages. It is likely the same configuration as your MX record above.

  ```
  smtp.mail.yourdomain.com      IN    A     192.168.1.3
  smtp.mail.yourdomain.com      IN    AAAA  2a00:1234:abcd:1::3
  ```

* **Route domain** - if you wish to receive incoming e-mail by sending messages directly to created routes in Postal, you'll need to configure a domain for this just to point to your MX servers.

  ```
  routes.mail.yourdomain.com    IN    MX    mx1.mail.yourdomain.com
  ```

* **Tracking domain** - to configure click & link tracking you'll need to configure a domain that will be used in rewritten links. This will point to the second IP address on your host. The second IP is used to distinguish traffic which is aimed at the management web server and that destined for the tracking web server.

  ```
  track.mail.yourdomain.com     IN    A     192.168.0.4
  track.mail.yourdomain.com     IN    AAAA  2a00:1234:abcd:1::4
  ```
