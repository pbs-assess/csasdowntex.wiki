**How to render the document in French:**

Open `index.Rmd` and change this:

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
and render as usual. You can switch back and forth at any time to see the changes in the examples. If you develop your document with this in mind you will save yourself a lot of work when you receive the translations and it's time to publish the French version. Render often in both languages when you are developing your document.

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
**Make sure all your table and figure-producing functions have a `translate` argument**

When you write a function call to create a figure or table, you send it the value of `french` in the csas document, and then have translations happen from withing the functions. For example:

```r
plot_example <- function(translate =FALSE){
  plot(1:10,
       2000:2020,
       xlab = ifelse(translate, rosettafish::en2fr("year"), "year"),
       ylab = ifelse(translate, rosettafish::en2fr("age"), "age"))
}
plot_example(translate = french)
```

This way, you don't have to do anything when you change from English to French; the plot will change its text to reflect that.

The [rosettafish](https://github.com/pbs-assess/rosettafish) package holds a terms dictionary which you can add new terms to with translations as you compile your document. Use [DeepTL](https://www.deepl.com/en/translator) to make these translations. Read the `rosettafish` documents on how to add new terms.

**When you get your French translations back from CSAS:**

1. Create a new branch in your Git repository called `french` and switch to it
2. Change the language to `french` in `index.Rmd` as shown above
3. Replace all the paragraph text with the French paragraphs
4. Render the document

### Notes
When producing both and English and a French version of a document, it is important to follow the language-specific formatting rules. These are controlled for you by the csasdown `french` setting, but if you add a number inline for example, you need to set it up with an `ifelse()` statement so that it renders correctly in both languages. For example, you would write the value 1.312 in your document like this:

**... and the value in 2019 was ```` `r ifelse(french, "1,312", "1.312")` ````. The ...**

Item | English | French
---|---|---
Decimal separator | period | comma
Long number separator | comma | space
