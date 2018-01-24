# About DocMag
DocMag (the Document Magnifier - get it?!?) helps you search the myriad of scanned documents you have been accumulating over the years. Using the power of Docker & Elasticsearch, you can run a powerful search engine that let's you convert scanned (image-based) PDFs to searchable text, group documents by letterhead, run fuzzy searches by date and view document metadata.

# Installation

A big goal of the DocMag project is ease in installation, with ready-made images hosted at https://hub.docker.com/r/deckerego/

## Installing

You can install docmag and its dependencies (including Elasticsearch and docidx) using 
just the docker-compose.yml file by downloading the file from this repository and executing:

    export DOCUMENT_HOST_DIR=/mnt/documents && docker-compose up -d

Where the value of `DOCUMENT_HOST_DIR` is the directory you would like to scan and
index for searching within docmag. So `DOCUMENT_HOST_DIR=/tmp/fs` would recursively
search within the directory `/tmp/fs`.

This should bring up docmag's user interface and Elasticsearch indexes, while also
indexing new documents in the background. By default the web application is running
locally on port 1080.


## Using docidx to Index Files

docidx indexes files within Elasticsearch and prepares them for display - this is the 
process that feeds docmag. More info is available at https://github.com/deckerego/docidx