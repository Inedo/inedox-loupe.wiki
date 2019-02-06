# Configuring Loupe Resource Credentials in BuildMaster

## Pre-requisites

The following pre-requisites are required to integrate a BuildMaster issue source with Loupe:

 - Valid Loupe account *(visit https://onloupe.com/ to sign up)*
 - BuildMaster v6.1 or later installed
 - [Loupe extension](https://inedo.com/den/inedox/loupe) installed *(i.e. the extension in this repository)*

## Configuring BuildMaster

To configure Loupe resource credentials, visit *Administration* > *Components & Extensibility* > *Resource Credentials*. Select "Loupe" as the credentials, and enter the following fields:

 - **Name:** a descriptive name to differentiate these credentials in the BuildMaster UI
 - **API base URL:** leave the default value (https://us.onloupe.com) unless you are self-hosting Loupe server
 - **Tenant name:** Hosted Loupe should always supply a tenant, also known as a customer name. If you are self-hosting Loupe, then you may still be be multi-tenant, although most likely your installation will be single tenant, in which case you can omit this value
 - **User name:** a user name (typically, if not always, an email address) used to connect to the Loupe server
 - **Password:** a valid password for the supplied user name
