# FAQ

1. **How do I include a citation or figure reference or r object value in a figure or table caption?**

```
    ```{r chunk1}
    x <- 7
    ```

    (ref:my-caption) A figure caption. See Appendix \@ref(app:my-appendix)). x has 
    the value `r x`. See @viridis2018.

    ```{r my-figure, fig.cap="(ref:my-caption)"}
    plot(1)
    ```

```

2. **How do I include extra packages for latex-rendered documents?**

In the `index.Rmd` file, add the following to the YAML part (the section between the `---` and `---`) for whatever package you want to include. For this example it is the `threeparttablex` package:
```
header-includes:
  - \usepackage{threeparttablex}
```
Note that if you need to include more than one package you will have to have them on the same line like this:
```
header-includes:
  - \usepackage{threeparttablex} \usepackage{caption}
```

This will NOT work, only the first one is added:
```
header-includes:
  - \usepackage{threeparttablex}
  - \usepackage{caption}
```