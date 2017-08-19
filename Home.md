Welcome to the MAMGED wiki!

**MAMGED (Meta-analysis for Microarray Gene Expression Data)**

[MAMGED](http://mamged.ibab.ac.in/, "meta-analysis of microarray gene expression data") Is a tool written in R to perform the meta-analysis of microarray gene expression data to quantify absolute expression calls and differential expression calls. The current version of this tool is able to handle raw/processed data from three different platforms i.e. Affymetrix, Codelink and Illumina. The process is to quantify the consistency of absolute expression calls (transcribed or not) made across experiments. The tool can be used to analyze the data from multiple studies across different types of microarray platforms to derive a consensus expression status of genes in a specific tissue or cell-type and a condition of interest. In addition, the tool extends the application of the method to provide a score for the consistency of differential expression pattern for each gene. MAMGED supports single study analysis, multiple study analysis and cross-platform study analysis. The scripts are written in [R](https://www.r-project.org/about.html, "Introduction to R"). The tool can be run online/offline.

**Online Version**

For online usage, the user doesn't need to install R and [Rstudio](https://www.rstudio.com/, "Rstudio") on their computer. The user can directly access the MAMGED tool for meta-analysis.

**Offline Version**

To access *MAMGED* offline, the user needs to [download the MAMGED package](http://mamged.ibab.ac.in/v01/,     "download mamged") and install [R](https://www.r-project.org/about.html, "Introduction to R") and [Rstudio](https://www.rstudio.com/, "Rstudio"). All other dependency R packages given in [manual](http://mamged.ibab.ac.in/v01/Stand-alone.pdf, "MAMGED stand-alone manual")) need to be installed. Once all the packages are installed, the user needs to load the shiny R package by typing library(shiny) into the R console before running the tool. All the other packages will be automatically loaded once the application starts. Now as a final step to run the tool offline, tool folder needs to be put in the current working directory. The working directory can be set at the top of the **Rstudio session-> Set Working Directory -> Choose Directory.** After setting the working directory (path), current working directory can be checked by **getwd()** to make sure that correct working directory is set. To run the program enter **runApp('name of your application)** i.e. the name of tool folder into R, open in browser and work.
