# Introduction

What is a **linear model**? We might have heard about it countless times but, do we really know what is a linear model and what is its purpose?

Let us start from the very beginning by defining different widely-used Machine Learning terms. 

## Terminology

Have you ever asked yourself what is the difference between Artificial Intelligence and Machine Learning concepts? Well, **Artificial Intelligence** is the concept of machines being able to perform tasks in a way that we would consider "smart". **Machine Learning** however is the current application of AI, where we just give machines access to data and let them learn for themselves (source [Forbes](https://www.forbes.com/sites/bernardmarr/2016/12/06/what-is-the-difference-between-artificial-intelligence-and-machine-learning/)).

The Machine Learning concept comprises different techniques whereby it is possible to make machines learning from diverse sets of data. Among the most important ones we can highlight **supervised learning** and **unsupervised learning**.

### Supervised learning

When the training data - the data we want machines learning about - comprises not only the input vectors but also their corresponding target vectors.

**Classification** is a supervised learning method used when the target vectors consist of a finite number of discrete categories.

The *iris* dataset available in R, for instance, can be used in classification problems because it provides different input vectors (*"Sepal.Length", "Sepal.Width", "Petal.Length" and "Petal.With"*) and a target vector (*"Species"*) with a finite number of categories (*"setosa", "versicolor" and "virginica"*).

```R
> summary(iris)
  Sepal.Length    Sepal.Width     Petal.Length    Petal.Width          Species  
 Min.   :4.300   Min.   :2.000   Min.   :1.000   Min.   :0.100   setosa    :50  
 1st Qu.:5.100   1st Qu.:2.800   1st Qu.:1.600   1st Qu.:0.300   versicolor:50  
 Median :5.800   Median :3.000   Median :4.350   Median :1.300   virginica :50  
 Mean   :5.843   Mean   :3.057   Mean   :3.758   Mean   :1.199                  
 3rd Qu.:6.400   3rd Qu.:3.300   3rd Qu.:5.100   3rd Qu.:1.800                  
 Max.   :7.900   Max.   :4.400   Max.   :6.900   Max.   :2.500  
```

**Regression** is also a supervised learning method but only used when the target vectors consist of one or more continuous variables.

The *longley* R dataset is an example of this type of data. It presents a collection of inputs vectors (*"GNP.deflator", "GNP", "Unemployed", "Armed.Forces", "Population", "Year"*) and a numeric vector output (*"Employed"*).

```R
> summary(longley)
  GNP.deflator         GNP          Unemployed     Armed.Forces     Population         Year         Employed    
 Min.   : 83.00   Min.   :234.3   Min.   :187.0   Min.   :145.6   Min.   :107.6   Min.   :1947   Min.   :60.17  
 1st Qu.: 94.53   1st Qu.:317.9   1st Qu.:234.8   1st Qu.:229.8   1st Qu.:111.8   1st Qu.:1951   1st Qu.:62.71  
 Median :100.60   Median :381.4   Median :314.4   Median :271.8   Median :116.8   Median :1954   Median :65.50  
 Mean   :101.68   Mean   :387.7   Mean   :319.3   Mean   :260.7   Mean   :117.4   Mean   :1954   Mean   :65.32  
 3rd Qu.:111.25   3rd Qu.:454.1   3rd Qu.:384.2   3rd Qu.:306.1   3rd Qu.:122.3   3rd Qu.:1958   3rd Qu.:68.29  
 Max.   :116.90   Max.   :554.9   Max.   :480.6   Max.   :359.4   Max.   :130.1   Max.   :1962   Max.   :70.55  
```
### Unsupervised learning

