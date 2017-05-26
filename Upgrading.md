Once you have installed Postal, you can upgrade it by simply pulling the latest copy of the repository.

## Automatic upgrade

There is an automatic upgrade script that will stop postal, get the latest copy from the repository, upgrade the database and start it again. 

```
postal auto-upgrade
```

## Manual upgrade from packages

If you have installed Postal from a package (default behaviour), you can upgrade like this:

```bash
# Backup the old application
sudo -u postal rm -Rf /opt/postal/app.backup
sudo -u postal cp -R /opt/postal/app /opt/postal/app.backup
# Get the new application package and extract 
wget https://postal.atech.media/packages/stable/latest.tgz -O - | sudo -u postal tar zxpv -C /opt/postal/app
# Install new dependencies
postal bundle /opt/postal/app/vendor/bundle
# Upgrade database
postal upgrade
# Restart postal
postal restart
```

## Manual upgrade from repository

If you have installed Postal from a repository, you can upgrade it with this. With a manual upgrade you can achieve a zero downtime upgrade. 

```bash
# Update to the latest version of the repository
cd /opt/postal/app
sudo -u postal git pull
# Install new dependencies
postal bundle /opt/postal/app/vendor/bundle
# Upgrade database
postal upgrade
# Restart postal
postal restart
```
