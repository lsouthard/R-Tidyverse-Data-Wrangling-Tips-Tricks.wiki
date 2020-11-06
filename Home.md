# Data Wrangling in R Tidyverse: Tips and Tricks
The goal of this workshop was to offer an opportunity for additional training in R. The focus will be on common problems that I have run across when preparing my data for analysis and is aimed at beginner to intermediate R users. 
* Recoding values (reverse coding, recoding, collapsing groups, etc.)
* Dealing with data classes (one-time switches, leveling, etc.)
* Creating a new variable (Add an ID variable, column aggregations, grouping, etc.)
* Other applications
The more experience you have with R the more likely you may know many of the concepts I plan to present, but hopefully you will walk away with a few new tips and tricks. I plan to cover these concepts using tidyverse in RStudio and assume knowledge of using the %>% to pipe in data.  

# It would be helpful to understand:
## The pipe %>% 
Chained method calls or in other words, this operator allows you to pass the results of one function onto the next line of code! 
[What is the pipe?](https://www.datacamp.com/community/tutorials/pipe-r-tutorial) Skim this link for a short history and/or description of what it is. Skip sections as needed!
## Tidyverse vs. Base
* [Tidyverse](https://www.tidyverse.org/) – typically used by statisticians/researchers. Replaces the need to write loops with intuitively named functions and packages that exist within this ‘verse’. 
* [Base](https://stat.ethz.ch/R-manual/R-devel/library/base/html/base-package.html) – typically used for programs or scriptwriting that will be connected to a warehouse (or something) so you can continuously run a program. 
* [Introduction to dplyr](https://datacarpentry.org/R-genomics/04-dplyr.html): If you are completely unfamiliar with tidyverse/dplyr vs base this can help you out. 