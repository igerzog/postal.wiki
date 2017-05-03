Postal runs a number of processes. It is helpful to understand what these all do when deploying Postal.

## The processes

* `web` - this is a web server that is used for the management interface and the HTTP API. By default it listens on port 5000. It is best practice to put an nginx proxy in front of this which will listen on port 80 and 443 and handle SSL for yoiu.

* `smtp` - this is the main SMTP server. By default it listens on port `2525`. Please see the instructions further down this page to redirect port `25` to this process.

* `worker` - this is what does most of the work. The worker connects to a queue and pulls jobs from it to process. The primary job it performs is handling an new message from the queue. It does not listen on any ports and you can run as many workers as you wish (depending on mail volume).

* `cron` - this automatically queues scheduled tasks for the worker. Only one of these should be running per installation. It does not listen on any ports.

* `requeuer` - this process handles the requeueing of messages that fail to be delivered immediately. Only one of these should be running per installation. It does not listen on any ports.

* `fast` - this is also a web server and it handles requests related to click & open tracking. It's job is to serve redirects & tracking images and log whenever they are accessed. Unlike the `web` process, it handles SSL because Postal supports Let's Encrypt for mail server tracking domains. It listens on port `5010` (HTTP) and `5011` (HTTPS). This will need its own IP address so it can be run alongside your `web` process. You can use an iptables rule to redirect ports `80/443` on your dedicated IP to the `5010/5011` ports. See [Click-&-Open-Tracking](https://github.com/atech/postal/wiki/Click-&-Open-Tracking) for more details.

## Process management

All of these processes will be started/stopped automatically by [Procodile](https://github.com/adamcooke/procodile) so you don't need to worry too much about them individually. 

You can find their log files in the `log` directory. You'll also find information in the `log/procodile.log` which may be useful too.

## Listening on privileged ports

The smtp processes need to be available on privileged ports. The easiest option is to use an iptables redirect to redirect the privileged port to the actual port the process is listening on. What follows is an example set of iptables rules which handle this.

The first 2 rules redirect connections addressed to `192.128.1.3:25` and send them instead to `192.128.1.3:2525`. The final rule opens the firewall to allow packets into this port from outside. Be sure to replace `192.128.1.3` with the IP address that will accept incoming SMTP connections.

```text
iptables -t nat -I PREROUTING -d 192.128.1.3 -p tcp -m tcp --dport 25 -j DNAT --to-destination 192.128.1.3:2525
iptables -t nat -I OUTPUT     -d 192.128.1.3 -p tcp -m tcp --dport 25 -j DNAT --to-destination 192.128.1.3:2525
iptables -I INPUT -p tcp -m tcp -d 192.128.1.3 --dport 2525 -j ACCEPT
```

These should be repeated with `ip6tables` for any IPv6 addresses that you have configured.

Note: If you are using the `fast` server for open and click tracking, you will also need the iptables rules found on the [Click-&-Open-Tracking](https://github.com/atech/postal/wiki/Click-&-Open-Tracking) page.

