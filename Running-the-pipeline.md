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

**2.** From the console home page, navigate to the search in the upper left.
<img width="1724" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/101872c3-02c4-4fd6-aa97-2db0501c675c">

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
<img width="1712" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/9cfb6a54-bdc7-4c0d-8246-031db9af6ba5">

**4.** Edit the config accordingly.
For example, to run for flight FH145 you would replace all mentions of "220513-FH135" with the appropriate flight ID, e.g. "240203-FH145".
You would also update the metadata processor version to FH145.
TODO: update image to sequential-mosaic

![image](https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/faea8fc7-9cee-40c1-8771-cb19ce6c568e)

**5.** Click on "Commit changes..." to save the changes. A new window will pop up. Click "Commit changes" a second time. The page should now be edited.
<img width="1707" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/96ad0cfa-3660-4161-aa92-53c95c9c3fcf">

**6.** Repeat steps A1 through A6.

# C) Running other use cases

**1.** Start with steps B1 through B5, but instead of editing [sequential-mosaic.yaml](https://github.com/AdlerFarHorizons/NITELite-pipeline/blob/main/configs/sequential-mosaic.yaml) edit the config according to the use case ([metadata.yaml](https://github.com/AdlerFarHorizons/NITELite-pipeline/blob/main/configs/metadata.yaml) or [mosaic.yaml](https://github.com/AdlerFarHorizons/NITELite-pipeline/blob/main/configs/mosaic.yaml)).

**2.** Repeat steps A1 through A4.

**3.** Instead of clicking "Start build" click "Start build with overrides".
TODO: Image

**4.** TODO