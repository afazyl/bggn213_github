# Class 17: Genome informatics
Adina Fazyl

``` r
url <- "https://bioboot.github.io/bggn213_W19/class-material/rs8067378_ENSG00000172057.6.txt"
expr <- read.table(url, header = TRUE)
```

``` r
head(expr)
```

       sample geno      exp
    1 HG00367  A/G 28.96038
    2 NA20768  A/G 20.24449
    3 HG00361  A/A 31.32628
    4 HG00135  A/A 34.11169
    5 NA18870  G/G 18.25141
    6 NA11993  A/A 32.89721

``` r
summary(expr)
```

           sample           geno          exp        
     Length   :462   Length   :462   Min.   : 6.675  
     N.unique :462   N.unique :  3   1st Qu.:20.004  
     N.blank  :  0   N.blank  :  0   Median :25.116  
     Min.nchar:  7   Min.nchar:  3   Mean   :25.640  
     Max.nchar:  7   Max.nchar:  3   3rd Qu.:30.779  
                                     Max.   :51.518  

``` r
table(expr$geno)
```

    A/A A/G G/G 
    108 233 121 

``` r
tapply(expr$exp, expr$geno, median)
```

         A/A      A/G      G/G 
    31.24847 25.06486 20.07363 

``` r
tapply(expr$exp, expr$geno, summary)
```

    $`A/A`
       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      11.40   27.02   31.25   31.82   35.92   51.52 

    $`A/G`
       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      7.075  20.626  25.065  25.397  30.552  48.034 

    $`G/G`
       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      6.675  16.903  20.074  20.594  24.457  33.956 

> Q13. Read this file into R and determine the sample size for each
> genotype and their corresponding median expression levels for each of
> these genotypes.

> Answer: Across the 462 total samples in the population dataset, the
> sample sizes and corresponding median ORMDL3 expression levels: A/A:
> n=108 samples, median expression = 31.25 A/G: n=233 samples, median
> expression = 25.06 G/G:n=121 samples, median expression = 20.07

``` r
plot <- boxplot(exp ~ geno, data = expr,
              xlab = "Genotype",
              ylab = "Expression",
             # main = "ORMDL3 Expression by rs8067378 Genotype",
              col = c("orange", "green", "blue"),
              notch = TRUE)
```

![](class17_files/figure-commonmark/unnamed-chunk-6-1.png)

``` r
plot$n
```

    [1] 108 233 121

``` r
plot$stats[3, ]
```

    [1] 31.24847 25.06486 20.07363

``` r
library(ggplot2)

ggplot(expr, aes(x = geno, y = exp, fill = geno)) +
  geom_boxplot(notch = TRUE, outlier.shape = NA) +
  geom_jitter() +
  labs(x = "Genotype", y = "Expression") +
  theme(legend.position = "none")
```

![](class17_files/figure-commonmark/unnamed-chunk-8-1.png)

> Q14. Generate a boxplot with a box per genotype, what could you infer
> from the relative expression value between A/A and G/G displayed in
> this plot? Does the SNP effect the expression of ORMDL3?

> Answer: Individuals with the A/A genotype show substantially higher
> ORMDL3 expression (median 31.25) than individuals homozygous for the
> G/G genotype (median 20.07). Heterozygous A/G individuals display
> intermediate expression levels (median 25.06). Yes, the SNP affects
> ORMDL3 expression in an additive manner (A/A \> A/G \> G/G), where
> carrying one or two copies of the asthma-associated G allele is
> associated with progressively reduced ORMDL3 expression.
