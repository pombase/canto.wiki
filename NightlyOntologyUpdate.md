## Nightly ontology update

The [update_ontologies](https://github.com/pombase/pombase-scripts/blob/main/update_ontologies) runs each night.  It downloads new OBO files (if available) into `/var/pomcur/canto-sources` and updates Canto.

Before loading, some processing is done to the GO OBO file using OWLTools to filter non-pombe terms using taxon constraints.
