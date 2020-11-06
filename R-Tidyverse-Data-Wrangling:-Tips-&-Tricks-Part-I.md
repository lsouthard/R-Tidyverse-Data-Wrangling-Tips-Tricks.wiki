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
[Tidyverse](https://www.tidyverse.org/) – typically used by statisticians/researchers. Replaces the need to write loops with intuitively named functions and packages that exist within this ‘verse’. 
[Base](https://stat.ethz.ch/R-manual/R-devel/library/base/html/base-package.html) – typically used for programs or scriptwriting that will be connected to a warehouse (or something) so you can continuously run a program. 
## [Introduction to dplyr](https://datacarpentry.org/R-genomics/04-dplyr.html) 
If you are completely unfamiliar with tidyverse/dplyr vs base this can help you out. 

# Today's data
I've used fake survey data with 1,160 observations. 
Variables we will use today:
* Gender – self-report as man, woman, or other
* Ethnicity – check all that apply
* Political views  - self-report as democrat, republican, independent, no preference, libertarian, or other
* Religiosity – rated self on a scale from 0 as least to 10 as most

#Load the data
```R
survey <- read_csv(“Fake Survey Data.csv")
```
Immediate problems: header errors
pic1
Keep row 1, delete row 2 (at index 1)
```R
survey <- survey[-c(1),]
```
pic2

Keep row 2, delete row 1 by adding specifications
```R
survey = read.csv("Fake Survey Data.csv", header=T, sep=",", skip = 1, na = c("", "NA"))
```
pic3

Create less cumbersome column names:
```R
survey  <-  survey %>%
	    setNames(c("state", "county", "gender", "gender.other", "age", "ethnicity", "highestedu", "hometowncity", "hometownstate", "homecountry",
"hometownsetting", "relationship.status",  "children", "political.views.shared", "income", "employment.status", "political.view.self",  "religiosity", "practicing.religion", "often.relig")
```

This syntax reads as:
* Save to a dataframe called `survey`
* Copy the dataframe currently called `survey`
* Then (`%>%`) set the column names (`setNames()`)
* to the following list (after `c()`)

Did it work?
```R
colnames(survey)```
pic4

# Peek at the data
Get familiar, learn the structure, and understand the data types

Preview the data
```R
head(survey)
```
pic5

Look at the structure/data formats
```R
str(survey)
```
pic6

How many variables have missing data?
```R
map(survey, ~sum(is.na(.)))
```
pic7

## Peek the data: Data formats
What are the datatypes?
```R
typeof(survey$gender)
```
_[1] “character”_

Is that really what it is?
#format: datatype(dataframe$columnname) %>% function()
```R
as.factor(survey$gender) %>% 
levels()
```
_[1] “Man” “Other” “Woman”_
_Note: There are no numeric values so this is accurate - should be formatted as a character or factor._

Overwrite variable to permanently change it to a factor
#format: dataframe$column %<>% call data type
`survey$gender %<>% as.factor()`
_Note: The %<>% operator automatically saves a data frame to itself, while the %>% operator allows for chains (but doesn’t save unless used with = or <- ). We will see more of this below._

Check it worked:

```R
typeof(survey$gender)
```
[1] “integer”
_Note: `typeof()` function returned “integer” because factors have an underlying numeric structure._

# Organizing factors
What is the order of your levels?
```R
survey$gender 
	%>% levels()
```
_[1] “Man” “Other” “Woman”_

Reorganize so the output is:
_[1] “Man” “Woman” “Other”_ 

Notes:
* levels() will tell you the ‘levels’ of your variable (or options) as a list. 
* levels() function can only take factor variables. 
* If you pass a variable in a numeric or character format it will return NULL. 
* This is another check to ensure that we have updated our variable type from character to factor.

Why would you want to manually reorganize factors?
Consider this figure:
pic8
religiosity is out of ‘order’ because it’s currently a factor (which is correct), but if we wanted to quantify it, we still may want to organize our factors.

Let's start with gender since that's what we were talking about (and it's simple).
Reorganize so the output is:
_[1] “Man” “Woman” “Other” _
```R
reordered.gender <- survey %>% 
	mutate(gender = as.factor(fct_relevel(gender, c(“Man", “Woman"))))
as.factor(reordered.gender$gender) %>% 
	levels()
```
pic9

Displays graph of gender, political alignment, and religiosity
```R
survey %>% 
  filter(political.view.self %in% c("Democrat", "Republican", "Independent")) %>% 
  ggplot(aes(x = fct_relevel(gender, c("Man", "Woman")), y = fct_relevel(religiosity, "10", after = Inf), fill = political.view.self))+
  geom_col(position = position_dodge())  +
  scale_fill_manual(values = c("#241571", "gray", "#710C04"))+
  labs(x="Gender Identity", y = "Religiosity", 
       title = "Comparison of Religiosity by Gender and Political Alignment",
       fill = "Political Alignment")+
  scale_y_discrete(expand = c(0,0))+
  scale_x_discrete(expand = c(0,0))+
  theme(axis.line = element_line(color = "black"),
        panel.background = element_blank(),
        axis.title.y = element_text(size =12), 
        axis.title.x = element_text(size=  12),
        axis.text.x = element_text(color = "black", size = 12),
        axis.text.y = element_text(size = 12, color = "black"),
        plot.title = element_text(hjust = 0.5,
                                  size = 12),
        text=element_text(size = 10, family = "serif"),
        legend.position = "top")
```
pic10
Example of how we can pipe in and make immediate changes that are specific to our visualization. 

## Other useful ways to reorder factors:
* `fct_reorder()`: Reordering a factor by another variable.
* `fct_infreq()`: Reordering a factor by the frequency of values.
* `fct_lump()`: Collapsing the least/most frequent values of a factor into “other”. 
* `fct_relevel()`: Changing the order of a factor by hand.
* `fct_rev()`: Reverse order of a factor.
### Other cool things:
* Lots of specifications options (put factor after this fact, last, first, etc.).
* `as.Date()`: Change character to be understood as a date
* `survey <- survey %>% remove_empty("cols")`: Empty columns at the end of the file. Use `janitor::remove_empty`.

# Creating new variables
Copies, new, aggregate columns, and tidy summaries
output: pic11
```R
survey %>% 
#creates an ID column by using the row index as an integer
 tibble::rowid_to_column("ID") %>%

#creates an aggregate column of the average political ratings
mutate(avg = mean(as.numeric(political.view.self))) %>%

#since there is no grouping the above will show the average repeated on all rows
  group_by(gender) %>% 
  mutate(gender.avg = mean(as.numeric(political.view.self))) %>% 
  ungroup() %>% 

#you can group by multiple columns, just separate with a column
  group_by(gender, ethnicity) %>% 
  mutate(demo.avg = mean(as.numeric(political.view.self))) %>% 
  ungroup() %>% 
  select(c(ID, avg, gender, gender.avg, ethnicity, demo.avg))`
```

# Recoding Values & Collapsing Groups
Using `if_else()`, `case_when()`, and `recode()`

I want to recode gender into numeric values: In the same variable: `gender`:

To get a character variable to numeric, you need to go through factor:
pic12

```R
recode <- survey %>% 
		mutate(gender = as.numeric(as.factor(gender))) %>%
		select(gender)
```

I like to use `select()` + `table()` functions to check that it worked:
pic13 & pic14

I want to recode gender into numeric values: In a new variable: numeric.gender
Just change the first specification inside the `mutate()` function from `gender` to `numeric.gender`

```R
recode <- survey %>% 
		mutate(numeric.gender = as.numeric(as.factor(gender))) %>%
		select(gender, numeric.gender)

#Compare with original
table(recode) 
```
pic15


Consider this mess:
This isn't a great visualization, but it shows you just how messy this data is... 
pic16

Let's say I'm interested in just those who identified as `"Asian"` compared to everyone else so I want to recode ethnicity as “Asian” or “other”:
Here's an example of recoding into a new variable
```R
collapse <- survey %>% 
  mutate(ethnicity.new = if_else(as.character(ethnicity) == "Asian", "Asian", "Other")) %>% 
  select(ethnicity, ethnicity.new)
```
pic17
pic18
pic19

Use `table()` to see if it worked:
pic20

Use `if_else()` + `grepl()` to include anyone who identifies as `“Asian”` in my `“Asian”` group
```R
collapse <- survey %>%
mutate(ethnicity.new = if_else(grepl(“Asian", as.character(ethnicity)), 
 					 “Asian", 
					 “Other") %>%
select(ethnicity, ethnicity.new)
```
pic21
pic22
pic23
pic24

```R
grepl(“Asian", as.character(ethnicity))
```
Did it work?
pic25

Collapse anyone who identifies as “Asian” into one group “Asian”, but leave everyone else the same by changing the `else` of the `if_else()` to the variable name:
```R
collapse <- survey %>%
mutate(ethnicity.new = if_else(grepl(“Asian", as.character(ethnicity)), 
 					 “Asian", 
					 as.character(ethnicity)) %>%
select(ethnicity, ethnicity.new)
```
pic26

_Note: `grepl()` has SO much more flexibility than I'm showing and it can be overwhelming. I'm providing this as a great launching point._

### What’s up with the as.character() around some variables and not others?
pic27

It's a question of `if_else()` vs. `ifelse()`
pic28

Here's an explanation of the differences:

If I run the `if_else()` function where the T/F are conflicting data types, I'll get an error:
```R
survey %>% 
	mutate(if_else.example = 
		if_else(gender == “Woman", “Woman", 0))
```
pic29

But I won't with `ifelse()`
```R
survey %>% 
	mutate(ifelse.example = 
		ifelse(gender == “Woman", “Woman", 0))
```
pic30

Using `if_else()` prevents the using `“Woman"` and `0` in the same column because they are different data types. 
Run code with matching data types (for example):

```R
survey %>% 
  mutate(if_else.example = if_else(gender == “Woman", 1, 0))
```
pic31

## Using `case_when()`
Use `case_when()` to create three groups: `“Asian”, “Hispanic or Latino”, “Other”` in the new variable `ethnicity.new`

```R
collapse3 <- survey %>% 
  mutate(ethncity.new = case_when(ethnicity == "Asian" ~ "Asian",
                                  ethnicity == "Hispanic or Latino" ~ "Hispanic or 											   Latino",
                                  T ~ "Other")) %>% 
  select(ethnicity, ethncity.new)
```

pic32
pic33
pic34
pic35
pic36

Here's some code to show some flexibility with `case_when()` and how to check it:
```R

recode.options <- survey %>% 
  mutate(option1.recode = recode(ethnicity, "Asian"  = "Asian",
                                 "Asian,Native Hawaiian or Pacific Islander,White or Caucasian" = "Asian",
                                 "Asian,Native Hawaiian or Pacific Islander,White or Caucasian,Hispanic or Latino"= "Asian"),
         option2.ifelse = if_else(grepl("Asian",
                                        as.character(ethnicity)), 
                                  "Asian", "Other"),
         option3a.casewhen = case_when(ethnicity == "Asian" ~ "Asian",
                                       ethnicity == "Hispanic or Latino" ~ "Hispanic or Latino",
                                       T ~ ethnicity),
         option3b.casewhen.grepl = case_when(grepl("Asian", ethnicity) ~ "Asian",
                                             grepl("Hispanic", ethnicity) ~ "Hispanic or Latino",
                                             T ~ "Other"),
         option3b.casewhen.grepl.mix = case_when(grepl("Asian", ethnicity) ~ "Asian",
                                                 ethnicity == "Hispanic or Latino" ~ "Hispanic or Latino",
                                                 T ~ ethnicity)) %>% 
  select(c(ethnicity, option1.recode, option2.ifelse, option3a.casewhen, option3b.casewhen.grepl, option3b.casewhen.grepl.mix))

levels(as.factor(recode.options$option1.recode))
levels(as.factor(recode.options$option2.ifelse))
levels(as.factor(recode.options$option3a.casewhen))
levels(as.factor(recode.options$option3b.casewhen.grepl))
levels(as.factor(recode.options$option3b.casewhen.grepl.mix))
```

## Which to use?
`recode()` – you want to manually code items
`if_else()` – you want to collapse to a binary OR you want to change one item and leave all else the same
`case_when()` – more than one observation needs to change in your df

Either way it can help you get closer to a better visualization (although this one needs way more work) or cleaner analyses.
```R
survey %>% 
  mutate(ethnicity = as.character(ethnicity),
         ethnicity = case_when(grepl("Asian", ethnicity) ~ "Asian",
                               grepl("Hispanic", ethnicity) ~ "Hispanic or Latino", 
                               grepl("Hawaii", ethnicity) ~ "Native Hawaiian or Pacific Islander",
                               T ~ ethnicity)) %>% 
  ggplot(aes(x = ethnicity, fct_relevel(religiosity, "10", after = Inf), fill =  fct_relevel(gender, c("Man", "Woman"))))+
  geom_col(position = position_dodge())  +
  scale_fill_manual(values = c("light blue", "gray", "light green"))+
  labs(x="Ethnicity", y = "Religiosity", 
       title = "Comparison of Religiosity by Gender and Political Alignment",
       fill = "Gender")+
  scale_y_discrete(expand = c(0,0))+
  scale_x_discrete(expand = c(0,0))+
  theme(axis.line = element_line(color = "black"),
        panel.background = element_blank(),
        axis.title.y = element_text(size =12), 
        axis.title.x = element_text(size=  12),
        axis.text.x = element_text(color = "black", size = 12),
        axis.text.y = element_text(size = 12, color = "black"),
        plot.title = element_text(hjust = 0.5,
                                  size = 12),
        text=element_text(size = 10, family = "serif"),
        legend.position = "top")+ coord_flip()
```
pic37
