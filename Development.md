This article covers the steps required to setup a local development configuration of the Rcpp Gallery website. Note that it's not required that you do this in order to contribute an article, however is recommended if you want see a preview of how the article will render within the website.

## Requirements

The Rcpp Gallery website is built using the [Jekyll](https://github.com/mojombo/jekyll/wiki) static website generator and uses [Pygments](http://pygments.org/) for syntax highlighting of code. The first thing you'll want to do is ensure that both of these utilities are installed on your system:

#### Ubuntu 

```
sudo apt-get install rubygems 
sudo gem install jekyll
sudo apt-get install python-pygments
```

#### Mac OS X

```
sudo gem install jekyll
sudo easy_install Pygments
```

## Local Preview

After you've cloned a copy of the Rcpp Gallery repository onto your local system, you can see a local preview of the website by switching to the repo directory and executing:

```
make preview
```

This will run a local web server at [http://localhost:4000](http://localhost:4000) that will serve a local preview of the website.


## Building and Testing

To build and test articles you simple save appropriately formatted files into the `src` directory and then run `make`. Rcpp Gallery articles are created using one of two formats:

1. **Doxygen** &mdash; A C++ source file annotated with [Doxygen](http://www.stack.nl/~dimitri/doxygen/) comments that are converted into freestanding text when published to the web. For more details on using Doxygen see [[Doxygen-Articles]].

2. **R Markdown** &mdash; A source file that intermixes C++ and R code with markdown formatted text. For more details on using R Markdown see [[R-Markdown-Articles]].





