Currently the pipeline can be used in three separate ways, or "stages".
It can process metadata (I), create a mosaic from referenced images (II), and georeference images via a sequential mosaic (III).

# Processing the metadata

We will start by processing the metadata.
This is the simplest stage, so it's a good starting point.

## Data flow
Below is the diagram of how data flows through the pipeline.
You do not need to fully internalize the data flow diagram—it exists so you know why you are going through the steps described below.

![Data flow diagram for the metadata processing stage.](https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/8119c4c5-eb67-43aa-b7aa-53744f276841)

## Step-by-step guide

1. We start at the AWS console home page—what you see immediately after logging in. From here, navigate to the search in the upper left.
<img width="1728" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/101872c3-02c4-4fd6-aa97-2db0501c675c">

2. Search for "CodeBuild" and click on the result under Services.
<img width="1121" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/8ceb6f10-a9b8-4413-b406-011584637db1">

# Creating a mosaic from referenced images

![Data flow diagram for the mosaic stage.](https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/e79b4802-377f-4740-bc70-8199878f6cf3)

# Georeferencing images via a sequential mosaic

![Data flow diagram for the sequential mosaic stage.](https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/03a87f22-9b3e-401c-bac5-299d8753a7c8)