This article covers the steps required to setup a local development configuration of the Rcpp Gallery website. Note that it's not required that you do this in order to contribute an example, however is recommended if you want see a preview of how the example will render within the website.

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


## Building and Testing Examples






