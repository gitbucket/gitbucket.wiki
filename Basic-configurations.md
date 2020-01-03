## CLI options

The following options are available in the standalone mode (`java --jar gitbucket.war`):

- `--gitbucket.home=[DATA_DIR]`
  - Data directory of this GitBucket instance (default is `~/.gitbucket`).
- `--port=[NUMBER]`
  - Port number in the standalone mode (default is 8080).
- `--host=[HOSTNAME]`
  - Host name in the standalone mode.
- `--prefix=[CONTEXTPATH]`
  - Context path in the standalone mode (default is /).
- `--max_file_size=[MAX_FILE_SIZE]`
  - Max file size in bytes for upload files (default is 3 MB -> 3 x 1024 x 1024).
- `--upload_timeout=[MAX_UPLOAD_TIMEOUT]`
  - Timeout for file uploading (default is 30 seconds -> 3 x 10000).
- `--temp_dir=[TEMP_DIR]`
  - Used as the [temporary directory for the jetty application context](https://www.eclipse.org/jetty/documentation/9.3.x/ref-temporary-directories.html). This is the directory into which the `gitbucket.war` file is unpacked, the source files are compiled, etc. If given this parameter **must** match the path of an existing directory or the application will quit reporting an error; if not given the path used will be a `tmp` directory inside the gitbucket home.
- `--plugin_dir=[PLUGIN_DIR]`
  - Extra directory for plugins. Mainly used for the plugin development (default is undefined).
- `--validate_password`
  - Whether to validate password, if false you can use any chars in password (default is true).

Most of these options can be given via environment variables or system properties.

|CLI options        |Environment variable       |System property            |
|-------------------|---------------------------|---------------------------|
|--gitbucket.home   |GITBUCKET_HOME             |gitbucket.home             |
|--port             |GITBUCKET_PORT             |-                          |
|--host             |GITBUCKET_HOST             |-                          |
|--prefix           |GITBUCKET_PREFIX           |-                          |
|--max_file_size    |GITBUCKET_MAXFILESIZE      |gitbucket.maxFileSize      |
|--upload_timeout   |GITBUCKET_UPLOADTIMEOUT    |gitbucket.UploadTimeout    |
|--temp_dir         |GITBUCKET_TEMPDIR          |gitbucket.tempDir          |
|--plugin_dir       |GITBUCKET_PLUGINDIR        |gitbucket.pluginDir        |
|--validate_password|GITBUCKET_VALIDATE_PASSWORD|gitbucket.validate.password|

## Override configuration

Normally, GitBucket configuration is saved to `GITBUCKET_HOME/gitbucket.conf` and database connection is configured by `GITBUCKET_HOME/database.conf`. All configuration items of these files can be given as system properties or environmental variables too. In particular, it's useful when running GitBucket in a docker container.

For example, it's possible to run GitBucket with a specified database as follows:

```bash
$ java -Dgitbucket.db.url=jdbc:postgresql://localhost/gitbucket \
       -Dgitbucket.db.user=test \
       -Dgitbucket.db.password=test \
       -jar gitbucket.war
```

While system properties are used in the above example, environmental variables can be used instead:

```bash
$ export GITBUCKET_DB_URL=jdbc:postgresql://localhost/gitbucket
$ export GITBUCKET_DB_USER=test
$ export GITBUCKET_DB_PASSWORD=test
$ java -jar gitbucket.war
```

Another example is giving a base url which is normally configured in `gitbucket.conf` as a system property:

```bash
$ java -Dgitbucket.base_url=http://localhost:8080 -jar gitbucket.war
```

Or as an environmental variable:

```bash
$ export GITBUCKET_BASE_URL=http://localhost:8080
$ java -jar gitbucket.war
```

GitBucket looks for each configuration item in the following order:

1. System property
2. Environment variable
3. Configuration file

So you can overwrite specific configuration items by specifying system properties or defining environment variables.