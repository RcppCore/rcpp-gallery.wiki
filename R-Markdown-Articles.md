R Markdown articles can include a mixture of C++ and R code as well as textual content formatted using markdown. R Markdown articlse need to include title, author, tags, and summary fields in a comment at the top of the file.

Here's an example of an R Markdown article:

```
<!---
title: Modifying a Data Frame
author: JJ Allaire
tags: dataframe
summary: Demonstrates modifying a data frame passed to a function and 
  returning the modified version
--->

Data frames can be manipulated using the `DataFrame` class. The indvidiual 
vectors composing a data frame can be accessed by name, modified, and then
recombined into a new data frame.

<code>
&#96;&#96;&#96;{r, engine='Rcpp'}
</code>
#include <Rcpp.h>
using namespace Rcpp;

// [[Rcpp::export]]
DataFrame modifyDataFrame(DataFrame df) {

  // access the columns
  Rcpp::IntegerVector a = df["a"];
  Rcpp::CharacterVector b = df["b"];
  
  // make some changes
  a[2] = 42;
  b[1] = "foo";       

  // return a new data frame
  return DataFrame::create(_["a"]= a, _["b"]= b);
}
<code>
&#96;&#96;&#96;
</code>

Note the use of the `_["a"]` syntax to create named arguments to the 
`DataFrame::create` function.

The function returns a modified copy of the data frame:

<code>
&#96;&#96;&#96;{r}
</code>
df <- data.frame(a = c(1, 2, 3), b = c("x", "y", "z"))
modifyDataFrame(df)
&#96;&#96;&#96;
`` ` ``