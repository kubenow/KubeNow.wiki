# Bootstrap Kubernetes on OpenStack
In this tutorial we assume that:
- You downloaded the OpenStack RC file for your tenancy
- You added your workstation's ssh public key in your tenancy
- You created a private network to boot your cluster nodes on, with a router that connect's it to the external network
- You need a floating IP for each master and edge node you are going to boot (at least 2 in total)

Some of this steps could be automated with Terraform, and we are thinking to do this in the future. However, some user may feel like having control over these step, and we are looking forward to your opinion about that. Unlikely, Terraform doesn't support conditional resource allocation for the moment, so we need to choose either an automatic or semi-automatic approach.