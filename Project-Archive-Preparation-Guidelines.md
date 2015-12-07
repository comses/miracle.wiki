### Model output files

* Choose open-source and/or open-standard file formats.
    - For structured data, use `csv`, `dbf` or SQL databases.
        + `csv` files must have proper headers with non-empty column names. Column names should not start with numbers.
* Avoid generating large amount of small files. Writing and reading small files are very inefficient and are one of the major bottlenecks of modern computing. We recommend that individual file size be in the magnitude of megabytes (MB).
* Group files of identical structure (i.e. columns) into a single folder. Each folder should contain one and only one type of files.

### Required file structure

An archive should have the following structure:

```
ROOT
├── TOKEN_NAME
│   ├── data
│   └── src
└── packrat
        └── init.R
```

where

- `ROOT` is a directory with any name. 
- `TOKEN_NAME` is a directory with a name that must match the `path` property of the `Project` Django model.
- The `packrat` folder should contain all the dependencies used in the project.

### Prepare your R code

Instructions on modifying R code using `deployrUtils`

### Prepare your archive

You must use [Packrat](https://rstudio.github.io/packrat/walkthrough.html) to keep track of your R dependencies.