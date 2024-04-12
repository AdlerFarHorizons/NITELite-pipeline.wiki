Currently the pipeline can be used via three stages.
It can (I) process metadata, (II) create a mosaic from referenced images, and (III) georeference images via a sequential mosaic.

# Processing the metadata

We will start by processing the metadata.
This is the simplest stage, so it's a good starting point.

## Step-by-step guide

0. Log in to your GitHub account, and ensure you have permission to edit [the NITELite-pipeline repository](https://github.com/AdlerFarHorizons/NITELite-pipeline).

1. [Click on this link to open the config file you will edit.](https://github.com/AdlerFarHorizons/NITELite-pipeline/blob/main/configs/metadata.yaml) If at any point the contents of the file become mis-formatted you can find [a fresh copy here](https://github.com/AdlerFarHorizons/night-horizons-mapmaker/blob/main/configs/metadata.yaml).

2. Click on the "Edit" button on the right side of the screen.
<img width="1712" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/9cfb6a54-bdc7-4c0d-8246-031db9af6ba5">

3. Replace all mentions of "220513-FH135" with the appropriate flight ID, e.g. "240203-FH145". Also update the metadata processor version to FH145 if necessary.

![image](https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/faea8fc7-9cee-40c1-8771-cb19ce6c568e)

4. Click on "Commit changes..." to save the changes. A new window will pop up again. Click "Commit changes" a second time. The page should now be edited.
<img width="1707" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/96ad0cfa-3660-4161-aa92-53c95c9c3fcf">

5. Log in to AWS via the IAM account you were provided.

![image](https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/69afd067-53ab-4987-b36c-53686d026f83)

6. From the console home page, navigate to the search in the upper left.
<img width="1728" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/101872c3-02c4-4fd6-aa97-2db0501c675c">

7. Search for "CodeBuild" and click on the result under Services.
<img width="1121" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/8ceb6f10-a9b8-4413-b406-011584637db1">

8. Click on the "nitelite-pipeline" project.
<img width="1717" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/70926cb1-5fa3-4934-884f-9203c42f7d0e">

9. Click "Start build"!
<img width="1703" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/c6f29499-c3ef-4407-9b30-f2836a489291">

10. Monitor the "Build logs" and the "Phase details" tabs to see the pipeline progress.
<img width="1712" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/76fb6270-a6f3-48a6-baff-505c630e5db2">


## Data flow
Below is the diagram of how data flows through the pipeline.
You do not need to fully internalize the data flow diagram—it exists so you know why you are going through the steps described below.

![Data flow diagram for the metadata processing stage.](https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/8119c4c5-eb67-43aa-b7aa-53744f276841)

# Creating a mosaic from referenced images

![Data flow diagram for the mosaic stage.](https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/e79b4802-377f-4740-bc70-8199878f6cf3)

# Georeferencing images via a sequential mosaic

![Data flow diagram for the sequential mosaic stage.](https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/03a87f22-9b3e-401c-bac5-299d8753a7c8)