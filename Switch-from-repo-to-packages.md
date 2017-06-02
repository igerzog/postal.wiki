We recently started publishing packages for Postal. This means that you don't need to pull data from the repository directly and should always be using a tested version of Postal. All new installations will have been using packages already. 

If you have deployed Postal from the git repository, you can switch to using packages quite easily - this is highly recommended. 

Once you have upgraded to using packages, the `auto-upgrade` command will simply pull the latest package rather than the latest commit.

**Running Postal in production directly from the repository is not officially supported.**

## How to switch to packages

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
