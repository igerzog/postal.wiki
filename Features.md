This is a list of features (in no real particular order) of things that Postal can do.

## General features

* Support for multiple organizations with mail servers & users within.
* Graphs and stats showing volume of incoming & outgoing mail.
* Access to view historical messages.
* Access to view the full outgoing & incoming message queue.
* Set up webhooks to receive live information about delivery information in realtime.
* Built-in DNS checking & monitoring to ensure domains you send mail from are configured correctly for maximum deliverability.
* Per server retention configuration to set how long messages should be kept in the database and the maximum size to keep on disk.

## Outgoing e-mails

* Send messages to the SMTP server or using the HTTP API.
* Manage multiple credentials per server.
* Support for DKIM signing of outbound messages.
* Enable development to hold messages in Postal without actually delivering them to recipients (message can be viewed in the Postal interface).
* Built-in suppression list to avoid sending mail to recipients that don't exist or can't accept e-mail.
* Click and open tracking to keep track of when recipients open your e-mails and click links within them.
* Configure per-server send limits to avoid abuse on mail servers.
* Management of multiple pools of sending IP addresses. 
* Configure different senders or recipients to have mail delivered from certain IP addresses.

## Incoming e-mails

* Ability to forward incoming e-mail to HTTP endpoints.
* Ability to forward incoming e-mail to other SMTP servers.
* Ability to forward incoming e-mail to other e-mail addresses.
* Spam & thread checking with SpamAssassin and ClamAV with configurable thresholds and different methods for dealing with spam messages.
