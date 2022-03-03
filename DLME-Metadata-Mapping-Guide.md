## Setting up local environment

In order to work on DLME data mapping files locally, you need to set up your environment. Create a local DLME directory in a place that makes sense to you. You will also need authentication; you have two options for authentication.

### Token based authentication

You can use [these directions](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token) to obtain a personal access token, then inside the DLME directory clone the following repositories:
- dlme-transform `git clone https://github.com/sul-dlss/dlme-transform.git`
- dlme-metadata `git clone https://github.com/sul-dlss/dlme-metadata.git`
- dlme-harvest `git clone https://github.com/sul-dlss/dlme-harvest.git`
- dlme-airflow `git clone https://github.com/sul-dlss/dlme-airflow.git`

### SSH authentication

[These instructions](https://docs.github.com/en/authentication/connecting-to-github-with-ssh) describe how to authenticate with ssh. Once authenticated, nside the DLME directory clone the following repositories:
- dlme-transform `git@github.com:sul-dlss/dlme-transform.git`
- dlme-metadata `git@github.com:sul-dlss/dlme-metadata.git`
- dlme-harvest `git@github.com:sul-dlss/dlme-harvest.git`
- dlme-airflow `git@github.com:sul-dlss/dlme-airflow.git`

In either case, it is important that these four repositories are sibling directories.

### Install docker

You will also need to install [docker](https://docs.docker.com/get-docker/)

## Adding data and data configurations for a new collection

There are several ways to add data for a new collection. DLME is in the process of moving most data harvesting to `dlme-airflow` but some edge cases will need to be harvested manually. This guide will assume you are mapping data harvested from `dlme-airflow`. 

For local mapping you will need to checkout a new branch in `dlme-transform`; the name of the provider is a good option for the branch name. If you've harvested data from `dlme-airflow`, you will find the data in `dlme-airflow/working/name_of_provider`. If you have harvested data manually, you can move it to `dlme-metadata/name_of_provider`. If the input data is a large csv file, you should create a sample data set (sample-data.csv) that you can use for revising your traject mapping config; it can be deleted once the mapping is complete. This will prevent you from transforming all records every time you need to test your config. 

### Configure a new provider

Open the `dlme-transform/config/metadata_mapping.json` file and add a new collection. Copy one of the json objects e.g. 

```
{
    "trajects": [
      "aims_config.rb"
    ],
    "paths": [
      "aims"
    ],
    "extension": ".xml",
    "settings": {
      "agg_provider": "The American Institute for Maghrib Studies",
      "agg_provider_country": ["Morocco", "Algeria", "Tunisia"],
      "agg_data_provider": "The American Institute for Maghrib Studies",
      "agg_data_provider_country": ["Morocco", "Algeria", "Tunisia"],
      "agg_provider_ar": "المعهد الأمريكي لدراسات المغرب",
      "agg_provider_country_ar": ["تونس" ,"الجزائر" ,"المغرب"],
      "agg_data_provider_ar": "المعهد الأمريكي لدراسات المغرب",
      "agg_data_provider_country_ar": ["تونس" ,"الجزائر" ,"المغرب"],
      "inst_id": "aims"
    }
  },
```
and paste it where the new collection will go (in alphabetical order according to the `paths` value), then modify the values. The `trajects` array should include all of the traject config files used on the collection (the file name only, with the ending). `paths` should be set to the path of the data in `dlme-metadata`. `extension` will always be `.csv` with data from `dlme-airflow`, otherwise it will be whatever the extension of the input data is. Assign the appropriate provider name and county values and use Google translate to assign Arabic values (these translations will be reviewed by a professional translator later). Save your changes and `dlme-traject` should have the information it needs to connect config files to the appropriate metadata.

## Drafting a new traject mapping file

Copy the `dlme-traject/traject_configs/template_config.rb` file and rename your copy `data_provider_collection_config.rb` (only add the collection to the config name when there are multiple collections for the same provider). The template contains all of the fields in the [DLME application profile](https://github.com/sul-dlss/dlme/blob/main/docs/application_profile.md). If any new fields are added, the template and the application profile will need to be updated.

### Field specific mapping notes

* agg_data_provider_collection: The intent of this field is to assign a name to a set of records that are loaded in the DLME web application. When the set is a proper collection, it likely already has a name assigned by the data provider. When possible the assigned name should be used. In some cases the set will not be a proper collection. For example, it may be all manuscripts harvested from an institution that are in the Arabic language. In such cases, we will need to assign our own name. Choose a name that makes sense e.g. `Arabic Manuscripts`. In both cases, add the name of the provider in parenthesis to the collection name. e.g. `Arabic Manuscripts (Data Provider Name)`. This will prevent multiple collections from different institutions being assigned the same name. Collection names should be title cased.
* agg_data_provider_collection_id: This is a unique identifier that we assign for the purpose of building a stable url to the collection in DLME. Assign a name that is short but unique. Start with the data provider name and then enough of the collection name to ensure uniqueness. Identifiers should be lower cased and hyphen separated. e.g. `data-provider-collection-name`.
* cho_description: As a practice more granular metadata fields that do not have a direct mapping in the DLME application profile are mapped to cho_description and prepended with a contextual description (e.g. manuscripts often have a ‘hand’ field which can be mapped to cho_description and prepended with the string: ‘Hand: ‘).
* cho_edm_type (controlled vocabulary, normalized, translated): The original intent was for this field to capture Europeana types, however, it has not been used in that way. European types are essentially media types; they are useful for machines to determine what can be done with a file but not very useful for end users. Instead we have currently implemented this field as a generic type field. 
* cho_has_type (controlled vocabulary, normalized, translated): This field is implemented as a narrower category of cho_edm_type. It does not use an external controlled vocabulary. Values change over time based on intuitions of what might be useful to end users and what data is available from data contributors. It works fairly well for ‘Text’ but is becoming unwieldy for ‘Object’ and ‘Image’ and is currently not useful for ‘Video’, ‘Dataset’, or ‘Sound’; there simply isn’t enough records to warrant use of narrower categories for these cho_edm_types. 
* cho_is_part_of: This field should always display in the record view in the production site. agg_data_provider_collection should also always display. Given that these fields will often, but not always, have the same data, cho_is_part_of should not be mapped when the value is effectively the same as that of agg_data_provider_collection.
* cho_language (controlled vocabulary, normalized, translated):
* cho_spatial: Minimal effort has been made to normalize spelling, case, and language. No effort has been made to map values to a controlled vocabulary other than that provided in the ‘spatial.yaml’ translation map (which controls spelling, case, and language only; consult this file for examples). The minimal normalization improves performance of the ‘Geographic region’ facet which is used to build browse groups/categories. This field is particularly important for improving discoverability of pre-Islamic objects.
* cho_temporal: Minimal effort has been made to normalize spelling, case, and language. No effort has been made to map values to a controlled vocabulary other than that provided in the ‘temporal.yaml’ translation map (which controls spelling, case, and language only; consult this file for examples). When the cho_temporal value is found in the ‘periodo.yaml’ file (a translation map used to fetch PeriodO uris from PeriodO labels) PeriodO labels are stored in the ‘cho_periodo_period’ field. The minimal normalization improves performance of the ‘Time period’ facet which is used to build browse groups/categories. The PeriodO labels are displayed in the record view in the DLME web application to provide context for end users. This field is particularly important for improving discoverability of pre-Islmic objects.
* cho_title: Since this is a required field, truncated descriptions may be used in cases of records without titles.Highly generic values in the title field should be supplemented with a truncated description, if appropriate, or an identifier.
* cho_type: This is an unmodified type value harvested from the data contributor.

## High level normalization strategies

When possible DLME tries to normalize incoming data to improve access across collections. The fields that are currently normalized are:

* agg_data_provider_collection
* cho_edm_type
* cho_has_type
* cho_language

Some fields can be quite complex to normalize. Below are some techniques for dealing with these fields:

### Type fields: There are three DLME type fields: `cho_edm_type`, `cho_has_type`, and `cho_type`. Its easiest to map `cho_type` first as this is the raw value from the data contributor. Then map `cho_has_type`, since `cho_edm_type` is derived from `cho_has_type`. Use the `normalize_has_type` macro and the `normalize_edm_type` macro to get values. The `map-check.py` file has a number of functions useful for quality assurance. 
`python map-check.py report` will allow you to see how many values made it into the each type field.  
`python map-check.py unique_values` with `cho_edm_type`, `cho_has_type`, or `cho_type` args will allow you to see unique values in the field (there should be an equal number of values in English and Arabic). 
`python map-check.py type_not_found cho_type` will look in `cho_type` and return any values not found in the translation maps. These values can then be added to the has_type_from_contributor translation map with  `python map-check.py extend_has_types`. The keys will be added with 0 as a placeholder value; the values will need to be updated manually. 
`python map-check.py check_translation_maps` will make sure all values in the has_type translation maps are fully mapped to cho_edm_type and fully translated into Arabic. `python map-check.py build_controlled_vocabulary` with the `edm_type_ar`, `edm_type_en`, `has_type_ar`, or `has_type_en` flags will fetch all values from the appropriate translation maps and build a controlled vocabulary from those values. This should always be run after making changes to the translation maps and manually inspected for undesirable values. This is a means of avoiding variant spelling and schema drift.

