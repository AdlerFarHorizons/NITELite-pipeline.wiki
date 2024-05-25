The NITELite pipeline can be used to create a mosaic from referenced images, to perform geo-referencing of unreferenced images, to query existing referenced images, and more.
For full details on use cases, see the ["What the pipeline does"](https://github.com/AdlerFarHorizons/NITELite-pipeline/wiki/What-the-pipeline-does) page.
The below steps will walk you through how to run the pipeline to accomplish these objectives, and how to edit pipeline settings.

Our default example use case will be to query existing referenced images.
When we perform a query, we search through referenced image metadata, identify all images that match our criteria, and copy those to a new location.
Note that querying does not produce a mosaic.
That is a separate use case.

**TODO:** Add for each step an explanation of what is being done.

# Navigating to the pipeline dashboard

**1. Log in to AWS via the IAM account you were provided.**
An IAM account is an AWS account for accessing using AWS resources.
It is different from your personal AWS account.

[AWS Console IAM Sign-in](https://611695165675.signin.aws.amazon.com/console)

(**NOTE**: Be sure to choose IAM user, you will not see the project in Step 4 if you are signed in with the incorrect credentials.)

<kbd><img alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/6f8df0d7-330a-4ac7-b4cc-4ee43dfaffd8"></kdb>

**2. Once logged in, ensure that your region is set to "N. Virginia" (aka us-east-1) and navigate to the search in the upper left.**
Our data pipeline lives on the us-east-1 data center, and we need to be connected to the same region to use it.
The image below shows this for the console home page, but the search and region are available on any page.

<kbd><img width="1724" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/4e78595c-f91e-45c2-a274-8bc45c2c9f75"></kbd>

**3. Search for "CodeBuild" and click on the result under Services.**
CodeBuild is the AWS resource we use to run the data pipeline.
It's main purpose is to "build" code (prepare code for release), but we can also use it to "build" data products.

<kbd><img width="1117" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/8ceb6f10-a9b8-4413-b406-011584637db1"></kbd>

**4. Click on the "nitelite-pipeline" project.**
The nitelite-pipeline project is the data pipeline.
The docker-nitelite-pipeline project is used by pipeline developers to create a new environment for the data pipeline to run in.
If you are a standard user you will not need to use or understand docker-nitelite-pipeline.
Click on the *left* link indicated by the arrow.

(**NOTE**: if you do not see the project here, you may have logged in with your root credentials. Please go back to step 1 and use the link and IAM sign-in information for your Adler IAM account.)

<kbd><img width="1713" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/70926cb1-5fa3-4934-884f-9203c42f7d0e"></kbd>

# A) Running the pipeline with default settings.
Starting from the pipeline dashboard (which we navigated to in the previous section), you can run the pipeline in its default state and access the output by doing the following.

**1. Click "Start build".**
This starts up the data pipeline.
As mentioned previously, we are not actually "building" any code.
Build is just the general term for executing a project.
You can think of the process as "building output", if you like.

<kbd><img width="1699" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/c6f29499-c3ef-4407-9b30-f2836a489291"></kbd>

**2. Monitor the "Build logs" and the "Phase details" tabs to see the pipeline progress.**
These are updated live.

<kbd><img width="1712" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/76fb6270-a6f3-48a6-baff-505c630e5db2"></kbd>

**3. Wait until the build says 'SUCCEEDED' and then look at the logs to find the output location.**
In the build logs look for for the line that says "Artifacts will be stored in s3://...".
Below is an example output (output info is at line 9120).
Copy or write down the output path for reference.

<kbd><img width="979" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/47498136/8edd715a-7d1b-4d93-8565-d220d39eee61"></kbd>

**4. Navigate to the S3 section of AWS, select "nitelite.pipeline-output", and navigate to the path listed in the previous step.**
You can navigate to S3 exactly how you navigated to CodeBuild—by using the search bar in the upper left.
S3 stands for "Simple Storage Service" and is where we store most data products long-term.

<img width="634" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/2252d7fb-eb9e-4709-8969-031d570f8922">

**TODO:** Make it as easy as possible to find the output, by just copy-pasting.

**5. You can download the output one file at a time by selecting the file, and then "Download".**
Downloading multiple objects at a time is more complex, but you can find [instructions here](https://docs.aws.amazon.com/AmazonS3/latest/userguide/download-objects.html#download-multiple-objects).
The data products below are general examples.
You may not have these data products produced as outputs.

(**NOTE**:  The path in the photo below is an example. Use the linked path to *your* output, found in the logs of CodeBuild build.)

<kbd><img width="1365" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/b9182f5d-4855-4fbb-a024-c96b3b155fbf"></kbd>

**TODO:** Ensure the output here matches that from running the default use case.

# B) Running the pipeline with a different use case.

By default, the steps in (A) will query the results of geo-referencing FH135.
In this section we will demonstrate how to change the use case to instead generate a mosaic from referenced images.
Starting from the pipeline dashboard (which we navigated to in the first section), do the following.

**1. Click "Start build with overrides"**, instead of clicking "Start build".
This allows you to override the default pipeline options with your custom options.

<kbd><img width="875" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/bc494af4-bae5-4aa2-8551-89f12ced8baa"></kbd>

**3. In the "Environment" section click on the "Additional configuration" tab.**
You can find the "Environment" section after scrolling down some.
This section specifies the environment the pipeline is run in,
including environment variables.

<kbd><img width="992" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/8a16e061-7826-43d5-bdb4-6f2ef960bb1a"></kbd>

**4. In the "Environment variables" subsection and in the CONFIG_FILEPATH line replace ./configs/query.yaml with ./configs/mosaic.yaml.**
Environment variables are user-defined variables that the data pipeline can read.
The data pipeline reads the CONFIG_FILEPATH variable and loads the config stored at that location.
By changing the CONFIG_FILEPATH we ask the data pipeline to load a different config.
Using a different config allows us to specify a different use case.
In this particular case, we will change the use case from retrieving the data to creating a mosaic from referenced images.

<kbd><img width="886" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/9e4507f0-61f9-4063-af83-7461fe48b940"></kbd>

**6. Scroll down to the very bottom and click "Start build"!** Monitor the "Build logs" and "Phase details" for progress, as before.

<kbd><img width="979" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/afd15024-1aef-4b47-9a39-95bbf52f3b9c"></kbd>

**7. Wait for the build to say "Successful" and find the location of the output in the build logs.**
To find the output, look in the build logs look for for the line that says "Artifacts will be stored in s3://...".
Below is an example output (output info is at line 9120).
You access the output by navigating to S3, just as you did in section A.

<kbd><img width="979" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/47498136/8edd715a-7d1b-4d93-8565-d220d39eee61"></kbd>

# C) Running with modified settings

**1a. First-time only: Log in to your GitHub account and "fork" [the NITELite-pipeline repository](https://github.com/AdlerFarHorizons/NITELite-pipeline).**
Forking makes a copy of the code that is yours to edit.
Click on the green button shown below and follow the prompts.

**TODO:** Add note about changing the name.

<kbd><img width="1479" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/e3c043c8-f91d-4f32-9782-0344157213e5"></kbd>

**1b. Second-time onwards: Sync your fork with the NITELite-pipeline repository.**
This ensures your code is up-to-date.
Click on the "Sync fork" button and then on the "Update branch" green button.
There is a chance that you have made edits to your code that are incompatible with the main branch,
in which case you will need to discard those edits.
This is referred to as "handling merge conflicts".

<kbd><img width="1034" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/c894cd02-f22d-4ce2-aa87-746ec0550bf9"></kbd>

**2. Navigate to your forked copy of the query config.**
Editing this copy of the config is how you will run with updated settings.
As an example, Zach's copy of the query config is found here: https://github.com/zhafen/NITELite-pipeline/blob/main/configs/query.yaml
If you just change the name in the URL from zhafen to your github username you should find your copy.
The image below shows visually where the config is.

<kbd><img width="919" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/c12281a5-b612-4422-9a3e-581e93ccbf88"></kbd>

**3. Click on the "Edit" button on the right side of the screen.**
This will open up an editor for you to make your changes.

<kbd><img width="1725" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/015960b0-4a7b-4955-82ca-982adac98bac"></kbd>

**4. Edit the config according to your objectives and rename it.**
For example, to select all data in a 1km-radius square around your favorite latitude and longitude, convert that coordinate to EPSG 3857 using [your favorite coordinate transformer](https://epsg.io/transform#s_srs=4326&t_srs=3857&x=NaN&y=NaN), and then change lines 32 through 35.
The new name should be a unique name that includes your name and/or what you will be using the config for.

<img width="951" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/750b2bd9-2189-43ed-aed6-72727010093e">

**5. Click on "Commit changes..." to save the changes.** A new window will pop up. Click "Commit changes" a second time. The page should now be edited.

<kbd><img width="520" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/5c0ca751-6713-4026-9d41-16ca520ea5e8"></kbd>

**6. Navigate back to the CodeBuild nitelite-pipeline project, and click "Start build with overrides".**
This is the same step you did previously to run the pipeline with modified settings.

<kbd><img width="1363" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/86ede9cd-e605-4589-bde8-62917d058ef1"></kbd>

**7. Scroll down to the "Source" section and replace the repository URL with the URL to your forked repository.**
For example, replacing the text at the red arrow with https://github.com/zhafen/NITELite-pipeline.
This tells the pipeline to use your code for the analysis.

<kbd><img width="833" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/c3701824-931c-47ef-ac1f-4fd7beafb95f"></kbd>

**8. Replace the CONFIG_FILEPATH environment variable with the new name for your config.**
This is in the "Environment variables" subsection of the "Environment" section, which you edited in B.
As before, this points the pipeline to the config you've chosen.

<kbd><img width="820" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/566e744f-ec69-426c-894a-9a2b6ff1765f"></kbd>

**9. Scroll down to the very bottom and press "Start build"!**

