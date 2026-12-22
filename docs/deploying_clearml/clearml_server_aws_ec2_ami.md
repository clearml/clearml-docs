---
title: AWS EC2 AMIs
---

Deployment of ClearML Server on AWS is easily performed using AWS AMIs, which are available in the AWS community AMI catalog.
The [ClearML Server community AMIs](#clearml-server-aws-community-amis) are configured by default without authentication
to allow quick access and onboarding.

After deploying the AMI, configure the ClearML Server instance to provide the authentication scheme that 
best matches the workflow.

For information about upgrading a ClearML Server in an AWS instance, see [here](upgrade_server_aws_ec2_ami.md).

:::important
If ClearML Server is being reinstalled, clearing browser cookies for ClearML Server is recommended. For example, 
for Firefox, go to Developer Tools > Storage > Cookies, and for Chrome, go to Developer Tools > Application > Cookies,
and delete all cookies under the ClearML Server URL.
:::

## Launching

:::warning
By default, ClearML Server deploys as an open network. To restrict ClearML Server access, follow the instructions 
in the [Security](clearml_server_security.md) page.
:::

The minimum recommended amount of RAM is 8 GB. For example, a `t3.large` or `t3a.large` EC2 instance type would accommodate the recommended RAM size.

**To launch a ClearML Server AWS community AMI**, use one of the [ClearML Server AWS community AMIs](#clearml-server-aws-community-amis) 
and see:

* The AWS Knowledge Center page, [How do I launch an EC2 instance from a custom Amazon Machine Image (AMI)?](https://aws.amazon.com/premiumsupport/knowledge-center/launch-instance-custom-ami/)
* Detailed instructions in the AWS Documentation for [Launching an Instance Using the Launch Instance Wizard](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/launching-instance.html).

## Accessing ClearML Server

Once deployed, ClearML Server exposes the following services:

* Web server on `TCP port 8080`
* API server on `TCP port 8008`
* File Server on `TCP port 8081`

**To locate ClearML Server address:**

1. Go to AWS EC2 Console.
1. In the **Details** tab, **Public DNS (IPv4)** shows the ClearML Server address.

**To access ClearML Server WebApp (UI):**

* Direct browser to its web server URL: `http://<Server Address>:8080`

**To SSH into ClearML Server:**

* Log into the AWS AMI using the default username `ec2-user`. Control the SSH credentials from the AWS management console.

### Logging in to the WebApp (UI)

Enter any name to log in to the ClearML WebApp (UI). If needed, modify the default login behavior to match workflow policy, 
see [Configuring Web Login Authentication](clearml_server_config.md#web-login-authentication) 
on the "Configuring Your Own ClearML Server" page.

## Storage Configuration

The pre-built ClearML Server storage configuration is the following:

* MongoDB: `/opt/clearml/data/mongo_4/`
* Elasticsearch: `/opt/clearml/data/elastic_7/`
* File Server: `/opt/clearml/data/fileserver/`


## Backing Up and Restoring Data and Configuration

:::warning
Stop your server before backing up or restoring data and configuration.
:::

:::note
If data is being moved between a **Trains Server** and a **ClearML Server** installation, make sure to use the correct paths 
for backup and restore (`/opt/trains` and `/opt/clearml` respectively).
:::

The commands in this section are examples for backing up and restoring data and configuration.

If data and configuration folders are in `/opt/clearml`, then archive all data into `~/clearml_backup_data.tgz`, and 
configuration into `~/clearml_backup_config.tgz`:

```bash
sudo tar czvf ~/clearml_backup_data.tgz -C /opt/clearml/data .
sudo tar czvf ~/clearml_backup_config.tgz -C /opt/clearml/config .
```

**If data and configuration need to be restored**:

1. Verify you have the backup files.
1. Replace any existing data with the backup data:

   ```bash
   sudo rm -fR /opt/clearml/data/* /opt/clearml/config/*
   sudo tar -xzf ~/clearml_backup_data.tgz -C /opt/clearml/data
   sudo tar -xzf ~/clearml_backup_config.tgz -C /opt/clearml/config
   ```
1. Grant access to the data:

   ```bash
   sudo chown -R 1000:1000 /opt/clearml
   ```
        

## ClearML Server AWS Community AMIs

The following section contains a list of AMI Image IDs per-region for the latest ClearML Server version.



### Latest Version

#### v2.6.0

* **af-south-1** : ami-0d3b1cec0d49230b0
* **ap-east-1** : ami-0e9db9e7a07424a3c
* **ap-east-2** : ami-0f2f5d3e8b05bf8d8
* **ap-northeast-1** : ami-0bf314076d0ccaf41
* **ap-northeast-2** : ami-0db7b890c1d2478f0
* **ap-northeast-3** : ami-07d3c41719a0a9e7a
* **ap-south-1** : ami-0ace97f6a66862b43
* **ap-south-2** : ami-0b43897484b45ebba
* **ap-southeast-1** : ami-0ae847887dfe6dd79
* **ap-southeast-2** : ami-0b9fb7508f871a552
* **ap-southeast-3** : ami-070a33a301698fc45
* **ap-southeast-4** : ami-052979f76ebe9aa3a
* **ap-southeast-5** : ami-00af58653760325a5
* **ap-southeast-6** : ami-0bad5a4332a07f7b0
* **ap-southeast-7** : ami-0e54db638cd48202f
* **ca-central-1** : ami-00f851be00f753243
* **ca-west-1** : ami-0b9ece5dee4a9aa99
* **eu-central-1** : ami-03c61e4262c2b1809
* **eu-central-2** : ami-057b04404c0c9c5ef
* **eu-north-1** : ami-06658bd5340115f68
* **eu-south-1** : ami-0e4996dc638463a17
* **eu-south-2** : ami-0d378f4b988743814
* **eu-west-1** : ami-0faf02e2250d90f88
* **eu-west-2** : ami-09c8d3dacb9085350
* **eu-west-3** : ami-050cd713a9fef501f
* **il-central-1** : ami-06cf6ddd90e67bcb5
* **me-central-1** : ami-0f55fd733c45fcf03
* **mx-central-1** : ami-0bd068f620434461a
* **sa-east-1** : ami-05617a9cffb13630b
* **us-east-1** : ami-0e34d9d0e927f12c8
* **us-east-2** : ami-0a1b7999ab7ed1207
* **us-west-1** : ami-0fe7e15bae8b28463
* **us-west-2** : ami-02bae2c2b0bdefc7c

## Next Step

To keep track of your experiments and/or data, the `clearml` package needs to communicate with your server. 
For instruction to connect the ClearML SDK to the server, see [ClearML Setup](../clearml_sdk/clearml_sdk_setup.md).
