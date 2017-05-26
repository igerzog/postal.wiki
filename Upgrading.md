Once you have installed Postal, you can upgrade it by simply pulling the latest copy of the repository.

## Automatic upgrade

There is an automatic upgrade script that will stop postal, get the latest copy from the repository, upgrade the database and start it again. 

```
postal auto-upgrade
```

## Manual upgrade from repository

If you have installed Postal from a repository, you can upgrade it with this. With a manual upgrade you can achieve a zero downtime upgrade. 

```
cd /opt/postal/app
sudo -u postal git pull
postal bundle /opt/postal/app/vendor/bundle
postal upgrade
postal restart
```
