# The Data Pipeline

## Overview

A data pipeline is a series of steps that move and process data from one place to another. In this context, it involves retrieving data from a source, performing transformations such as cleaning or converting the data into a different format, enriching it with additional information, and finally storing it in a designated output. This process is commonly referred to as ETL, which stands for:

-	Extract: Gathering raw data from one or more sources.
-	Transform: Cleaning, reformatting, or enriching the data.
-	Load: Storing the processed data in a destination system for further use.

In the SKKG project, the source data originates from an instance of MuseumPlus, a collection management system widely used by museums and other cultural institutions to document and manage their collections. The data is ultimately transformed into Linked Data and output as a Turtle file(s), which serves two purposes: it powers the Sammlung Digital website and is made publicly available via a SPARQL endpoint (a standard interface for querying Linked Data).

This documentation explains each step of the pipeline and describes the technical components involved. It is intended both for users who want to reuse parts of the pipeline and for those who seek a general understanding of how it works.

next: [Design Considerations](design-considerations)