## Install MongoDB Locally 
- [MongoDB Community Edition Install](https://docs.mongodb.com/manual/administration/install-community/)

## Create superUser

```console
mongo

useadmin

db.createUser(
  {
    user: "superUser",
    pwd: "yourPWD",
    roles: [ "root" ]
  }
)
```

## Enable Authentication

```console
sudo nano /lib/systemd/system/mongod.service
```

Find the line
```
ExecStart=/usr/bin/mongod --config /etc/mongod.conf
```

Add to it `--auth`
```
ExecStart=/usr/bin/mongod --auth --config /etc/mongod.conf
```

## Then reload system config and restart mongod
```console
sudo systemctl daemon-reload
sudo systemctl restart mongod
```

## Add test and dev users

Login as superUser
```
mongo -u superUser -p --authenticationDatabase admin
```

```
use private-money
db.createUser(
  {
    user: "testUser",
    pwd: "yourPWD",
    roles: [ { role: "readWrite", db: "private-money" } ]
  }
)

db.createUser(
  {
    user: "devUser",
    pwd: "yourPWD",
    roles: [ { role: "readWrite", db: "private-money" } ]
  }
)
```