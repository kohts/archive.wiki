# Table of Contents
  * [Introduction](#introduction)
  * [Server configuration](#server-configuration)
  * [DSpace installation](#dspace-installation)
  * [Applying custom changes](#applying-custom-changes)
    * [bin/dspace -Xmx](#bindspace--xmx)
    * [Default UTF-8 encoding for HTML bitstreams in XMLUI](#default-utf-8-encoding-for-html-bitstreams-in-xmlui)
    * [Allow HTTP for REST API](#allow-http-for-rest-api)
  * [Prepare scanned images](#prepare-scanned-images)
  * [Prepare OCRed documents](#prepare-ocred-documents)
    * [Install Docbook suite](#install-docbook-suite)
    * [Prepare Fonts for PDF output](#prepare-fonts-for-pdf-output)
    * [Build HTML and PDF for docbook sources](#build-html-and-pdf-for-docbook-sources)
  * [Initial import of catalog](#initial-import-of-catalog)
    * [Configure aconsole.pl](#configure-aconsolepl)
    * [Create archive community and collection](#create-archive-community-and-collection)
    * [Prepare afk-status.txt](#prepare-afk-statustxt)
    * [Generate catalog csv to be imported into DSpace](#generate-catalog-csv-to-be-imported-into-dspace)
    * [Load CSV into DSpace](#load-csv-into-dspace)
    * [Export DSpace collection in DSpace SAF](#export-dspace-collection-in-dspace-saf)
    * [Link external bitstreams to SAF collection](#link-external-bitstreams-to-saf-collection)
    * [Import updated DSpace collection](#import-updated-dspace-collection)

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
    #
    # adjust /etc/network/interfaces
    # dns-nameservers 127.0.0.1
```

* nginx (name-based virtual hosts)
```
    apt-get install nginx
```

* java 7 -- install Oracle Java 7 according to <https://launchpad.net/~webupd8team/+archive/ubuntu/java>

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
```

* tomcat 7 -- install and configure to run as dspace user (minimum requirements below)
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

* aconsole.pl Perl dependencies:
```
apt-get install libdatetime-perl liblog-log4perl-perl libtext-csv-perl libxml-simple-perl libjson-perl
cpan install Yandex::Tools
```

* ImageMagick (for PDF thumbnails)
```
apt-get install imagemagick ghostscript
```

* Raise the limit of the number of open files (update 
```
# /etc/security/limits.conf
* hard nofile 65536
* soft nofile 65536
```

# DSpace installation
```
    sudo su - postgres
    createuser -U postgres -d -A -P dspace

    sudo su - dspace
    createdb -U dspace -E UNICODE dspace6
    
    sudo su - postgres
    psql dspace6
    CREATE EXTENSION pgcrypto;

    sudo su -
    mkdir /dspace6
    chown dspace:dspace /dspace6
    
    sudo su - dspace
    edit [dspace-source]/build.properties
        dspace.install.dir: /dspace6
        dspace.hostname: archive.nathist.ru
        dspace.baseUrl: http://archive.nathist.ru
        dspace.name: State Darwin Museum
        solr.server: http://archive.nathist.ru/solr
        db.url: jdbc:postgresql://localhost:5432/dspace6
        mail.server: localhost
        mail.from.address:
        mail.feedback.recipient:
        mail.admin:
        mail.alert.recipient:
        mail.registration.notify:

    cd [dspace-source]
    mvn package
    cd [dspace-source]/dspace/target/dspace-installer
    ant fresh_install
    
    /dspace6/bin/dspace create-administrator
    /dspace6/bin/dspace dsrun org.dspace.administer.MetadataImporter -f /home/petya/github/kohts/archive/trunk/data/sdm-archive.xml

```

# Applying custom changes
There're few custom changes that were found to be useful in our installation.
We do not think these changes are useful for all of the DSpace installations
(and they even might be sub-optimal, so make your own judgement before
implementing), but nevertheless they implement some functionality
which is important for our archive.

All the changes below are presented in so called unified diff format
(the line which starts with minus sign **-** are the lines which should be
removed from the file, the lings starting with plus sign **+** are the lines
which should be added to the file; all other lines should not be changed.

## bin/dspace -Xmx
Default value of 256m is definitely not enough for
generating previews for a lot of high resolution images.

Change to 1580m:
```
/dspace/bin/dspace

 #Allow user to specify java options through JAVA_OPTS variable
 if [ "$JAVA_OPTS" = "" ]; then
   #Default Java to use 256MB of memory
-  JAVA_OPTS="-Xmx256m -Dfile.encoding=UTF-8"
+  JAVA_OPTS="-Xmx1580m -Dfile.encoding=UTF-8"
 fi

 # Now invoke Java
```

## Default UTF-8 encoding for HTML bitstreams in XMLUI
With default XMLUI web.xml DSpace fails to set correct HTTP header for HTML bitstream
which makes browsers (at least Chrome) fail guessing the right encoding of HTML document
and render garbage instead of expected text.

The issue was discussed several times on dspace mailing lists,
but the only working solution we found is to replace SetCharacterEncoding filter:
```
/dspace/webapps/xmlui/WEB-INF/web.xml

   <!--
     - Declare a filter to force UTF-8 encoding for all servlet requests
     -->
   <filter>
     <filter-name>SetCharacterEncoding</filter-name>
-    <filter-class>org.dspace.app.xmlui.cocoon.SetCharacterEncodingFilter</filter-class>
+    <filter-class>org.springframework.web.filter.CharacterEncodingFilter</filter-class>
     <init-param>
       <param-name>encoding</param-name>
       <param-value>UTF-8</param-value>
     </init-param>
+    <init-param>
+      <param-name>forceEncoding</param-name>
+      <param-value>true</param-value>
+    </init-param>
   </filter>

```

## Allow HTTP for REST API
This is a change which makes /rest API available through plain HTTP
(useful for servers without HTTPS)
```
/dspace/webapps/rest/WEB-INF/web.xml

     <!-- Security settings and mapping -->
+<!--
     <security-constraint>
         <web-resource-collection>
             <web-resource-name>DSpace REST API</web-resource-name>
             <url-pattern>/*</url-pattern>
         </web-resource-collection>
         <user-data-constraint>
             <transport-guarantee>CONFIDENTIAL</transport-guarantee>
         </user-data-constraint>
     </security-constraint>
+-->

```

# Prepare scanned images
Scanned images (prepared by `archive_format.pl`) have been copied to `/_gdm/raw-afk`
and configured in `/etc/aconsole-config.pl` as follows:
```
    'external_archive_storage_base' => '/_gdm/raw-afk',
```

# Prepare OCRed documents
## Install Docbook suite
```
    # Makefile is used to generate html and pdf
    apt-get install make

    # One of the engines for Docbook
    apt-get install xsltproc

    # Docbook
    apt-get install docbook-xml docbook-xsl docbook-xsl-doc-html

    # Apache FOP
    http://www.apache.org/dyn/closer.cgi/xmlgraphics/fop
    wget http://apache-mirror.rbc.ru/pub/apache/xmlgraphics/fop/binaries/fop-2.0-bin.tar.gz
    tar zxf fop-2.0-bin.tar.gz
    mv fop-2.0 /usr/local
    ln -s /usr/local/fop-2.0/fop /usr/bin/fop
```

## Prepare Fonts for PDF output
Originally font "Literaturnaya" was bought from [Paratype](http://www.paratype.com) to generate
PDF files. According to Paratype license agreement font files can not be distributed,
so they are not included into the source control (and can actually be replaced with any
other Cyrillic font (keeping in mind that Literaturnaya was specifically prepared
for Kohts archive to include several specific characters which were not present in it).

## Build HTML and PDF for docbook sources
```
    aconsole.pl --build-docbook-for-dspace --docbook-filename nvf-2116-0383.docbook
```

# Initial import of catalog

## Configure aconsole.pl
Configure paths in `/etc/aconsole-config.pl` (will work for all the users) or in `~/.aconsole.pl`
(docbook_source_base is configured automatically to point to the archive directory,
where aconsole.pl is started from):

```
    our $config = {
        'external_archive_storage_base' => '/_gdm/raw-afk',
        'docbook_source_base' => '',
        'docbook_dspace_html_out_base' => '/var/www/html/OUT/afk-works/html-dspace',
        'docbook_dspace_pdf_out_base' => '/var/www/html/OUT/afk-works/pdf-dspace',
        'dspace_rest_url' => 'http://127.0.0.54:8080/rest',
        'dspace_upload_user_email' => 'user',
        'dspace_upload_user_pass' => 'password',
    };
    return $config;
```

Before running `aconsole.pl` run convenience script `setenv.sh` which adds
aconsole.pl into PATH and makes it available without full command-line. It also
makes available shell completion for aconsole.pl commands (below).

Check configuration with the following commands:
```
    /home/kohts/github/kohts/archive/trunk/bin/setenv.sh
    aconsole.pl --dump-config | less
```

List of scanned documents:
```
    /home/kohts/github/kohts/archive/trunk/bin/setenv.sh
    aconsole.pl --dump-scanned-docs | less
```

## Create archive community and collection
Once DSpace is up and running (with REST module) and `aconsole.pl` is configured
(as described above) creating community (Archive) and collection (Kohts A.E.)
is a straight-forward task:
```
    /home/kohts/github/kohts/archive/trunk/bin/setenv.sh
    aconsole.pl --create-kohtsae-community-and-collection

target collection:
$VAR1 = {
          'copyrightText' => '',
          'expand' => [
                        'parentCommunityList',
                        'parentCommunity',
                        'items',
                        'license',
                        'logo',
                        'all'
                      ],
          'handle' => '123456789/4',
          'id' => 2,
          'introductoryText' => '',
          'items' => [],
          'license' => undef,
          'link' => '/rest/collections/2',
          'logo' => undef,
          'name' => 'Архив А.Ф. Котс',
          'numberItems' => 3050,
          'parentCommunity' => undef,
          'parentCommunityList' => [],
          'shortDescription' => '',
          'sidebarText' => '',
          'type' => 'collection'
        };
```

If the community or collection exist they will not be removed.
Note the handle of the collection in the output, it will be needed
further.

## Prepare afk-status.txt
This is basically contents of the archive being imported into DSpace which might be
(and usually is tracked) in some external system. For A. E. Kohts archives it is afk-status.xls
exported from Excel to tsv.

After export convert the file to UTF-8 (Notepad++, File -> Encoding -> Convert to UTF-8 without BOM).

In case text is exported as question marks – check that System Locale (Windows language for non-Unicode programs) is Russian.

## Generate catalog csv to be imported into DSpace
Run the following command, substituting parameter of `--target-collection-handle` with
the handle generated by `aconsole.pl --create-kohtsae-community-and-collection` on one
of the previous steps.

```
/home/kohts/github/kohts/archive/trunk/bin/setenv.sh
aconsole.pl --external-tsv /home/kohts/afk-status.txt --initial-import --target-collection-handle 123456789/4 > initial.csv
```

## Load CSV into DSpace
After loading initial CSV into DSpace don't forget to refresh search index
(which requires running tomcat).
```
    sudo su - dspace
    /dspace6/bin/dspace metadata-import --file /home/kohts/initial.csv --email upload@archive.nathist.ru --silent
    /dspace6/bin/dspace index-discovery
```

## Export DSpace collection in DSpace SAF
Export just imported collection as Simple Archive Format.
```
sudo su - dspace
mkdir /home/dspace/test3
/dspace6/bin/dspace export --id 123456789/4 --type COLLECTION --dest /home/dspace/initial_import5 --number 1
```

## Link external bitstreams to SAF collection
```
sudo su - dspace
/home/kohts/github/kohts/archive/trunk/bin/setenv.sh
aconsole.pl --external-tsv /home/kohts/afk-status.txt --dspace-exported-collection /home/dspace/initial_import5 --import-bitstreams
```

## Import updated DSpace collection
```
sudo su - dspace
dspace itemupdate --eperson upload@archive.nathist.ru --addbitstreams --source /home/dspace/initial_import5
dspace filter-media
dspace index-discovery
```
