## Steps to create this package


1. Get repo created

2. Establish initial package structure with devtools (NAMESPACE, README, CONDUCT etc)

3. Download [Rstudio add-ins package](https://rstudio.github.io/rstudioaddins/)
  ```r 
   devtools::install_github("rstudio/addinexamples", type = "source", force=T)
  ```

4. Download the rstudio API package, which allows allows you to interact with RStudio directly from the R code you write.
  ```r
   install.packages("rstudioapi", type = "source")
  ```

5. Download [node.js](https://nodejs.org/en/): 
   ```shell 
    Node.js was installed at

   /usr/local/bin/node

   npm was installed at

   /usr/local/bin/npm

   Make sure that /usr/local/bin is in your $PATH.
   ```

6. 