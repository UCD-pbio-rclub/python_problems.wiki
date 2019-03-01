# Chapter 9 problem set 2
## John

1. Recreate the two plots below using this dataset: [diamonds](https://github.com/UCD-pbio-rclub/python-data-analysis_JohnD/raw/master/datasets/diamonds.csv)

Note: In the 2nd plot, there are approximately the same number of points in each bin

![Plot 1](https://d33wubrfki0l68.cloudfront.net/2bb18193f75fe829a1bfd3144efc191046bec699/e2639/eda_files/figure-html/unnamed-chunk-34-1.png)
![Plot 2](https://d33wubrfki0l68.cloudfront.net/2b853af846efb6683ab09371144a96b0a2e179cb/c3ba5/eda_files/figure-html/unnamed-chunk-35-1.png)

## Min-Yao

#### Using the same data from chapter 8. (Import my RNA-Seq CPM data from 'Expression Browser_CPM_practice.xlsx' file. [Expression Browser_CPM_practice.xlsx](https://github.com/UCD-pbio-rclub/python-data-analysis_MinYaoJ/blob/master/Expression%20Browser_CPM_practice.xlsx)).

#### We are interested in lignin biosynthesis genes. Here are the genes:
#### COMT (CAFFEIC ACID O-METHYLTRANSFERASE)
#### PAL (PHENYLALANINE AMMONIA-LYASE)
#### TAL (Tyrosine Ammonia-lyase)
#### C4H (CINNAMATE 4-HYDROXYLASE)
#### C3H (p-COUMARATE 3-HYDROXYLASE)
#### 4CL (4-COUMARATE:CoA LIGASE)
#### F5H (FERULATE 5-HYDROXYLASE)

### 1. Please go to [Sol Genomics](https://solgenomics.net/) and find out the Solyc ID for these genes.

### 2. Please use the Solyc ID to find these genes in this dataset and make boxplots to show the expression level of each gene in different genotypes and treatments combination.


## Joel Rodriguez

Use the weather data from the _nycflights13_ dataset (https://raw.githubusercontent.com/hadley/nycflights13/master/data-raw/weather.csv) to have some fun plotting.


1. How would you look at the overall distribution of temperatures in each airport (origin). 
For now, don't filter by month/day/hour.  

<details><summary>1 (answer)</summary>
<p>

Use a boxplot:

```python
import pandas as pd
weather = pd.read_csv('https://raw.githubusercontent.com/hadley/nycflights13/master/data-raw/weather.csv')
weather.boxplot(column=["temp"],by=["origin"])
```

</p>
</details>

2. Plot the temperatures over a warm and a cold month. Is the scale in farenheit or celsius? 

<details><summary>2 (answer)</summary>
<p>


```python
import seaborn as sns

## Plot December, using hour as the x axis. 
# seaborn automatically uses the mean as the main line and shades the ranges.
dat = weather[(weather.month==12)]
sns.lineplot(data=dat, x="hour",y="temp",hue="origin",style="origin",palette="tab10", linewidth=2.5)

## Plot July, now using day as the x axis. 
dat = weather[(weather.month==7)]
sns.lineplot(data=dat, x="day",y="temp",hue="origin",style="origin", linewidth=2.5)


Water boils at 100˚C and freezes at ~32˚F. Looking at the plots, it seems that temperatures are given in ˚F. 

```

</p>
</details>

## Julin

Use the [tomato data set](https://github.com/UCD-pbio-rclub/python_problems/blob/master/Tomato.csv)

1.  Make a boxplot of hypocotyl length ("hyp") with the data plotted separately for 'species' and 'trt'.  Try making this plot both with and without using facets.

2. Make a plot of the internode data, int1, int2, int3, and int4 where each internode is in a different facet.  plot values for each trt and species.  Layout the plot so that it is a 2X2 grid 

## Kae 

Using the data [here](https://raw.githubusercontent.com/UCD-pbio-rclub/python-data-analysis_KaeL/master/titanic.csv) please make a bar graph showing the number of men and the number of women (a bar for each) that survived the trip on the titanic at each age point.

