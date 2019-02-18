See here for discussion: https://github.com/pombase/canto/issues/1779

```json
{
  "PMID:2120045": {
    "genes": [
      "FBgn0004107",
      "FBgn0016131"
    ],
    "alleles": {
      "FBal0119310": {
        "gene": "FBgn0004107",
        "allele_type": "...",
        "allele_name": "...",
        "allele_description": "..."
      },
      "FBal0119685": {
        "gene": "FBgn0016131",
        "allele_type": "...",
        "allele_name": "...",
        "allele_description": "..."
      }
    },
    "genotypes": {
      "FB<something>": {
        "genotype_name": "...",
        "background": "...",
        "comment": "...",
        "alleles": [
          {
            "uniquename": "FBgn0004107"
          },
          {
            "uniquename": "FBgn0016131"
          }
        ]
      }
    }
  }
}
```