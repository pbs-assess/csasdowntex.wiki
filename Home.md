# FAQ

How do I include a citation or figure reference or r object value in a figure or table caption?

```
x <- 99
(ref:my-caption) `r x`. (Appendix \@ref(app:spatial-modeling)) [@viridis2018].

```{r my-figure, fig.cap="(ref:my-caption)"}
    plot(1)

```