## Notes on R Basics Unit 

Objectives:
* installing R, RStudio, Docker 
* Getting started with GitHub 
* introduction to R commands 

Time estimated: 3 h; taken 5 h; date started: 2023-01-11; date completed: 2023-02-24

***

## Chapter 1 About 
- download R -> make sure its right one for your system 
- download RStudio -> make sure its right one for your system
- or just download Docker 
- using Docker helps with the ever changing and updates 
- using Docker container allows you to reproduce your results in the exact environment anywhere (with the same packages, libraries, etc.) without having to do the manual work of checking to see if everything is the same set-up
- using Docker allows you to test different versions and never losing the version that was working before 
- use the corresponding Docker image for this course to run Assignments to make sure you get no errors when trying to get HTML notebook 
- you can run multiple Docker containers at the same time 
- a container is from an image of that instance that you create (you make images by giving instructions of what to include in it, an image is the set of instructions - the reciepe) 
- you can make images from previous images and add to it 
- you can make multiple containers using same image
- Docker image - is reciepe + ingredients 
- Docker container - is different dishes/food you make using the reciepe and ingredients 
- Docker volumes - a filesystem that will keep everything in a container even after you delete the container, it "maps a drive on the host system to a drive on the container" - 1.8.3 Docker volumes from R Basics Unit 
- Docker set-up on MacOS:
- open terminal 
- open Docker 
- go to the folder you linked to git and the place you want keep all the stuff
- run: 
docker run -e PASSWORD=changeit --rm \
  -v "$(pwd)":/home/rstudio/projects -p 8787:8787 \
  risserlin/bcb420-base-image:winter2023
- go on web browser and search localhost8787, enter username: rstudio, password: changeit
- to specifiy where you save a copy on your local machine add after /projects line 
- created a rmd notebook on the localhost RStudio and found in my local machine too
- packages:
- need to install package 
- to use the package and its functions you can:
1) packagename::function/library(x)
2) or you can load the libraries seperately: library(x)
**- do task 1.12.1 exercise **
- to help with finding what packages to use, use:
if (! requireNamespace("sos", quietly=TRUE)) {
    install.packages("sos")
}
library(help = sos)       # basic information
browseVignettes("sos")    # available vignettes
 
sos::findFn("moving average")

- when installing packages use:
if (! requireNamespace("seqinr", quietly = TRUE)) {
    install.packages("seqinr")
}

- exercise 1.12.1 solutions

after running the following chunk the result is:

> seqinr::words(3, c("A", "B", "C", "U"))


 [1] "AAA" "AAB" "AAC" "AAU" "ABA" "ABB"
 [7] "ABC" "ABU" "ACA" "ACB" "ACC" "ACU"
[13] "AUA" "AUB" "AUC" "AUU" "BAA" "BAB"
[19] "BAC" "BAU" "BBA" "BBB" "BBC" "BBU"
[25] "BCA" "BCB" "BCC" "BCU" "BUA" "BUB"
[31] "BUC" "BUU" "CAA" "CAB" "CAC" "CAU"
[37] "CBA" "CBB" "CBC" "CBU" "CCA" "CCB"
[43] "CCC" "CCU" "CUA" "CUB" "CUC" "CUU"
[49] "UAA" "UAB" "UAC" "UAU" "UBA" "UBB"
[55] "UBC" "UBU" "UCA" "UCB" "UCC" "UCU"
[61] "UUA" "UUB" "UUC" "UUU"



**- do 1.14-1.23**


## Chapter 2 
use the console:
- 
-  

## References 
- https://bcb420-2023.github.io/R_basics/
