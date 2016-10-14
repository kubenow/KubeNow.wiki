Here we are listing some of the most useful logging/debug commands that could help you finding issues when trying to deploy with KubeNow.

## Error from Terraform while provisioning
It you are having problems with terraform, one usual problem is that the terraform saved state files are out of sync with your infrastructure, destroy your nodes manually in your tenancy and remove all state files and cached modules:
```
.terraform/ # remove this directory
terraform.tfstate # remove this file
terraform.tfstate.backup # remove this file
```

## Bootstrap on OpenStack

If you ane not able to connect the nodes with `ansible master -a "kubectl get nodes"` the nodes might not have started alright.

```bash
**List the startup and installation logs of a node:**
# first get a list of node id:s
nova list

# then show console output from node of interest
nova console-log <id of node of interest>
```


ansible master -a "kubectl get nodes"

If all of the nodes are not yet connected and in the Ready state, wait a minute and try again. Keep in mind that booting the instances takes a couple of minutes.

To list your nodes ip and id numbers:



To see log (boot and install log) on your nodes:

# get list of node id:s
nova list



General 1. are the nodes up and running

OpenStack
Are the nodes up and running

Not able to connect to the master node:

List the nodes and their ip-numbers on OpenStack:
nova list

List the startup and installation logs of a node:


Is your OpenStack ssh key added to your local keyring
ssh-add my_openstack_keypair_private_key

Connect to the nodes with ssh:

One way to run commands on the nodes is using Ansible

Check the startup and installation logs of the nodes when deployed with therraform

- Is there some errors whe



Is the ssh key 
