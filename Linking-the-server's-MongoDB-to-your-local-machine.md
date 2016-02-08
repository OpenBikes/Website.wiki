By running `ssh -L 2000:localhost:27017 <ip> -l <user>` with the appropriate credentials, the server's MongoDB will be linked to your port 2000. If your MongoDB version is above 3.2 then you can run `mongodump --archive --db OpenBikes --collection Toulouse --port 2000 | mongorestore --archive --port 27017 --db OpenBikes_DO` to copy the server's data.

You can also connect to [Robomongo](https://robomongo.org/) and use the database through the distant connection after having run the first command, however this will prove to be slow. 

- [mongodump documentation](https://docs.mongodb.org/manual/reference/program/mongodump/)
- [mongorestore documentation](https://docs.mongodb.org/manual/reference/program/mongorestore/)