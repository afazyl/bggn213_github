# Class11: AlphaFold2 structure prediction
Adina Fazyl

- [Background](#background)
- [HIV-Pr Monomer](#hiv-pr-monomer)
  - [1. Read all AF2 models](#1-read-all-af2-models)
  - [2. RMSD](#2-rmsd)
  - [3. RMSF per residue](#3-rmsf-per-residue)
  - [5. Score residue conservation](#5-score-residue-conservation)

## Background

We ran AlphaFold2 from
[colabfold](https://colab.research.google.com/github/sokrypton/ColabFold/blob/main/AlphaFold2.ipynb)

We will: 1. Read all model AF2 files 2. Calculate RMSD between all
models 3. Calculate RMSF between all residues of all models 4. Examine
AF2 scores pLDDT and PAE 5. Calculate residue conservation scores for
all residues

## HIV-Pr Monomer

We get a zip archive file from colabfold that I have moved and unziped
in my project directory

### 1. Read all AF2 models

``` r
model_dir <- "hivpr_monomer_94b5b/"
```

``` r
pdb_files <- list.files(model_dir, pattern = ".pdb", full.names = TRUE)
```

``` r
library(bio3d)
library(bio3dview)

pdbs <- pdbaln(pdb_files, fit=TRUE, exefile="msa")
```

    Reading PDB files:
    hivpr_monomer_94b5b//hivpr_monomer_94b5b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb
    hivpr_monomer_94b5b//hivpr_monomer_94b5b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb
    hivpr_monomer_94b5b//hivpr_monomer_94b5b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb
    hivpr_monomer_94b5b//hivpr_monomer_94b5b_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb
    hivpr_monomer_94b5b//hivpr_monomer_94b5b_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: hivpr_monomer_94b5b//hivpr_monomer_94b5b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb 
    pdb/seq: 2   name: hivpr_monomer_94b5b//hivpr_monomer_94b5b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb 
    pdb/seq: 3   name: hivpr_monomer_94b5b//hivpr_monomer_94b5b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb 
    pdb/seq: 4   name: hivpr_monomer_94b5b//hivpr_monomer_94b5b_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb 
    pdb/seq: 5   name: hivpr_monomer_94b5b//hivpr_monomer_94b5b_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb 

### 2. RMSD

``` r
rd <- rmsd(pdbs, fit=T)
```

    Warning in rmsd(pdbs, fit = T): No indices provided, using the 99 non NA positions

``` r
range(rd)
```

    [1] 0.000 1.227

``` r
library(pheatmap)

colnames(rd) <- paste0("m",1:5)
rownames(rd) <- paste0("m",1:5)
pheatmap(rd)
```

![](Class11_files/figure-commonmark/unnamed-chunk-6-1.png)

### 3. RMSF per residue

``` r
rf <- rmsf(pdbs$xyz)
plot(rf, type="h")
```

![](Class11_files/figure-commonmark/unnamed-chunk-7-1.png)

``` r
plot(pdbs$b[1, ], type="l")
points(pdbs$b[2, ], type="l", col="red")
points(pdbs$b[3,], typ="l", col="blue")
points(pdbs$b[4,], typ="l", col="darkgreen")
points(pdbs$b[5,], typ="l", col="orange")
```

![](Class11_files/figure-commonmark/unnamed-chunk-8-1.png)

### 5. Score residue conservation

``` r
aln_file <- list.files(model_dir, pattern = ".a3m", full.names = TRUE)
```

``` r
aln <- read.fasta(aln_file[1], to.upper = TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"

``` r
s <- conserv(aln)
```

``` r
plot(s, typ="h")
```

![](Class11_files/figure-commonmark/unnamed-chunk-12-1.png)

``` r
consensus(aln, cutoff=0.9)$seq
```

      [1] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [19] "-" "-" "-" "-" "-" "-" "D" "T" "G" "A" "-" "-" "-" "-" "-" "-" "-" "-"
     [37] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [55] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [73] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [91] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [109] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [127] "-" "-" "-" "-" "-" "-"

``` r
library(bio3dview)
#view.pdbs(pdbs)
```
