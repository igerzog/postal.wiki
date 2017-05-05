To get up and running quickly, you can follow these steps.

1. Provision a new server running Ubuntu 16.04 LTS. This can be from any provider. We use [Digital Ocean](https://m.do.co/c/17696597a9ed) for testing.

2. Login to your new server and run the following command to install Postal:

```
curl https://raw.githubusercontent.com/atech/postal/master/script/install/ubuntu1604.sh | sh
```

3. Create a new user for you to login with:

```
postal make-user
```

4. Access your Postal installation in a web browser. You'll start with an SSL warning because the certificate isn't valid but you can fix that later.