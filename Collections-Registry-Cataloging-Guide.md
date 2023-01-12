## Introduction

Every MENA librarian is responsible for helping students and researchers find digital resources needed to study the MENA region. As part of this effort, they often create subject guides which are lists of collections related to the Middle East and North Africa. These guides are difficult to create and maintain and quickly fall out of date. A collections registry, collaboratively maintained by the Digital Library of the Middle East (DLME) and the Middle East Librarians Association (MELA) will lower the effort required to assist researchers in finding resources, lower the possibility of error by spreading the effort over a larger network of experts, and allow for better user interactions than a sorted list. It would serve as a starting point for research on the region and a first step in establishing a DLME data partnership. Ultimately, MENA librarians would direct their students and researchers to this collection registry instead of their own subject guide, increasing DLME users, and would add entries in this collection registry rather than building/extending their own subject guide.

## Mapping guidelines

The metadata standard used to describe collections for the DLME collections registry is the [Dublin Core™ Collection Description Application Profile](https://www.dublincore.org/specifications/dublin-core/collection-description/collection-application-profile/#colcldisAccessedVia). Please consult the application profile for details. Collections can be entered in the [DLME collections registry spreadsheet](https://docs.google.com/spreadsheets/d/1pMsOhhKB6kOr1homXgzqbgIAj-ur0uAB/edit#gid=255518315). We welcome contributions. If you are interested in contributing, please contact the DLME Data Manager (Jacob Hill: jacobhill@stanford.edu) for request access to the collection registry spreadsheet.

Below are some field specific guidelines and tips that can be used in tandem with the above metadata application profile.
* Identifier: this field is the DLME collection id field `agg_data_provider_collection_id`. It can be found by selecting the `Data provider` facet and then the selecting the specific data provider of interest. Once selected, you can select the `Collection ID` facet and choose the collection id for the collection you are cataloguing. 
* IsAccessedVia: This is the url to the collection in DLME (when available). To get the url, follow the same process used for `identifier` and select the collection id, then copy and paste the url. 

![ezgif-id-etc](https://user-images.githubusercontent.com/37662787/212179522-b3f5952e-64d5-4c39-8d9f-5e4f6b6cdbed.gif)

* dataProviderUrl: the url to the collection on the data provider site.
* Subject: values separated by semi-colons.
* Size: the number of items in the collection.
* Language: human-readable values separated by semi-colons e.g. "Arabic; Persian".
* SpatialCoverage: values separated by semi-colons.
* TemporalCoverage: a date range expressed as e.g. 1800-1899.
* DateCollectionAccumulated: a date range expressed as e.g. 1800-1899.
* DateItemsCreated: a date range expressed as e.g. 1800-1899.
* ObjectType: use values from the DLME website Type facet.
