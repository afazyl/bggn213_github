# class07: Machine Learning 1
Adina Fazyl

## Background

Today we will explore some unsupervised machine learning methods that
are very popular in bioinformatics, including clustering and
dimensionality reduction methods.

## K-means clustering

The main function in “base R” for K-means is called `kmeans()`.

Before going to deep, let’s make up some data to cluster where we know
what the answer should be. For this we can use the `rnorm()` function.

``` r
rnorm(10)
```

     [1] -0.66638667  0.88402752 -1.80376859 -0.03011553 -1.56856184  0.10112250
     [7] -0.07175633  1.77364193  0.46366666 -0.73663674

``` r
hist(rnorm(10000, mean = -100, sd = 100))
```

![](Class07_files/figure-commonmark/unnamed-chunk-2-1.png)

> Q. Return 30 numbers centered at +3 and another 30 centered at -3:

``` r
x <- C(rnorm(30, mean = 3),
       rnorm(30, mean = -3))
```

``` r
rev( letters)
```

     [1] "z" "y" "x" "w" "v" "u" "t" "s" "r" "q" "p" "o" "n" "m" "l" "k" "j" "i" "h"
    [20] "g" "f" "e" "d" "c" "b" "a"

``` r
z <- cbind(x=x, y=rev(x))
z
```

           x  y
     [1,] 25 26
     [2,] 29 14
     [3,] 22  8
     [4,]  3 23
     [5,] 27 21
     [6,] 17 10
     [7,] 13 28
     [8,]  1  7
     [9,]  4 16
    [10,] 19 24
    [11,] 12 18
    [12,] 30  5
    [13,] 20 15
    [14,] 11  6
    [15,]  9  2
    [16,]  2  9
    [17,]  6 11
    [18,] 15 20
    [19,]  5 30
    [20,] 18 12
    [21,] 24 19
    [22,] 16  4
    [23,]  7  1
    [24,] 28 13
    [25,] 10 17
    [26,] 21 27
    [27,] 23  3
    [28,]  8 22
    [29,] 14 29
    [30,] 26 25

``` r
x <- c(rnorm(30, mean = 3),
       rnorm(30, mean = -3))

z <- cbind(x=x, y=rev(x))
plot(z)
```

![](Class07_files/figure-commonmark/unnamed-chunk-6-1.png)

``` r
k <- kmeans(z, centers = 2)
```

> Q. How do you get at the main clustering result (i.e. the “clustering
> vector” aka “membership vector” or “cluster”)

``` r
k$cluster
```

     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

``` r
k$centers
```

              x         y
    1 -2.726265  3.152816
    2  3.152816 -2.726265

``` r
k$iter
```

    [1] 1

> Q. Make a results figure showing our data colore by cluster membership
> and bonus points ass the cluster centers in a different color.

``` r
plot(z, col=k$cluster)
points(k$centers, col="magenta", pch=16, cex=2)
```

![](Class07_files/figure-commonmark/unnamed-chunk-9-1.png)

> Q. Run Kmeans agains and cluster into 4 groups and show the results
> figure as above.

``` r
k2 <- kmeans(z, centers = 4)
k2
```

    K-means clustering with 4 clusters of sizes 9, 21, 21, 9

    Cluster means:
              x         y
    1 -4.092546  2.827393
    2 -2.140716  3.292283
    3  3.292283 -2.140716
    4  2.827393 -4.092546

    Clustering vector:
     [1] 4 3 3 3 4 3 3 3 3 3 3 3 4 3 3 3 3 3 4 4 3 3 4 3 3 4 3 4 4 3 2 1 1 2 1 2 2 1
    [39] 2 2 1 1 2 2 2 2 2 1 2 2 2 2 2 2 2 1 2 2 2 1

    Within cluster sum of squares by cluster:
    [1] 20.01897 18.42647 18.42647 20.01897
     (between_SS / total_SS =  93.4 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

``` r
plot(z, col=k2$cluster)
points(k2$centers, col="magenta", pch=16, cex=2)
```

![](Class07_files/figure-commonmark/unnamed-chunk-11-1.png)

> Q. Run kmeans with different values of `centers` between 1 and 10.

``` r
ans <- NULL

for(i in 1:10) {
  #cat(i, "\n")
 k3 <-  kmeans(z, centers = i)
  ans <- c(ans, k3$tot.withinss)
}
```

``` r
ans
```

     [1] 1164.52335  127.61546  102.17718   87.59567   62.23337   56.46441
     [7]   45.61893   37.59021   70.68128   32.30260

``` r
plot(ans, typ="o")
```

![](Class07_files/figure-commonmark/unnamed-chunk-14-1.png)

## Hierarchical Clustering

The main function for Hierarchical Clustering in base R is called
`hclust()`.

This function does not take our “raw” data for clustering rather you
must provide it with a “distance matrix” computed from your data.

``` r
d <- dist(z)
hc <- hclust(d)
hc
```

    Call:
    hclust(d = d)

    Cluster method   : complete 
    Distance         : euclidean 
    Number of objects: 60 

``` r
plot(hc)
abline (h=8, col="red")
```

![](Class07_files/figure-commonmark/unnamed-chunk-15-1.png)

We can “cut” our tree at a given hights to yield groupings
(i.e. clusters). In R, we can do this with the `cutree()`

``` r
cutree(hc, h=8)
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

We can also run `cutree()` with `k=2` instead of a given `h=` height
value.

``` r
grps <- cutree(hc, k=2)
grps
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

> Q. Make a results figure of our data `z` colored by our Hierarchical
> Clustering results:

``` r
plot(z, col="red")
```

![](Class07_files/figure-commonmark/unnamed-chunk-18-1.png)

## PCA

Here we play with some data on the unhealthy eating habits of folks from
the UK.

### Data import

``` r
url <- "https://tinyurl.com/UK-foods"
x <- read.csv(url)
x
```

                         X England Wales Scotland N.Ireland
    1               Cheese     105   103      103        66
    2        Carcass_meat      245   227      242       267
    3          Other_meat      685   803      750       586
    4                 Fish     147   160      122        93
    5       Fats_and_oils      193   235      184       209
    6               Sugars     156   175      147       139
    7      Fresh_potatoes      720   874      566      1033
    8           Fresh_Veg      253   265      171       143
    9           Other_Veg      488   570      418       355
    10 Processed_potatoes      198   203      220       187
    11      Processed_Veg      360   365      337       334
    12        Fresh_fruit     1102  1137      957       674
    13            Cereals     1472  1582     1462      1494
    14           Beverages      57    73       53        47
    15        Soft_drinks     1374  1256     1572      1506
    16   Alcoholic_drinks      375   475      458       135
    17      Confectionery       54    64       62        41

``` r
url <- "https://tinyurl.com/UK-foods"
x <- read.csv(url, row.names = 1)
x
```

                        England Wales Scotland N.Ireland
    Cheese                  105   103      103        66
    Carcass_meat            245   227      242       267
    Other_meat              685   803      750       586
    Fish                    147   160      122        93
    Fats_and_oils           193   235      184       209
    Sugars                  156   175      147       139
    Fresh_potatoes          720   874      566      1033
    Fresh_Veg               253   265      171       143
    Other_Veg               488   570      418       355
    Processed_potatoes      198   203      220       187
    Processed_Veg           360   365      337       334
    Fresh_fruit            1102  1137      957       674
    Cereals                1472  1582     1462      1494
    Beverages                57    73       53        47
    Soft_drinks            1374  1256     1572      1506
    Alcoholic_drinks        375   475      458       135
    Confectionery            54    64       62        41

``` r
barplot(as.matrix(x), beside=T, col=rainbow(nrow(x)))
axis(4, at = c(100, 1000))
```

![](Class07_files/figure-commonmark/unnamed-chunk-21-1.png)

A plot that is somewhat useful is a pairs plot:

``` r
pairs(x, col=rainbow(nrow(x)), pch=16)
```

![](Class07_files/figure-commonmark/unnamed-chunk-22-1.png)

``` r
library(pheatmap)
pheatmap(x)
```

![](Class07_files/figure-commonmark/unnamed-chunk-23-1.png)

## PCA to the rescue

The main function in “base R” for PCA is called `prcomp()`

For this function we will want to take the transpose of our data so we
analyze the foods.

``` r
t(x)
```

              Cheese Carcass_meat  Other_meat  Fish Fats_and_oils  Sugars
    England      105           245         685  147            193    156
    Wales        103           227         803  160            235    175
    Scotland     103           242         750  122            184    147
    N.Ireland     66           267         586   93            209    139
              Fresh_potatoes  Fresh_Veg  Other_Veg  Processed_potatoes 
    England               720        253        488                 198
    Wales                 874        265        570                 203
    Scotland              566        171        418                 220
    N.Ireland            1033        143        355                 187
              Processed_Veg  Fresh_fruit  Cereals  Beverages Soft_drinks 
    England              360         1102     1472        57         1374
    Wales                365         1137     1582        73         1256
    Scotland             337          957     1462        53         1572
    N.Ireland            334          674     1494        47         1506
              Alcoholic_drinks  Confectionery 
    England                 375             54
    Wales                   475             64
    Scotland                458             62
    N.Ireland               135             41

``` r
pca <- prcomp(t(x))
```

We can see how well our PCs are doing:

``` r
summary((pca))
```

    Importance of components:
                                PC1      PC2      PC3       PC4
    Standard deviation     324.1502 212.7478 73.87622 2.921e-14
    Proportion of Variance   0.6744   0.2905  0.03503 0.000e+00
    Cumulative Proportion    0.6744   0.9650  1.00000 1.000e+00

``` r
library(ggplot2)
```

Let’s make our main PC plot results figure:

``` r
pca$x
```

                     PC1         PC2        PC3           PC4
    England   -144.99315   -2.532999 105.768945 -9.152022e-15
    Wales     -240.52915 -224.646925 -56.475555  5.560040e-13
    Scotland   -91.86934  286.081786 -44.415495 -6.638419e-13
    N.Ireland  477.39164  -58.901862  -4.877895  1.329771e-13

``` r
ggplot(pca$x)+
  aes(PC1, PC2) +
  geom_point(col=c("orange", "red", "blue", "darkgreen"))
```

![](Class07_files/figure-commonmark/unnamed-chunk-29-1.png)

Finally, let’s plot the variable “loadings” i.e. how the original
variables contribute to the PC1.

``` r
pca$rotation
```

                                 PC1          PC2         PC3          PC4
    Cheese              -0.056955380  0.016012850  0.02394295 -0.409382587
    Carcass_meat         0.047927628  0.013915823  0.06367111  0.729481922
    Other_meat          -0.258916658 -0.015331138 -0.55384854  0.331001134
    Fish                -0.084414983 -0.050754947  0.03906481  0.022375878
    Fats_and_oils       -0.005193623 -0.095388656 -0.12522257  0.034512161
    Sugars              -0.037620983 -0.043021699 -0.03605745  0.024943337
    Fresh_potatoes       0.401402060 -0.715017078 -0.20668248  0.021396007
    Fresh_Veg           -0.151849942 -0.144900268  0.21382237  0.001606882
    Other_Veg           -0.243593729 -0.225450923 -0.05332841  0.031153231
    Processed_potatoes  -0.026886233  0.042850761 -0.07364902 -0.017379680
    Processed_Veg       -0.036488269 -0.045451802  0.05289191  0.021250980
    Fresh_fruit         -0.632640898 -0.177740743  0.40012865  0.227657348
    Cereals             -0.047702858 -0.212599678 -0.35884921  0.100043319
    Beverages           -0.026187756 -0.030560542 -0.04135860 -0.018382072
    Soft_drinks          0.232244140  0.555124311 -0.16942648  0.222319484
    Alcoholic_drinks    -0.463968168  0.113536523 -0.49858320 -0.273126013
    Confectionery       -0.029650201  0.005949921 -0.05232164  0.001890737

``` r
ggplot(pca$rotation) +
  aes(PC1, rownames(pca$rotation)) +
  geom_col(fill = "steelblue") +
  xlab("PC1 Loading Score") +
  ylab("") +
  theme_bw() +
  theme(axis.text.y = element_text(size = 9))
```

![](Class07_files/figure-commonmark/unnamed-chunk-31-1.png)
