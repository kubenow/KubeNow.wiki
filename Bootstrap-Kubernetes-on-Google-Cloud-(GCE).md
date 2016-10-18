## Prerequisites
In this tutorial we assume that:
- You have downloaded a service account file for your GCE project: Api manager > Credentials > Create credentials > Service account key

## Step 0: Build the KubeNow image (only the first time you are deploying)
The first time you are going to deploy KubeNow, you'll have to create its cloud image. This considerably speeds up the following bootstraps, as all of the required software will already be installed on the instances.

Start by creating a `packer-conf.json` file. There is a template that you can use for your convenience: `mv packer-conf.json.gce-template packer-conf.json`. In this configuration file you will need to set:
 
- **image_name**: the name of the image that will be created after the build (e.g. "kube-now")
- **source_image_name**: a Ubuntu Xenial image, already present at Google Cloud
- **account_file**: path to your service account file
- **zone**: the zone in which to launch the instance used to create the image (e.g. "europe-west1-b")
- **project_id**: your project id

Once you are done with your settings you are ready to build KubeNow using [Packer](https://www.packer.io/):

```bash
packer build -var-file=packer-conf.json packer/build.json
```

If everything goes well, you will see the new image in the GCE web interface (Compute Engine > Images). As an alternative, you can check that the image is present using the google cloud command line client:

```bash
gcloud compute images list
```

## Step 1: Bootstrap Kubernetes
Now we are going to provision the required virtual infrastructure in OpenStack using [Terraform](https://www.terraform.io/). This procedure will inject enough information in each instance, to independently provision itself. 

Start by creating a `terraform.tfvars` file. There is a template that you can use for your convenience: `mv terraform.tfvars.template terraform.tfvars`. In this configuration file you will need to set:

**Cluser configuration**
- **cluster_prefix**: every resource in your tenancy will be named with this prefix
- **KuberNow_image**: name of the image that you previously created using packer
- **keypair_name**: name of a keypair already present in your OpenStack project (for ssh node access)
- **private_network**: name of the network to fire up the instances on
- **floating_ip_pool**: a floating IP pool name
- **kubeadm_token**: a token that will be used by kubeadm, to bootstrap Kubernetes. You can run `generate_kubetoken.sh` to create a valid one.

**Master configuration**
- **master_flavor**: an instance flavor for the master

**Node configuration**
- **node_count**: number of Kubernetes nodes to be created (no floating IP is needed for these nodes)
- **node_flavor**: an instance flavor for the Kubernetes nodes 

**Edge configuration**
- **edge_count**: number of egde nodes to be created
- **edge_flavor**: an instance flavor for the edge nodes  

Once you are done with your settings you are ready to bootstrap the cluster using [Terraform](https://www.terraform.io/):

```bash
terraform get openstack # get required modules (only the first time you deploy)
terraform apply openstack # deploy the cluster
```

If everything goes well, something like the following message will be printed:

```bash
Apply complete! Resources: X added, 0 changed, 0 destroyed.
```

To verify that each node connected to the master you can run:

```bash
ansible master -a "kubectl get nodes"
```

If all of the nodes are not yet connected and in the `Ready` state, wait a minute and try again. Keep in mind that booting the instances takes a couple of minutes.

If not? Check the [Troubleshooting pages] (Troubleshooting)

Good! Now you have the core components of Kubernetes up and running, and you are ready to [install the add-ons](https://github.com/mcapuccini/KubeNow/wiki#step-2-install-add-ons).
