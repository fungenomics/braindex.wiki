Please note that this app is best viewed on a desktop or with landscape mode on a tablet computer. Some visualizations are large in width and may display unexpected behaviour on mobile devices.

# Input sidebar

## Gene input

Users may choose to type desired gene names into the text box, or upload a list of genes. Please use the toggle button below the gene input textbox to activate the file upload mode.

<a href="url"><img src="https://github.com/fungenomics/braindex/blob/dev-bhavyaa/wiki/gene%20list%20toggle.gif" height = "300"></a>

### File type and formatting for gene list

Users may upload gene lists in `.txt`, `.csv`, or `.tsv` format.  

All `.txt` files provided to the app must have one gene on each line of the file. 
For `.csv` files and `.tsv` files, we recommend using the default separation (i.e. comma-separation or tab-separation respectively) between genes.

### Gene input validation

The app will display an error message if gene(s) provided as input do not match with any of the genes in the atlas. An error message with the unrecognized gene name should be displayed in this case instead of the relevant plots.

**Note:** In the case of the timecourse tab, error messages are only displayed when selecting the unrecognized gene for display, since only one gene's plot can be shown at a time. In the case of the clusters ranked by expression tab, if the option for mean gene expression is off, only the first gene's plot is displayed, and therefore an error will only occur if the first gene is unrecognized.

### Troubleshooting gene list upload

Please check the following specifications if you are having trouble uploading a gene list to the app:

* Please check the capitalization of your gene names. The app's input is case-sensitive and will only accept matching capitalizations. The required capitalization convention (common for mouse gene names) is to capitalize only the first letter of the gene name (e.g. "Pdgfra", not "PDGFRA")
* Please check your file for whitespace. If you have included extra empty lines in your file, this may cause errors. Additionally, gene names containing whitespace (e.g. "Neurod2  " or "  Dlx1") will not be accepted by the app as it is whitespace-sensitive.
* The app is built to read files encoded in `UTF-8` format. If your file encoding is different (e.g. `Latin1`) the app may behave unexpectedly.

## Bookmarking

The braindex clusters app currently implements a URL bookmarking system, where the current state of the app is stored as variables within a URL. You can bookmark this URL or otherwise save it to preserve the current settings of the app.

**Important note:** The URL bookmarking system only saves input genes from the textbox, and not the contents of uploaded gene lists. That is, if you saved the state of the app when it displayed genes from a gene list, you will need to upload the same file to the app once you have opened the URL.