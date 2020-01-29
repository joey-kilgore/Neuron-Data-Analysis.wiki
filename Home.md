Welcome to the Neuron-Data-Analysis wiki!  
The following is a reference for setting up your environment for running the Neuron-Data-Analysis application.  
---
# Windows (with R Studio)  
Working with R in Windows is best done with [R Studio](https://rstudio.com/products/rstudio/). R Studio is an open source application, and the source is available on [GitHub](https://github.com/rstudio) but I would recommend using the following link for downloading the desktop environment.  
[https://rstudio.com/products/rstudio/](https://rstudio.com/products/rstudio/)  
Once downloaded you can load the work space by loading the .Rproj file. This should set the working directory to this repository. From there navigate down to /Neuron-Shiny/app.R and you should be able to click 'Run App' in the top of the code pane.  
# Linux (with Terminal)  
Working with R in Linux is relatively simple to do straight from the command line. To install R, run the following  
```
sudo apt install r-base
```
---
# Fixing errors when trying to run  
Likely when you try and run the application, you will come across some errors. Initial data is loaded from a hard coded folder. You should change this in the 'app.R' file, and set it to somewhere that actually has data generated from the [Nerve-Block-Modeling repository](https://github.com/joey-kilgore/Nerve-Block-Modeling). (there is some sample data you can [download](https://github.com/joey-kilgore/Nerve-Block-Modeling/tree/master/Data/Test%20AP)  
You may also have errors loading various libraries. In which case you should run the following command within R:  
```R
install.packages(<whatever you are missing>)
```
