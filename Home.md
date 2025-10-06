Welcome to the documentation for the **SKKG Pipeline**.  
This wiki describes the design, components, and operation of the pipeline used to extract, transform, enrich, and publish cultural heritage data from the SKKG collection. It is intended for both technical users who may wish to reuse or adapt parts of the pipeline, and non-technical readers who want to understand how the system works.

## Overview

The SKKG Pipeline processes collection data stored in the MuseumPlus system, transforms it into Linked Data, enriches it with external references, and publishes it for public access through the **Sammlung Digital** website and other endpoints.

At a high level, the pipeline:

1. **Extracts** source data from MuseumPlus via its Web Service API.  
2. **Transforms** the XML data into RDF using the X3ML Mapping Engine, applying preprocessing steps where needed.  
3. **Enriches** the dataset by retrieving additional information from external authorities such as AAT, GND, and Wikidata.  
4. **Publishes** the consolidated dataset as a Turtle file, stored in S3 for reuse and public access.


## Documentation Sections

The wiki is structured to follow the main stages and components of the pipeline:

- [The Data Pipeline](https://github.com/swiss-art-research-net/skkg-pipeline/wiki/1.-Data-Pipeline) — General introduction to the concept and the SKKG-specific setup, including
  - [Design Considerations](https://github.com/swiss-art-research-net/skkg-pipeline/wiki/1.-Data-Pipeline#design-considerations) — Architectural choices and rationale.  
  - [ETL Steps](data-pipeline#pipeline-steps) — Detailed description of extraction, transformation, and loading processes.  
  - [Images and IIIF](https://github.com/swiss-art-research-net/skkg-pipeline/wiki/1.-Data-Pipeline#images-and-iiif) — How images are processed and integrated using the IIIF framework.  
- [Tools Used](https://github.com/swiss-art-research-net/skkg-pipeline/wiki/2.-Tools-Used) — Key tools and libraries in the pipeline, including Task, Python, X3ML, ResearchSpace, Blazegraph, and Prometheus.  
- [Components](https://github.com/swiss-art-research-net/skkg-pipeline/wiki/3.-Components) — Detailed breakdown of each technical component, including:
  - Data Retrieval from MuseumPlus  
  - Conversion to RDF  
  - Internal Data Ingest  
  - Retrieval of Additional Data  
  - Data Dump Creation and Upload  


## Audience

This documentation is designed for:

- **Developers** who want to understand or extend the pipeline.  
- **Cultural heritage data specialists** interested in the transformation and enrichment process.  
- **System maintainers** responsible for running, monitoring, or troubleshooting the pipeline.

Where possible, technical terms are explained on first use, and implementation details are linked to their source code.

## Related Resources

- [SKKG Digital Website](https://digital.skkg.ch/)  
- [MuseumPlus Web Service API Documentation](https://docs.zetcom.com/framework-public/index.html)  
- [X3ML Mapping Engine](https://github.com/isl/x3ml)  
- [Linked.Art](https://linked.art/)  
- [CIDOC-CRM](http://www.cidoc-crm.org/)


