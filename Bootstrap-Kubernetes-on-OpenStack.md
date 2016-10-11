# Bootstrap Kubernetes on OpenStack
## Prerequisites
In this tutorial we assume that:
- You downloaded the OpenStack RC file for your tenancy
- You added your workstation's ssh public key in your tenancy
- You created a private network to boot your cluster nodes on, with a router that connect's it to the external network
- You need a floating IP for each master and edge node you are going to boot (at least 2 in total)