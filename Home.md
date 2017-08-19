Welcome to the MAMGED wiki!

**MAMGED (Meta-analysis for Microarray Gene Expression Data)**

[MAMGED](http://mamged.ibab.ac.in/, "meta-analysis of microarray gene expression data") Is a tool written in R to perform the meta-analysis of microarray gene expression data to quantify absolute expression calls and differential expression calls. The current version of this tool is able to handle raw/processed data from three different platforms i.e. Affymetrix, Codelink and Illumina. The process is to quantify the consistency of absolute expression calls (transcribed or not) made across experiments. The tool can be used to analyze the data from multiple studies across different types of microarray platforms to derive a consensus expression status of genes in a specific tissue or cell-type and a condition of interest. In addition, the tool extends the application of the method to provide a score for the consistency of differential expression pattern for each gene. MAMGED supports single study analysis, multiple study analysis and cross platform study analysis. The scripts are written in [R](https://www.r-project.org/about.html, "Introduction to R"). The tool can be run online/offline.

**Online Version**
For online usage, the user doesn't need to install R and [Rstudio](https://www.rstudio.com/, "What is Rstudio") on their computer. User can directly access the MAMGED available at [MAMGED](http://mamged.ibab.ac.in/v01/)
However, for the offline version, the user needs to download the MAMGED package and install R and Rstudio. All other dependency R packages given in [manual](http://mamged.ibab.ac.in/v01/Stand-alone.pdf, "MAMGED stand-alone manual")) need to be installed. Once all the packages are installed, the user needs to load the shiny R package before running the tool.

##Offline Version##
Once you are done with all the installation and loading process, put the tool folder in the current working directory. You can also set your working directory at the top of the **Rstudio session-> Set Working Directory -> Choose Directory.** After setting the path, you can check the current working directory  by **getwd()** to make sure that  correct working directory is  set.  To run the program enter **runApp('name of your application)** i.e. the name of tool folder into R, open in browser and work.


The tool can be run online/offline. For the online version, a user needs not to install any package (R and Rstudio) to use the tool. However, for using offline version, [R](https://cran.r-project.org/) and [Rstudio](https://www.rstudio.com/products/RStudio/#Desktop) compatible to the system need to be installed. Once the installation is done, the packages given in [manual](http://mamged.ibab.ac.in/v01/Stand-alone.pdf) need to be installed.