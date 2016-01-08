# Introduction
This is a step by step instruction on how to prepare O/S and install
and configure DSpace 6 from scratch (the process should be quite similar
for other DSpace versions though package names and versions might be different
as well as some configuration options).

This instruction assumes Ubuntu Linux distribution (though it should be
quite simple to adjust commands to other Linux distributions).

# Server configuration

* Local mailserver able to send to external world
```
    apt-get install postfix
```

* rng-tools -- otherwise tomcat7 start up might be slow
```
    apt-get install rng-tools
    HRNGDEVICE=/dev/urandom (configure in /etc/default/rng-tools)
```

* bind9 (local dns caching)
```
    apt-get install bind9
```

* nginx
```
    apt-get install nginx
```

* postgres 9.4
```
    /etc/apt/sources.list: deb http://apt.postgresql.org/pub/repos/apt/ trusty-pgdg main
    wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add –
    apt-get install postgresql-9.4

    /etc/postgresql/X.Y/main/pg_hba.conf:
    local   all             postgres                                peer
    local   all             all                                     peer
    
    /etc/postgresql/X.Y/main/postgresql.conf:
    listen_addresses = 'localhost'

    /etc/init.d/postgresql stop
    /etc/init.d/postgresql start

    sudo su - postgres
    createuser -U postgres -d -A -P dspace

    sudo su - dspace
    createdb -U dspace -E UNICODE dspace
    
    sudo su - postgres
    psql dspace
    CREATE EXTENSION pgcrypto;
```

* tomcat 7 -- install and configure to run as dspace user
```
    apt-get install tomcat7

    /etc/default/tomcat7
        * TOMCAT6_USER=dspace
        * TOMCAT6_GROUP=dspace
        * JAVA_OPTS  = “-Xmx512M -Xms128M -XX:MaxPermSize=256m -Dfile.encoding=UTF-8”

    /etc/init.d/tomcat7 stop

    chown -R dspace:dspace /var/lib/tomcat7/*
    chown -R dspace:dspace /var/log/tomcat7/*
    chown dspace /var/log/tomcat7
    chown :adm /var/log/tomcat7
    chown -R dspace:dspace /var/cache/tomcat7/*
    chown dspace /var/cache/tomcat7
    chown -R :dspace /etc/tomcat7/*

    /etc/init.d/tomcat7 start
```

* tsv_to_dspace.pl Perl dependencies:
```
apt-get install libdatetime-perl liblog-log4perl-perl libtext-csv-perl libxml-simple-perl
```

