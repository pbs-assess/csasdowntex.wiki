**How to render the document in French:**

In general, the simplest way we've found to do translation is to:
- copy the contents of the .Rmd files into corresponding .docx files
- create an Excel spreadsheet with a row for each figure axis label, legend, etc. that needs to be translated but isn't directly within the .Rmd files
- have the .docx files translated; include a set of instructions (here's [a template](https://www.dropbox.com/s/9gfchko35loyrno/00-translation-notes-example.docx?dl=1) to start
- copy the contents of your report folder with the .Rmd files; e.g. `report` and `report-french`
- paste the translated .docx files into the .Rmd; do this file by file and render the document to find any errors that translation has introduced

As for figures and tables (and anything created by code)

Open `index.Rmd` in your French report folder and change this (for example):

```
output:
 csasdown::techreport_pdf:
   french: false
```

to this:

```
output:
 csasdown::techreport_pdf:
   french: true
```

**How to make table and figure captions in french automatically:**

> You must create two separate caption references for each figure and use an if statement to select which one is to be used. It is best to set this up for *every* figure when first writing the document, so that when you get your french translations back it is just a cut/paste exercise.

```r
   (ref:my-caption) A figure caption in English.

   (ref:my-caption-french) A figure caption in French.

    ```{r figure-chunk-name, fig.cap = ifelse(french, "(ref:my-caption-french)", "(ref:my-caption)")
       # Figure or table R code goes here
    ```
```

> Table captions are created another way. The `csasdown::csas_table()` function has a `caption` argument where you place an `ifelse()` statement with the English and French captions.

```r
d <- tribble(
  ~Year, ~`Value 1`, ~`Value 2`,
   2018,       1.12,       31.9,
   2019,       2.32,        2.8,
   2020,       3.67,      112.2)

csasdown::csas_table(d,
  align = c("c", "r", "r"),
  caption = ifelse(french,
                   "French caption goes here.",
                   "English caption goes here."))
```

**Make sure all your table and figure-producing functions create both French and English versions based on the `french` global option.

E.g.

```r
library(rosettafish)

plot_example <- function(){
  french <- isTRUE(getOption("french"))
  plot(1:10, 2011:2020, xlab = en2fr("year", french))
}

# English:
plot_example()

# French:
options(french = TRUE)
plot_example()
```

When producing both and English and a French version of a document, it is important to follow the language-specific formatting rules. 

Item | English | French
---|---|---
Decimal separator | period | comma
Long number separator | comma | space

You can set the decimal to comma with R global option:

```r
options(OutDec = ",")
```

You can set the long numbers separator with:

```r
x <- 123456789101112 
formatC(x, format = "f", big.mark = " ", digits = 0)
```