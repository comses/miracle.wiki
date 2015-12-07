## Filesystem organization

### Client side

A project archive, when extracted, should conform to the following structure. `TOKEN_NAME` is the project short name that user specified when creating the project on the `miracle` website. User should prepare the archive using [packrat](https://rstudio.github.io/packrat/walkthrough.html), which will automatically generate the `packrat` folder.

```
MIRACLE_ROOT
├── TOKEN_NAME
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

* `apps`: The `apps` folder contains interactive applications such as Shiny apps and RMarkdown documents. Each Shiny app should be in its own folder, while all RMarkdown documents go to the `rmd` folder. Shiny apps and RMarkdown documents should reference data using relative paths.
* `data`: The `data` folder contains all model output data. Please refer to [[Project Archive Preparation Guidelines]] for requirements on data files.
* `docs`: The `docs` folder contains all documentation for the project
* `output`: The `output` folder contains all outputs from running a script or application. This folder is the folder that can contain files that change.
* `src`: The `src` folder contains R code and libraries. Please refer to [[Project Archive Preparation Guidelines]] for instructions on how to make R scripts compatible with the `miracle` system.

### Server side

```
MIRACLE_ROOT
└── luxedemo
│   ├── apps
│   ├── data
│   ├── docs
│   ├── output
│   └── src
└── rhea
    ├── apps
    ├── data
    ├── docs
    ├── output
    └── src
```

The `packrat` folder will be archived to a different location.

### Mounting points

* DeployR container
    - `{MIRACLE_ROOT}` ==> `/home/deployr/deployr/7.4.1/deployr/external/data/public`
* Radiant/Shiny containers
    - `{MIRACLE_ROOT}` ==> `/srv/shiny-server/miracle`
