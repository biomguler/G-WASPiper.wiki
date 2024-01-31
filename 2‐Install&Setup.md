### Setup packages/software and dependencies
* Step 1: All the pipeline written in R. So you need to install R/Rstudio.
How to: Please follow the instraction <a href="https://posit.co/download/rstudio-desktop/">here.
* Step 2: Even though is not written in the R, other softwares need to be downloaded/installed.

* The list of software needed:



<p>If your instution has HPC and Rstudioserver probably all this tools already availbe as envrinmental module </p>

* To check if your HPC has this softwares:

* In the terminal

```
module avail
```

```
module load R/4.2.0
```

* In the R studioserver

```
module_list <- system("module avail", intern= TRUE)
```

<p>Please carefully check if this softwares are availble, names and version can be different and it will work in major case except Plink which has different functions for these two version </p>
<p>After installing all softwares you need to give path to R to find this softwares!</p>

* For example plink1.9

<p>If you have plink1.9 in the this directory</p>

```
C:/Users/username/Desktop/plink_win64_20231211
```

<p>You need to explicitly give this path in the R code like:</p>

```
#wrong
> system("plink -h")
sh: plink: command not found
Warning message:
In system("plink -h") : error in running command

#proper
> system("C:/Users/admm112r/Desktop/plink_win64_20231211/plink -h")
PLINK v1.90b7.2 64-bit (11 Dec 2023)           www.cog-genomics.org/plink/1.9/
(C) 2005-2023 Shaun Purcell, Christopher Chang   GNU General Public License v3

  plink <input flag(s)...> [command flag(s)...] [other flag(s)...]
  plink --help [flag name(s)...]

Commands include --make-bed, --recode, --flip-scan, --merge-list,
--write-snplist, --list-duplicate-vars, --freqx, --missing, --test-mishap,
--hardy, --mendel, --ibc, --impute-sex, --indep-pairphase, --r2, --show-tags,
--blocks, --distance, --genome, --homozyg, --make-rel, --make-grm-gz,
--rel-cutoff, --cluster, --pca, --neighbour, --ibs-test, --regress-distance,
--model, --bd, --gxe, --logistic, --dosage, --lasso, --test-missing,
--make-perm-pheno, --tdt, --qfam, --annotate, --clump, --gene-report,
--meta-analysis, --epistasis, --fast-epistasis, and --score.

"plink --help | more" describes all functions (warning: long).
[1] 0

```

* Step 3: Please create a new folder named "data" (optinal but highly recommended)

<p>Bash terminal</p>

```
mkdir data
```
<p><b>OR</b></p>
<p>R</p>

```
system("mkdir data")

#OR

dir.create("data")
```

* Step 4: Please download/copy ***Starter.R*** script to ***data*** folder and run this script

<p>Bash terminal</p>

```
cd data
Rscript --no-save Starter.R

```
<p><b>OR</b></p>
<p>R</p>

```
setwd("data")

system ("Rscript --no-save Starter.R")

#OR

source("Starter.R")
```
<p>This starter script will:</p>

  - Create folders for outputs
  - Download scripts from this reposotory and unzip it
  - Check necessery R packages ("tidyverse", "data.table", "dplyr", "ggplot2") installed properly.

* Step 5: Please create a safe copy for your raw data before doing any modifications and move/copy your starting data to ***data*** folder

<p>This optinal step but highly recommended</p>

<p><b>Please install all necessery softwares and if you use any pipeline that dependent on the these softwares please cite the orginal work!</b> </p>

