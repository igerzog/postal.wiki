Postal can integrate with SpamAssassin and ClamAV to automatically scan incoming & outgoing messages that pass through mail servers. 

By default, this functionality is disabled.

## Setting up SpamAssassin

By default, Postal will talk to SpamAssassin's `spamd` using an TCP socket connection (port 783). You'll need to install SpamAssassin on your server and then enable it within Postal.

### Installing SpamAssassin

```
sudo apt install spamassassin
```

Once you have installed this, you will need to open up `/etc/default/spamassassin` and change `ENABLED` to `1` and  `CRON` to `1`. Then you should restart SpamAssassin.

```
sudo /etc/init.d/spamassassin restart
```

### Enabling in Postal

To enable spam checking, you'll need to add the following to your `postal.yml` configuration file and restart. If you have installed SpamAssassin on a different host to your Postal installation you can change the host here but be sure to ensure that the `spamd` is listening on your external interfaces.

```yaml
spamd:
  enabled: true
  host: 127.0.0.1
  port: 783
```

```
postal restart
```