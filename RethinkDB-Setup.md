To get going you'll need to setup a RethinkDB database for all of the players to connect to. See [RethinkDB's install page](https://rethinkdb.com/docs/install/) for platform specific setup instructions, or you can use my recommended setup with Docker and SSH tunnels as detailed below.

#### Docker

The easiest way to setup RethinkDB is using Docker, just use the following command:

```
docker run -p 127.0.0.1:28015:28015 --name rethinkdb -v "$PWD:/data" -d rethinkdb
```

This will start RethinkDB in a Docker container and bind the database to `localhost:28015` to access this port remotely use an SSH tunnel (see below).

You can now start/stop the database using the following commands:

```
docker stop rethinkdb
docker start rethinkdb
```

#### SSH Tunnel

You can use `ssh -L <local_port>:localhost:<driver_port> <ip_of_rethinkdb_server>` to access a remote RethinkDB instance using an SSH tunnel. For example, use the following command to remotely bind to the Docker database:

```
ssh -L 28015:localhost:28015 <user@foo.bar>
```

In the Burp extension we'd now connection to `localhost` on port `28015`, and specify any project name we want.


#### RethinkDB Security
* https://rethinkdb.com/docs/security/
