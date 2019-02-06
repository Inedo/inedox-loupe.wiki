# Configuring a Loupe Issue Source in BuildMaster

## Pre-requisites

The following pre-requisites are required to integrate BuildMaster with Loupe:

 - Valid Loupe account *(visit https://onloupe.com/ to sign up)*
 - Existing issues in Loupe *(see [Managing Events and Issues](https://doc.onloupe.com/ServerUsersGuide_Issues_ManageSummary.html) for more information)*
 - BuildMaster v6.1 or later installed
 - [Loupe extension](https://inedo.com/den/inedox/loupe) installed *(i.e. the extension in this repository)*

## Configuring BuildMaster

An issue source in BuildMaster may configured at the system level, or the application level. In this example, we will configure a Loupe issue source for a single application.

### Connection Information

Before configuring the issue source, we must configure the credentials used to connect. Visit *Administration* > *Components & Extensibility* > *Resource Credentials*. Select "Loupe" as the credentials, and enter the following fields:

 - **Name:** a descriptive name to differentiate these credentials in the BuildMaster UI
 - **API base URL:** leave the default value (https://us.onloupe.com) unless you are self-hosting Loupe server
 - **Tenant name:** Hosted Loupe should always supply a tenant, also known as a customer name. If you are self-hosting Loupe, then you may still be be multi-tenant, although most likely your installation will be single tenant, in which case you can omit this value
 - **User name:** a user name (typically, if not always, an email address) used to connect to the Loupe server
 - **Password:** a valid password for the supplied user name

### Creating the Issue Source

Once the credentials are saved, we can add the issue source. To add one, visit the *Issues* submenu of an application, and select *configure external source*. Select "Loupe Issue Source" (if applicable), then enter the following fields:

 - **Name:** *default*
 - **Credentials:** select the credentials created in the previous step
 - **Tenant:** *default*
 - **Product:** enter the name of the Loupe product, this value can be found in the "All Apps" section of the Loupe application (red text from the image below)
 - **Application:** enter the name of the Loupe application (blue text from the image below)
![Loupe dashboard products and applications](images/loupe-products-and-apps.png "Loupe Products and Applications")
 - **Application version:** this value determines which BuildMaster releases are associated with which Loupe issues. By default it uses the `$ReleaseNumber` variable from BuildMaster, meaning release 1.2.3 in BuildMaster automatically synchronizes with application version 1.2.3 in Loupe. If the release number in Loupe does not match the release number in BuildMaster exactly, issues will not be returned. This can be mitigated with wildcards, e.g. specifying `$ReleaseNumber.*` will pull all issues from Loupe that start with `1.2.3.`

### Synchronizing Issues

To synchronize Loupe issues in BuildMaster, simply create a new release in BuildMaster with the same release number as an application version in the Loupe application that has existing issues:

![Loupe Issue](images/loupe-issue.png)

After specifying `$ReleaseNumber.*` in the issue source configuration and creating the BuildMaster release with a matching value (in this case 6.1.0), browsing to the *Issues* section in the application's submenu will display the matching issues after perfoming a *quick refresh*:

**BuildMaster Release**

![BuildMaster Release](images/buildmaster-release.png)

**Issues Page - BuildMaster**

![Loupe Issues - BuildMaster](images/loupe-issues-buildmaster.png)

**Issues Page - Loupe**

![Loupe Issues - Loupe](images/loupe-issues-loupe.png)

### Troubleshooting

Common issues that arise are:

##### No issues are synchronized:

For an issue to be synchronized, the "application version" field must match a Loupe issue's application version such that the field in BuildMaster matches a Loupe application version that falls between the "first seen in" and "last seen in" fields, inclusive. Additionally, at least one release *must* exist in BuildMaster for the synchronization to occur.

For more diagnostic information, see the [Logs](#logs) section below.

##### Only some issues appear to be synchronized:

Issues are associated with applications in Loupe, so if issues are scattered across multiple applications, they may not get picked up during synchronization. To mitigate this, multiple issue sources can be defined within BuildMaster with different Loupe applications specified.

##### Logs:

Logs for issue source synchronization are found on the *Administration* > *Executions* page under the type "Issue Source Refresh". Quick refreshes on the *Issues* will not be logged, however. To ensure a log gets generated for a refresh, edit the existing issue source (either on the *Issues* submenu *configure issue source* for applications, or *Administration* > *Issue Sources*), and select "Manual Refresh".

