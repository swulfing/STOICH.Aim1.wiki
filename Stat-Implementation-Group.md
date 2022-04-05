## Initial data analysis, visualization and modelling; Due 8th April, 2022.

Hi all,
In today's mini-biogeochem. meeting (04/24/22) Linnea, David, Reilly and I discussed the next steps for the data org. and stats. teams. We decided it would be useful to conduct some preliminary data analysis and visualization to show to the entire group over the course of the next two weeks. The goal is to familiarize all members of this team/paper with the data and some of trends that are (or are not) present.
In addition, we discussed fitting some (simple) models to get a feel for the data and inform future analyses.

In brief, the tasks for April 8th are as follows: 
1. Describe the data
> nr. of sites, streams/rivers/lakes; nr. of variables and their abundance in the data set (e.g. pH is available for 80% of observations, etc.); descriptive statistics of the data (as a whole and by groups; e.g. trophic state, lake vs. rivers, etc.)
2. Visualize relationships and distribution of data
> Scatterplots, boxplots, histograms, etc. of data to highlight trends and patterns. Visualization should be conducted for data as a whole as well as groups.
3. Preliminarily modelling of DOC, NO3 and PO4.
> Use of some simple models to highlight relationships between variables of primary interest.

Results from the above will be presented to the group as a PowerPoint presentations using a Google Slide Deck. Please add your results/slides [here](https://docs.google.com/presentation/d/1yiS1cNN833-aqy61aRlDM5ail08RcPLcWALQq0cOJ9A/edit?usp=sharing)

---

### Task allocation.

1. Linnea: Summary stats. and info. on data set.
2. Daniel: Visualization of data.
3. David: Initial model fitting.

---

### Data loading/existing analysis

Copied and pasted from email sent by LRock 0n 24/03/2022

Here’s some info to pull the data so we can all begin working on the PP for April 8!!
To see all the data, open the STOICH.Aim1 project and run this line of code:  source("Code/masterDataVARIABLES.R"). This takes about 1 min 25 seconds to run, could just be my machine but the csv files are pretty large.
After running, your environment will be populated with the following objects:
1. ALL_CNP

This has DOC, NO3, and PO4 for every site and every collection date.Technically, this dataset is not “tidy” because DOC, NO3, and PO4 are columns.

2. ALL_CNP_VARS

This has same data as ALL_CNP plus 36 other variables (ions, other forms C, N, P, temp, etc.)

3. observations.per.site.of.CNP

3.1. Gives a count of observations (concurrently collected DOC, NO3, PO4) at each site. 

4. prop.sites

This dataset tells you the proportion of sites that have each variable. It also provides units for each variable. E.g., 100% of our sites include DOC, NO3, and PO4 (duh), 93.6% include pH, 92.6% include NH4, and so on.

5. stats.per.site

gives median, mean, and standard deviation of DOC, NO3, and PO4 at each site. 

6. Values:

number.lakes

number.rivers

number.sites

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
04/05/2022 -- LAR: I added a few slides with some info about the data. Let me know if there are other data you think is crucial to include! Thanks :) 