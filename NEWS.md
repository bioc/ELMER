ELMER 2.38.1
==============

Changes:
* Fixed installation with rvest 1.1.0. rvest no longer re-exports the `%>%` pipe, so ELMER no longer imports it from rvest.

ELMER 2.37.3
==============

Changes:
* New maintainer: Christopher Smolen. Tiago Chedraoui Silva remains an author.
* ELMER is no longer deprecated.

ELMER 2.37.2
==============

Changes:
* Fixed writing output files with current readr: the write functions now use `file` instead of the removed `path` argument.
* Probe names are kept when converting probe GRanges to data frames.
* keepStandardChromosomes() is now imported from GenomeInfoDb.

ELMER 2.11.0
==============

Changes:
* Minor bug fixes to support R 4.0

ELMER 2.5.7
==============

Changes:

* The article describing the new version was published in Bioinformatics (http://dx.doi.org/10.1093/bioinformatics/bty902)





