When we launched Postal we made a decision to use `iptables` to allow your services to be available on privileged ports. This wasn't really a good idea and we have since changed the way Postal works so that it listens directly on the appropriate ports. However, if you had Postal installed before this change was made, you will need to make some updates to ensure your system continues to function.

1. Remove all iptables rules that you added before to redirect ports 25 (for the SMTP server), 80 and 443 (for the fast server).

2. Configure your operating system to allow Ruby to listen on privileged ports. If you have installed Postal on a shared server this may be a security risk and you should consider the this before doing this. 

  ```
  sudo setcap 'cap_net_bind_service=+ep' /usr/bin/ruby2.3
  ```

3. If you're using the fast server, you need to tell it which IP to listen on. Add a `bind_address` to the `fast_server` section of your `postal.yml` configuration file. You may also need to update your nginx configuration to ensure that it hasn't bound itself to all IP addresses.

Finally, apologies for the steps involved here. We feel the new approach is far easier to get started with and far less complex to maintain going forward.

If you would prefer to keep the current iptables setup, you can configure your SMTP server to listen on port 2525 (rather than 25) and your fast server to listen on 5010 and 5011.

```yaml
fast_server:
  port: 5010
  ssl_port: 5011

smtp_server:
  port: 2525
```
