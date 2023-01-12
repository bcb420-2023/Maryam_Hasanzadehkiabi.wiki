

# initial course set - up 

## R set-up
- installed R
- installed RStudio

## Docker set-up
- Installed Docker
- created a new image and container 
- opened Terminal and inputed: docker run -e PASSWORD=changeit --rm \
  -v "$(pwd)":/home/rstudio/projects -p 8787:8787 \
  risserlin/bcb420-base-image:winter2023

- went to browser searched: [localhistoryl](localhost:8787)
and entered:

username: rstudio 

pass: changeit