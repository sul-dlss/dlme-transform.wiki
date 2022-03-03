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

In either case, tt is important that these four repositories are sibling directories.

### Install docker

You will also need to install [docker](https://docs.docker.com/get-docker/)

## Adding data and data configurations for a new collection

There are several ways to add data for a new collection. DLME is in the process of moving most data harvesting to `dlme-airflow` but some edge cases will need to be harvested manually. This guide will assume you are mapping data harvested from `dlme-airflow`. 

For local mapping you will need to checkout a new branch in `dlme-transform`; the name of the provider is a good option for the branch name. You will need to temporarily create a new directory inside of `dlme-metadata` named after the data provider with sub-directories for each collection (separate csv file) you are mapping. Move the data into the appropriate directory. The complete data file from `dlme-airflow` (data.csv) can be used to create a sample data set (sample-data.csv) that you can use for revising your traject mapping config, then delete once the mapping is complete. Finally, open the `dlme-transform/config/metadata_mapping.json` file and add a new collection. Copy one of the json objects e.g. 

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



and paste it where the new collection will go (in alphabetical order according to the `paths` value), then modify the values. `trajects` should be all of the traject config files used on the collection. `paths` should be set to the path of the data in `dlme-metadata`. `extension` will always be `.csv` with data from `dlme-airflow`. Assign the appropriate provider name and county values and use Google translate to assign Arabic values. Save your changes and `dlme-traject` should have the information it needs to connect config files to the appropriate metadata.

## Drafting a new traject mapping file

Copy the `dlme-traject/traject_configs/template_config.rb` file and rename your copy `data_provider_collection_config.rb` (only add the collection to the config name when there are multiple collections for the same provider). 