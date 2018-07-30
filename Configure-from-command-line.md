GitBucket configuration is saved to `GITBUCKET_HOME/gitbucket.conf` and database connection is configured by `GITBUCKET_HOME/database.conf`.

All configuration items of these files can be given as system properties or environmental variables. In particular, it's useful when running GitBucket in a docker container.

For example, you can run GitBucket with a specified database as follows:

```bash
$ java -Dgitbucket.db.url=jdbc:postgresql://localhost/gitbucket \
       -Dgitbucket.db.user=test \
       -Dgitbucket.db.password=test \
       -jar gitbucket.war
```

Or you can give configurations via environmental variables as follows:

```bash
$ export GITBUCKET_DB_URL=jdbc:postgresql://localhost/gitbucket
$ export GITBUCKET_DB_USER=test
$ export GITBUCKET_DB_PASSWORD=test
$ java -jar gitbucket.war
```