# Server configuration

* Local mailserver able to send to external world
>
    apt-get install postfix

* rng-tools -- otherwise tomcat7 start up might be slow

    apt-get install rng-tools
    HRNGDEVICE=/dev/urandom (configure in /etc/default/rng-tools)

* bind9 (local dns caching)

    apt-get install named

* nginx

    apt-get install nginx

* postgres 9.4

    apt.sources.list: deb http://apt.postgresql.org/pub/repos/apt/ trusty-pgdg main
    wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add –
    apt-get install postgresql-9.4
