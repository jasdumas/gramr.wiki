- Rstudio add-in drop down menu

- Provided the current Rmarkdown document or a file name to run the linter on

- Provide and additional check box (with shiny gadgets) for:
   - Hex codes
   - file extensions
   - existing package names


--- 
- Simplest version 1 would be an RStudio addin which scans the `getSourceEditorContext()` for the content then supplies that to the the write-good command line tool
