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

### Loading the configuration

The extension configuration is loaded with this command from the Canto directory:

     ./script/canto_extension_process.pl <file.obo> <file.obo> ...

The files from extension_conf_files are read to find all term IDs mentioned as domains or
ranges.

This script then uses the output of "owtools --save-closure-for-chado" to find the
child terms of all terms from the configuration.
A cvtermprop named "canto_subset" is added to each domain or range term 
and to all descendant terms.

### Usage in Canto

The Canto web app loads these configuration on start up.  When a term is used in
an annotation, its "canto_subset" properties are read.  Those property values refer
to domain or range term IDs in the config.  If a domain ID matches the GUI code
shows that relation and constrains the range.

### Further information

- http://geneontology.org/page/annotation-extension
- http://wiki.geneontology.org/index.php/Annotation_Extension