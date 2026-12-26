## Tomcat depended configuration for gitbucket
I will add more info as i discover (@tlcd96)

### location in ubuntu of `catalina.properties`
`/var/lib/tomcat9/conf/catalina.properties`

### Upload limits

Since 4.34.0 the upload limits are set by an administrator in `Administration > System settings > File upload` (sizes in bytes, timeouts in milliseconds). To fix them in Tomcat instead, add to the end of `catalina.properties`, for example:

`gitbucket.upload.maxFileSize=10485760` (10 MB)

`gitbucket.upload.timeout=30000` (30 seconds)

`gitbucket.upload.largeMaxFileSize` and `gitbucket.upload.largeTimeout` are the limits for release files. A value set this way overrides the one in the admin page. The old `gitbucket.maxFileSize` and `gitbucket.UploadTimeout` are not read any more.

### GitBucket Home 
(i do not recommend changing this if you don't know what is does)

to change the gitbucket home, add to the end of `catalina.properties`

`gitbucket.home=(DIR)`

the rest of the configurations, as showed above, are in the same aspect as shown

### configuration parameters

the configurations that you can configure in the catalina.properties are:

### logging

the config to add to catalina.properties is:

`logback.configurationFile=(dir)\logback.xml`

see: [Tracing and Logging](https://github.com/gitbucket/gitbucket/wiki/Tracing-and-logging#for-tomcat8tomcat9) for more info.

```
gitbucket.home
gitbucket.pluginDir
gitbucket.upload.maxFileSize
gitbucket.upload.timeout
gitbucket.upload.largeMaxFileSize
gitbucket.upload.largeTimeout
logback.configurationFile
```

Any other item of `gitbucket.conf` works the same way with a `gitbucket.` prefix, see [Basic configurations](https://github.com/gitbucket/gitbucket/wiki/Basic-configurations#overwrite-configuration).
