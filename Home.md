Welcome to the MAMGED wiki!
==============================================================================================================================================================================================================================================
**MAMGED (Meta-analysis for Microarray Gene Expression Data)**

[MAMGED](http://mamged.ibab.ac.in/, "meta-analysis of microarray gene expression data") Is a tool written in R to perform the meta-analysis of microarray gene expression data to quantify absolute expression calls and differential expression calls. The current version of this tool is able to handle raw/processed data from three different platforms i.e. Affymetrix, Codelink and Illumina. The process is to quantify the consistency of absolute expression calls (transcribed or not) made across experiments. The tool can be used to analyze the data from multiple studies across different types of microarray platforms to derive a consensus expression status of genes in a specific tissue or cell-type and a condition of interest. In addition, the tool extends the application of the method to provide a score for the consistency of differential expression pattern for each gene. MAMGED supports single study analysis, multiple study analysis and cross-platform study analysis. The scripts are written in [R](https://www.r-project.org/about.html, "Introduction to R"). The tool can be run online/offline.

**Online Version**

For online usage, the users doesn't need to install [R](https://www.r-project.org/about.html "Introduction to R") and [Rstudio](https://www.rstudio.com/ "Rstudio") on their computer. The user can directly access the MAMGED tool for meta-analysis.

**Offline Version**
To get started with the offline version of the tool, install R base from the link https://cran.r-project.or/bin/windows/base/. Install    RStudio    compatible    to    your    machine    from https://www.rstudio.com/products/rstudio/ download/.  Once  you  are  done,  start  RStudio and enter the following commands to install the following needed packages.

##Not run
## shiny
##Version >=0.14.2
install.packages(''shiny'')

##Not run
## markdown
##Version >= 0.7.7
install.packages(''markdown'')

##Not run
## plyr
## Version >= 1.8.4
install.packages(''plyr'')

## Not run
## data.table
## Version >= 1.10.0
install.packages(''data.table'')

## Not run
## dplyr
##Version >= 0.5.0
install.packages("dplyr")

## Not run
## dtplyr
## Version >= 0.0.2
install.packages("dtplyr")

## Not run
## tibble
## Version >= 1.3.3
install.packages("tibble")

## Not run 
## shinyjs
##Version >= 0.8
install.packages("shinyjs")

## Not run
## gtools
## Version >= 3.5.0
install.packages("gtools") 

## Not run
## affyio 
##Version >=1.44.0
source("https://bioconductor.org/biocLite.R")
biocLite("affyio")

## Not run 
## affy 
## Version >= 1.52.0
source("http://bioconductor.org/biocLite.R")
biocLite("affy")

## Not run
## oligo 
## Version >= 1.40.1
source("https://bioconductor.org/biocLite.R")
biocLite("oligo")

##
Not run
## simpleaffy
##
Version
>= 2.50.0
source("http://bioconductor.org/biocLite.R")
biocLite("simpleaffy")
## 
Not run
## codelink
##
Version
>= 1.42.0
source("http://bioconductor.org/biocLite.R")
biocLite("codelink")
##
Not run
## lumi 
## Version >= 2.26.3
source("http://bioconductor.org/biocLite.R")
biocLite("lumi") 

To access *MAMGED* offline, the user needs to [download the MAMGED package](http://mamged.ibab.ac.in/v01/ "download mamged") and install [R](https://www.r-project.org/about.html "Introduction to R") and [Rstudio](https://www.rstudio.com/, "Rstudio"). All other dependency R packages given in [manual](http://mamged.ibab.ac.in/v01/Stand-alone.pdf, "MAMGED stand-alone manual")) need to be installed. Once all the packages are installed, the user needs to load the shiny R package by typing `library(shiny)` into the R console before running the tool. All the other packages will be automatically loaded once the application starts. Now as a final step to run the tool offline, tool folder needs to be put in the current working directory. The working directory can be set at the top of the **Rstudio session-> Set Working Directory -> Choose Directory.** After setting the working directory (path), current working directory can be checked by `getwd()` to make sure that correct working directory is set. To run the program enter **runApp('name of your application)** i.e. the name of tool folder into R, open in browser and work.
