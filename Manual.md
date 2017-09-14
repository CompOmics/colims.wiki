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
  * [Analytical run view](#analytical-run-view)
  * [Export](#export)
    * [MzIdentML export](#MzIdentML-export)
    * [MzTab export](#MzTab-export)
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

## Project, experiment, and sample

Colims provides tree layout to be able to keep the runs in an organized way. User can create different projects and each project can have multiple experiments and each experiment can include desired number of samples. Sample is the leaf node of the tree where runs are stored.

![](https://github.com/compomics/colims/wiki/project-exp-sample.png)

Project permissions are available at the project-level administration panel. Experiment and sample management stages let user to add additional information like storage location and related attachments. In sample management stage, protocols and materials used in the analytical runs can be stored.

## Analytical run addition

The first step to store analytical run is to click "other" button on the left buttom of the main page. From the menu as it is seen below, "add run(s)..." option should be selected.

![](https://github.com/compomics/colims/wiki/add_run.png)

This selection will redirect to analytical run addition panel. At the moment, colims stores Peptide Shaker and MaxQuant data. Type of data to be selected is available on the left hand side of the panel.

![](https://github.com/compomics/colims/wiki/peptide_shaker_add_run.png)

![](https://github.com/compomics/colims/wiki/maxquant_add_run.png)

Since maxQuant data has protein quantification information, relevant label chemistry should be selected by the user in order to parse correct quantification information. It is also important to provide protein quantification label for MzTab export. For non-labeled experiments, "label free" option is available.