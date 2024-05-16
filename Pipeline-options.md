The pipeline has a great number of settings, most of which end-users can ignore, and are therefore hidden away.
This page describes the settings, going from most-accessible and commonly-used, to least.
To understand how to run the pipeline, please go to ["Running the pipeline"](https://github.com/AdlerFarHorizons/NITELite-pipeline/wiki/Running-the-pipeline).

## Level 0: Changing use case
The pipeline use case is decided by which of [the config files](https://github.com/AdlerFarHorizons/NITELite-pipeline/tree/main/configs) you use.
How to change which config file you use is described in [Section B of "Running the pipeline"](https://github.com/AdlerFarHorizons/NITELite-pipeline/wiki/Running-the-pipeline#b-geo-referencing-images-different-configs).

## Level 1: Changing default config values
Each config includes annotated descriptions of the main options the user may want to change (e.g. [take a look inside this config](https://github.com/AdlerFarHorizons/NITELite-pipeline/blob/main/configs/query.yaml)).
How to use an updated config file is described in [Section C of "Running the pipeline"](https://github.com/AdlerFarHorizons/NITELite-pipeline/wiki/Running-the-pipeline#c-querying-the-data-modified-settings).

## Level 2: Changing any config value
This is not recommended for most users.
The most-useful config options are shown in the annotated configs.
You can find [templates that show all possible config values inside the night-horizons-mapmaker repository](https://github.com/AdlerFarHorizons/night-horizons-mapmaker/blob/c0c193715544d2dca217b9a07c4921f960c73652/configs/generated_templates/query.yaml).
Inside each template each block corresponds to the settings for an individual object, and next to it is either the link to the webpage describing what each setting does, or the name of the constructor called, which can be used to look up the settings.
