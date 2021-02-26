To make tables on landscape pages, just make your call to `csas_table()` as usual and wrap the code chunk in these latex macros:

````latex
\begin{landscape}
```{r chunkname}
 csas_table(data)
```
\end{landscape}
````

This will work for any of the three documents.