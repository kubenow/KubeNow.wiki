## Prerequisites
In this tutorial we assume that:
- You downloaded and sourced the OpenStack RC file for your tenancy

```bash
source project-openrc.sh
```

- You added your workstation's ssh public key in your tenancy
- You created a private network to boot your cluster nodes on, with a router that connect's it to the external network
- You have a floating IP for each master and edge node you are going to boot (at least 2 in total)
- You have a Ubuntu Xenial image in your tenancy

Some of this steps could be automated with Terraform, and we are thinking to do this in the future. However, some user may feel like having control over these steps, and we are looking forward to your opinion about that. Unlikely, Terraform doesn't support conditional resource allocation yet, so we need to choose either an automatic or semi-automatic approach.

## Step 0: Build the KubeNow image (only the first time you are deploying)
The first time you are going to deploy KubeNow, you'll have to create its cloud image. This considerably speeds up the following bootstraps, as all of the required software will already be installed on the instances.

Start by creating the `packer-conf.json` file. There is a template that you can use for your convenience: `mv packer-conf.json.template`. In this configuration file you will need to set:

- **image_name**: the name of the image that will be created after the build (e.g. "KubeNow")
- **source_image_name**: a Ubuntu Xenial image, already present in your tenancy
- **network**: the ID of a private network, already present in your tenancy
- **flavor**: a instance flavor to use, in order to build the image
- **floating_ip_pool**: a floating IP pool

Once you are done with your setting you are ready to build KubeNow using [Packer](https://www.packer.io/):

```bash
packer build -var-file=packer-conf.json packer/build.json
```

If everything goes well, you will see the new image in the OpenStack web interface (Compute > Images). As an alternative, you can check that the image is present using the OpenStack command line client:

```bash
nova image-list
```

## Step 1: Bootstrap Kubernetes
Now we are going to provision the required virtual infrastructure in OpenStack using [Terraform](https://www.terraform.io/). This procedure will inject enough information in each instance, to independently provision itself. 


