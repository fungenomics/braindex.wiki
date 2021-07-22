# Sidebar inputs

## Gene list upload

### File type and formatting

Users may upload `.txt`, `.csv`, `.tsv` files to the app. 

All `.txt` files provided to the app must have one gene on each line of the file. For `.csv` files and `.tsv` files, we recommend using the default separation (i.e. comma-separation or tab-separation respectively) between genes.

### Troubleshooting gene list upload

Please check the following specifications if you are having trouble uploading a gene list to the app:

* Please check the capitalization of your gene names. The app's input is case-sensitive and will only accept matching capitalizations. 
* Please check your file for whitespace. If you have included extra empty lines in your file, this may cause errors. Additionally, gene names containing whitespace (e.g. `Neurod2  ` or `  Dlx1`) will not be accepted by the app as it is whitespace-sensitive.
* The app is built to read files encoded in `UTF-8` format. If your encoding is different (e.g. `Latin1`) the app may behave unexpectedly.
