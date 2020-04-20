**The renv package management system is currently only in the renv branch**

The package [renv](https://rstudio.github.io/renv/articles/renv.html#downloads) is a package-management system for R projects.

csasdown uses renv to make sure any user of the package has the exact same versions of the dependency packages. After you clone the repository, and open the RStudio project for the first time, the script **renv/activate.R** will automatically run. This script creates the **renv** local package library on your machine. This could take a long time the first time you run it, depending on if you are missing some libraries on your machine or they are not of the same version csasdown uses.

If there is an error during this process, and you are on Windows, the first thing to do is run:
```r
renv::equip()
```
This will download the `curl` program which is a more advanced URL downloader than what standard `r install.packages()` uses. Once you have done that, restart your R session, and run:
```r
source("renv/activate.R")
```
to complete the installation of the required libraries.
**NOTE - If you have curl.exe anywhere on your PATH, you will probably have to take it off the PATH or rename it. Mine was breaking badly here because it found a really old version of curl and was trying to use that instead of the new one that `renv::equip()` installed.**

Check your library location: `r .libPaths()`. In a normal R project this will be something like:
```
[1] "C:/R/library"
```
On an **renv**-controlled project it will look something like:
```
[1] "C:/github/pbs-assess/csasdown/renv/library/R-3.6/x86_64-w64-mingw32"
[2] "C:/Users/your_user_name/AppData/Local/Temp/RtmpkbgLSa/renv-system-library"
```
Make sure yours looks like the latter for the csasdown project.

Try running package documentation, package check, and tests:
```r
devtools::document()
devtools::check()
testthat::test()
```
If you get an error and compilation stops saying a package can't be found, simply install the package as usual: `r install.packages("packagename")`. The package will be installed locally for the project.
If any packages need updating, say 'Yes' and the newer versions will be loaded into your local csasdown library.
If any were updated, you need to run:
```r
renv::snapshot()
```
to update the package information. Make sure you have run the tests successfully first though.
If you've taken a snapshot, the `renv.lock` file will be changed, and you will have to make a commit to the repository. When other developers of the csasdown package pull this change, they will need to run:
```r
renv::restore()
```
to apply the changes to their local csasdown package libaries.

It would be a good idea to run the restore command above every time you pull from the repository.