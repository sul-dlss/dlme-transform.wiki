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

## Mapping a new data provider

### 1. Configure a new provider in dlme-airflow

Airflow is used to manage Extract, Transform, and Load (ETL) automation for DLME. It manages the execution and reporting around sequences of tasks called Directed Acyclic Graphs (DAGs), which are sequences of executable tasks, where there are no loops in the sequence. A diagram of a DLME ETL DAGs for one provider will make this clear:

<img width="1602" alt="Screen Shot 2022-09-23 at 1 52 50 PM" src="https://user-images.githubusercontent.com/37662787/192027897-a6e47f1d-bdae-409f-96b8-76e01eb4a187.png">

The above diagram shows the DAGs for Harvard University, which has two collections. Each box represents a task that is executed if and when the prior task succeeds. The tasks and descriptions are:
* provider_collection_harvest: triggers a harvest task to harvest metadata from the data provider and converts it to a csv file.
* sync_collection_metadata: syncs the metadata in Amazon S3; this is where the data is stored.
* transform_provider_collection: triggers a traject config to transform the csv file into a jsonnd file conforming to the DLME [application profile](https://github.com/sul-dlss/dlme/blob/main/docs/application_profile.md).
* index_provider_collection: indexes the ndjson file in the [DLME dev environment](https://dev.dlmenetwork.org/transform)
* provider_collection_harvest_report: generates a coverage and data quality report that can be used by DLME data providers to understand how we transformed their data, and surface data coverage, quality issues.
* provider_collection_harvest_send_report: sends the above report to a number of pre configured email addresses.

To configure a new provider, add an entry to `dlme-airlfow/catalogs/catalog.yaml` with the file path to the catalog for that provider. 
Each new data provider must be added in the `catalog.yaml` file  under `sources` like so:

```
aub:
    args:
      path: /opt/airflow/catalogs/aub.yaml
    description: "American University of Beirut"
    driver: intake.catalog.local.YAMLFileCatalog
    metadata: {}
```
`catalog.yaml` is read in order to know where to fetch configuration catalogs for each provider. `args.path` and `description` will be different for each provider and must be specified by the user. `driver` and `metadata` can be copied as above.

For each provider, create a separate configuration file and update `args.path` with its location. Here are the contents of an example configuration file:

```
metadata:
  version: 1
sources:
  aco:
    driver: oai_xml
    args:
      collection_url: https://libraries.aub.edu.lb/xtf/oai
      metadata_prefix: oai_dc
      set: "aco"
    metadata:
      fields:
        id:
          path: "//header:identifier"
          namespace:
            header: "http://www.openarchives.org/OAI/2.0/"
          optional: True
```

Each collection is nested under `sources` and the specific configurations for that collection are nested within it. `driver` specifies the intake driver you wish to use to map the source data to a pandas dataframe. The `args` will vary slightly across drivers; these variations are listed below, under each driver heading. For all driver types, `metadata.fields.id` must be filled out with the `path`


#### csv 

For csv files, the pandas dtype needs to be specified as intake will attempt to guess the pandas dtype when not specified and it may guess incorrectly.

#### iiif_json

The `iiif_json` driver will fetch all contents nested under the `metadata` field of a IIIF manifest. Objects that are not nested under `metadata` must be explicitly listed in the configuration file. Here is an example:

```
alexandria_bombardment:
    description: "Alexandria Bombardment of 1882 Photograph Album"
    driver: iiif_json
    metadata:
      data_path: auc/iiif/alexandria_bombardment
      config: auc_iiif_config_csv
      fields:
        context:
          path: '@context'
          optional: true
        description_top:
          path: 'description'
          optional: true
        id:
          path: '@id'
          optional: true
        iiif_format:
          path: 'sequences..format'
        profile:
          path: 'sequences..profile'
        resource:
          path: 'sequences..resource.@id'
        thumbnail:
          path: 'thumbnail..@id'
          optional: true 
```

#### oai_xml

#### xml

The `xml` driver is intended to be a generic driver for parsing any xml file. As such, it cannot safely make assumptions about the data, such as shape or naming conventions. These must be specified in the configuration file. The `record_selector` must be specified in order to identify the xml element denoting a new record. All fields must be listed in the configuration file (with the correct path and namespace) in order to be be mapped. Here is an example:

```
metadata:
  version: 1
sources:
  aims:
    description: "American Institute for Maghrib Studies"
    driver: xml
    metadata:
      data_path: aims
      config: aims_config
      record_selector:
        path: "//item"
        namespace:
      fields:
        id:
          path: ".//guid"
          namespace:
          optional: false
        title:
          path: ".//title"
          namespace:
          optional: true
    args:
      collection_url: https://feed.podbean.com/themaghribpodcast/feed.xml
```

### 2. Getting data for a new provider

There are several options for getting data for a new provider.

#### Using `bin/get`

Sometimes it can be useful to be able to fetch data from a provider on the command line. This can be useful when adding or modifying a catalog entry, developing a driver, or when working with the data that is collected. To aid in that the `bin/get` utility will fetch data from a provider/collection and output the collected CSV to stdout or to a file.

First you'll want to enter the poetry virtual environment:

```
$ poetry shell
```

and then run `bin/get` with a provider and collection as arguments (optionally you can write to a file with `--output`, or aboart the harvest early with `--limit`):

```
$ bin/get yale babylonian --limit 20
```

To harvest a single record for a known identifier:

```
$ bin/get yale babylonian --id some_known_id
```

By default `bin/get` will output json format. A csv file may be useful for checking available fields and coverage. To harvest as csv, use `--format`:

```
$ bin/get yale babylonian --format csv
```

#### Running `dlme-airflow` locally 

Another option for getting data locally is to make catalog changes on a local branch in `dlme-airflow` and then follow the instructions [here](https://github.com/sul-dlss/dlme-airflow/blob/main/README.md) to run Airflow locally. You can then use the Airflow UI to trigger the DAG and the files will be written to `dlme-airflow/working/data-provider`

This guide will assume you are mapping data harvested from [dlme-airflow](https://github.com/sul-dlss/dlme-airflow), which currently supports OAI-PMH, csv files, IIIF, and some generic json and xml collections.

For local mapping you will need to checkout a new branch in `dlme-transform`; the name of the provider is a good option for the branch name. This guide assumes you have harvested json data via [dlme-airflow](https://github.com/sul-dlss/dlme-airflow) and the data is in `dlme-airflow/working/data-provider`

You will want to write your traject config at the highest level possible, ideally at the provider level, e.g. one config per provider that can be used to map all collections for that provider. There are some cases where this will not be possible, including:
* conflicting fields: two or more collections have the same column names, but the fields inside are sufficiently different that they cannot be mapped with a common strategy
* metadata in more than 2 scripts: in some cases a provider may have one collection with metadata in Arabic, another in Hebrew, and another in English. In such cases, you will not be able to assign the correct languages to all fields in a single traject config.

### 3. Configure a new provider in dlme-transform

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

### 4. Drafting a new traject mapping file

There is a mapping helper tool in `dlme-airflow/bin` that can be used to generate a traject config template. From the `dlme-airflow` directory, you can run it with:

```
bin/map path-to/dlme-transform/traject_configs/config_name -t
```

The mapping helper will look for all fields in the source data that is configured in `dlme-transform/config/metadata_mapping.json` and will write those fields to the template. It will also predict the language of the values in those fields. Here is a line from a sample traject config written by the mapping helper:

```
to_field '#####', extract_json(.title), strip arabic_script_lang_or_default('#####', '#####') languages_detected = [Language.ENGLISH, None, Language.ARABIC]
```

You will need to replace `#####` with the correct values and delete the `languages_detected = [Language.ENGLISH, None, Language.ARABIC]` section.

### 5. Field specific mapping notes

* agg_data_provider_collection: The intent of this field is to assign a name to a set of records that are loaded in the DLME web application. When the set is a proper collection, it likely already has a name assigned by the data provider. When possible the assigned name should be used. In some cases the set will not be a proper collection. For example, it may be all manuscripts harvested from an institution that are in the Arabic language. In such cases, we will need to assign our own name. Choose a name that makes sense e.g. `Arabic Manuscripts`. In both cases, add the name of the provider in parenthesis to the collection name. e.g. `Arabic Manuscripts (Data Provider Name)`. This will prevent multiple collections from different institutions being assigned the same name. Collection names should be title cased.
* agg_data_provider_collection_id: This is a unique identifier that we assign for the purpose of building a stable url to the collection in DLME. Assign a name that is short but unique. Start with the data provider name and then enough of the collection name to ensure uniqueness. Identifiers should be lower cased and hyphen separated. e.g. `data-provider-collection-name`.
* cho_description: As a practice more granular metadata fields that do not have a direct mapping in the DLME application profile are mapped to cho_description and prepended with a contextual description (e.g. manuscripts often have a 'hand' field which can be mapped to cho_description and prepended with the string: 'Hand: ').
* cho_edm_type (controlled vocabulary, normalized, translated): The original intent was for this field to capture Europeana types, however, it has not been used in that way. European types are essentially media types; they are useful for machines to determine what can be done with a file but not very useful for end users. Instead we have currently implemented this field as a generic type field. 
* cho_has_type (controlled vocabulary, normalized, translated): This field is implemented as a narrower category of cho_edm_type. It does not use an external controlled vocabulary. Values change over time based on intuitions of what might be useful to end users and what data is available from data contributors. It works fairly well for ‘Text’ but is becoming unwieldy for ‘Object’ and ‘Image’ and is currently not useful for ‘Video’, ‘Dataset’, or ‘Sound’; there simply aren’t enough records to warrant use of narrower categories for these cho_edm_types. 
* cho_is_part_of: This field should always display in the record view in the production site. agg_data_provider_collection should also always display. Given that these fields will often, but not always, have the same data, cho_is_part_of should not be mapped when the value is effectively the same as that of agg_data_provider_collection.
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

### Type fields

There are three DLME type fields: `cho_edm_type`, `cho_has_type`, and `cho_type`. Its easiest to map `cho_type` first as this is the raw value from the data contributor. Then map `cho_has_type`, since `cho_edm_type` is derived from `cho_has_type`. Use the `normalize_has_type` macro and the `normalize_edm_type` macro to get values. Finally, there is a composite field called `cho_type_facet` that is built from `cho_edm_type` and `cho_has_type`. It takes values from each of these fields and re-formats them like so: `["Image","Image:Paintings"]`, where "Image" is the `cho_edm_type` value and "Paintings" is the `cho_has_type` value. The only purpose of this field is to drive the hierarchical type facet in the web app. In cases where it is certain that there will only be one `cho_edm_type` value (most cases) you can build this field by adding `each_record add_cho_type_facet` to the end of your config (it must come after any `convert_to_language_hash` fields e.g. at the end of the config). In cases where there may be more than one value in `cho_edm_type`, you can map the `cho_edm_type` values directly to the `cho_type_facet` field and you can use the `type_hierarchy_from_contributor` translation map to get the colon joined value (e.g. "Image:Paintings").

### Translation maps

DLME uses translation maps as controlled vocabularies and to normalize partner metadata. Translation maps are stored in `dlme-transform/lib/translation-maps`. File names always capture the flow of data through the map and hint at how they should be used e.g. `has_type_from_fr.yaml` expects French values as input and will return a normalized value that is expected to be used in the DLME `cho_has_type` field, `temporal_ar_from_en.yaml` expects an English temporal value and it will return an Arabic value that should be used in the DLME `cho_temporal` field.

## Language aware fields

All fields in the DLME data model, except those that expect integer values or urls, need to be assigned a language code. This code is used in the DLME web application to determine which data to display in which view (e.g. if there are `en` titles and `ar-Arab` titles available for a record, the first will be displayed when a user is in the English view, and the second will display in the Arabic view). These values also impact search, as there are language specific tokenization and stemming rules. Applying the wrong language tags during transform will cause the data to display in unexpected ways and will lead to a degradation of search performance.

### Getting Data

Sometimes it can be useful to be able to fetch data from a provider on the command line. This can be useful when adding or modifying a catalog entry or traject config. To aid in that the `bin/get` utility will fetch data from a provider/collection and output the collected CSV to stdout or to a file.

First you'll want to enter the poetry virtual environment:

```
$ poetry shell
```

and then run `bin/get` with a provider and collection as arguments (optionally you can write to a file with `--output`, or aboart the harvest early with `--limit`):

```
$ bin/get yale babylonian --limit 20
```

### Templating, Testing, & Debugging

#### Generate a field template for a new config

```
python bin/mapping/dlme_mapper.py <taject_config>
```

This will read the `metadata_mapping.json` file for the source data directory and generate a traject template that includes all of the fields present in the data and the script the metadata is in (e.g. Latin, Arabic). 

#### To test your traject config for coverage

```
python bin/mapping/coverage_test.py <taject_config>
```
This will read the `metadata_mapping.json` file for the source data directory and check that all fields in that directory have been mapped. It will give a report of fields that are missed in the traject config (some fields may be intentionally omitted) and fields that may be in the traject config that are not in the source data.

#### Did you get all of the fields from the source data?

When writing a traject config, you will need to check which fields are available in the source data for mapping. There is a `get_input_fields.py` script to help with this; just invoke the script (from the dlme-airflow directory) and pass in the data provider directory name.

```
python bin/mapping/get_input_fields.py cambridge
```

There is also a `-c` flag that is used with a column name to return the source files that contain that column. This can be helpful when a data providers has many collections.

```
python bin/mapping/get_input_fields.py auc -c title
```

You can use the `-d` flag with the traject config name as an argument to get the difference between the columns in the source data csv files and the columns mapped in your traject config. This is helpful to see which fields you have not yet added to your traject config.

```
python bin/mapping/get_input_fields.py cambridge -d cambridge
```

#### Are you trying to map any fields that don't exist in the source data?

Finally, you can add `-r` flag with no arguments to reverse the difference so that you see fields mapped in your traject config that do not actually exist in the source data. This can be useful for removing cruft from your configs.

```
python bin/mapping/get_input_fields.py cambridge -d cambridge -r
```

#### Did you assign the correct language tags to each field?

## Loading data in the DLME development environment

The final task in DLME airflow ETL DAGs will load data in the DLME dev environment. You may also want to send data from your local machine for testing. To do so you can run:

```
docker run --rm -e PUSH_TO_AWS=true \
                -e S3_BUCKET=dlme-metadata-dev \
                -e DEV_ROLE_ARN=[DEVELOPERS ROLE ARN] \
                -e AWS_ACCESS_KEY_ID=[YOUR ACCESS KEY] \
                -e AWS_SECRET_ACCESS_KEY=[YOUR SECRET ACCESS KEY] \
                -e AWS_DEFAULT_REGION=us-west-2 \
                -e SNS_TOPIC_ARN=arn:aws:sns:us-west-2:418214828013:dlme-status \
                -e SKIP_FETCH_DATA=true \
                -v $(pwd)/../dlme-transform:/opt/traject \
                -v $(pwd)/../dlme-metadata:/opt/traject/data \
                -v $(pwd)/tmp/output:/opt/traject/output \
                --network="host" \
                suldlss/dlme-transform:latest \
                stanford/rumsey-maps/data/rumsey-maps-1.json
```