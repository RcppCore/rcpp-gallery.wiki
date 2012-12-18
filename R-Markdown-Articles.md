R Markdown articles can include a mixture of C++ and R code as well as textual content formatted using markdown. R Markdown articles need to include title, author, tags, and summary fields in a comment at the top of the file. For example:

```
<!---
title: Modifying a Data Frame
author: JJ Allaire
tags: dataframe
summary: Demonstrates modifying a data frame passed to a function and 
  returning the modified version
--->
```
	
Note that if you wish to continue the summary field on a second (or subsequent) line you need
to indent it as shown above.

Within R Markdown documents you can specify that the code inside a chunk is C++ code by specifying
the engine='Rcpp' option, for example:

    ```{r, engine='Rcpp'}
 
