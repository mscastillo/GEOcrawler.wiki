**GEOcrawler: a web-crawler to retrieve information from GEO**
================================================

# **geocrawler**

`geocrawler` is a bash script that downloads information from all the samples within a given series from GEO and process them to summarize it in a table.

## Metadata download

Metadata are downloaded from GEO using `wget` in *soft* file. This format stores the information as rows in a plain text file. Each line starting by `!` describes a new entry, followed by the name of the field and its content after `=`. By using basic text manipulation commands, a set of known metadata are recorded for further processing.

## Input series

This program accepts as input a GEO series accession (for instances, *GSE48086*), downloads its *soft* profile and process it to extract information of the series and all the GEO samples accessions. Later, it will download the *soft* profiles for all the samples comprising the given series and will process the metadata.

Alternatively, `geocrawler` can operate in batch mode and process a list of series by using `--file` followed by a one-column text file with the series ID. 

GEO series accessions includes a hierarchical structure of superseries comprising several series. `geocrawler` can be run in `--superseries` mode to retrieve all samples of the superseries of a given series (if there is any).

## Keywords

Samples are classified in three major repositories:

* HAEMCODE, haematopoiesis related samples
* ESCODE, embryo stem cell related samples
* LEUKODE, leaukaemia related samples

by using a set of keywords and performing text matching along the samples description and details. Experiments are then scored by counting the number of keywords founded. To modify or add a custom keywords' library, please follow instructions on the header of the script.

## Output

The output table summarises the main features of all the samples from a given series. Alternatively, the output format may be retrieved to match the structure of the *staging.staging_table* table from CODEX's DB by using the `--staging` option.

The output table is stored with a default name that could be modify by using the `--output` option followed by destination file name. The format of the output table will be in *tsv*, independently of the custom file name and extension.
