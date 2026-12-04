# Class 15: Essential UNIX for bioinformatics
Adina Fazyl

``` r
res <- read.delim( "results.tsv", header=FALSE)

# Set the colnames
colnames(res) <- c("qseqid", "sseqid", "pident",
                   "length", "mismatch", "gapopen",
                   "qstart", "qend", "sstart",
                   "send", "evalue", "bitscore")
```

Q6. From reading your results into R how many alignments did we generate
statistics for in total? how to answer this question in R? i would
answer this question by using the `nrow()` function in R, which returns
the number of rows in a data frame. Since each row in your `res` data
frame represents an alignment, you can find the total number of
alignments by running the following command:

``` r
nrow(res)
```

    [1] 52447

``` r
library(ggplot2)

ggplot(res, aes(x = bitscore)) +
  geom_histogram(binwidth = 25, fill = "red", colour = "white") +
  labs(x = "Bitscore", y = "Count", title = "BLAST hit bitscores")
```

![](Class15_files/figure-commonmark/unnamed-chunk-3-1.png)

``` r
summary(res$bitscore)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
       26.2   184.0   225.0   223.3   266.0   897.0 

``` r
ggplot(res, aes(x = pident, y = bitscore)) +
  geom_point(alpha = 0.1) +
  labs(x = "Percent identity", y = "Bitscore")
```

![](Class15_files/figure-commonmark/unnamed-chunk-5-1.png)

``` r
cor(res$pident, res$bitscore)
```

    [1] 0.4597778

``` r
cor(res$pident, res$bitscore, method = "spearman")
```

    [1] 0.4482557

``` r
p0<-ggplot(res, aes(x = length, y = bitscore)) +
  geom_point(alpha = 0.1) +
  geom_smooth(method = "lm", colour = "red") +
  labs(x = "Alignment length", y = "Bitscore")

cor(res$length, res$bitscore)
```

    [1] 0.628861

``` r
ggsave("q9_plot.png", plot = p0, width = 7, height = 5, dpi = 300)
```

    `geom_smooth()` using formula = 'y ~ x'

``` r
p<-ggplot(res, aes(x = pident * length, y = bitscore)) +
  geom_point(alpha = 0.1) +
  geom_smooth(method = "lm", colour = "red") +
  labs(x = "Percent Identity * Alignment Length", y = "Bit Score")
```

``` r
p2<-ggplot(res, aes(x = pident * length, y = -log(evalue))) +
  geom_point(alpha = 0.1) +
  geom_smooth(method = "lm", colour = "red") +
  labs(x = "Percent Identity * Alignment Length", y = "-log(E-value)")
```

``` r
ggsave("q10_plot.png", plot = p2, width = 7, height = 5, dpi = 300)
```

    `geom_smooth()` using formula = 'y ~ x'

    Warning: Removed 284 rows containing non-finite outside the scale range
    (`stat_smooth()`).
