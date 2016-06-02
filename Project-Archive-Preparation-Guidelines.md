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

* `ROOT` is a directory with any name. 
* `TOKEN_NAME` must match the short name you selected when you create your project on the `miracle` system
* The `packrat` folder should contain all the dependencies used in the project. The folder is automatically generated when you use `packrat` to manage your R dependencies. See [packrat](https://github.com/rstudio/packrat) for details.

### Prepare your R code

You should declare R package dependencies, input parameters and input data using `deployrUtils`. This will ensure `miracle` correctly setup your scripts for execution.

* Declare all package dependencies using `deployrUtils::deployrPackage`. Simple replace `library(package_name)` or `require(package_name)` with `deployrUtils::deployrPackage("package_name")`
* Declare all input parameters using `deployrUtils::deployrInput`. For example:

```r
deployrUtils::deployrInput('{"name": "x", "label": "World size (x)", "render": "numeric", "default": 100, "valueList": [100, 200, 300]}')
```

  - Possible values for input parameters can be declared using a list (as in the example above), or range and interval (`"valueRange": [min, max, interval]`)
* Declare all input data location using `deployrUtils::deployrExternal`. For example:

```
data <- read.csv(file = deployrExternal(file_path_string, isPublic=TRUE)) 
```

  - file_path_string is the file path relative to the `ROOT` folder

* Declare all R code used in `source` command using `deployrUtils::deployrExternal`. This is due to a limitation of DeployR

### Prepare your archive

You must use `packrat` to keep track of your R dependencies. RStudio has integrated support for `packrat`. Visit https://rstudio.github.io/packrat/walkthrough.html for details.

