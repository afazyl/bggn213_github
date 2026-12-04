# class09: Structural Bioinformatics Pt.1
Adina Fazyl

- [Background](#background)
- [Mol-star viewer](#mol-star-viewer)
- [Reading structural data in R](#reading-structural-data-in-r)
- [Predict protein dynamics](#predict-protein-dynamics)

## Background

The [PDB database](http://www.rcsb.org/) is the main repository of
biomolecular data:

We can “scrape” the PDB statistics data from
https://www.rcsb.org/statistics/summary with the **datapasta** package.

``` r
pdb
```

               Molecular.Type   Xray    EM   NMR Integrative Multiple.methods
    1          Protein (only) 184948 25926 12907         365              232
    2 Protein/Oligosaccharide  10729  4048    34           8               11
    3              Protein/NA   9345  7539   288          27                8
    4     Nucleic acid (only)   3222   347  1599           3               15
    5                   Other    178    27    35           4                0
    6  Oligosaccharide (only)     11     1     6           0                1
    7                   Total 208433 37888 14869         407              267
      Neutron Other  Total
    1      86    32 224496
    2       1     0  14831
    3       0     0  17207
    4       3     1   5190
    5       0     0    244
    6       0     4     23
    7      90    37 261991

> Q1: What percentage of structures in the PDB are solved by X-Ray and
> Electron Microscopy.

``` r
total.ind <- pdb$Molecular.Type == "Total"
n.xray <- pdb$Xray[total.ind]
n.em <- pdb$EM[total.ind]
n.total <- pdb$Total[total.ind]
round(n.xray/n.total*100, 2)
```

    [1] 79.56

``` r
round(n.em/n.total*100, 2)
```

    [1] 14.46

X-ray: 79.56% Electron Microscopy: 14.46%

> Q2: What proportion of structures in the PDB are protein?

``` r
prot.ind <- pdb$Molecular.Type == "Protein (only)"
n.prot <- pdb$Total[prot.ind]

round(n.prot/n.total*100, 2)
```

    [1] 85.69

Protein only: 85.69%

> Q3: Type HIV in the PDB website search box on the home page and
> determine how many HIV-1 protease structures are in the current PDB?
> Searching for HIV-1 protease gives 1,128 Structures.

## Mol-star viewer

An image form Mol-star of HIV-protease (or HIV-PR)

![HIV-PR is a homo-dimer with two chains](1HSG.png)

> Q4: Water molecules normally have 3 atoms. Why do we see just one atom
> per water molecule in this structure? Hydrogens are very small and
> cannot be resolved at the 2Å resolution X-ray crystal structur.

![The catalytic ASP25 residues and all important active site water
molecule in relation to the inhibitor](1HSG-2.png)

> Q5: There is a critical “conserved” water molecule in the binding
> site. Can you identify this water molecule? What residue number does
> this water molecule have. Yes, I can. HOH 308. Q6: Generate and save a
> figure clearly showing the two distinct chains of HIV-protease along
> with the ligand. You might also consider showing the catalytic
> residues ASP 25 in each chain and the critical water (we recommend
> “Ball & Stick” for these side-chains). Add this figure to your Quarto
> document.

![Surface display showing active site cavity](1HSG-3.png)

## Reading structural data in R

We can use the bio3d package to work with str data in R:

``` r
library(bio3d)
hiv <- read.pdb("1hsg")
```

      Note: Accessing on-line PDB file

``` r
hiv
```

     Call:  read.pdb(file = "1hsg")

       Total Models#: 1
         Total Atoms#: 1686,  XYZs#: 5058  Chains#: 2  (values: A B)

         Protein Atoms#: 1514  (residues/Calpha atoms#: 198)
         Nucleic acid Atoms#: 0  (residues/phosphate atoms#: 0)

         Non-protein/nucleic Atoms#: 172  (residues: 128)
         Non-protein/nucleic resid values: [ HOH (127), MK1 (1) ]

       Protein sequence:
          PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIGGFIKVRQYD
          QILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFPQITLWQRPLVTIKIGGQLKE
          ALLDTGADDTVLEEMSLPGRWKPKMIGGIGGFIKVRQYDQILIEICGHKAIGTVLVGPTP
          VNIIGRNLLTQIGCTLNF

    + attr: atom, xyz, seqres, helix, sheet,
            calpha, remark, call

``` r
head(hiv$atom)
```

      type eleno elety  alt resid chain resno insert      x      y     z o     b
    1 ATOM     1     N <NA>   PRO     A     1   <NA> 29.361 39.686 5.862 1 38.10
    2 ATOM     2    CA <NA>   PRO     A     1   <NA> 30.307 38.663 5.319 1 40.62
    3 ATOM     3     C <NA>   PRO     A     1   <NA> 29.760 38.071 4.022 1 42.64
    4 ATOM     4     O <NA>   PRO     A     1   <NA> 28.600 38.302 3.676 1 43.40
    5 ATOM     5    CB <NA>   PRO     A     1   <NA> 30.508 37.541 6.342 1 37.87
    6 ATOM     6    CG <NA>   PRO     A     1   <NA> 29.296 37.591 7.162 1 38.40
      segid elesy charge
    1  <NA>     N   <NA>
    2  <NA>     C   <NA>
    3  <NA>     C   <NA>
    4  <NA>     O   <NA>
    5  <NA>     C   <NA>
    6  <NA>     C   <NA>

``` r
pdbseq(hiv)
```

      1   2   3   4   5   6   7   8   9  10  11  12  13  14  15  16  17  18  19  20 
    "P" "Q" "I" "T" "L" "W" "Q" "R" "P" "L" "V" "T" "I" "K" "I" "G" "G" "Q" "L" "K" 
     21  22  23  24  25  26  27  28  29  30  31  32  33  34  35  36  37  38  39  40 
    "E" "A" "L" "L" "D" "T" "G" "A" "D" "D" "T" "V" "L" "E" "E" "M" "S" "L" "P" "G" 
     41  42  43  44  45  46  47  48  49  50  51  52  53  54  55  56  57  58  59  60 
    "R" "W" "K" "P" "K" "M" "I" "G" "G" "I" "G" "G" "F" "I" "K" "V" "R" "Q" "Y" "D" 
     61  62  63  64  65  66  67  68  69  70  71  72  73  74  75  76  77  78  79  80 
    "Q" "I" "L" "I" "E" "I" "C" "G" "H" "K" "A" "I" "G" "T" "V" "L" "V" "G" "P" "T" 
     81  82  83  84  85  86  87  88  89  90  91  92  93  94  95  96  97  98  99   1 
    "P" "V" "N" "I" "I" "G" "R" "N" "L" "L" "T" "Q" "I" "G" "C" "T" "L" "N" "F" "P" 
      2   3   4   5   6   7   8   9  10  11  12  13  14  15  16  17  18  19  20  21 
    "Q" "I" "T" "L" "W" "Q" "R" "P" "L" "V" "T" "I" "K" "I" "G" "G" "Q" "L" "K" "E" 
     22  23  24  25  26  27  28  29  30  31  32  33  34  35  36  37  38  39  40  41 
    "A" "L" "L" "D" "T" "G" "A" "D" "D" "T" "V" "L" "E" "E" "M" "S" "L" "P" "G" "R" 
     42  43  44  45  46  47  48  49  50  51  52  53  54  55  56  57  58  59  60  61 
    "W" "K" "P" "K" "M" "I" "G" "G" "I" "G" "G" "F" "I" "K" "V" "R" "Q" "Y" "D" "Q" 
     62  63  64  65  66  67  68  69  70  71  72  73  74  75  76  77  78  79  80  81 
    "I" "L" "I" "E" "I" "C" "G" "H" "K" "A" "I" "G" "T" "V" "L" "V" "G" "P" "T" "P" 
     82  83  84  85  86  87  88  89  90  91  92  93  94  95  96  97  98  99 
    "V" "N" "I" "I" "G" "R" "N" "L" "L" "T" "Q" "I" "G" "C" "T" "L" "N" "F" 

> Q7-Q9

![Screenshot of answers to Q7, Q8, Q9](Q7-Q9.png)

``` r
library(bio3dview)
asp<- atom.select(hiv, resno=25)

#view.pdb(hiv, 
        # highlight = asp,
       #  highlight.style = "spacefill",
      #  backgroundColor="pink")
```

## Predict protein dynamics

Lets predict the internal dynamics and flexibility of ADK:

``` r
adk <- read.pdb("6s36")
```

      Note: Accessing on-line PDB file
       PDB has ALT records, taking A only, rm.alt=TRUE

``` r
adk
```

     Call:  read.pdb(file = "6s36")

       Total Models#: 1
         Total Atoms#: 1898,  XYZs#: 5694  Chains#: 1  (values: A)

         Protein Atoms#: 1654  (residues/Calpha atoms#: 214)
         Nucleic acid Atoms#: 0  (residues/phosphate atoms#: 0)

         Non-protein/nucleic Atoms#: 244  (residues: 244)
         Non-protein/nucleic resid values: [ CL (3), HOH (238), MG (2), NA (1) ]

       Protein sequence:
          MRIILLGAPGAGKGTQAQFIMEKYGIPQISTGDMLRAAVKSGSELGKQAKDIMDAGKLVT
          DELVIALVKERIAQEDCRNGFLLDGFPRTIPQADAMKEAGINVDYVLEFDVPDELIVDKI
          VGRRVHAPSGRVYHVKFNPPKVEGKDDVTGEELTTRKDDQEETVRKRLVEYHQMTAPLIG
          YYSKEAEAGNTKYAKVDGTKPVAEVRADLEKILG

    + attr: atom, xyz, seqres, helix, sheet,
            calpha, remark, call

``` r
m <- nma(adk)
```

     Building Hessian...        Done in 0.008 seconds.
     Diagonalizing Hessian...   Done in 0.173 seconds.

``` r
plot(m)
```

![](class09_files/figure-commonmark/unnamed-chunk-11-1.png)

``` r
#view.nma(m)
```

``` r
mktrj(m, file="adk_dynamics.pdb")
```

> Q10-Q12

![Screenshot of answers to Q10, Q11, Q12](Q10-Q12.png)

> Q13. How many amino acids are in this sequence, i.e. how long is this
> sequence? 214 amino acids
