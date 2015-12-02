### Model output files

* Choose open-source and/or open-standard file formats.
    - For structured data, use `csv`, `dbf` or SQL databases.
        + `csv` files must have proper headers with non-empty column names. Column names should not start with numbers.
* Avoid generating large amount of small files. Writing and reading small files are very inefficient and are one of the major bottlenecks of modern computing. We recommend that individual file size be in the magnitude of megabytes (MB).
* Group files of identical structure (i.e. columns) into a single folder. Each folder should contain one and only one type of files.

### Required file structure


### Prepare your R code


### Prepare your archive