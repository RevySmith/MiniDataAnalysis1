# Mini Data-Analysis: Deliverable 2


Total points available: 61

# Task 0: Setup

Begin by loading your data and the tidyverse package below:

**0.1: Load Packages**

Typically, R Packages are loaded in at the very beginning of the
analysis. If you later want to use other packages, please come back and
add them here:

``` r
library(tidyverse)
library(diversedata)

#--- Add any other packages below this line ---#
library(moderndive)

wildfire_tidy <- wildfire |>
  select(year, general_cause, fire_type)
```

# Task 1: Your Research Questions

### 1.1: Write Research Questions (1 point)

First, write out the two research questions you defined in Milestone 1.
If you’d like to refine them, you can do so here and just write the new
question. This will guide your work through Milestone 2:

<!-------------------------- Start your work below ---------------------------->

Q1 (Primary): How did the annual number of recorded wildfires vary by
general cause from 2006 to 2024?

Q2 (Secondary): Does this relationship differ among fire types (Surface,
Ground, and Crown fires)?

<!----------------------------------------------------------------------------->

# Task 2: Summarizing Your Data

### 2.1: Summarize Over Levels of a Categorical Variable **(8 points)**

Use your `tidyverse` knowledge to create one table that calculates mean
of one numeric variable for each of the levels of another categorical
variable (for example, the mean age of each class in the titanic data).

Show the outputted table.

<!-------------------------- Start your work below ---------------------------->

``` r
avg_year_per_cause <- wildfire |>
  group_by(general_cause) |>
  summarise(
    mean_year = mean(year, na.rm = TRUE)
  )

print(avg_year_per_cause, n = 35)
```

    # A tibble: 15 × 2
       general_cause        mean_year
       <chr>                    <dbl>
     1 Agriculture Industry     2018.
     2 Forest Industry          2014.
     3 Government               2018.
     4 Incendiary               2016.
     5 Lightning                2014.
     6 Oil & Gas Industry       2013.
     7 Other Industry           2013.
     8 Power Line Industry      2016.
     9 Prescribed Fire          2008 
    10 Railroad                 2014.
    11 Recreation               2014.
    12 Resident                 2013.
    13 Restart                  2008.
    14 Under Investigation      2023.
    15 Undetermined             2016.

<!----------------------------------------------------------------------------->

### 2.2: Plot Distributions (8 points)

- **2.2.1** Use `ggplot` to plot the distribution of one of the numeric
  variables in your tidied data set.

- **2.2.2** Use `ggplot` to create a visualization showing the relative
  proportions of each category/level for one of categorical variable in
  your tidied data set.

Clearly label the variable that is being plotted in each plot. Make sure
the output is as clear as possible, provide an English title along with
readable x and y column names

<!-------------------------- Start your work below ---------------------------->

``` r
wildfire |>
  ggplot(aes(x = year)) +
  geom_histogram(binwidth = 1) +
  labs(
    title = "Recorded Wildfires by Year",
    x = "Year",
    y = "Number of Recorded Wildfires"
  )
```

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-3-1.png)

``` r
wildfire |>
  ggplot(aes(x = "", fill = general_cause)) +
  geom_bar(position = "fill") + 
  labs(
    title = "Proportion of Recorded Wildfires by General Cause",
    x = "",
    y = "Proportion of Recorded Wildfires",
    fill = "General Cause"
  )
```

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-3-2.png)

<!----------------------------------------------------------------------------->

# Task 3: Exploring Relationships

### 3.1: Visualize Relationships **(12 points)**

Now, for *each* of your research questions, choose one Graphing Task.
Discuss the results (does this help answer your research question, or
point toward more things to further explore?).

Ensure that the output of each operation is printed!

Also make sure that you’re using `dplyr` and `ggplot2` rather than base
R. Outside of this project, you may find that you prefer using base R
functions for certain tasks, and that’s just fine! But part of this
project is for you to practice the tools we learned in class, which is
dplyr and ggplot2.

**Graphing Tasks:**

- G1. Create a graph of your choosing, make one of the axes logarithmic,
  and format the axes labels so that they are easier to read but still
  say what is being measured (log-scaled).

- G2. Make a graph where it makes sense to customize the alpha
  transparency.

- G3. Create a graph that has at least two geom\_\* layers.

- G4. Create 3 histograms, with each histogram having different sized
  bins. Pick the “best” one and explain why it is the best.

- G5: Create a graph where you map the colour of a line/point/plot to
  the level of categorical variable, using a colourblind-friendly
  palette

- G6: Create a plot that involves facets (sub-panels)

All of your plots should follow the guidelines presented in class with
clear axis labels, titles, etc.

<!------------------------- Start your work below ----------------------------->

**Primary Question:**

Task: How did the annual number of recorded wildfires vary by general
cause from 2006 to 2024?

``` r
# Plot 1
wildfire |>
  ggplot(aes(x = year, fill = general_cause)) +
  geom_bar() +
  labs(
    title = "Recorded Wildfires by Year and General Cause",
    x = "Year",
    y = "Number of Fires",
    fill = "General Cause"
  )
```

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-4-1.png)

Discussion: The three most common types of fires are lightning,
recreation, and resident fires. The number of recorded wildfires in 2020
is extremely low. There is a possibility that this is caused by some
recording error because the number of lightning fires that year is very
low, making it unlikely that this low number was due to COVID.

**Secondary Question:**

Task: Does this relationship differ among fire types (Surface, Ground,
and Crown fires)?

``` r
# Plot 2
wildfire |>
  ggplot(aes(x = general_cause, fill = fire_type)) +
  geom_bar() +
  coord_flip() +
  labs(
    title = "Recorded Wildfires by General Cause and Fire Type",
    x = "General Cause",
    y = "Number of Fires",
    fill = "Fire Type"
  )
```

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-5-1.png)

Discussion: Surface fires are the most common type of fire. Except for
recreational fires, all general causes consist mainly of surface fires,
with some ground fires. Half of the fires with a general caused by
recreational have an unknown fire type. Crown fires are very uncommon,
mainly occurring in lightning fires, but also rarely in power line
industry, recreation, and undetermined fires.

<!----------------------------------------------------------------------------->

### 3.2: Fit a Model **(3 points)**

Fit a linear model or run a hypothesis test that provides insight on
this variable with respect to the research question. Store the model
object as a variable, and print its output to screen.

<!-------------------------- Start your work below ---------------------------->

``` r
resident_counts <- wildfire_tidy |>
  group_by(year) |>
  summarise(
    number_of_fires = sum(general_cause == "Resident")
  )

fire_model <- lm(
  number_of_fires ~ year,
  data = resident_counts
)

fire_model
```


    Call:
    lm(formula = number_of_fires ~ year, data = resident_counts)

    Coefficients:
    (Intercept)         year  
       33382.31       -16.45  

<!----------------------------------------------------------------------------->

### 3.3: Investigate Your Model (3 points)

Produce something relevant from your fitted model: either predictions on
Y, or a single value like a regression coefficient or a p-value.

- Be sure to indicate in writing what you chose to produce.
- Your code should either output a tibble (in which case you should
  indicate the column that contains the thing you’re looking for), or
  the thing you’re looking for itself.
- Obtain your results using the `moderndive` package we have used in
  class.

<!-------------------------- Start your work below ---------------------------->

``` r
get_regression_table(fire_model)
```

    # A tibble: 2 × 7
      term      estimate std_error statistic p_value lower_ci upper_ci
      <chr>        <dbl>     <dbl>     <dbl>   <dbl>    <dbl>    <dbl>
    1 intercept  33382.    5525.        6.04       0  21725.   45040. 
    2 year         -16.5      2.74     -6.00       0    -22.2    -10.7

<!----------------------------------------------------------------------------->

Discussion: I produced a regression table of annual wildfire counts
caused by residents modeled by year. The estimate column for year is
about -16.45, meaning an estimated decrease of 16.45 recorded wildfires
caused by residents per year.

# Task 4: Reading and writing data

Get set up for this exercise by making a folder called `output` in the
top level of your project folder / repository. You’ll be saving things
there.

### 4.1 Output Using `here()` (3 points)

Take a summary table that you made from Task 2.1, and write it as a csv
file in your `output` folder. Use the `here::here()` function.

- **Robustness criteria**: You should be able to move your Mini Project
  repository / project folder to some other location on your computer,
  or move this very `.qmd` file to another location within your project
  repository / folder, and your code should still work.
- **Reproducibility criteria**: You should be able to delete the csv
  file, and remake it simply by rendering this `.qmd` file.

<!-------------------------- Start your work below ---------------------------->

``` r
write_csv(
  avg_year_per_cause,
  here::here("output", "avg_year_per_cause.csv")
)
```

<!----------------------------------------------------------------------------->

### 4.2 Input Using `here()` (3 points)

Write your model object from Task 3.2 to an R binary file (an RDS), and
load it again. Be sure to save the binary file in your `output` folder.
Use the functions `saveRDS()` and `readRDS()`.

- The same robustness and reproducibility criteria as in 4.1 apply here.

<!-------------------------- Start your work below ---------------------------->

``` r
saveRDS(
  fire_model,
  here::here("output", "fire_model.rds")
)

loaded_model <- readRDS(
  here::here("output", "fire_model.rds")
)

loaded_model
```


    Call:
    lm(formula = number_of_fires ~ year, data = resident_counts)

    Coefficients:
    (Intercept)         year  
       33382.31       -16.45  

<!----------------------------------------------------------------------------->

# Task 5: Tidy Your Submission Overall

Check over your document and GitHub repository for the following:

### 5.1: Coherence **(2 points)**

The document should read sensibly from top to bottom, with no major
continuity errors. An example of a major continuity error is having a
data set listed for Task 3 that is not part of one of the data sets
listed in Task 1.

### 5.2: Error-free code **(2 points)**

For full marks, all code in the document should run without error and be
completely reproducible.

### 5.3 README **(6 points)**

There should be a file named `README.md` at the top level of your
repository. Its contents should automatically appear when you visit the
repository on GitHub.

Minimum contents of the README file:

- In a sentence or two, explains what this repository is, so that
  future-you or someone else stumbling on your repository can be
  oriented to the repository.
- List the files/folders contained in the repository
- In a sentence or two, briefly explains how to engage with the
  repository. You can assume the person reading knows the material from
  CSI 2300. Basically, if a visitor to your repository wants to explore
  your project, what should they know? How can they reproduce your
  report?

### 5.4 Generative AI Disclosure **(3 points)**

In this course, Generative AI can be used in the following ways:

- to clarify concepts discussed in class

- as an “advanced search engine” (i.e., searching error codes)

- debugging code that students wrote and attempted to debug on their own

Generative AI **CANNOT** be used to generate text or code (including
comments) from scratch.

Any use of Generative AI must be disclosed.

**To disclose your use, please copy and paste the following template
into the README of your GitHub Repository and fill out the relevant
details** \[in square brackets\]. BE SPECIFIC. Saying you used it to
debug your code is not enough. Explicitly describe where you got stuck

Here is an example of a specific, explicit debug:

> “I had the error `attempt to apply non-function` after running my
> code. I used Claude to help me identify that this error was due to me
> attempting to multiply two numbers together without the use of a `*`,
> i.e. `(2)(3)` instead of `2*3`.”

``` markdown

## Generative AI Statement 

Generative AI (through [LIST MODELS USED, i.e. ChatGPT, CoPilot)] was used to 
help me complete  this assignment in the following ways. 

1. [Describe here]

2. [Describe here]

...

I affirm that Generative AI was not used to generate text, code, or comments for 
my assessments. 
```

If you did not use Generative AI, please include the following in your
README:

``` markdown

## Generative AI Statement 

Generative AI was not used in any way throughout this assignment.
```

Assessments suspected of having AI-generated text and/or code, or
assignments where the Generative AI use was not disclosed, will be
flagged and temporarily assigned a grade of zero. Students will be
required to meet with the instructor to receive a grade.

### 5.5 Output **(4 points)**

All output on GitHub is readable, recent and relevant:

- All `.qmd` files have been rendered to their output `.md` files.
- All rendered `.md` files are viewable without errors on Github.
  Examples of errors: Missing plots, “Sorry about that, but we can’t
  show files that are this big right now” messages, error messages from
  broken R code
- All of these output files are up-to-date – that is, they haven’t
  fallen behind after the source (`.qmd`) files have been updated.
- There should be no relic output files. For example, if you were
  rendering a `.qmd` to `.html`, but then changed the output to be only
  a markdown file, then the `.html` file is a relic and should be
  deleted.

# Step 4: Submission

### 4.1: Tag a Release **(1 point)**

To submit this milestone, tag a release on GitHub and submit the link to
Canvas.
