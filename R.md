# R for data analysis

[TOC]

## Intro

R is an open source programming language that was developed for statistics and data analysis.
It's easiest to use R through RStudio, which is an integrated development environment.
RStudio offers lots of tools to make your life easier, so it's certainly worth using!

There are many great tutorials on using R and this wiki isn't aiming to better them, but to bring some of the information to the same place.
For further learning consider the following resources:

#### Books (free online, or buy a physical copy):

* [R for Data Science](http://r4ds.had.co.nz/) book by Wickham and Grolemund
* [Efficient R programming](https://csgillespie.github.io/efficientR/) book by Gillespie and Lovelace
* [R Markdown: The Definitive Guide](https://bookdown.org/yihui/rmarkdown/) book by Xie, Allaire, and Grolemund
* [Geocomputation with R](https://csgillespie.github.io/efficientR/) book by Lovelace, Nowosad and Muenchow
* [Text Mining with R](https://www.tidytextmining.com/) book by Silge and Robinson
* [R packages](http://r-pkgs.had.co.nz/) book by Wickham
* [Advanced R](https://adv-r.hadley.nz/) book by Wickham
* [Building reproducible analytical pipelines with R](https://raps-with-r.dev/) by Bruno Rodriques


#### Courses

* [R programming](https://www.coursera.org/learn/r-programming) MOOC by Johns Hopkins University
* [Intro to R programming](http://www.ccace.ed.ac.uk/students-training/training/r-programming-course) course by CCACE at University of Edinburgh.


#### Other

* [R-bloggers](https://www.r-bloggers.com/) collects blogs written about R from around the world
* [Maps in R](http://r.iresmi.net/2019/05/11/kernel-spatial-smoothing-transforming-points-pattern-to-continuous-coverage/)
* [Working with labelled survey data (e.g. SPSS) in R](https://martinctc.github.io/blog/working-with-spss-labels-in-r/).
* [Captions and citations in Rmarkdown](https://www.cillianmchugh.com/rblog/rmarkdown-workshop/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+Cillianmacaodh+%28CillianMacAodh%29).
* [Agile data science](https://edwinth.github.io/ADSwR/).
* [GovDown templates - could be adapted!](https://ukgovdatascience.github.io/govdown/).
* [Sending dashboard emails](https://github.com/rstudio/beyond-dashboard-fatigue)
* [First package in an hour](https://www.pipinghotdata.com/posts/2020-10-25-your-first-r-package-in-1-hour/)
* [Shiny tutorial](https://deanattali.com/blog/building-shiny-apps-tutorial/)
* [Using parquet files can hugely speed up your code](https://www.rstudio.com/blog/speed-up-data-analytics-with-parquet-files/)
* [Documenting functions](https://cran.r-project.org/web/packages/docstring/index.html)
* [Assertive programming to catch data errors early](https://www.milesmcbain.com/posts/assertive-programming-for-pipelines/)


If you have questions [Stack Overflow](https://stackoverflow.com/questions/tagged/r) probably has an answer already, and the [#rstats](https://twitter.com/hashtag/rstats) handle on Twitter is well used.

R uses packages to extend functionality, think of these like little toolboxes of ready made scripts.
Amazingly, there are 10,000 of these available!
I prefer to keep things simple and use as few as possible, but to help you choose which you might need there is a [page which collects together packages for different tasks](https://cran.r-project.org/web/views/).

If you're new to programming, start simple.
Think about breaking the task into sections: reading your data, transforming your data (if required), and then plotting some variables.
This simple approach will help you build knowledge to do more complex things.

Hadley Wickham and associates have done some great work on lowering the bar to data analysis in R.
He's grouped many of his packages together into the *Tidyverse*.
You can read more about these on the [dedicated website](https://www.tidyverse.org/packages/).
To install the tidyverse, run the following command in your R(Studio) console:

```R
install.packages("tidyverse")
```

## HELP!

To get help using R type `?function_name` in your console, or use the help pane in RStudio.
This will pull up the help page for that particular function, which includes sections on what arguments a function takes, what the defaults are and some example uses.
The tidyverse website is invaluable for working with tidyverse packages.


## Reading data

There are many ways to read data into R. Some useful packages are:

* [arrow]() for parquet, but excellent with csv too
* [readr](http://readr.tidyverse.org/) for csv type files
* [readxl](http://readxl.tidyverse.org/) for Excel files
* [haven](http://haven.tidyverse.org/) for Stata and SPSS files

Only readr is part of the core tidyverse, so if you need the others you'll need to install them with:

```R
install.packages("arrow")
install.packages("readxl")
install.packages("haven")
```

How do you read data in practice?
When you run a read command in R it looks at the file you've pointed it to and extracts the information.
If you have not told R to assign (put) this information to a variable it will print it to your console.
For example, if you're reading a file called `test.csv` using the readr package, here's how you'd go about it (note anything after a `#` is a comment and is not run by R):

```R
# Load the readr package
library(readr)

# print the file to the console
read_csv("test.csv")

# assign the file to x
x <- read_csv("test.csv")
```

In the RStudio environment pane you'll now have a new variable called x, along with a little information about it.
The same method applies to the other packages/functions mentioned in this section for reading data into R.
**Note** that R loads data into your RAM, so the size of file you can open is limited by how much RAM you have.
A 2 MB file takes up approximately 4 MB of RAM when loaded into R.

This RAM use is one of the big advantages of using `arrow`, which uses [Apache Hive](https://en.wikipedia.org/wiki/Apache_Hive).
Arrow can work on file(s) *without* loading them into R!
It's even compatible with `dplyr` verbs.
There's a comprehensive [R cookbook for Arrow](https://arrow.apache.org/cookbook/r/index.html), but here's a quick example:

```R
f = list.files(".", pattern = "csv")

open_dataset(f, format = "csv") %>%
   filter(col_x == "bananas") %>%
   count(something) %>%
   collect()
```


## Transforming data

Often when we've read data into R it isn't ready for analysis, but needs manipulating.
There are a thousand and one ways to do this in R and learning them is time spent far better than copy/pasting in a spreadsheet.

The [tidyr](http://tidyr.tidyverse.org/) package is really useful for converting between wide and long format.
See the [gather](http://tidyr.tidyverse.org/reference/gather.html) and [spread](http://tidyr.tidyverse.org/reference/spread.html) functions for examples.

[dplyr](http://dplyr.tidyverse.org/) mainly offers up database like functionality.
This means you can do operations on subsets of your data.
At its most simple this is like a pivot table in a spreadsheet.
There are so many tricks here it's worth exploring the web link to see what's possible.

Another package to look at is [stringr](http://stringr.tidyverse.org/), which helps you work with character data.


## Plotting data

There are three main plotting packages in R, these are base (what comes with R as standard), lattice and [ggplot2](http://ggplot2.tidyverse.org/).
I'm not going to cover lattice as it's complicated and the times one *needs* it are limited.
Plotting in base R is great and can give lots of control and some very quick plots.
In contrast, ggplot2 lets you do complex graphics quite easily.
In order to use ggplot2, you'll need your data in a [tidy format](http://vita.had.co.nz/papers/tidy-data.pdf), which is what the previous section on transforming data is for!


## Modelling

* [tidymodels framework](https://www.tidymodels.org/)
* Guide to anova [on twitter](https://twitter.com/WeAreRLadies/status/1223790298024726528)


## Dashboards and reporting

* [R Markdown](https://rmarkdown.rstudio.com/) blends a mix of markdown with code to create outputs in a range of formats, e.g. html, pdf, Word
* [Quarto](https://quarto.org/) is a newer implementation of R Markdown which works better with languages other than R, e.g. Python
* [Flexdashboard](https://pkgs.rstudio.com/flexdashboard/) is a package that uses R Markdown to create dashboards, these can be static html or interactive Shiny ones
* [Shiny](https://shiny.rstudio.com/)
* A number of packages exist to send html emails from R, these can include data viz and can combat dashboard fatigue (e.g. a weekly status update on a service). One package to do this is [Blastula](https://rstudio.github.io/blastula/).


### Deploying

It's possible to create many types of outputs from R.
For pdfs, Word, images, etc. there are established practices for how we share these.
But for dashboards (either static or interactive), these can require further infrastructure.

#### Static outputs

Static R Markdown and Quarto html outputs can be hosted on any webserver (e.g. Github pages).
These files are standalone webpages (leaflet maps do require a web connection), and so can also be emailed.
html with interactivity (i.e. Shiny based) are discussed below.

R Markdown and Quarto can output in Github flavoured markdown, which renders nicely in Github's markdown interpreter.
This is activated with `output: github_document` in R Markdown and `format: gfm` in Quarto.
You can use this to create README files, or just host internal analysis content.

#### Interactive outputs

R is able to be run as a server and provide on-the-fly calculation for dashboards; this is typically achieved with the Shiny package.
Shiny requires more infrastructure than a static html because of the R/Shiny server for the interactivity, hence you cannot use Github pages or other plain web servers.
RStudio (the maintainer for Shiny) provide a hosting service on [shinyapps.io](https://www.shinyapps.io/), which has a number of price tiers including free.
Use for shinyapps.io is capped on running hours users and authentication.

[Shiny Server](https://shiny.rstudio.com/articles/shiny-server.html) is an open source stack which can be deployed, but this doesn't include user authentication.
RStudio provide a paid version of Shiny Server which adds user authentication and other features.

[ShinyProxy](https://www.shinyproxy.io) is a fully featured, open source host for Shiny apps.
This includes user authentication.
ShinyProxy takes apps packaged in Docker containers, which makes them portable for other use cases.
Some guides for getting started with ShinyProxy:

* [DigitalOcean marketplace app](https://marketplace.digitalocean.com/apps/shinyproxy)
* [How to Dockerise Shiny apps](https://www.statworx.com/en/content-hub/blog/how-to-dockerize-shinyapps/)
* [Rocker project](https://rocker-project.org/)
* [Deploying apps to ShinyProxy](https://www.shinyproxy.io/documentation/deploying-apps/)
* [ShinyProxy on AWS](https://www.kenwuyang.com/en/post/deploying-shiny-apps-or-interactice-documents-with-shinyproxy-docker-and-aws/)
* [Towards data science: ShinyProxy](https://towardsdatascience.com/an-open-source-solution-to-deploy-enterprise-level-r-shiny-applications-2e19d950ff35)
* [Deploy Shiny with GH actions](https://nrennie.rbind.io/blog/2022-10-05-automatically-deploying-a-shiny-app-for-browsing-rstats-tweets-with-github-actions/)


--------------------------

[![Creative Commons License](https://i.creativecommons.org/l/by/4.0/88x31.png)](http://creativecommons.org/licenses/by/4.0/)
This work is licensed under a [Creative Commons Attribution 4.0 International License](http://creativecommons.org/licenses/by/4.0/).
