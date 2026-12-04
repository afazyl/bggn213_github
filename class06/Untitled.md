# Class06: R functions
Adina Fazyl

- [Background](#background)
- [A first function](#a-first-function)
- [A DNA sequence generator](#a-dna-sequence-generator)
  - [Optional format switch](#optional-format-switch)
- [Protein sequence generator](#protein-sequence-generator)

## Background

All functions in R have at least three things:

- a *name* (we pick this and use it to call the functions)
- input *arguments* (one or more comma separated inputs)
- the *body* (the lines of R code that do the work of the function)

## A first function

Let’s write a function to add some numbers:

``` r
add <- function(x, y=0) {
  x + y
}
```

We can test it out:

``` r
add(1, 100)
```

    [1] 101

``` r
add(c(1,2,10), 100)
```

    [1] 101 102 110

``` r
add(100)
```

    [1] 100

Function arguments can be *required* or *optional*. This just means they
have a default fall back value that is used if the user does not supply
one (like our `y` input above).

What if I wanted to run our `add()` function on three inputs?

``` r
add <- function(x, y=0, z=0) {
  x + y + z
}
```

``` r
add (1, 100, 10)
```

    [1] 111

**Side-note** R has the ability to take any number of inputs that you
don’t have to spell out like our `x`, `y`, `z`, via `...` called “dots”
or “elipses” input argument.

We can explicitly output or **return** a value from a function with the
special function `return()`. It is often a good idea to use this even
though we might not need it.

## A DNA sequence generator

Write a wee function to generate random nucleotide sequences of a user
specified length.

A useful function to get us started is the base R `sample()` function.

``` r
sample(x=1:10, size=1)
```

    [1] 1

Let’s make a random di-nucleotide sequence

``` r
sample(c("A", "C", "G", "T"), size = 5, replace =T)
```

    [1] "G" "C" "T" "A" "C"

This is our working “snipet” of code that does what we want so lets make
it function.

``` r
generate_dna <- function(seq_length) {
  sample(c("A", "C", "G", "T"), size = seq_length, replace =T)}
```

``` r
generate_dna(6)
```

    [1] "T" "G" "G" "T" "A" "A"

``` r
x <- generate_dna(6)
x
```

    [1] "A" "A" "C" "G" "G" "G"

### Optional format switch

At the minute our lovely function returns sequences like this “G” “A”
“C” “A” “G” “C” i.e. a multi element character vector with one
nucleotide per element of the vector.

We may want it to look like this “GACAGC”, which will likely be more
useful.

A base R function that might help us here is `paste()`

``` r
paste(x, collapse = "")
```

    [1] "AACGGG"

``` r
generate_dna <- function(seq_length) {
  n <- sample(c("A", "C", "G", "T"), size = seq_length, replace =T)
  paste(n, collapse="")
  }
```

``` r
generate_dna(6)
```

    [1] "CCGCCT"

We want to allow the user to pick the format, for this we can use a
TRUE/FALSE kind of input argument…

``` r
generate_dna <- function(seq_length=15, fasta=T) {
  n <- sample(c("A", "C", "G", "T"), size = seq_length, replace =T)
  cat("Hello..")
  if(fasta){
    cat("...is it me you are looking for...")
  n <- paste(n, collapse="")
  }
  return(n)
}
```

``` r
generate_dna(6, fasta=T)
```

    Hello.....is it me you are looking for...

    [1] "TACAGT"

``` r
x <- generate_dna(6, fasta=T)
```

    Hello.....is it me you are looking for...

We want FASTA format

> len6 AGTCAT

``` r
generate_dna <- function(seq_length=15, fasta=T) {
  n <- sample(c("A", "C", "G", "T"), size = seq_length, replace =T)

  if(fasta){
  id <- paste(">len", seq_length, sep="")
  n <- paste(n, collapse="")
  cat(id, n, sep="\n")
  }
  return(n)
}
```

``` r
x <- generate_dna(6)
```

    >len6
    GATGAG

## Protein sequence generator

``` r
generate_protein <- function(prot_length, fasta=T) {
  n <- sample(c("A", "R", "N", "D", "C", "E", "Q", "G", "H", "I", "L", "K", "M", "F", "P", "S", "T", "W", "Y", "V"), size = prot_length, replace =T)
  if(fasta){
   id <- paste(">id.", prot_length, sep="")
  n <- paste(n, collapse="")
  cat(id, n, sep="\n")
  }
 return(n)
}
```

``` r
y <- generate_protein(10)
```

    >id.10
    ILWPLLLYCT

``` r
sapply(6:13, generate_protein)
```

    >id.6
    TANLRS
    >id.7
    RQIFHAF
    >id.8
    EPVQFDPV
    >id.9
    SFAASHLSR
    >id.10
    YYDPIYAWKI
    >id.11
    ALLQSCCGYNC
    >id.12
    WSRKKLIVYPEW
    >id.13
    FEDCQSHWEFDKE

    [1] "TANLRS"        "RQIFHAF"       "EPVQFDPV"      "SFAASHLSR"    
    [5] "YYDPIYAWKI"    "ALLQSCCGYNC"   "WSRKKLIVYPEW"  "FEDCQSHWEFDKE"

``` r
for(i in 6:13){
  x <- generate_protein(i)
}
```

    >id.6
    NKWTWV
    >id.7
    MTICYMP
    >id.8
    WDWFIMPS
    >id.9
    ENPWDDPCV
    >id.10
    LQLHTVSISN
    >id.11
    IQYTGFRLIAS
    >id.12
    WIDRRHTQRVFD
    >id.13
    CKPTGMTLMVMCI

> Q. Are these sequences unique in Nature

| Length | %Cov | %ide | Unique |
|--------|------|------|--------|
| 6      | 100  | 100  | No     |
| 7      | 100  | 100  | No     |
| 8      | 88   | 100  | Yes    |
| 9      | 29   | 88   | Yes    |
| 10     | 90   | 100  | Yes    |
| 11     | 37   | 91   | Yes    |
| 12     | 36   | 100  | Yes    |
| 13     | 33   | 68   | Yes    |

> Answer to Q6: The open-ended MHC class II groove binds a 8-10 aa plus
> flanking residues, so presented peptides are at least ~13 aa, above
> the 8 aa point where my random peptides became unique. Short peptides
> likely match self proteins and can’t signal “foreign”, risking
> autoimmunity or tolerance to pathogens.
