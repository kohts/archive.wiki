# Introduction
This is the log of initial import of N.N. Ladygina-Kohts archive into SDM dspace - saved for the future reference.

# Initial import
## Create N.N archive collection
```
env: dspace@MainArchiveServer:~# aconsole.pl --create-kohtsnn-collection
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
          'handle' => '11517/5216',
          'id' => 4,
          'introductoryText' => '',
          'items' => [],
          'license' => undef,
          'link' => '/rest/collections/4',
          'logo' => undef,
          'name' => 'Н.Н. Ладыгина-Котс',
          'numberItems' => 0,
          'parentCommunity' => undef,
          'parentCommunityList' => [],
          'shortDescription' => '',
          'sidebarText' => '',
          'type' => 'collection'
        };
env: dspace@MainArchiveServer:~#
```

## Generate CSV file from Kamis database dump
```
env: kohts@MainArchiveServer:~# aconsole.pl --initial-import --kamis-database kamis_import --target-collection-handle 11517/5216 > ladygina-kohts-initial.csv
```

## Load CSV into DSpace
```
dspace@MainArchiveServer:~$ /dspace54/bin/dspace metadata-import --file /home/kohts/ladygina-kohts-initial.csv --email dspace@archive.nathist.ru --silent

dspace@MainArchiveServer:~$ /dspace54/bin/dspace index-discovery
```

