# Using the server's database

By running `ssh -L 2000:localhost:27017 <ip> -l <user>` with the appropriate credentials, the server's MongoDB will be linked to your port 2000. You can then connect to [Robomongo](https://robomongo.org/) and use the database through the distant connection after having run the first command. You can also change the `MongoClient()` call in `mongo/__init__.py` to `MongoClient(port=2000)` to use the connection with Pymongo. This way of doing will prove to be slow. 

# Creating a backup Pymongo

- Run `ssh -L 2000:localhost:27017 <ip> -l <user>` into a shell and then open another one.
- Open a Python interpreter with the newly opened shell.
- Run the following Python commands

```py
from pymongo import MongoClient

city = 'Toulouse'

connServer = MongoClient(port=2000)
connLocal = MongoClient()

connLocal.OpenBikes_Backup[city].insert(list(connServer.OpenBikes[city].find()))
```

This will copy the collection which has the name `Toulouse` to a local MongoDB database called `OpenBikes_Backup`. Change the `__init__.py` in the `mongo` folders appropriately.

# Creating a backup with `mongodump` and `mongorestore`

- [mongodump documentation](https://docs.mongodb.org/manual/reference/program/mongodump/)
- [mongorestore documentation](https://docs.mongodb.org/manual/reference/program/mongorestore/)