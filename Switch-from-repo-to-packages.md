If you have deployed Postal from the git repository, you can switch to using packages. Packages are more tested and less likely to have issues.

Begin by stopping Postal

```
postal stop
```

Next, you need to take a quick backup of your application folder.

```
mv /opt/postal/app /opt/postal/app.backup
```

Now, you can download the latest stable version of Postal into the new application folder.

```
sudo -i -u postal mkdir -p /opt/postal/app
wget https://postal.atech.media/packages/stable/latest.tgz -O - | sudo -u postal tar zxpv -C /opt/postal/app
```

Finish things off by checking dependencies, upgrading & starting Postal again.

```
postal bundle /opt/postal/vendor/bundle
postal upgrade
postal start
```