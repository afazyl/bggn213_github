# Class19: Pertussis and the CMI-PB project
Adina Fazyl

- [Background](#background)
- [1. Investigating pertussis cases by
  year](#1-investigating-pertussis-cases-by-year)
- [2. A tale of two vaccines (wP &
  aP)](#2-a-tale-of-two-vaccines-wp--ap)
- [3. Exploring CMI-PB data](#3-exploring-cmi-pb-data)
  - [Joining multiple tables](#joining-multiple-tables)
- [4. Examine IgG Ab titer levels](#4-examine-igg-ab-titer-levels)
- [5. Obtaining CMI-PB RNASeq data](#5-obtaining-cmi-pb-rnaseq-data)

## Background

Pertussis (more commonly known as whooping cough) is a highly contagious
respiratory disease caused by the bacterium Bordetella pertussis.

## 1. Investigating pertussis cases by year

``` r
library(ggplot2)
library(dplyr)
library(readr)

cdc <- read_csv("pertussis.csv")
head(cdc)
```

    # A tibble: 6 × 3
       Year  Cases Status   
      <dbl>  <dbl> <chr>    
    1  1922 107473 Finalized
    2  1923 164191 Finalized
    3  1924 165418 Finalized
    4  1925 152003 Finalized
    5  1926 202210 Finalized
    6  1927 181411 Finalized

> Q1. Using either the archival file (pertussis.csv) or the most recent
> data on the NNDSS assign the CDC pertussis case number data to a data
> frame called cdc and use ggplot to make a plot of cases numbers over
> time. To this plot add a line for the introduction of the first
> pertussis vaccine in 1946. You can use the geom_vline() function to
> add this line.

``` r
baseplot<- ggplot(cdc) +
  aes(x = Year, y = Cases) +
  geom_point() +
  geom_line() +
 geom_vline(xintercept = 1946, linetype = "dashed", color = "blue") +
 scale_y_continuous(labels = scales::label_comma()) +
  labs(title = "Pertussis Cases by Year (1922-2025)",
       x = "Year", y = "Number of cases")

baseplot
```

![](Class19_files/figure-commonmark/unnamed-chunk-2-1.png)

## 2. A tale of two vaccines (wP & aP)

Two types of pertussis vaccines have been developed: whole-cell
pertussis (wP) and acellular pertussis (aP). The first vaccines were
composed of ‘whole cell’ (wP) inactivated bacteria. The latter aP
vaccines use purified antigens of the bacteria (the most important
pertussis components for our immune system)

> Q2. Using the ggplot geom_vline() function add lines to your previous
> plot for the 1992 switch to the aP vaccine (DTaP), along with the
> roll-out of “booster shots” in 2005 (Tdap). You can also add a line
> for your birthday or any other notable event that you think might be
> relevant. See example in the hint below. What do you notice about case
> numbers around these events?

``` r
baseplot +
  geom_vline(xintercept = 1992, linetype = "dashed", color = "red")+
  geom_vline(xintercept = 2005, linetype = "dashed", color = "darkgreen")+
  geom_vline(xintercept = 1999, linetype = "dashed", color = "orange")
```

![](Class19_files/figure-commonmark/unnamed-chunk-3-1.png)

> Q3. Describe in your own words what happened after the introduction of
> the aP vaccine? Do you have a possible explanation for the observed
> trend? Discuss this with your classmates and/or instructor. Answer:
> Immunity induced by aP wanes faster than the one by wP.

## 3. Exploring CMI-PB data

Why is this vaccine-preventable disease on the upswing? To answer this
question we need to investigate the mechanisms underlying waning
protection against pertussis. This requires evaluation of
pertussis-specific immune responses over time in wP and aP vaccinated
individuals.

The CMI-PB project aims to provide the scientific community with this
very information. In particular, CMI-PB tracks and makes freely
available long-term humoral and cellular immune response data for a
large number of individuals who received either DTwP or DTaP combination
vaccines in infancy followed by Tdap booster vaccinations.

The project website returns data vua a JSON format API that we can read
with the help of the **jsonlite** package.

Install: `install.packages("jsonlite")`

``` r
library(jsonlite)

subject <- read_json("https://www.cmi-pb.org/api/v5_1/subject", simplifyVector = TRUE)

head(subject)
```

      subject_id infancy_vac biological_sex              ethnicity  race
    1          1          wP         Female Not Hispanic or Latino White
    2          2          wP         Female Not Hispanic or Latino White
    3          3          wP         Female                Unknown White
    4          4          wP           Male Not Hispanic or Latino Asian
    5          5          wP           Male Not Hispanic or Latino Asian
    6          6          wP         Female Not Hispanic or Latino White
      year_of_birth date_of_boost      dataset
    1    1986-01-01    2016-09-12 2020_dataset
    2    1968-01-01    2019-01-28 2020_dataset
    3    1983-01-01    2016-10-10 2020_dataset
    4    1988-01-01    2016-08-29 2020_dataset
    5    1991-01-01    2016-08-29 2020_dataset
    6    1988-01-01    2016-10-10 2020_dataset

> Q4. How many aP and wP infancy vaccinated subjects are in the dataset?
> Answer: 87 aP and 85 wP

``` r
nrow(subject)
```

    [1] 172

``` r
table(subject$infancy_vac)
```

    aP wP 
    87 85 

> Q5. How many Male and Female subjects/patients are in the dataset?
> Answer: 112 Female and 60 Males

``` r
table (subject$biological_sex)
```

    Female   Male 
       112     60 

> Q6. What is the breakdown of race and biological sex (e.g. number of
> Asian females, White males etc…)?

``` r
table(subject$race, subject$biological_sex) 
```

                                               
                                                Female Male
      American Indian/Alaska Native                  0    1
      Asian                                         32   12
      Black or African American                      2    3
      More Than One Race                            15    4
      Native Hawaiian or Other Pacific Islander      1    1
      Unknown or Not Reported                       14    7
      White                                         48   32

``` r
library(lubridate)
today() #What is today’s date
```

    [1] "2026-12-04"

``` r
today() - ymd("2000-01-01") #How many days have passed since new year 2000
```

    Time difference of 9834 days

``` r
today() - ymd("1999-01-04") #My age in days
```

    Time difference of 10196 days

``` r
time_length( today() - ymd("2000-01-01"),  "years") #What is this in years?
```

    [1] 26.92402

Note that here we are using the ymd() function to tell lubridate the
format of our particular date and then the time_length() function to
convert days to years.

> Q7. Using this approach determine (i) the average age of wP
> individuals, (ii) the average age of aP individuals; and (iii) are
> they significantly different? Answer: the average age of wP
> individuals = 38, the average age of aP individuals = 29

``` r
# Use todays date to calculate age in days
subject$age <- today() - ymd(subject$year_of_birth)
subject$age
```

    Time differences in days
      [1] 14947 21522 16043 14217 13121 14217 16773 15312 11295 16408 14947 16408
     [13] 10929 12390 13851 14582 17139 10929 12025 16773 16043 15312 13121 12756
     [25] 14217 16043 10929 16408 10929 14217 13851 10929 13486 16043 13121 10929
     [37] 10564 10929 15312 12025 15312 10929 10564 10564 10929 10564 11295 10564
     [49] 10929 10929 10929 10564 10564 10929 10929 10929 11295 10929 10929 10929
     [61] 14582 12390 11660 12390 13486 18600 20061 20061 13486 10564 10564 13121
     [73] 11660 11660 10564 10564 14217 12390 14582 12756 12390 10564 10199 10929
     [85]  9834 10564  9834  9834 10929 10199 10564  9834 11295 10199 10564  9834
     [97] 14947 12390 10199  9468  8738  8738 12025 13851 12025 11295 10564 11660
    [109] 13851 10929 11295 11295 11295 13486  9103  9834 12025 10564 10564 11660
    [121]  9834 10199 11295  9834 12390 12390 11295 12025 13121 11295 10564 11660
    [133] 10929 13486 11660 11660 10564  9834 12390  9468 11295 13121  8738 10199
    [145]  9103 12756  9834 14217 13121 13121 12756 11660 10564 10929 10929  9468
    [157] 10929  9834 12025 11295 12390 10199 12390 13121 12390  9468 10929 13121
    [169]  8738 12756  8738 14947

``` r
library(dplyr)

ap <- subject |> filter(infancy_vac == "aP")

round( summary( time_length( ap$age, "years" ) ) )
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
         24      28      29      29      30      36 

``` r
# wP
wp <- subject |> filter(infancy_vac == "wP")
round( summary( time_length( wp$age, "years" ) ) )
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
         24      34      36      38      41      59 

### Joining multiple tables

> Q10. Complete the code to join specimen and subject tables to make a
> new merged data frame containing all specimen records along with their
> associated subject details:

``` r
# Complete the API URLs...
specimen <- read_json("https://www.cmi-pb.org/api/v5_1/specimen", simplifyVector = TRUE) 

head (specimen)
```

      specimen_id subject_id actual_day_relative_to_boost
    1           1          1                           -3
    2           2          1                            1
    3           3          1                            3
    4           4          1                            7
    5           5          1                           11
    6           6          1                           32
      planned_day_relative_to_boost specimen_type visit
    1                             0         Blood     1
    2                             1         Blood     2
    3                             3         Blood     3
    4                             7         Blood     4
    5                            14         Blood     5
    6                            30         Blood     6

To make sense of this data and be able to ask questions that use data
from multiple database tables I need to “merge” or “join” the `subject`
and `specimen` tables together.

``` r
meta <- inner_join(subject, specimen)

head (meta)
```

      subject_id infancy_vac biological_sex              ethnicity  race
    1          1          wP         Female Not Hispanic or Latino White
    2          1          wP         Female Not Hispanic or Latino White
    3          1          wP         Female Not Hispanic or Latino White
    4          1          wP         Female Not Hispanic or Latino White
    5          1          wP         Female Not Hispanic or Latino White
    6          1          wP         Female Not Hispanic or Latino White
      year_of_birth date_of_boost      dataset        age specimen_id
    1    1986-01-01    2016-09-12 2020_dataset 14947 days           1
    2    1986-01-01    2016-09-12 2020_dataset 14947 days           2
    3    1986-01-01    2016-09-12 2020_dataset 14947 days           3
    4    1986-01-01    2016-09-12 2020_dataset 14947 days           4
    5    1986-01-01    2016-09-12 2020_dataset 14947 days           5
    6    1986-01-01    2016-09-12 2020_dataset 14947 days           6
      actual_day_relative_to_boost planned_day_relative_to_boost specimen_type
    1                           -3                             0         Blood
    2                            1                             1         Blood
    3                            3                             3         Blood
    4                            7                             7         Blood
    5                           11                            14         Blood
    6                           32                            30         Blood
      visit
    1     1
    2     2
    3     3
    4     4
    5     5
    6     6

> Q11. Now using the same procedure join meta with titer data so we can
> further analyze this data in terms of time of visit aP/wP, male/female
> etc.

``` r
titer <- read_json("https://www.cmi-pb.org/api/v5_1/plasma_ab_titer", simplifyVector = TRUE) 
```

``` r
abdata <- inner_join(meta, titer)
dim (abdata)
```

    [1] 61956    21

``` r
head (abdata)
```

      subject_id infancy_vac biological_sex              ethnicity  race
    1          1          wP         Female Not Hispanic or Latino White
    2          1          wP         Female Not Hispanic or Latino White
    3          1          wP         Female Not Hispanic or Latino White
    4          1          wP         Female Not Hispanic or Latino White
    5          1          wP         Female Not Hispanic or Latino White
    6          1          wP         Female Not Hispanic or Latino White
      year_of_birth date_of_boost      dataset        age specimen_id
    1    1986-01-01    2016-09-12 2020_dataset 14947 days           1
    2    1986-01-01    2016-09-12 2020_dataset 14947 days           1
    3    1986-01-01    2016-09-12 2020_dataset 14947 days           1
    4    1986-01-01    2016-09-12 2020_dataset 14947 days           1
    5    1986-01-01    2016-09-12 2020_dataset 14947 days           1
    6    1986-01-01    2016-09-12 2020_dataset 14947 days           1
      actual_day_relative_to_boost planned_day_relative_to_boost specimen_type
    1                           -3                             0         Blood
    2                           -3                             0         Blood
    3                           -3                             0         Blood
    4                           -3                             0         Blood
    5                           -3                             0         Blood
    6                           -3                             0         Blood
      visit isotype is_antigen_specific antigen        MFI MFI_normalised  unit
    1     1     IgE               FALSE   Total 1110.21154       2.493425 UG/ML
    2     1     IgE               FALSE   Total 2708.91616       2.493425 IU/ML
    3     1     IgG                TRUE      PT   68.56614       3.736992 IU/ML
    4     1     IgG                TRUE     PRN  332.12718       2.602350 IU/ML
    5     1     IgG                TRUE     FHA 1887.12263      34.050956 IU/ML
    6     1     IgE                TRUE     ACT    0.10000       1.000000 IU/ML
      lower_limit_of_detection
    1                 2.096133
    2                29.170000
    3                 0.530000
    4                 6.205949
    5                 4.679535
    6                 2.816431

> Q12. How many specimens (i.e. entries in abdata) do we have for each
> isotype?

``` r
table(abdata$isotype)
```

      IgE   IgG  IgG1  IgG2  IgG3  IgG4 
     6698  7265 11993 12000 12000 12000 

``` r
table (abdata$antigen)
```

        ACT   BETV1      DT   FELD1     FHA  FIM2/3   LOLP1     LOS Measles     OVA 
       1970    1970    6318    1970    6712    6318    1970    1970    1970    6318 
        PD1     PRN      PT     PTM   Total      TT 
       1970    6712    6712    1970     788    6318 

## 4. Examine IgG Ab titer levels

``` r
ggplot(abdata) +
  aes(MFI_normalised, antigen) +
  geom_boxplot()
```

![](Class19_files/figure-commonmark/unnamed-chunk-17-1.png)

``` r
igg <- abdata |> filter(isotype == "IgG")
head(igg)
```

      subject_id infancy_vac biological_sex              ethnicity  race
    1          1          wP         Female Not Hispanic or Latino White
    2          1          wP         Female Not Hispanic or Latino White
    3          1          wP         Female Not Hispanic or Latino White
    4          1          wP         Female Not Hispanic or Latino White
    5          1          wP         Female Not Hispanic or Latino White
    6          1          wP         Female Not Hispanic or Latino White
      year_of_birth date_of_boost      dataset        age specimen_id
    1    1986-01-01    2016-09-12 2020_dataset 14947 days           1
    2    1986-01-01    2016-09-12 2020_dataset 14947 days           1
    3    1986-01-01    2016-09-12 2020_dataset 14947 days           1
    4    1986-01-01    2016-09-12 2020_dataset 14947 days           2
    5    1986-01-01    2016-09-12 2020_dataset 14947 days           2
    6    1986-01-01    2016-09-12 2020_dataset 14947 days           2
      actual_day_relative_to_boost planned_day_relative_to_boost specimen_type
    1                           -3                             0         Blood
    2                           -3                             0         Blood
    3                           -3                             0         Blood
    4                            1                             1         Blood
    5                            1                             1         Blood
    6                            1                             1         Blood
      visit isotype is_antigen_specific antigen        MFI MFI_normalised  unit
    1     1     IgG                TRUE      PT   68.56614       3.736992 IU/ML
    2     1     IgG                TRUE     PRN  332.12718       2.602350 IU/ML
    3     1     IgG                TRUE     FHA 1887.12263      34.050956 IU/ML
    4     2     IgG                TRUE      PT   41.38442       2.255534 IU/ML
    5     2     IgG                TRUE     PRN  174.89761       1.370393 IU/ML
    6     2     IgG                TRUE     FHA  246.00957       4.438960 IU/ML
      lower_limit_of_detection
    1                 0.530000
    2                 6.205949
    3                 4.679535
    4                 0.530000
    5                 6.205949
    6                 4.679535

> Q13. Complete the following code to make a summary boxplot of Ab titer
> levels (MFI) for all antigens:

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen) +
  geom_boxplot()
```

![](Class19_files/figure-commonmark/unnamed-chunk-19-1.png)

> Q14. What antigens show differences in the level of IgG antibody
> titers recognizing them over time? Why these and not others? To help
> address this question you can modify your simple boxplot code above to
> facet by visit (i.e. a proxy for the time of sample collection) and
> limit the x-axis to 0-75 MFI units.

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen) +
  geom_boxplot() + 
    xlim(0,75) +
  facet_wrap(vars(visit), nrow=2)
```

![](Class19_files/figure-commonmark/unnamed-chunk-20-1.png)

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen, col=infancy_vac ) +
  geom_boxplot(show.legend = FALSE) + 
  facet_wrap(vars(infancy_vac), nrow=2) +
  xlim(0,75) +
  theme_bw()
```

![](Class19_files/figure-commonmark/unnamed-chunk-21-1.png)

We can attempt to examine differences between wP and aP here by setting
color and/or facet values of the plot to include infancy_vac status (see
below). However these plots tend to be rather busy and thus hard to
interpret easily.

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen, col=infancy_vac ) +
  geom_boxplot(show.legend = FALSE) + 
  facet_wrap(vars(visit), nrow=2) +
  xlim(0,75) +
  theme_bw()
```

![](Class19_files/figure-commonmark/unnamed-chunk-22-1.png)

> Q15. Filter to pull out only two specific antigens for analysis and
> create a boxplot for each. You can chose any you like. Below I picked
> a “control” antigen (“OVA”, that is not in our vaccines) and a clear
> antigen of interest (“FIM2/3”, one of the key virulence factors
> produced by the bacterium B. pertussis).

``` r
igg |>
  filter(antigen %in% c("FIM2/3", "OVA", "PT", "FHA")) |>
  filter(visit %in% c(1:8)) |>
  ggplot() +
    aes(x=MFI_normalised, 
        y=antigen,
        col=infancy_vac) +
  geom_boxplot(show.legend = FALSE) +
  facet_wrap(vars(visit), nrow=2) +
  theme_bw()
```

![](Class19_files/figure-commonmark/unnamed-chunk-23-1.png)

> Q16. What do you notice about these two antigens time courses? What
> other antigens follow this trend of FIM2/3 and why?

> Q17. Do you see any clear difference in aP vs. wP responses?

``` r
abdata |> 
  filter(dataset == "2021_dataset") |> 
  filter(isotype == "IgG") |>
  filter(antigen == "PT") |>
  ggplot() +
    aes(x=planned_day_relative_to_boost,
        y=MFI_normalised,
        col=infancy_vac,
        group=subject_id) +
    geom_point(alpha = 0.4) +
    geom_line(alpha = 0.4) +
  geom_smooth(span=0.3, aes(group = infancy_vac), method = "loess", se = FALSE) +
 
   geom_vline(xintercept=0, linetype="dashed") +
  geom_vline(xintercept=14, linetype="dashed") +
  labs(title="2021 dataset IgG PT",
       subtitle = "Dashed lines indicate day 0 (pre-boost) and 14 (apparent peak levels)")
```

![](Class19_files/figure-commonmark/unnamed-chunk-24-1.png)

## 5. Obtaining CMI-PB RNASeq data

OPTIONAL. DO IT FOR EXTRA POINTS
