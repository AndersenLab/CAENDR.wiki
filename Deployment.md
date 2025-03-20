# Overview

This page outlines how to deploy a new version of a module to the public site.


# Deploying the Site

*Pre-requisites*: 
- Ensure that you are logged in to the GCLOUD GCP project in the CLI, or using a devops service account.

## Publishing a New Version

This section describes how to compile your changed code and upload it to GCP, where it can then be deployed.  All(?) of the CaeNDR modules are compiled as Docker containers, which are published to the Google Cloud Registry.

1.  Open a terminal at the root of the project.

2.  Set the required environment variables ([read more](Running-CaeNDR-Locally#environment-variables)):
    ```bash
    export ENV={ ENV_TO_DEPLOY }
    export GOOGLE_APPLICATION_CREDENTIALS={ PATH_TO_GCP_CREDENTIALS }
    ```

3.  Increment the versions for each module that is being updated as part of the deployment:
    * Update the `version` property for the module in the `/env/{env}/global.env`
    * Update `version` in the file `src/modules/{module_name}/module.env`

4.  Move to each module folder and configure the modules for deployment:
    ```bash
    cd src/modules/{module_name}
    make configure
    ```
    * The module root folder should now contain a *.env* file
    * The module root folder SHOULD NOT contain a *venv* folder

5.  Publish the module to GCR (src/modules/{module_name}):
    ```bash
    make publish
    ```

6.  When the command completes, check the [GCR](https://console.cloud.google.com/gcr/images/caendr/global/caendr-db-operations?authuser=1&project=caendr) and confirm your image with the proper version tag is appearing.


## Deploying a Published Image

### Old Method (DEPRECATED)

5. Deploy new app version:
    ```bash
    make cloud-resource-deploy
    ```


# Troubleshooting

* Even if ENV and GOOGLE_APPLICATION_CREDENTIALS are set correctly you will need to be [logged into gcloud and configure docker](#setting-the-environment-and-gcloud-login) to enable publishing containers to GCR since the service account does not have permissions to publish.
* Sometimes after deployment of the full application the ext_assets folder will not copy to the GCP static bucket, but terraform state will reflect the correct bucket resources. You'll notice the CeNDR logo and worms video will not show up on the home page. Simply redeploy the full application and the assets should be correctly copied to the GCP static bucket, fixing the issue.
* Deployment will not work if a virtual environment exists in `img_thumb_gen`, giving an error like the following:
    ```
    ╷
    │ Error: Error while updating cloudfunction configuration: Error waiting for Updating CloudFunctions Function: Error code 14, message: The service has encountered an error during container import. Please try again later
    │ 
    │   with module.img_thumb_gen.google_cloudfunctions_function.generate_thumbnails,
    │   on modules/img_thumb_gen/cloud-function.tf line 1, in resource "google_cloudfunctions_function" "generate_thumbnails":
    │    1: resource "google_cloudfunctions_function" "generate_thumbnails" {
    │ 
    ╵
    make: *** [cloud-resource-deploy] Error 1
    ```
  Remove the `venv` directory and try redeploying.
* Due to a race condition, sometimes Terraform will attempt to access the new site image before it has been built and published to GCP. Manually publishing the image by running `make publish` in `src/modules/site` (or `src/modules/site-v2`), then deploying, should fix this issue.


## Deployment of Individual Components
-------------------------------------------------------------------
Targeted deployment is under construction until isolated TF states can be establish for each module.