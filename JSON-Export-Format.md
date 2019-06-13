<pre>
  <code>
{
  "curation_sessions" : {
    "<session_key>": {  <a href="#session_key">see note below</a>

      "genes" : {
        "<organism_name_and_gene_uniquename>" : { <a href="#organism_name_and_gene_uniquename">see note below</a>
          "organism" : "Drosophila melanogaster",
          "uniquename" : "FBgn0040505"
        },
        "<another_organism_name_and_gene_uniquename" : {
          ...
        }
      },

      "alleles" : {   <a href="#allele_section">see note below</a>
        "<unique_allele_id>": {    <a href="#unique_allele_id">see note below</a>
          "allele_type" : "<alle_type>",
          "gene" : "<organism_name_and_gene_uniquename>",  <a href="#organism_name_and_gene_uniquename">see note below</a>
          "name" : "<gene_name>",
          "primary_identifier" : "<unique_allele_id>>",
          "synonyms" : []
        },
        "<another_unique_allele_id>" : {
          ...
        }
      },

      "genotypes" : {
        "<unique_genotype_id>": {   <a href="#unique_genotype_id">see note below</a>
          "loci": [   <a href="#loci">see note below</a>
            [
              {
                "id" : "FBal0157358"
              },
              {
                "id" : "FBal0157359"
              }
            ]
          ],
          "organism_taxonid" : 7227
        },
        "<another_unique_genotype_id>": {
          ...
        }
      },
      "annotations" : [
        {
          "conditions" : [],
          "creation_date" : "2019-06-11",
          "curator" : {
            "community_curated" : false,
            "email" : "kmr44@cam.ac.uk",
            "name" : "Kim Rutherford"
          },
          "evidence_code" : "",
          "extension" : [],
          "genotype" : "<unique_genotype_id>",
          "publication" : "<some_pubmed_id>",
          "status" : "new",
          "submitter_comment" : null,
          "term" : "<some_",
          "type" : "phenotype",
          "with_gene_id" : null
        },
        {
          ...
        }
      ],
      "metadata": {   <a href="#metadata">see note below</a>
        "accepted_timestamp" : "2019-05-31 10:00:22",
        "annotation_status" : "APPROVED",
        "annotation_status_datestamp" : "2019-06-12 10:48:22",
        "approval_in_progress_timestamp" : "2019-06-12 10:47:39",
        "approved_timestamp" : "2019-06-12 10:48:22",
        "approver_email" : "flybase-admin@pombase.org",
        "approver_name" : "Admin Person",
        "canto_session" : "4e77f8cbed7cd6c6",
        "curation_accepted_date" : "2019-05-31 10:00:22",
        "curation_pub_id" : "PMID:17285636",
        "curator_email" : "kmr44@cam.ac.uk",
        "curator_name" : "Kim Rutherford",
        "curator_role" : "FlyBase-test",
        "first_approved_timestamp" : "2019-06-12 10:48:22",
        "needs_approval_timestamp" : "2019-06-12 10:47:19",
        "session_created_timestamp" : "2019-05-27 05:53:39",
        "session_first_submitted_timestamp" : "2019-06-12 10:47:19",
        "session_genes_count" : "4",
        "session_term_suggestions_count" : "0",
        "session_unknown_conditions_count" : "0",
        "term_suggestion_count" : "0",
        "unknown_conditions_count" : "0"
      },
      "organisms" : {
        "7227" : {
          "full_name" : "Drosophila melanogaster"
        }
      },
      "publications": {   <a href="#publications">see note below</a>
        "<some_pubmed_id>" : {}
      }
    },
    "<some_other_session_key>": {
      ...
    },
    ...
  }
}
  </code>
</pre>


## `<session_key>`
The Canto session key is a unique 16 character hexadecimal ID for the
session.

## `<organism_name_and_gene_uniquename>`
These keys are used in the `allele` section to refer to genes in the
`genes` section.  The current format of organism + gene_uniquename may
change in future.

## `<unique_allele_id>`
Used to uniquely refer to alleles in the [`alleles` section](#alleles) from the
`genotypes` section.  If the allele has been loaded from an external JSON
file (see [JSON import file](JSON-Import-Format)) then this ID will
the imported ID.  Allele that are added in a Canto sesssion get
assigned a unique ID for use in when exporting.

## Alleles section
Each allele will have an `allele_type` and a `primary_identifier`.
Example allele types are "deletion" and "wild_type".  The
`primary_identifier` will match the key of this allele (see [`unique_allele_id`](#unique_allele_id).
