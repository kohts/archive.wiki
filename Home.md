This is the repository with the sources of the archives
of the creators of State Darwin Museum in Moscow
(Alexander Kohts and Nadezhda Ladygina-Kohts) as it was planned
and implemented since 2009.

The repository contains all the sources except for images of scanned documents
(which are too big for github) and fonts (licensing of which should be cleared up
before distributing publicly).

Repository layout with some notes on its contents (as of February 2016
might be not up-to-date, because of a number of changes related
to the upcoming public opening of the archive):
* bin/
  * `aconsole.pl` -- aids import of A.E. Kohts archive into DSpace (both catalog and import of bitstreams)
  * `setenv.sh` -- helper script (should be run before aconsole.pl)
  * `archive_format.pl` -- keeps scanned images named consistently (to some extent)
* books/ -- docbook source files
  * `afk-works/` -- docbook source files for the documents from Alexander Erich Kohts archive, as well as the source of "The Works" which were published by the State Darwin Museum in 2013-2015 (three volumes to the date).
* data/ -- contains changes and configurations of different DSpace versions which were used for online archive of SDM
  * `sdm-archive.xml` - SDM metadata schema
* fonts/ -- configuration file for fop (embedded pdf fonts)
* tools/ -- contains few tools used to maintain archive
  * `tools/prepare-book.pl` -- general formatting rules (runs docbook through tools/filters) for docbook sources
