Currently the pipeline can be used in three main ways:

(I) [**Geo-reference images via a sequential mosaic**](https://github.com/AdlerFarHorizons/NITELite-pipeline/wiki/What-the-pipeline-does#iii-georeferencing-images-via-a-sequential-mosaic) - matches the flight photos to manually-referenced images.

(II) [**Create a mosaic from referenced images**](https://github.com/AdlerFarHorizons/NITELite-pipeline/wiki/What-the-pipeline-does#ii-creating-a-mosaic-from-referenced-images) - uses referenced (manually or otherwise) flight images to create a mosaic.

(III) **Querying the data** - filtering through the output data to retrieve particular images.

The below steps will walk you through how to run the pipeline to accomplish these objectives, and how to edit pipeline settings.

**TODO:** Make which of the above we're doing below clearer.

**TODO:** Add for each step an explanation of what is being done.

# A) Run the pipeline with default settings.

**1.** Log in to AWS via the IAM account you were provided

[AWS Console IAM Sign-in](https://611695165675.signin.aws.amazon.com/console)

(**NOTE**: Be sure to choose IAM user, you will not see the project in Step 4 if you are signed in with the incorrect credentials.)

<kbd><img alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/6f8df0d7-330a-4ac7-b4cc-4ee43dfaffd8"></kdb>

**2.** Once logged in, ensure that your region is set to "N. Virginia" (aka us-east-1).
Next, navigate to the search in the upper left. The image below shows this for the console home page, but the search and region are available on any page.

<kbd><img width="1724" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/4e78595c-f91e-45c2-a274-8bc45c2c9f75"></kbd>

**3.** Search for "CodeBuild" and click on the result under Services.

<kbd><img width="1117" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/8ceb6f10-a9b8-4413-b406-011584637db1"></kbd>

**4.** Click on the "nitelite-pipeline" project.  
(**NOTE**: if you do not see the project here, you may have logged in with your root credentials. Please go back to step 1 and use the link and IAM sign-in information for your Adler IAM account.)

Click on the *left* link indicated by the arrow.

<kbd><img width="1713" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/70926cb1-5fa3-4934-884f-9203c42f7d0e"></kbd>

**5.** Click "Start build".  
(**NOTE**: we are not actually "building" any code. Build is just the general term for executing a project. You can think of the process as "building output", if you like.)

<kbd><img width="1699" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/c6f29499-c3ef-4407-9b30-f2836a489291"></kbd>

**6.** Monitor the "Build logs" and the "Phase details" tabs to see the pipeline progress.

<kbd><img width="1712" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/76fb6270-a6f3-48a6-baff-505c630e5db2"></kbd>

**7.** When your build is completed successfully, it will say 'SUCCEEDED'.
To find the output, look in the build logs look for for the line that says "Artifacts will be stored in s3://...".
Below is an example output (output info is at line 9120).
Copy or write down the output path for reference.

<kbd><img width="979" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/47498136/8edd715a-7d1b-4d93-8565-d220d39eee61"></kbd>

**8.** Navigate to the S3 section of AWS (use the search bar as you did for CodeBuild), and select "nitelite.pipeline-output".
Once inside, navigate to the path listed at the previous step.

<img width="634" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/2252d7fb-eb9e-4709-8969-031d570f8922">

**TODO:** Make it as easy as possible to find the output, by just copy-pasting.

**9.** You can download the output one file at a time by selecting the file, and then "Download".
Downloading multiple objects at a time is more complex, but you can find [instructions here](https://docs.aws.amazon.com/AmazonS3/latest/userguide/download-objects.html#download-multiple-objects).
(**NOTE**:  The path in the photo below is an example, the linked path to *your* output from CodeBuild point to your build output)<kbd><img width="1365" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/b9182f5d-4855-4fbb-a024-c96b3b155fbf"></kbd>

**TODO:** Ensure the output here matches that from running the default use case.

# B) Change the use case

By default, the steps in (A) will query the results of geo-referencing FH135.
In this step we will demonstrate how to change the use case to generating a mosaic from referenced images.

**1.** Repeat steps A1 through A4.

**2.** Instead of clicking "Start build" click "Start build with overrides".

<kbd><img width="875" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/bc494af4-bae5-4aa2-8551-89f12ced8baa"></kbd>

**3.** Scroll down to the "Environment" section and click on the "Additional configuration" tab.

<kbd><img width="992" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/8a16e061-7826-43d5-bdb4-6f2ef960bb1a"></kbd>

**4.** Scroll down to the "Environment variables" section and replace the ./configs/query.yaml with ./configs/mosaic.yaml.
This will change the use case from retrieving the data to creating a mosaic from referenced images.

<kbd><img width="886" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/9e4507f0-61f9-4063-af83-7461fe48b940"></kbd>

**6.** Scroll down to the bottom and click "Start build"! Monitor the "Build logs" and "Phase details" for progress.

<kbd><img width="979" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/afd15024-1aef-4b47-9a39-95bbf52f3b9c"></kbd>

**7.** When your build is completed successfully, it will say 'Successful'.
To find the output, look in the build logs look for for the line that says "Artifacts will be stored in s3://...".
Here is an example output (output info is at line 9120):

<kbd><img width="979" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/47498136/8edd715a-7d1b-4d93-8565-d220d39eee61"></kbd>


# C) Running with modified settings

**1.** Log in to your GitHub account and "fork" this repository. Forking makes a copy of the code that is yours to edit.
[the NITELite-pipeline repository](https://github.com/AdlerFarHorizons/NITELite-pipeline).

(**NOTE:** You only need to fork the repository the first time you modify settings.)

**TODO:** Add note about syncing forks.
**TODO:** Add note about changing the name.

<kbd><img width="1479" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/e3c043c8-f91d-4f32-9782-0344157213e5"></kbd>

**2.** Navigate to your forked copy of /NITELite-pipeline/blob/main/configs/query.yaml

Please be sure you are editing in **your** repo: https://github.com/[**GithubUser**]/NITELite-pipeline/blob/main/configs/sequential-mosaic.yaml

<kbd><img width="919" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/c12281a5-b612-4422-9a3e-581e93ccbf88"></kbd>


If at any point the contents of the file become mis-formatted you can find [a fresh copy here](https://github.com/AdlerFarHorizons/night-horizons-mapmaker/blob/main/configs/sequential-mosaic.yaml).


**3.** Click on the "Edit" button on the right side of the screen.

<kbd><img width="1725" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/015960b0-4a7b-4955-82ca-982adac98bac"></kbd>

**4.** Edit the config accordingly.
For example, to select all data in a 1km-radius square around your favorite latitude and longitude, convert that coordinate to EPSG 3857 using [your favorite coordinate transformer](https://epsg.io/transform#s_srs=4326&t_srs=3857&x=NaN&y=NaN), and then change lines 32 through 35.

<kbd><img width="863" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/d3c7fb99-8fdf-43df-8d0e-7e639890abcf"></kbd>

**5.** Click on "Commit changes..." to save the changes. A new window will pop up. Click "Commit changes" a second time. The page should now be edited.

<kbd><img width="563" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/cce0a30a-a6b7-404b-bdc4-fb2e5bc093ae"></kbd>

**6.** Repeat steps B1 (which is actually A1 to A6) and B2. In the "Source" section change the Repository URL to your forked URL.

**TODO:** Avoid jumping around.

**TODO:** Add note about how to find the URL.

<kbd><img width="833" alt="image" src="https://github.com/AdlerFarHorizons/NITELite-pipeline/assets/8739972/c3701824-931c-47ef-ac1f-4fd7beafb95f"></kbd>

**7.** Repeat steps the rest of the steps in B, and you're done!

