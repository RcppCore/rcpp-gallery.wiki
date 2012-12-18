Rcpp Gallery articles can be authored as C++ source files that use Doxygen comments to provide additional meta-data about the article. Doxygen-based article need to include @title, @author, @tags, and @summary fields in their opening block comment, and can include other text using additional block comments.

For example, the following is a valid article:

```cpp
/**
 * @title Modifying a Data Frame
 * @author JJ Allaire
 * @tags dataframe
 * @summary Demonstrates modifying a data frame passed to a function and 
 *   returning the modified version.
 *
 * Data frames can be manipulated using the `DataFrame` class. The
 * indvidiual vectors composing a data frame can be accessed by name, 
 * modified, and then recombined into a new data frame.
 */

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

/**
 * Note the use of the `_["a"]` syntax to create named arguments to the 
 * `DataFrame::create` function.
 * 
 * The function returns a modified copy of the data frame:
 */

/*** R
df <- data.frame(a = c(1, 2, 3), b = c("x", "y", "z"))
modifyDataFrame(df)
*/
```

Note that the continuation of the @summary field to a second line required that the second line be indented.

Note also that R code is included in the article at the bottom. This code will be executed (and it's output printed) as part of rendering the article.

