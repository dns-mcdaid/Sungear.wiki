1. [Sungear Data File](#sungear-data-file)
2. [Gene/Case Definition File](#genecase-definition-file)
3. [Group Definition File](#group-definition-file)
4. [Group Hierarchy File](#group-hierarchy-file)
5. [Element to Group File](#group-to-element)
6. [GeneLights File](#genelights-file)

### General Information

There are four files that are required for Sungear to load a Sungear file. There is a file for defining the genes, the groups, how the groups are organized, and which groups will have which elements.

Comments are allowed at the beginning of each file, but not afterwards, in the from of beginning bracket and end bracket.

Example: `{ comments in here }`

Delimiters are pipes and in some instances spaces, `|` and ` `.

Files can be named with any or no extension.

### Sungear Data File

This file contains two parts, the header and the data. The header contains a list of the anchor names and a name for the elements. The anchor names will be displayed on the sungear dialog within the application. Element identification should be unique.

#### Examples

* [Gene Example](https://github.com/RajahBimmy/Sungear-Port/blob/master/docs/examples/example.sun.txt)
* [Baseball Example](https://github.com/RajahBimmy/Sungear-Port/blob/master/docs/examples/batting2004.txt)

### Gene/Case Definition File

This file contains element identification and any other information you wished to be displayed about the elements. The element identification should be unique and will be used by the Sungear Data File and the Elements to Groupings File.

#### Formal Definition

`ElementID | [Any Information]`

#### Examples

* [Gene Example](https://github.com/RajahBimmy/Sungear-Port/blob/master/docs/examples/example.annotation.txt)
* [Baseball Example](https://github.com/RajahBimmy/Sungear-Port/blob/master/docs/examples/players.txt)

### Group Definition File

This file contains group names and any other information you wish displayed about the groups.

#### Formal Definition

`GroupName | [Any Information]`

#### Examples

* [Gene Example](https://github.com/RajahBimmy/Sungear-Port/blob/master/docs/examples/example.groups.txt)
* [Baseball Example](https://github.com/RajahBimmy/Sungear-Port/blob/master/docs/examples/teams-annot.txt)

### Group Hierarchy File

This file contains how the groups are organized in a hierarchy. This is done by giving the group name followed by a list of groups that are underneath. This file can be blank but must be provided.

#### Formal Definition

`GroupName | [GroupName [GroupName]*]`

#### Examples

* [Gene Example](https://github.com/RajahBimmy/Sungear-Port/blob/master/docs/examples/example.hier.txt)
* [Baseball Example](https://github.com/RajahBimmy/Sungear-Port/blob/master/docs/examples/teams-hier.txt)

### Group to Element

This puts all elements into the appropriate group. Elements may be put into separate groups.

#### Formal Definition

`Group Name | Z Score | [Element]*`

#### Examples

* [Gene Example](https://github.com/RajahBimmy/Sungear-Port/blob/master/docs/examples/example.2group.txt)
* [Baseball Example](https://github.com/RajahBimmy/Sungear-Port/blob/master/docs/examples/team2player.txt)

### GeneLights

A GeneLights file has a similar format to the Sungear file. It specifies a value (e.g. log fold change in expression) for each element across a range of conditions, or `NA` if the value is unknown. Generally the conditions will be the same as the Sungear anchors, but this is not required. The GeneLights file will be automatically recognized and loaded if it has the same name as the Sungear file with the additional of a `.gl` suffix.

#### Example

* [Gene Example](https://github.com/RajahBimmy/Sungear-Port/blob/master/docs/examples/example.sun.gl)

## Adding new data (experiments, species, hierarchies) to Sungear

1. [Adding a new experiment](#adding-a-new-experiment-to-sungear)
2. [Adding a new species](#adding-a-new-species-to-sungear)
3. [Adding a new hierarchy](#adding-a-new-hierarchy-to-sungear)

### Adding a new experiment to Sungear

If you have a local installation of Sugnear, you can add new experiments to the list of experiments in the `File | Load` list by adding lines to the `exper.txt` file. Each line of the file describes a single experiment as follows:

`Experiment ID | File Name | Description [ | species]`

`Experiment ID` must be unique across all experiments in the file. `File name` gives the path, relative to the data directory, of the Sungear data file. `Description` is the description displayed in the experiment list. The optional `species` designation is required for any species other than the default arabidposis.

### Adding a new species to Sungear

Addinga new species to Sungear is a fairly simple process, however, completing the process requires interaction with the Sungear team. There are three stages to the process.

First, prepare a list of genes and descriptions as described in the [Gene/Case Definition File](#genecase-definition-file) section.

Second, a "gene-to-go" (Element-to-Group) file that associates genes with GO terms must be created. The format of this file is similar to the other Sungear files described in [Creating Sungear Files](#creating-sungear-files). Each line of this file consists of a gene ID, followed by a delimiter, and then zero or more GO terms with which that gene is associated:

`Gene ID | [GO Term ID]*`

Once these files are created, they need to be processed to generate a Group-to-Element file from the Eleent-toGroup file. Notify the team using the contact form on the main upload page, or open a new issue on the GitHub page. We will contact you and tell you how to send us the files. Once we have the files, we will translate the Element-to-Group file into our [Group to Element](#group-to-element) format, which includes a pre-calculated number used for on-the-fly calculation of z-scores for GO terms.

After we process this file, the new species will appear in the pull-down list on the main upload page, and any file prepared according to the Sungear Data File rules can be uploaded and viewed in Sungear.

### Adding a new hierarchy to Sungear

There are two steps to adding a new hierarchy (set of groups) to Sungear. The first is the creation of the two group files described in [Creating Sungear Files](#creating-sungear-files): Group Definition File and Group Hierarchy File. Typically these will be generated programmatically (e.g., the GO hierarchy files were generated by a program designed to read the [Gene Ontology](http://geneontology.org/) `.obo` file).

The second step is to generate a new "species" by following the instructions above for adding a new species. In Sungear, the term "species" refers to a unique combination of gene (element) definitions and groups. For example, arabidopsis with TAIR annotations and the GO hierarchy would be one species; arabidopsis with TAIR annotations and the [Plant Ontology](http://www.plantontology.org/) hierarchy would technically be another species; and arabidopsis with the GO hierarchy and another set of annotations (e.g., UniProt vs. HGNC for human) would be a third species.