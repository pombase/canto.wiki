## Configuring annotation extensions in Canto

### Config file format

Each row of the files configures a separate extension.  The files are tab-delimited with these columns:

- domain term ID - The extension configured on this row applies to this term and its descendants
- subset relation - The relation used to find domain term descendants (usually "is_a")
- allowed extension - The extension relation name
- range - See below
- text for display - The text to show in the user interface for this relation
- cardinality - Possible values: "0","1" or "*"

#### Domain term ID

After an annotation is made the configurations are searched using the annotated term ID.  Any configuration where the annotated ID is the domain term ID or a descendant is shown to the user.

#### Annotation extension ranges

The range of an extension can be a ontology term (and its descendants) like "GO:0005575", or a specifier giving the type of feature that is allowed:

- "GeneID"
- "ProteinID"
- "TranscriptID"

### Setting configuration file names

"extension_conf_files" should be set in canto_deploy.yaml to set the configuration file names.  This setting is a list.  eg.

    extension_conf_files:
      - file_one.tsv
      - file_two.tsv

### Further information

- http://geneontology.org/page/annotation-extension
- http://wiki.geneontology.org/index.php/Annotation_Extension