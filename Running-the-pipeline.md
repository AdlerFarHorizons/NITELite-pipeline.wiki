Currently the pipeline can be used in three ways.
It can
(I) process metadata,
(II) create a mosaic from referenced images,
and
(III) georeference images via a sequential mosaic.
Georeferencing images (III) is the default use case for the pipeline,
and correspondingly it's slightly easier to run than the (I) or (II).

# A) Running with default settings

**1.** Log in to AWS via the IAM account you were provided.

<img alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/6f8df0d7-330a-4ac7-b4cc-4ee43dfaffd8">

**2.** Once logged in, ensure that your region is set to "N. Virginia" (aka us-east-1).
Next, navigate to the search in the upper left.
The image below shows this for the console home page, but the search and region are available on any page.

<img width="1724" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/4e78595c-f91e-45c2-a274-8bc45c2c9f75">

**3.** Search for "CodeBuild" and click on the result under Services.
<img width="1117" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/8ceb6f10-a9b8-4413-b406-011584637db1">

**4.** Click on the "nitelite-pipeline" project.
<img width="1713" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/70926cb1-5fa3-4934-884f-9203c42f7d0e">

**5.** Click "Start build"
<img width="1699" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/c6f29499-c3ef-4407-9b30-f2836a489291">

**6.** Monitor the "Build logs" and the "Phase details" tabs to see the pipeline progress.
<img width="1712" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/76fb6270-a6f3-48a6-baff-505c630e5db2">

# B) Running with a modified config

**1.** Log in to your GitHub account, and ensure you have permission to edit [the NITELite-pipeline repository](https://github.com/AdlerFarHorizons/NITELite-pipeline).

**2.** [Click on this link to open the config file you will edit.](https://github.com/AdlerFarHorizons/NITELite-pipeline/blob/main/configs/sequential-mosaic.yaml)
If at any point the contents of the file become mis-formatted you can find [a fresh copy here](https://github.com/AdlerFarHorizons/night-horizons-mapmaker/blob/main/configs/sequential-mosaic.yaml).

**3.** Click on the "Edit" button on the right side of the screen.

<img width="1718" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/ab605240-61e3-4c77-b749-8edac965a9f0">

**4.** Edit the config accordingly.
For example, to run for flight FH145 you would replace all mentions of "220513-FH135" with the appropriate flight ID, e.g. "240203-FH145".
You would also update the metadata processor version to FH145.

<img width="646" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/02492218-d0ed-4fb4-b883-b549128332fe">

**5.** Click on "Commit changes..." to save the changes. A new window will pop up. Click "Commit changes" a second time. The page should now be edited.

<img width="1720" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/47feb09b-951a-4d4d-a1f2-257adbbda8d0">

**6.** Repeat steps A1 through A6.

# C) Running other use cases

**1.** Start with steps B1 through B5, but instead of editing [sequential-mosaic.yaml](https://github.com/AdlerFarHorizons/NITELite-pipeline/blob/main/configs/sequential-mosaic.yaml) edit the config according to the use case ([metadata.yaml](https://github.com/AdlerFarHorizons/NITELite-pipeline/blob/main/configs/metadata.yaml) or [mosaic.yaml](https://github.com/AdlerFarHorizons/NITELite-pipeline/blob/main/configs/mosaic.yaml)).

**2.** Repeat steps A1 through A4.

**3.** Instead of clicking "Start build" click "Start build with overrides".

<img width="875" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/bc494af4-bae5-4aa2-8551-89f12ced8baa">

**4.** Scroll down to the "Environment" section and click on the "Additional configuration" tab.

<img width="992" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/8a16e061-7826-43d5-bdb4-6f2ef960bb1a">

**5.** Scroll down to the "Environment variables" section and replace the ./configs/sequential-mosaic.yaml with ./configs/metadata.yaml or ./configs/mosaic.yaml depending on your use case.

<img width="985" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/4e58335a-aca2-40cd-9114-f8b23e77beb8">

**6.** Scroll down to the bottom and click "Start build"! Monitor the "Build logs" and "Phase details" for progress.

<img width="979" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/afd15024-1aef-4b47-9a39-95bbf52f3b9c">
