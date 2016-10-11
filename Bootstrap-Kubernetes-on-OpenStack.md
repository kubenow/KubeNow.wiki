## Prerequisites
In this tutorial we assume that:
- You downloaded and sourced the OpenStack RC file for your tenancy

```bash
source project-openrc.sh
```

- You added your workstation's ssh public key in your tenancy
- You created a private network to boot your cluster nodes on, with a router that connect's it to the external network
- You have a floating IP for each master and edge node you are going to boot (at least 2 in total)

Some of this steps could be automated with Terraform, and we are thinking to do this in the future. However, some user may feel like having control over these steps, and we are looking forward to your opinion about that. Unlikely, Terraform doesn't support conditional resource allocation for the moment, so we need to choose either an automatic or semi-automatic approach.

## Step 0: Build the KubeNow image (only the first time you are deploying)
The first time you are going to deploy KubeNow, you'll have to create its cloud image. This considerably speeds up the following bootstraps, as all of the required software will already be installed on the instances.

