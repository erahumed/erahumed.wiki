This Wiki documents the frameworks used for building the `{erahumed}` R package, and the design patterns and conventions adopted within this project.

## Developer tools and frameworks

The development and testing of the software relies on several external tools and
frameworks, which I list below in approximate order of importance. After each 
item you can find a list of relevant references. 

* **R packages.** We obviously rely on this general framework, which I 
adopted to make the software easy to deploy and test, mainly. 
  - [R Packages](https://r-pkgs.org/)
  - [Advanced R](https://adv-r.hadley.nz/)
* **`{roxygen2}`.** The mechanism used for R package documentation.
  - [`{roxygen2}` website](https://roxygen2.r-lib.org/)
* **Shiny.** The framework for creating the interactive dashboard.
  - [The Shiny Website](https://shiny.posit.co/)
* **`{testthat}` and derivatives.** This R package was used to build the 
software testing infrastructure.
  - [`{testthat}` documentation](https://r-pkgs.org/)
* **Codecov.** For generating package coverage reports. This was implemented 
through the [{covr}](https://covr.r-lib.org/) R package.
  - [Codecov official documentation](https://docs.codecov.com/docs/quick-start)
  - [{covr} R package website](https://covr.r-lib.org/)
* **Git and Github.** For code versioning.
  - [GitHub official documentation](https://docs.github.com/)
* **Github Actions.** For continuous testing.
  - [Github official documentation](https://github.com/features/actions)
* **Semantic versioning.** The rationale I used to name software versions.
  - [Semantic Versioning Manifesto](https://semver.org/)

Finally, while this is not really a dependence, if you are going to actively 
work on the code for `{erahumed}` I strongly suggest using RStudio and the 
packages `{devtools}` and `{usethis}`, that automatize a lot of the mechanical 
work required to get an R package working smoothly.

## Bird's eye view on the data pipeline

The diagram below provides a highly schematic view of the internal data 
processing performed by the various components of the `{erahumed}` R package. 
The main function of `{erahumed}` is to produce the interactive dashboard of the 
[ERAHUMED DSS](https://www.erahumed.com/decision-support-system/), which is 
represented by the "User Interface" block at the bottom of the diagram. The 
remaining solid blocks represent various intermediate outputs, that are supposed 
to be computed in real time while the user is navigating through the 
dashboard, by internal functions of the package. User interactions allow the 
user to tweak the models' inputs, both at the level of data and parameters, 
which explains the necessity of being able to recompute in real time these 
solid blocks.

In contrast to what we just said, the "Raw Data" block on the top of the 
diagram, and its functional connection to the "Processed Data" block (
"data cleaning/imputation") are not required to be computed/executed in real 
time and are relegated to one-time scripts whose execution is left to the 
package developer whenever the data needs to be updated (this is standard 
practice in R package development, see *e.g.* 
[the "Data" chapter](https://r-pkgs.org/data.html) of the "R Packages" online 
book).

![{erahumed} data stack](erahumed_data_stack.png)