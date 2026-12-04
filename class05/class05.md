# Class05: Data Visualization with GGPLOT
Adina Fazyl

- [Background](#background)
  - [Comparing base graphics with
    ggplot2](#comparing-base-graphics-with-ggplot2)
- [Gene Expression Plot](#gene-expression-plot)
- [The GapMinder data](#the-gapminder-data)

## Background

Today we are going to learn all about the **ggplot2** package in R.

There are tons of graphics packages in R.These include “base R graphics”
(like the `plot()` function we used last day) and add on packages like
**ggplot2**.

### Comparing base graphics with ggplot2

We can use the in-built data frame `cars` to play with plotting:

``` r
head(cars, 10)
```

       speed dist
    1      4    2
    2      4   10
    3      7    4
    4      7   22
    5      8   16
    6      9   10
    7     10   18
    8     10   26
    9     10   34
    10    11   17

``` r
plot (cars)
```

![](class05_files/figure-commonmark/unnamed-chunk-2-1.png)

Now with ggplot: First, I need to install the package with the
`installl.packages()`

> I do not want to run `install.packages("ggplot2")` in my quarto
> document as this will result in re-installing the package every time I
> render my report.

Every time I want to use a function from a given package, I need to load
it up with a `library()` call:

``` r
library (ggplot2)
ggplot(cars)
```

![](class05_files/figure-commonmark/unnamed-chunk-3-1.png)

Every ggplot needs at least three things:

- the **data** (data.frame we want to plot from)
- the **aesthetics** (how the columns of the input data map to the plot)
- the **geometry** (how you want the plot drawn, points, lines, etc.)

``` r
ggplot(data=cars) +
  aes(x=speed, y=dist) +
  geom_point() +
  geom_smooth(method = "lm", color = "purple") +
  theme_classic() +
  labs(x="Speed (MPH)", 
       y="Stopping Distance (ft)",
       title="Speed vs Stop Distance")
```

    `geom_smooth()` using formula = 'y ~ x'

![](class05_files/figure-commonmark/unnamed-chunk-4-1.png)

## Gene Expression Plot

Read the data from online:

``` r
url <- "https://bioboot.github.io/bimm143_S20/class-material/up_down_expression.txt"
genes <- read.delim(url)
head(genes)
```

            Gene Condition1 Condition2      State
    1      A4GNT -3.6808610 -3.4401355 unchanging
    2       AAAS  4.5479580  4.3864126 unchanging
    3      AASDH  3.7190695  3.4787276 unchanging
    4       AATF  5.0784720  5.0151916 unchanging
    5       AATK  0.4711421  0.5598642 unchanging
    6 AB015752.4 -3.6808610 -3.5921390 unchanging

``` r
my_plot <- ggplot(genes) + 
  aes(x=Condition1, y=Condition2, col=State) +
  geom_point() +
  scale_color_manual(values=c("blue", "grey", "red")) +
  labs(x="Control (no drug)", 
       y="Treated (with drug)",
       title="Gene Expression change",
       subtitle = "GLP-1 inhibitor from Novo")
```

``` r
my_plot + theme_classic()
```

![](class05_files/figure-commonmark/unnamed-chunk-7-1.png)

``` r
my_plot + facet_wrap(~State)
```

![](class05_files/figure-commonmark/unnamed-chunk-8-1.png)

``` r
library(patchwork)
# Setup some example plots 
p1 <- ggplot(mtcars) + geom_point(aes(mpg, disp))
p2 <- ggplot(mtcars) + geom_boxplot(aes(gear, disp, group = gear))
p3 <- ggplot(mtcars) + geom_smooth(aes(disp, qsec))
p4 <- ggplot(mtcars) + geom_bar(aes(carb))

# Use patchwork to combine them here:
(p1 | p2 | p3) /
      p4
```

    `geom_smooth()` using method = 'loess' and formula = 'y ~ x'

![](class05_files/figure-commonmark/unnamed-chunk-9-1.png)

``` r
(p1 | p2 ) /
  (p3 | p4)
```

    `geom_smooth()` using method = 'loess' and formula = 'y ~ x'

![](class05_files/figure-commonmark/unnamed-chunk-9-2.png)

``` r
p1 / (p2 | p3 | p4)
```

    `geom_smooth()` using method = 'loess' and formula = 'y ~ x'

![](class05_files/figure-commonmark/unnamed-chunk-9-3.png)

> How many genes are in this dataset?

``` r
nrow(genes)
```

    [1] 5196

> How many are “up” regulated?

``` r
head(genes)
```

            Gene Condition1 Condition2      State
    1      A4GNT -3.6808610 -3.4401355 unchanging
    2       AAAS  4.5479580  4.3864126 unchanging
    3      AASDH  3.7190695  3.4787276 unchanging
    4       AATF  5.0784720  5.0151916 unchanging
    5       AATK  0.4711421  0.5598642 unchanging
    6 AB015752.4 -3.6808610 -3.5921390 unchanging

``` r
#genes$State
table(genes$State)
```

          down unchanging         up 
            72       4997        127 

``` r
sum(genes$State=="up")
```

    [1] 127

> What percentage of genes are “down” regulated?

``` r
a = sum(genes$State=="down")
b = sum(genes$State=="down") + sum(genes$State!="down") 
round(a/b*100, 2)
```

    [1] 1.39

``` r
n.total <- nrow(genes)
n.down <- sum(genes$State == "down")
ans <- round(n.down/n.total *100, 2)
```

The percentage of down genes is 1.39%.

## The GapMinder data

The gapminder dataset is rather famous and has lots of stuff we can
plot.

``` r
# File location online
url <- "https://raw.githubusercontent.com/jennybc/gapminder/master/inst/extdata/gapminder.tsv"

gapminder <- read.delim(url)

head(gapminder)
```

          country continent year lifeExp      pop gdpPercap
    1 Afghanistan      Asia 1952  28.801  8425333  779.4453
    2 Afghanistan      Asia 1957  30.332  9240934  820.8530
    3 Afghanistan      Asia 1962  31.997 10267083  853.1007
    4 Afghanistan      Asia 1967  34.020 11537966  836.1971
    5 Afghanistan      Asia 1972  36.088 13079460  739.9811
    6 Afghanistan      Asia 1977  38.438 14880372  786.1134

> How many data entries are there in this dataset?

``` r
nrow(gapminder)
```

    [1] 1704

> How many countries are in this dataset?

``` r
length(unique(gapminder$country))
```

    [1] 142

``` r
ggplot(gapminder) +
  aes(x=gdpPercap, y=lifeExp, color=continent, size=pop) +
  geom_point(alpha=0.5) +
  facet_wrap(~continent)
```

![](class05_files/figure-commonmark/unnamed-chunk-17-1.png)

``` r
ggplot(gapminder) +
  aes(lifeExp, fill=continent) +
  geom_histogram() 
```

    `stat_bin()` using `bins = 30`. Pick better value `binwidth`.

![](class05_files/figure-commonmark/unnamed-chunk-18-1.png)

``` r
ggplot(gapminder) +
  aes(x=lifeExp, y=continent, fill=continent) +
  geom_boxplot() 
```

![](class05_files/figure-commonmark/unnamed-chunk-19-1.png)
