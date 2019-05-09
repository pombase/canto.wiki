See here for discussion: https://github.com/pombase/canto/issues/1779

```json
{
  "PMID:2120045": {
    "genes": [
      "FBgn0004107", "FBgn0016131"
    ],
    "alleles": {
      "FBal0119310": {
        "gene": "FBgn0004107",
        "allele_type": "other",
        "allele_name": "Dmel\\Cdk2_UAS.Tag:MYC",
        "allele_description": null
      },
      "FBal0064432": {
        "gene": "FBgn0016131",
        "allele_type": "other",
        "allele_name": "Dmel\\Cdk4_k06503",
        "allele_description": null
      },
      "FBab0036462": {
        "allele_type": "aberration",
        "allele_name": "Df(3R)ED5223"
      }
    },
    "genotypes": {
      "FB<something>": {
        "taxon_id": 7227,
        "genotype_name": "...",
        "background": "...",
        "comment": "...",
        "alleles": [
          {
            "allele_uniquename": "FBal0119310"
          },
          {
            "allele_uniquename": "FBal0064432"
          }
        ]
      }
    }
  }
}
```

Possible new format including diploids:

```json
{
  "PMID:2120045": {
    "genes": [
      "FBgn0004107", "FBgn0016131"
    ],
    "alleles": {
      "FBal0119310": {
        "gene": "FBgn0004107",
        "type": "other",
        "name": "Dmel\\Cdk2_UAS.Tag:MYC",
        "description": null
      },
      "FBal0064432": {
        "gene": "FBgn0016131",
        "type": "other",
        "name": "Dmel\\Cdk4_k06503",
        "description": null
      },
      "FBab0036462": {
        "type": "aberration",
        "name": "Df(3R)ED5223"
      }
    },
    "genotypes": {
      "FB<something>": {
        "taxon_id": 7227,
        "genotype_name": "...",
        "background": "...",
        "comment": "...",
        "alleles": [
          {
            "uniquename": "FBal0119310"
          },
          {
            "uniquename": "FBal0064432"
          }
        ]
      },
      "FB<something_else>": {
        "taxon_id": 7227,
        "genotype_name": "...",
        "background": "...",
        "comment": "...",
        "alleles": [
          {
            "uniquename": "FBal0119310"
          },
          {
            "uniquename": "FBal0064432"
          }
        ],
        "diploids": {
          "some_diploid_name": [
            "FBal0119310",
            "FBal0064432"
          ]
        }
      }
    }
  }
}
```