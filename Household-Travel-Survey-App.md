The Household Travel Survey App is a web application for exploring and visualizing summarized data related to travel behavior, and household and respondent characteristics.  

The app is currently in development and is not yet available to the public.

### What time period does the data cover?
Currently only 2017

### What can you see in the app?
The app contains a 'Crosstab Generator', allowing users to select two variables that exist in the data to produce a cross-tabulated summary. It also allows users to generate a 'Simple Table'.

Not all variables in the household travel survey are available for selection. We've curated a list of ones that we believe users are most interested in and ones that are most requested for narratives. 

Either table type produces 5 types of summaries: 
* shares (%), 
* estimates, 
* number of households, 
* margin of error for shares (%), 
* and the sample count of responses.

### What does the app run on?
RStudio's Shiny library. 

The app is still in development and is not yet hosted on our internal shiny server; however, PSRC staff can run the app on their local machine. Simply set up the following:
1. Download and install the latest version of [R code](https://cran.r-project.org/)
2. Download and install the [RStudio IDE (RStudio Desktop)](https://www.rstudio.com/products/rstudio/download/#download) 
3. Install the following packages via the RStudio IDE console:
`install.packages(c("shiny", "shinythemes", "data.table", "tidyverse", "DT", "openxlsx", "plotly", "shinyjs", "htmltools"))`
4. Copy the following files from `J:\Projects\Surveys\HHTravel\Survey2017\Data\travel_crosstab\for_shiny_app` into the `travel-study-stories/shiny` 'dev' branch part of the repo
* person.csv
* trip.csv
* variables.xlsx (our curated list, which includes their alias, subject category, detailed info, and the data file that they are associated with)
* variables_values.xlsx (variables containing categorical values that should be displayed in a specific order that is not alphabetical)

### I'm an Author and/or Maintainer, how do I load/update the app on our internal shiny server?
These details will be posted on the wiki page of our `Microsoft Teams: Household Travel Survey, channel: Shiny app UI and data`. See the admins for access to the Team.
