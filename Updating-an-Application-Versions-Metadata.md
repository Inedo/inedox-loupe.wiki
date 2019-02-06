# Updating a Loupe Application Version's Metadata from BuildMaster

## Pre-requisites

The following pre-requisites are required to allow BuildMaster to manipulate application versions:

 - Valid Loupe account with administrative access *(visit https://onloupe.com/ to sign up)*
 - BuildMaster v6.1 or later installed
 - Existing Loupe product and application
 - Existing release types "Internal" and "Release", otherwise the pipeline requires modification
 - Original BuildMaster environments (Integration, Testing, Production), otherwise the pipeline requires modification
 - [Loupe extension](https://inedo.com/den/inedox/loupe) installed *(i.e. the extension in this repository)*

## Use-Cases

Updating a Loupe application's version metadata is performed in the context of a CI/CD pipeline. With BuildMaster, any of the the following use-cases can be completely automated:

 - creating a Loupe application version any time a release is created in BuildMaster
 - setting the "release type" of an application version based on pipeline progress or a BuildMaster release variable
 - setting the "promotion level" in the same manner
 - assigning a release notes URL that could link back to BuildMaster itself, or externally if published from BuildMaster
 - applying the exact release date to the version

## Configuring BuildMaster

All of the use-cases above can be accomplished with the `Loupe::Ensure-ApplicationVersion` operation in a deployment plan. In this example, we will create an application in BuildMaster using a single deployment plan and pipeline to demonstrate. 

### Connection Information

In order to update version metadata, we must configure the credentials used to connect. See the [Configuring Loupe Resource Credentials tutorial](configuring-loupe-resource-credentials) to configure the necessary credentials.

### Create the Application

Create a new BuildMaster application via the application dropdown in the header and select *Create new application...*. For simplicity, name the application "Loupe" and use the default pipeline environments. This will auto-create a plan and pipeline. 

### Edit the Pipeline

Select the *Pipelines* submenu, and replace the auto-generated "Loupe" pipeline via the JSON Editor:

```
{
  "Name": "Loupe",
  "Color": "#f27e1a",
  "Stages": [
    {
      "Name": "Integration",
      "Targets": [
        {
          "PlanName": "Deploy Loupe",
		   "EnvironmentName": "Integration"
        }
      ]
    },
    {
      "Name": "Testing",
      "Targets": [
        {
          "PlanName": "Deploy Loupe",
          "EnvironmentName": "Testing"
        }
      ]
    },
    {
      "Name": "Production",
      "Targets": [
        {
          "PlanName": "Deploy Loupe",
          "EnvironmentName": "Production"
        }
      ],
      "Variables": {
		"LoupeReleaseStatus": "Release"
	  }
    }
  ],
  "Variables": {
	"LoupeReleaseStatus": "Internal"
  },
  "PostDeploymentOptions": {
    "CreateRelease": false,
    "CancelReleases": false,
    "DeployRelease": true
  }
}
```

### Edit the Plan

Visit the *Plans* submenu, and replace the "Deploy Loupe" plan with the following in text mode:

```
set $ReleaseDate = "";

if $LoupeReleaseStatus == Release
{
    set $ReleaseDate = $Date;
}

Loupe::Ensure-ApplicationVersion
(
    Credentials: Loupe,
    Product: {your-loupe-product},
    Application: {your-loupe-application},
    Description: Updated by BuildMaster on $Date,
    ReleaseType: $LoupeReleaseStatus
);
```

Make sure you replace the `{your-loupe-product}` and `{your-loupe-application}` with your own product and application names as per:

![Loupe dashboard products and applications](images/loupe-products-and-apps.png "Loupe Products and Applications")

Once saved, we can begin the automation.

### Creating a New Build

From the *Releases* submenu, select *create*, version 0.0.0 will work as a default, and then select the "Create Release" button. If you already have a version in mind to edit, use that instead of 0.0.0, but note that it *will* update the metadata in Loupe including the description and release status.

From the release page, select "Create Build", and the deployment plan will execute, likely too quickly to watch live. Selecting the deployment in the "Deployments" section of the build page will display the logs of the operation, particular whether it was successful or not.

When viewed within Loupe, the new version appears as follows:

![Loupe Version 0.0.0](images/loupe-new-version.png)

### Releasing the Build

With the version created, we can then deploy the BuildMaster build to Testing, then Production. Once the deployment to the Production stage is completed, the release will be updated within Loupe and release date set:

![Loupe Version 0.0.0](images/loupe-new-version-released.png)

