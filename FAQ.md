FAQ
===

  1. [What's default root username and password?](#1-whats-default-root-username-and-password)
  1. [What's limitation of password?](#2-whats-limitation-of-password)
  1. [Docker image?](#3-docker-image)
  1. ["UnsupportedClassVersionError" or GitBucket doesn't start?](#4-unsupportedclassversionerror-or-gitbucket-doesnt-start)
  1. [```gitbucket-gist-plugin``` doesn't work after upgrading to GitBucket 4.x](#5-gitbucket-gist-plugin-doesnt-work-after-upgrading-to-gitbucket-4x)
  1. [How to upgrade GitBucket?](#6-how-to-upgrade-gitbucket)
  1. [How to backup GitBucket data?](#7-how-to-backup-gitbucket-data)
  1. [How to contribute to GitBucket?](#8-how-to-contribute-to-gitbucket)
  1. [How to reset admin password?](#9-how-to-reset-admin-password)

-----
## 1. What's default root username and password?

root / root

## 2. What's limitation of password?

GitBucket has a limitation of password as below.

- Use alphanumeric character, "-", "_" and "."

If you use more strong password, GitBucket suggests to use external authorization system like LDAP.

## 3. Docker image?

See https://github.com/gitbucket/gitbucket/wiki/Docker for more details.

## 4. "UnsupportedClassVersionError" or GitBucket doesn't start?

GitBucket 4.42.0 and later require Java 17 or later; Java 25, the latest LTS, is recommended. Older versions: 4.40.0 and 4.41.0 need Java 11, earlier ones Java 8. Check the version with `java -version`, using the same `java` that starts GitBucket.

On Java 8 GitBucket stops with:

```
Exception in thread "main" java.lang.UnsupportedClassVersionError: JettyLauncher has been compiled by a more recent version of the Java Runtime (class file version 55.0), this version of the Java Runtime only recognizes class file versions up to 52.0
```

On Java 11 it doesn't start and logs no error.

## 5. ```gitbucket-gist-plugin``` doesn't work after upgrading to GitBucket 4.x

If you had used [gitbucket-gist-plugin](https://github.com/gitbucket/gitbucket-gist-plugin) with GitBucket 3.x, it does not work after upgrading to GitBucket 4.x. Solution is below:

1. `UPDATE VERSIONS SET VERSION='2.0.0' WHERE MODULE_ID='gist';`
2. restart GitBucket
3. can open snippets page
4. `SELECT VERSION FROM VERSIONS WHERE MODULE_ID='gist'` -> `4.2.0`

See [[Connect to H2 database]] to know how to execute SQL on the GitBucket database.

## 6. How to upgrade GitBucket?

See the [Installation](https://github.com/gitbucket/gitbucket#installation) section of README. 

We strongly recommend to backup your data before upgrade GitBucket.

## 7. How to backup GitBucket data?

Basically, you can backup GitBucket data by copying `GITBUCKET_HOME` directory (`~/.gitbucket` in default) to the other place **after stopping GitBucket**.

See [[Backup]] also to check advanced topics about backup.

## 8. How to contribute to GitBucket?

You can help the project in many different ways:

- we need readers to comment/correct/translate in good English the existing documentation/FAQ/wiki
- we need help to write more documentation either in GitBucket main documentation, wiki or FAQ.
- we need help to consume/answer issues. If you know any answer to some issues, please help us answering them.
- when contributing, please follow our [contributing](https://github.com/gitbucket/gitbucket/blob/master/.github/CONTRIBUTING.md) guidelines and respect the templates when creating issues and pull-request

## 9. How to reset admin password?

You can reset admin password by updating the database directly by executing the following SQL:

```sql
update account set password='dc76e9f0c0006e8f919e0c515c66dbba3982f785' where user_name = 'root';
```
See more details at: https://github.com/gitbucket/gitbucket/issues/872#issuecomment-129834424