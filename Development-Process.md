## Steps to create this package


1. Get repo created

2. Establish initial package structure with devtools (NAMESPACE, README, CONDUCT etc)

3. Download [Rstudio add-ins package](https://rstudio.github.io/rstudioaddins/)
  ```r 
   devtools::install_github("rstudio/addinexamples", type = "source", force=T)
  ```

4. Download the rstudio API package
  ```r
   install.packages("rstudioapi", type = "source")
  ```