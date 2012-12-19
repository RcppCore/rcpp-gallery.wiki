Contributions to the Rcpp Gallery are very welcome. To encourage broad use in both open-source and commercial projects, all of the code in the Rcpp Gallery is published under the 
[MIT License](https://github.com/jjallaire/rcpp-gallery/blob/gh-pages/LICENSE.txt). 

To contribute an article to the Rcpp Gallery you create a source file containing the C++ and R code along with appropriate context and explanation. Source files can either be plain C++ files (with some special [Doxygen](http://www.stack.nl/~dimitri/doxygen/) comments) or an [R Markdown](http://www.rstudio.com/ide/docs/r_markdown) file that includes C++ and R code blocks.

## C++ with Doxygen

To create an article using a C++ source file you add an opening comment to the source file containing a pre-defined set of Doxygen fields. For example:

    /**
     * @title Modifying a Data Frame
     * @author Dirk Eddelbuettel
     * @license MIT
     * @tags dataframe
     * @summary Demonstrates modifying a data frame passed to a function and 
     *   returning the modified version.
     */


Note that the `@license MIT` field is required for all submissions and that the `@summary` field requires indenting if you want to continue it on additional lines.

C++ source files will be processed using the `Rcpp::sourceCpp` function so can also include embedded R code chunks. For example:

    /*** R
    df <- data.frame(a = c(1, 2, 3),
                     b = c("x", "y", "z"))
    modifyDataFrame(df)
    */

Here are two examples of articles authored using this format:

* [2012-14-14-modifying-a-data-frame.cpp](https://github.com/jjallaire/rcpp-gallery/blob/gh-pages/src/2012-12-14-modifying-a-data-frame.cpp)
* [2012-12-14-transforming-a-matrix.cpp](https://github.com/jjallaire/rcpp-gallery/blob/gh-pages/src/2012-12-14-transforming-a-matrix.cpp)

## R Markdown

R Markdown articles can include a mixture of C++ and R code as well as textual content formatted using markdown. R Markdown articles need to include title, author, tags, and summary fields in a `---` delimited block at the top of the file:

    ---
    title: Modifying a Data Frame
    author: Dirk Eddelbuettel
    license: MIT
    tags: dataframe
    summary: Demonstrates modifying a data frame passed to a function and 
       returning the modified version
    ---
	
Note that the `license: MIT` field is required for all submissions and that the `summary` field requires indenting if you want to continue it on additional lines.

Within R Markdown documents you can specify that the code inside a chunk is C++ code by specifying
the engine='Rcpp' option, for example:

    ```{r, engine='Rcpp'}
 
Here is an example of a source file authored using this format: [2012-12-18-simulating-vector-autoregressive-process.Rmd](https://github.com/jjallaire/rcpp-gallery/blob/gh-pages/src/2012-12-18-simulating-vector-autoregressive-process.Rmd)

## Submitting an Article

Rcpp Gallery articles are very straightforward to create and consist of a single source file (either C++ or R Markdown). There are two ways to contribute an article:

1. [Fork](https://help.github.com/articles/fork-a-repo) the Rcpp Gallery website and submit a [pull request](https://help.github.com/articles/using-pull-requests) with your new or updated articles; or

2. Post your article on the web (e.g. using a [Gist](https://gist.github.com/)) and then [submit an issue](https://github.com/jjallaire/rcpp-gallery/issues/new) requesting that we include the article.

In either case, you can choose one of two authoring formats:

1. **Doxygen** &mdash; A C++ source file annotated with [Doxygen](http://www.stack.nl/~dimitri/doxygen/) comments that are converted into freestanding text when published to the web (for more details see [[Doxygen-Articles]]).

2. **R Markdown** &mdash; A source file that intermixes C++ and R code with markdown formatted text (for more details see [[R-Markdown-Articles]]).

If you are submitting a pull request or want to preview what your article will look like once it's published, you'll likely want to clone the Rcpp Gallery repository and setup a local development configuration. Details on doing this are covered in the [[Development-Setup]] article.