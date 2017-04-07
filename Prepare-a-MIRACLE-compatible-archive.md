MIRACLE enables modellers to preserve their research results in a reproducible environment by preserving research data (i.e. model output data), data analysis scripts and their software environment and dependencies. Making research and analysis reproducible often means significant effort for researchers, and the MIRACLE infrastructure is designed to make this process easier. This section presents the technical details on making a project compatible with MIRACLE. With some easy modifications to the project layout and data analysis code, one can turn a desktop data analysis project into a web-based suite of reproducible interactive applications.

## File system structure guidelines

To use MIRACLE to its full potential, a predefined file system folder structure is required. The file system structure, based on common practise in software development and scientific computing (Wilson, 2016), makes it easier for researchers to organize their source code and data, as well as for MIRACLE to identify and store each type of data, and for MIRACLE to make scripts/apps runnable on the website without any manual intervention.

As of this writing, the required folder structure for MIRACLE is

```
MIRACLE_ROOT
├── SHORT_NAME
│   ├── apps
│   │   ├── shiny_app
│   │   │   └── ui.R
│   │   └── rmd
│   │       └── file.rmd
│   ├── data
│   ├── docs
│   ├── output
│   └── src
└── packrat
        └── init.R
```

where

* `MIRACLE_ROOT` is the root directory of the R project.
* `SHORT_NAME` is the project short name that the user specified when creating a project on MIRACLE.
* `apps` folder contains interactive applications such as Shiny apps and RMarkdown documents. Each Shiny app should be in its own folder, while all RMarkdown documents go to the `rmd` folder. Shiny apps and RMarkdown documents should reference data using relative paths.
* `data` folder contains all model output data. See [model output data guidelines](#model-output-data-guidelines) for recommendations on generating and preparing model output data.
* `docs` folder contains all documentation for the project.
* `output` folder contains all output files from scripts or apps.
* `src` folder contains R code and private R libraries not in a repository. See [scripts preparation guidelines](#scripts-preparation-guidelines) for instructions on how to make R scripts compatible with MIRACLE.
* `packrat` folder contains all R package dependencies used by the project. This folder is automatically generated when using RStudio and `packrat` to manage R dependencies. See [archive preparation guidelines](#archive-preparation-guidelines) for preparation instructions.

## Model output data guidelines

To make it easier to manage data and metadata, and to make R scripts run more efficiently on MIRACLE, we recommend that model output data are generated according to the following guidelines:  

* Choose [open file formats](https://library.stanford.edu/research/data-management-services/data-best-practices/best-practices-file-formats) to preserve output data. For structured data, we recommend `csv`, `dbf` or SQL databases. A simulation output file format survey at ESSA 2014 found that `csv` was the most popular output format for social simulation models (Polhill, 2014). Currently MIRACLE only supports managing metadata for `csv` files, but we plan to support more formats in the near future.
    - `csv` files must have proper headers with non-empty column names. Column names should not start with numbers.
* Avoid generating a large number of small output files from the ABM model, as writing and reading small files is very inefficient and creates one of the major bottlenecks of modern computing. We recommend that individual file size be in the magnitude of megabytes (MB).
* Group data files of identical column structure into a single folder. It is recommended that each folder contain one and only one type of files.

## Scripts preparation guidelines

A few simple modifications are recommended to make R scripts fully compatible with MIRACLE. These modifications enable MIRACLE to automatically load package dependencies, dynamically create parameter input forms where a user can run scripts with different parameters, and link data to corresponding scripts. MIRACLE uses Microsoft DeployR open source edition to execute R scripts and uses the `deployrUtils` R package to manage dependencies, parameters and input data. `deployrUtils` must be installed first before these modifications are made (note that these modifications are not applicable to RMarkdown documents and Shiny apps). R code modified to use `deployrUtils` can run both locally and on the MIRACLE server, allowing for maximum flexibility.

### Dependencies

In R code, simply replace `library(package_name)` or `require(package_name)` with `deployrUtils::deployrPackage("package_name")`. Note that it is best to perform this step as the very last step of the archive preparation process, after enabling the private `packrat` dependency repository, as `packrat` does not automatically recognize dependencies declared by `deployrUtils` at the moment.

### Input parameters

To enable the parameter input interface, input parameters in R code must be identified using `deployrUtils::deployrInput`. For example, the code below, from an analysis script from the LUXE model (Huang et al., 2013), declares that the parameter `sdp2` is a numeric value and has a default value of 0.4, with all possible values being 0, 0.1, 0.2, 0.3, 0.4 and 0.5.

```r
deployrUtils::deployrInput('{"name": "sdp2", "label": "Standard deviation of preference to proximity", "render": "numeric", "default": 0.4, "valueList": [0, 0.1, 0.2, 0.3, 0.4, 0.5]}')
```

Following the parameter sweep protocols of two of the most popular ABM platforms, Repast Simphony and Netlogo, MIRACLE supports three different methods of defining parameter space for a parameter:

* `"valueList": [100, 200, 300]` lists all possible values one-by-one.
* `"valueRange": [min, max, interval]` defines possible values as all values between (including) the min and max values with the specified interval.
* `"valueSet": [0.60,0.65,0.70,0.75,0.80]` means that the value can be any subset of the provided list (`[0.60]` or `[0.60, 0.70, 0.80]` in this example).

### Input data

In all places that the R scripts access input data files, replace the file references with `deployrUtils::deployrExternal`. For example,

```r
data <- read.csv(file = deployrExternal(file_path_string)) 
```

where `file_path_string` is the data file path relative to the R project root folder.

## Archive preparation guidelines

MIRACLE uses `packrat` to preserve R code package dependencies and make R scripts fully reproducible using the exact same version of R and R packages on the cloud-based platform. Among the several R package dependency management tools available (for example `checkpoint` and `gRAN`), `packrat` was chosen as it allows maximum flexibility in preserving package dependencies from not only public CRAN repositories, but also GitHub and private repositories. 

The easiest way to use `packrat` is to create an R project using RStudio, or import an existing project into RStudio, then in `Project Options` of RStudio, check `Use packrat with this project`. `Packrat` will create an isolated private package library for this project, and store the source code for all dependencies in such a way that it can be easily restored on another computer or on the MIRACLE server. A detailed user guide of `packrat` is available on its website [Packrat Tutorial](http://rstudio.github.io/packrat/rstudio.html).

Once data and scripts have been organized according to the guidelines above and `packrat` package management enabled, a project archive that contains data, scripts, and R package dependencies can be created using the command `packrat::bundle()`. The resulted `tar.gz` file can then be uploaded to MIRACLE using an easy drag-to-drop interface.

We have prepared [two example projects](https://github.com/comses/miracle-example-projects) using the guidelines above.