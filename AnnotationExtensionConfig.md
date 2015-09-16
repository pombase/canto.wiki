## Configuring annotation extensions in Canto

### Config file format

The files are tab-delimited with these columns:

- domain term ID - The extension configured on this row applies to this term and its descendants
- subset relation - The relation used to find domain term descendants (usually "is_a")
- allowed extension - The extension relation name
- range - See below
- text for display - The text to show in the user interface for this relation
- cardinality - Possible values 0,1 or *

### Annotation extension ranges

The range of an extension can be a ontology term (and its descendants) like "GO:0005575", or a specifier giving the type of feature that is allowed:

- "GeneID"
- "ProteinID"
- "TranscriptID"

### Further information

- http://geneontology.org/page/annotation-extension
- http://wiki.geneontology.org/index.php/Annotation_Extension