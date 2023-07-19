The FSAR template is still in early development within csasdown. The template takes a set of R Markdown files, creates a .docx version of an FSAR with meta-data such as the title, report number, region, and regional CSA address and content derived from rendering the R Markdown files.

The use case is for individuals who already have their Research Document in csasdown or some other reproducible format and wish to use that code to draft a reproducible FSAR.

Although it's likely possible to take a csasdown FSAR to completion entirely from R Markdown files, a user may also choose at some point to start editing the .docx file and track changes as they circulate the document amongst contributors and participants of the CSAS meeting.

## Steps to work through an example:

1. Install tinytex:

```r
install.packages("tinytex")
tinytex::install_tinytex()
```

2. Install csasdown (with the 'fsar' branch for now):

```r
install.packages("remotes")
remotes::install_github("pbs-assess/csasdown", ref = "fsar")
```

3. Navigate to a folder where you want to keep the FSAR files. If you want, you can follow along with a temporary folder:

```r
testing_path <- file.path(tempdir(), "fsar-test")
dir.create(testing_path)
setwd(testing_path)
```

4. Create a draft FSAR:

```r
csasdown::draft("fsar")
```

5. Navigate to that folder in your file system and open the `fsar-test.Rroj` (or otherwise named) RStudio project. You can open the folder quickly with:

```r
browseURL(getwd())
```

6. Render the document by clicking the 'Knit' button in RStudio or running:

```r
csasdown::render_sar()
```

If this is your first time, this may take a long time as tinytex installs LaTeX packages.

7. Now look in the `_book` folder for the file `fsar.docx` and open that in MS Word to read it.

```r
browseURL(getwd())
```

8. Close the MS Word file. Try editing the file `01_fsar.Rmd` and `index.Rmd`, re-knitting, and opening the .docx file again.

Continue as needed. At any point you can choose to stop updating the .docx from the .Rmd files and continue editing within the .docx file.