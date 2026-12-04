# class 10: Halloween Candy Mini-Project
Adina Fazyl

- [Exploratory analysis](#exploratory-analysis)
- [Overall Candy Rankings](#overall-candy-rankings)
- [Taking a look at pricepercent](#taking-a-look-at-pricepercent)
- [Exploring the correlation
  structure](#exploring-the-correlation-structure)
- [Principal Component Analysis](#principal-component-analysis)
- [PCA from Scratch on a mystery
  dataset](#pca-from-scratch-on-a-mystery-dataset)
- [Summary](#summary)

``` r
candy_file <- "candy-data.csv"

candy = read.csv(candy_file, row.names=1)
head(candy)
```

                 chocolate fruity caramel peanutyalmondy nougat crispedricewafer
    100 Grand            1      0       1              0      0                1
    3 Musketeers         1      0       0              0      1                0
    One dime             0      0       0              0      0                0
    One quarter          0      0       0              0      0                0
    Air Heads            0      1       0              0      0                0
    Almond Joy           1      0       0              1      0                0
                 hard bar pluribus sugarpercent pricepercent winpercent
    100 Grand       0   1        0        0.732        0.860   66.97173
    3 Musketeers    0   1        0        0.604        0.511   67.60294
    One dime        0   0        0        0.011        0.116   32.26109
    One quarter     0   0        0        0.011        0.511   46.11650
    Air Heads       0   0        0        0.906        0.511   52.34146
    Almond Joy      0   1        0        0.465        0.767   50.34755

> Q1. How many different candy types are in this dataset? 85

``` r
nrow(candy)
```

    [1] 85

> Q2. How many fruity candy types are in the dataset? 38

``` r
sum(candy$fruity)
```

    [1] 38

``` r
candy["Twix", ]$winpercent
```

    [1] 81.64291

``` r
library(dplyr)
```

    Attaching package: 'dplyr'

    The following objects are masked from 'package:stats':

        filter, lag

    The following objects are masked from 'package:base':

        intersect, setdiff, setequal, union

``` r
candy |> 
  filter(row.names(candy)=="Twix") |> 
  select(winpercent)
```

         winpercent
    Twix   81.64291

> Q3. What is your favorite candy (other than Twix) in the dataset and
> what is it’s winpercent value? 50.35%

``` r
round(candy["Almond Joy", ]$winpercent, 2)
```

    [1] 50.35

``` r
candy |>
  filter(row.names(candy)=="Almond Joy") |>
  select(winpercent)
```

               winpercent
    Almond Joy   50.34755

> Q4. What is the winpercent value for “Kit Kat”? 76.77%

``` r
round(candy["Kit Kat", ]$winpercent, 2)
```

    [1] 76.77

> Q5. What is the winpercent value for “Tootsie Roll Snack Bars”? 49.65%

``` r
round(candy["Tootsie Roll Snack Bars", ]$winpercent, 2)
```

    [1] 49.65

``` r
library(skimr)
skim(candy)
```

|                                                  |       |
|:-------------------------------------------------|:------|
| Name                                             | candy |
| Number of rows                                   | 85    |
| Number of columns                                | 12    |
| \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_   |       |
| Column type frequency:                           |       |
| numeric                                          | 12    |
| \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ |       |
| Group variables                                  | None  |

Data summary

**Variable type: numeric**

| skim_variable | n_missing | complete_rate | mean | sd | p0 | p25 | p50 | p75 | p100 | hist |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---|
| chocolate | 0 | 1 | 0.44 | 0.50 | 0.00 | 0.00 | 0.00 | 1.00 | 1.00 | ▇▁▁▁▆ |
| fruity | 0 | 1 | 0.45 | 0.50 | 0.00 | 0.00 | 0.00 | 1.00 | 1.00 | ▇▁▁▁▆ |
| caramel | 0 | 1 | 0.16 | 0.37 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| peanutyalmondy | 0 | 1 | 0.16 | 0.37 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| nougat | 0 | 1 | 0.08 | 0.28 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▁ |
| crispedricewafer | 0 | 1 | 0.08 | 0.28 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▁ |
| hard | 0 | 1 | 0.18 | 0.38 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| bar | 0 | 1 | 0.25 | 0.43 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| pluribus | 0 | 1 | 0.52 | 0.50 | 0.00 | 0.00 | 1.00 | 1.00 | 1.00 | ▇▁▁▁▇ |
| sugarpercent | 0 | 1 | 0.48 | 0.28 | 0.01 | 0.22 | 0.47 | 0.73 | 0.99 | ▇▇▇▇▆ |
| pricepercent | 0 | 1 | 0.47 | 0.29 | 0.01 | 0.26 | 0.47 | 0.65 | 0.98 | ▇▇▇▇▆ |
| winpercent | 0 | 1 | 50.32 | 14.71 | 22.45 | 39.14 | 47.83 | 59.86 | 84.18 | ▃▇▆▅▂ |

## Exploratory analysis

> Q8. Plot a histogram of winpercent values using both base R and
> ggplot2.

``` r
hist(candy$winpercent, breaks = 50)
```

![](class10_files/figure-commonmark/unnamed-chunk-11-1.png)

``` r
library(ggplot2)
ggplot(candy, aes(winpercent)) +
  geom_histogram()
```

    `stat_bin()` using `bins = 30`. Pick better value `binwidth`.

![](class10_files/figure-commonmark/unnamed-chunk-12-1.png)

> Q9. Is the distribution of winpercent values symmetrical? I do not
> think so. Most candies are between 30 and 60.

> Q10. Is the center of the distribution above or below 50%? The median
> is 47.83. The mean is 50.32. I would choose Median, so below 50%.

``` r
summary(candy$winpercent)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      22.45   39.14   47.83   50.32   59.86   84.18 

> Q11. On average is chocolate candy higher or lower ranked than fruit
> candy? Chocolaty is higher on average

``` r
#candy$winpercent[as.logical(candy$nougat)]
choco <- candy$winpercent[as.logical(candy$chocolate)]
fruity <- candy$winpercent[as.logical(candy$fruity)]
mean(choco)
```

    [1] 60.92153

``` r
mean(fruity)
```

    [1] 44.11974

> Q12. Is this difference statistically significant? It is statistically
> significant with the p-value = 2.871e-08

``` r
t.test(choco, fruity)
```

        Welch Two Sample t-test

    data:  choco and fruity
    t = 6.2582, df = 68.882, p-value = 2.871e-08
    alternative hypothesis: true difference in means is not equal to 0
    95 percent confidence interval:
     11.44563 22.15795
    sample estimates:
    mean of x mean of y 
     60.92153  44.11974 

## Overall Candy Rankings

> Q13. What are the five least liked candy types in this set?

``` r
head(candy[order(candy$winpercent), ], n=5)
```

                       chocolate fruity caramel peanutyalmondy nougat
    Nik L Nip                  0      1       0              0      0
    Boston Baked Beans         0      0       0              1      0
    Chiclets                   0      1       0              0      0
    Super Bubble               0      1       0              0      0
    Jawbusters                 0      1       0              0      0
                       crispedricewafer hard bar pluribus sugarpercent pricepercent
    Nik L Nip                         0    0   0        1        0.197        0.976
    Boston Baked Beans                0    0   0        1        0.313        0.511
    Chiclets                          0    0   0        1        0.046        0.325
    Super Bubble                      0    0   0        0        0.162        0.116
    Jawbusters                        0    1   0        1        0.093        0.511
                       winpercent
    Nik L Nip            22.44534
    Boston Baked Beans   23.41782
    Chiclets             24.52499
    Super Bubble         27.30386
    Jawbusters           28.12744

``` r
candy |> arrange(winpercent) |> head(5)
```

                       chocolate fruity caramel peanutyalmondy nougat
    Nik L Nip                  0      1       0              0      0
    Boston Baked Beans         0      0       0              1      0
    Chiclets                   0      1       0              0      0
    Super Bubble               0      1       0              0      0
    Jawbusters                 0      1       0              0      0
                       crispedricewafer hard bar pluribus sugarpercent pricepercent
    Nik L Nip                         0    0   0        1        0.197        0.976
    Boston Baked Beans                0    0   0        1        0.313        0.511
    Chiclets                          0    0   0        1        0.046        0.325
    Super Bubble                      0    0   0        0        0.162        0.116
    Jawbusters                        0    1   0        1        0.093        0.511
                       winpercent
    Nik L Nip            22.44534
    Boston Baked Beans   23.41782
    Chiclets             24.52499
    Super Bubble         27.30386
    Jawbusters           28.12744

> Q14. What are the top 5 all time favorite candy types out of this set?
> Reese’s Peanut Butter cup (1st place) Reese’s Miniatures (2nd) Twix
> (3rd) Kit Kat (4th) Snickers (5th)

``` r
head(candy[order(candy$winpercent, decreasing = TRUE), ], n=5)
```

                              chocolate fruity caramel peanutyalmondy nougat
    Reese's Peanut Butter cup         1      0       0              1      0
    Reese's Miniatures                1      0       0              1      0
    Twix                              1      0       1              0      0
    Kit Kat                           1      0       0              0      0
    Snickers                          1      0       1              1      1
                              crispedricewafer hard bar pluribus sugarpercent
    Reese's Peanut Butter cup                0    0   0        0        0.720
    Reese's Miniatures                       0    0   0        0        0.034
    Twix                                     1    0   1        0        0.546
    Kit Kat                                  1    0   1        0        0.313
    Snickers                                 0    0   1        0        0.546
                              pricepercent winpercent
    Reese's Peanut Butter cup        0.651   84.18029
    Reese's Miniatures               0.279   81.86626
    Twix                             0.906   81.64291
    Kit Kat                          0.511   76.76860
    Snickers                         0.651   76.67378

``` r
candy |> arrange(winpercent) |> tail(5)
```

                              chocolate fruity caramel peanutyalmondy nougat
    Snickers                          1      0       1              1      1
    Kit Kat                           1      0       0              0      0
    Twix                              1      0       1              0      0
    Reese's Miniatures                1      0       0              1      0
    Reese's Peanut Butter cup         1      0       0              1      0
                              crispedricewafer hard bar pluribus sugarpercent
    Snickers                                 0    0   1        0        0.546
    Kit Kat                                  1    0   1        0        0.313
    Twix                                     1    0   1        0        0.546
    Reese's Miniatures                       0    0   0        0        0.034
    Reese's Peanut Butter cup                0    0   0        0        0.720
                              pricepercent winpercent
    Snickers                         0.651   76.67378
    Kit Kat                          0.511   76.76860
    Twix                             0.906   81.64291
    Reese's Miniatures               0.279   81.86626
    Reese's Peanut Butter cup        0.651   84.18029

> Q15. Make a first barplot of candy ranking based on winpercent values.

``` r
library(ggplot2)

ggplot(candy) + 
  aes(winpercent, rownames(candy)) +
  geom_col()
```

![](class10_files/figure-commonmark/unnamed-chunk-20-1.png)

> Q16. This is quite ugly, use the reorder() function to get the bars
> sorted by winpercent?

``` r
ggplot(candy) + 
  aes(winpercent, reorder(rownames(candy), winpercent)) +
  geom_col()
```

![](class10_files/figure-commonmark/unnamed-chunk-21-1.png)

``` r
my_cols=rep("black", nrow(candy))
my_cols[as.logical(candy$chocolate)] = "chocolate"
my_cols[as.logical(candy$bar)] = "brown"
my_cols[as.logical(candy$fruity)] = "red"
```

``` r
ggplot(candy) + 
  aes(winpercent, reorder(rownames(candy),winpercent)) +
  geom_col(fill=my_cols) +
  ylab("")
```

![](class10_files/figure-commonmark/unnamed-chunk-23-1.png)

> Q17. What is the worst ranked chocolate candy? Sixiets

> Q18. What is the best ranked fruity candy? Starburst

## Taking a look at pricepercent

``` r
library(ggrepel)

ggplot(candy) +
  aes(winpercent, pricepercent, label=rownames(candy)) +
  geom_point(col=my_cols) + 
  geom_text_repel(col=my_cols, size=3.3, max.overlaps = 5)
```

![](class10_files/figure-commonmark/unnamed-chunk-24-1.png)

> Q19. Which candy type is the highest ranked in terms of winpercent for
> the least money - i.e. offers the most bang for your buck? Reese’s
> Miniatures

``` r
candy |>
  filter(pricepercent < 0.3) |>
  arrange(desc(winpercent)) |>
  head()
```

                       chocolate fruity caramel peanutyalmondy nougat
    Reese's Miniatures         1      0       0              1      0
    Starburst                  0      1       0              0      0
    Skittles original          0      1       0              0      0
    Sour Patch Kids            0      1       0              0      0
    Hershey's Kisses           1      0       0              0      0
    Skittles wildberry         0      1       0              0      0
                       crispedricewafer hard bar pluribus sugarpercent pricepercent
    Reese's Miniatures                0    0   0        0        0.034        0.279
    Starburst                         0    0   0        1        0.151        0.220
    Skittles original                 0    0   0        1        0.941        0.220
    Sour Patch Kids                   0    0   0        1        0.069        0.116
    Hershey's Kisses                  0    0   0        1        0.127        0.093
    Skittles wildberry                0    0   0        1        0.941        0.220
                       winpercent
    Reese's Miniatures   81.86626
    Starburst            67.03763
    Skittles original    63.08514
    Sour Patch Kids      59.86400
    Hershey's Kisses     55.37545
    Skittles wildberry   55.10370

> Q20. What are the top 5 most expensive candy types in the dataset and
> of these which is the least popular? Nik L Nip, Nestle Smarties, Ring
> pop, Hershey’s Krackel, Hershey’s Milk Chocolate, Hershey’s Special
> Dark. Nik L Nip is the least popular (winpercent = 22.45)

``` r
candy |>
  arrange(desc(pricepercent)) |>
  head()
```

                             chocolate fruity caramel peanutyalmondy nougat
    Nik L Nip                        0      1       0              0      0
    Nestle Smarties                  1      0       0              0      0
    Ring pop                         0      1       0              0      0
    Hershey's Krackel                1      0       0              0      0
    Hershey's Milk Chocolate         1      0       0              0      0
    Hershey's Special Dark           1      0       0              0      0
                             crispedricewafer hard bar pluribus sugarpercent
    Nik L Nip                               0    0   0        1        0.197
    Nestle Smarties                         0    0   0        1        0.267
    Ring pop                                0    1   0        0        0.732
    Hershey's Krackel                       1    0   1        0        0.430
    Hershey's Milk Chocolate                0    0   1        0        0.430
    Hershey's Special Dark                  0    0   1        0        0.430
                             pricepercent winpercent
    Nik L Nip                       0.976   22.44534
    Nestle Smarties                 0.976   37.88719
    Ring pop                        0.965   35.29076
    Hershey's Krackel               0.918   62.28448
    Hershey's Milk Chocolate        0.918   56.49050
    Hershey's Special Dark          0.918   59.23612

## Exploring the correlation structure

``` r
library(corrplot)
```

    corrplot 0.95 loaded

``` r
cij <- cor(candy)
corrplot(cij)
```

![](class10_files/figure-commonmark/unnamed-chunk-27-1.png)

> Q22. Examining this plot what two variables are anti-correlated
> (i.e. have minus values)? Chocolate and fruity

> Q23. Use your corrplot result to make a prediction: which variables do
> you expect will have the largest contributions (i.e. loadings) to PC1
> (i.e., drive the most separation between candies along the first
> principal component)? Both big blue dots and big red dots (chocolate,
> bar, winpercent AND fruity, pluribus)

## Principal Component Analysis

``` r
pca <- prcomp(candy, scale=TRUE)
summary(pca)
```

    Importance of components:
                              PC1    PC2    PC3     PC4    PC5     PC6     PC7
    Standard deviation     2.0788 1.1378 1.1092 1.07533 0.9518 0.81923 0.81530
    Proportion of Variance 0.3601 0.1079 0.1025 0.09636 0.0755 0.05593 0.05539
    Cumulative Proportion  0.3601 0.4680 0.5705 0.66688 0.7424 0.79830 0.85369
                               PC8     PC9    PC10    PC11    PC12
    Standard deviation     0.74530 0.67824 0.62349 0.43974 0.39760
    Proportion of Variance 0.04629 0.03833 0.03239 0.01611 0.01317
    Cumulative Proportion  0.89998 0.93832 0.97071 0.98683 1.00000

``` r
ggplot(pca$x) +
  aes(PC1, PC2) +
  geom_point(col= my_cols)
```

![](class10_files/figure-commonmark/unnamed-chunk-29-1.png)

``` r
# Make a new data-frame with our PCA results and candy data
my_data <- cbind(candy, pca$x)
```

``` r
p <- ggplot(my_data) + 
        aes(x=PC1, y=PC2, 
            size=winpercent/100,  
            text=rownames(my_data),
            label=rownames(my_data)) +
        geom_point(col=my_cols)+
geom_text_repel(col=my_cols, size=3.3, max.overlaps = 5)

p
```

![](class10_files/figure-commonmark/unnamed-chunk-31-1.png)

> Q24. Complete the code to generate the “Halloween Candy PCA Space Map”
> above. Be sure to have legable labels along with a plot title and
> subtitle:

``` r
p + geom_text_repel(size=3.3, col=my_cols, max.overlaps = 5)  + 
  theme(legend.position = "none") +
  labs(title="Halloween Candy PCA Space Map",
       subtitle = "Colored by type: chocolate bar (dark brown), chocolate other (light brown), fruity (red), other (black)",
       caption = "Data from 538")
```

![](class10_files/figure-commonmark/unnamed-chunk-32-1.png)

``` r
#library(plotly)
#ggplotly(p)
```

``` r
ggplot(pca$rotation) +
  aes(PC1, reorder(rownames(pca$rotation), PC1)) +
  geom_col()
```

![](class10_files/figure-commonmark/unnamed-chunk-34-1.png)

> Q25. Complete the code to generate the loadings plot above. What
> original variables are picked up strongly by PC1 in the positive
> direction? Do these make sense to you? Where did you see this
> relationship highlighted previously? Fruity, pluribus and hard were
> picked up strongly in the positive direction They make sense because
> they describe candy’s texture: fruity, hard candies sold many in one
> bag. They appeared before in the correlation matrix: fruity correlates
> positively with hard and pluribus.

> Q26. Based on your exploratory analysis, correlation findings, and PCA
> results, what combination of characteristics appears to make a
> “winning” candy? How do these different analyses (visualization,
> correlation, PCA) support or complement each other in reaching this
> conclusion? A “winning” candy tends to be chocolate, combined with bar
> or peanutyalmondy or caramel or nougat, and not fruity, hard, or
> pluribus. The top five Visualization: chocolate candies were mostly at
> the top of the winpercent barplot. The t-test showed chocolate beats
> fruity. Correlation: winpercent correlates most positively with
> chocolate, peanutyalmondy, and then bar, and negatively with fruity,
> hard and pluribus. PCA: winpercent is in the same side of PC1 as
> chocolate and bar, opposite to fruity, pluribus and hard.

## PCA from Scratch on a mystery dataset

``` r
# Read a mystery 3D dataset - what could it be?
m <- read.csv("mystery.csv")
head(m)
```

         x    y    z
    1 40.6 28.3 -1.1
    2 40.1 30.4 -1.1
    3 40.7 31.1 -1.1
    4 42.0 30.4 -1.1
    5 43.5 28.3 -1.1
    6 37.5 28.3 14.5

``` r
library(scatterplot3d)
scatterplot3d(m)
```

![](class10_files/figure-commonmark/unnamed-chunk-36-1.png)

> Q27. Hmm… can you tell what the mystery dataset represents from this
> 3D plot? Hint: It is something that goes well with chocolate in
> Barry’s opnion. Not yet. Maybe coffee or tea?

``` r
# Step 1: Compute the covariance matrix
cij <- cov(m)
cij
```

                 x           y           z
    x 2036.5727580 134.9131571  -0.2923907
    y  134.9131571 761.6970573   0.0343026
    z   -0.2923907   0.0343026 553.4070615

``` r
# Step 2: Eigen decomposition of the covariance matrix
ans <- eigen(cij)

eigenval <- ans$values   # variance captured by each PC
eigenvec <- ans$vectors  # the new axes (principal components)

# How much variance does each PC capture?
round(cumsum(eigenval) / sum(eigenval) * 100, 2)
```

    [1]  61.18  83.49 100.00

> Q28. What percentage of the total variance is captured by the first
> two principal components together? Does this seem like enough to get a
> meaningful 2D representation of a 3D object? 83.49% of the total
> variance is captured by the first two PCs. I am not sure, maybe no?

``` r
# Step 3: Project data onto the top 2 eigenvectors
scores <- as.matrix(m) %*% eigenvec[, 1:2]

# Set some colnames for easier plotting
colnames(scores) <- c("PC1", "PC2")
```

``` r
ggplot(-scores) +
  aes(PC1, PC2) +
  geom_point()
```

![](class10_files/figure-commonmark/unnamed-chunk-40-1.png)

> Q29. What is the mystery dataset? Does it make sense that PCA was able
> to recover a recognizable 2D view from 3D data? What has been “lost”
> in the reduction from 3D to 2D? Seems like flipped upside-down teapot.

``` r
# Verify with prcomp() - note no scaling needed here
p <- prcomp(m)
summary(p)
```

    Importance of components:
                               PC1     PC2     PC3
    Standard deviation     45.2846 27.3418 23.5246
    Proportion of Variance  0.6118  0.2230  0.1651
    Cumulative Proportion   0.6118  0.8349  1.0000

``` r
ggplot(p$x) +
  aes(PC1, PC2) +
  geom_point(size=2, col="steelblue", alpha=0.5) +
  labs(title="Mystery dataset: PCA projection",
       subtitle="3D structure recovered in 2D") +
  theme_bw()
```

![](class10_files/figure-commonmark/unnamed-chunk-42-1.png)

> Q30. Do the results from prcomp() match your manual eigen
> decomposition? The scores may differ in sign (direction) — this is
> normal and does not affect interpretation. Why do you think this is?
> Teapot! Eigenvector only defines a direction. Flipping a PC mirrors
> the plot without changing distances.

## Summary

``` r
losers  <- candy[which(candy$winpercent < 50), ]
winners <- candy[which(candy$winpercent >= 50), ]

mean(winners$pricepercent)
```

    [1] 0.580359

``` r
mean(losers$pricepercent)
```

    [1] 0.3743696

``` r
t.test(winners$pricepercent, losers$pricepercent)
```

        Welch Two Sample t-test

    data:  winners$pricepercent and losers$pricepercent
    t = 3.5653, df = 82.798, p-value = 0.0006068
    alternative hypothesis: true difference in means is not equal to 0
    95 percent confidence interval:
     0.09107157 0.32090727
    sample estimates:
    mean of x mean of y 
    0.5803590 0.3743696 

> Q31. Are popular candies more expensive? In other words: is price
> significantly different between “winners” and “losers”? List both
> average values and a P-value along with your answer. Winners’ mean =
> 0.58 Losers’ mean = 0.37, and the difference is statistically
> significant (p-value = 0.0006068)

> Q32. Are candies with more sugar more likely to be popular? What is
> your interpretation of the means and P-value in this case? More sugar
> does not seem to be make the candy popular. Not significant (p-value =
> 0.09373).

``` r
mean(winners$sugarpercent)
```

    [1] 0.5343077

``` r
mean(losers$sugarpercent)
```

    [1] 0.4314565

``` r
t.test(winners$sugarpercent, losers$sugarpercent)
```

        Welch Two Sample t-test

    data:  winners$sugarpercent and losers$sugarpercent
    t = 1.6958, df = 81.799, p-value = 0.09373
    alternative hypothesis: true difference in means is not equal to 0
    95 percent confidence interval:
     -0.01780701  0.22350935
    sample estimates:
    mean of x mean of y 
    0.5343077 0.4314565 
