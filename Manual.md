# Manual

## [Table of contents](#table-of-contents)

  * [Administrative settings](#administrative-settings)
    * [User management](#user-management)
    * [Instrument management](#instrument-management)
    * [Material management](#material-management)
    * [Protocol management](#protocol-management)
  * [Project, experiment, and sample](#project-experiment-and-sample)
  * [Analytical run addition](#analytical-run-addition)
    * [Data type selection](#data-type-selection)
    * [File selection](#file-selection)
      * [Fasta files](#fasta-files)
      * [Label selection](#label-selection)
  * [Update delete analytical run](#update-delete-analytical-run)
  * [Export](#export)
    * [MzIdentML export](#mzidentml-export)
    * [MzTab export](#mztab-export)
  * [Protein view](#protein-view)
  * [Queries](#queries)
  * [Tasks](#tasks)

[Go to top of page](#table-of-contents)

----

## Administrative settings

### User management

### Instrument management

### Material management

### Protocol management

[Go to top of page](#table-of-contents)

## Project, experiment, sample and run management

In order to store analytical runs in an organised way, colims provides the following hierarchical structure; 
a project consists of one or more experiments, an experiment has one or more samples and a sample contains one or more analytical runs. When storing a MaxQuant experiment for example, a user has to select a single sample where all the runs of the experiment will be added to. A user with the right permissions can remove projects, experiments, samples and runs but caution is advised because all underlying database entities (spectra, psms, peptides, ...) will be removed as well.

![](https://github.com/compomics/colims/wiki/project-exp-sample.png)

Project permissions can be configured in the project metadata management panel. In the experiment metadata management panel, a user can add additional information like a storage location and attachments (images, text files, ...). The attachments are stored in the database in binary format so don't use it for storing RAW files. Used protocols and materials can be added in the sample metadata management panel. In the analytical run management panel, an instrument, a storage location and attachments are configurable.

[Go to top of page](#table-of-contents)

## Analytical run addition

Click the "other..." button on the left bottom of the main page. From the menu as seen below, select the "add run(s)..." option.

![](https://github.com/compomics/colims/wiki/add_run.png)

This selection will redirect you to analytical run addition panel. At the moment, colims supports PeptideShaker and MaxQuant data. Choose the data type on the left hand side of the first panel of the run storage wizard.

### Data type selection

![](https://github.com/compomics/colims/wiki/peptide_shaker_add_run.png)

![](https://github.com/compomics/colims/wiki/maxquant_add_run.png)

For MaxQuant data, select the relevant quantification method in order to parse quantification information. Providing the correct quantification method metadata is important for MzTab export for example. For non-labeled experiments, choose "label free".

### File selection

PeptideShaker and MaxQuant have different input data to parse, so colims provides two different panels for file selections. 

![](https://github.com/compomics/colims/wiki/peptide_shaker_file_add.png)

This window allows the selection of PeptideShaker files and the used FASTA file. After adding files, the finish button will send a task to the storage module and the parsing and storage process will start.

![](https://github.com/compomics/colims/wiki/maxquant_file_add.png)

Because a MaxQuant experiment could have different combined folders, the user has to select the relevant one, as well as the mqpar.xml file. The mqpar.xml is an xml file that is used to do mappings between runs and protein quantification values by using experiment names. For this reason, user should provide experiments tags when setting up the experiment in MaxQuant.

To avoid unnecessary growing of the database, storing unidentified spectra and proteins from the contaminants file is optional.

[Go to top of page](#table-of-contents)

#### Fasta files

While PeptideShaker import requires a single fasta file, MaxQuant uses a primary, a contaminant and optional additional FASTA files. Colims stores FASTA metadata information for export purposes.

![](https://github.com/compomics/colims/wiki/fasta_db_maganement.png)

A FASTA database has to be saved once before using it for storing runs. FASTA files are editable and user can add another different versions of the same FASTA.

![](https://github.com/compomics/colims/wiki/fasta_db_add.png)

When adding FASTA files to the database, choosing the correct header parse rule (for MaxQuant only) is crucial for successfully parsing the data to import. The header parse rule makes it possible for colims to link the protein accessions from the FASTA database to the protein IDs from the MaxQuant result files. Providing the database name is again important for exporting data. You can choose out of all databases listed at the EMBL-EBI website. Providing the correct FASTA metadata again is important for exporting data. Colims parses FASTA files for retrieving the protein sequence. Protein IDs in protein group file (MaxQuant) and keys in fasta database map should match. Since protein group files differ and there are many type of fasta files, user should test by clicking the "test" button next to the parse rule. If it is needed, a new regular expression (parse rule) can be added by clicking on the "add" button. For contaminants, the same parse rule used for primary fasta file can be chosen.

[Go to top of page](#table-of-contents)

#### Label selection

Label selection is shown when there is SILAC or iCAT labeled experiment (MaxQuant only). In order to keep the database size minimal user is asked to choose label of interest whereas those experiments have many labels. 

![](https://github.com/compomics/colims/wiki/label_selection.png)

User can click on the optional header(s) from "availabe" frame and move it to "added" frame. All selected optional quantification values and mandatory ones will be stored in the database.

## Update delete analytical run

The first step to view analytical runs is to click "other" button on the left buttom of the main page. From the menu as it is seen below, "view runs..." option should be selected.

![](https://github.com/compomics/colims/wiki/view_run.png)

![](https://github.com/compomics/colims/wiki/run_update_delete.png)

Analytical runs can be viewed, updated and deleted.

[Go to top of page](#table-of-contents)

## Export

Colims generates mzIdentML file which is the HUPO-PSI standard for protein/peptide identifications in order user to do complete submission to Pride. Another export option of colims is MzTab which is light-weight, easy to parse  tab-delimited file format. It contains minimal information required to evaluate the results of a proteomics experiment.

### MzIdentML export
---
### MzTab export

The first step to export mzTab file is to click "other" button on the left buttom of the main page. From the menu as it is seen below, "export to mzTab..." option should be selected.

![](https://github.com/compomics/colims/wiki/export_mztab.png)

![](https://github.com/compomics/colims/wiki/mztab-export-1.png)

MzTab type is available on the left hand side of the first mzTab export panel. Assays are automatically generated depending on the number of analytical runs and quantification reagents. For some labels used in MaxQuant, user will be asked to match quantification reagent and quantification labels.

![](https://github.com/compomics/colims/wiki/mztab-export-2.png)

In the second MzTab export panel, study variable(s) should be created and assays should be matched with the study variables. This process can be completed by clicking "proceed" button. MzTab export might take several minutes depending on the size of the experiment.

[Go to top of page](#table-of-contents)

## Protein view

![](https://github.com/compomics/colims/wiki/protein-view.png)

Protein view panel is accessible by clicking "Proteins" tab on the right hand side of the main page. This panel displays protein groups of selected analytical run(s), and related PSMs under protein groups, and spectrums of the selected PSM. user can also visualize annotated spectrum by double clicking on it.

## Queries

Queries panel is accessible by clicking "Queries" tab on the right hand side of the main page. This panel allows direct access to database to retrive information by using SQL queries.

## Tasks

This panel is also reachable from "Tasks" tab on the right hand side of the main page. User can follow the stages of the analytical run addition process. If any error occurs during parsing, the process will be shown on the errors panel and user will be able to modify the search and rerun. Completed processes are shown on the completed panel to inform the user.

[Go to top of page](#table-of-contents)