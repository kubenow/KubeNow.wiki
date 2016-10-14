Here we are listing some of the most useful logging/debug commands that could help you finding issues when trying to deploy with KubeNow.

### Error from Terraform while provisioning
It you are having problems with Terraform, sometimes the terraform saved state files or cached Terraform modules are out of sync with your infrastructure, destroy your nodes manually in your tenancy and remove all state files and cached modules:
```
.terraform/ # remove this directory
terraform.tfstate # remove this file
terraform.tfstate.backup # remove this file
```

### Bootstrap on OpenStack

If you are unable to get a Ready status from the nodes with `ansible master -a "kubectl get nodes"` the nodes might not have started all right.

**List the startup and installation logs of a node:**
```bash
# first get a list of node id:s
nova list

# then show console output from node of interest
nova console-log <id of node of interest>
```

## Listing the host names and ip numbers

```bash
# The bootstrap step should create an inventory list being used by Ansible,
# this inventory contains host-names and ip numbers
cat inventory
```

## Kubernetes debug

Some frequently used commands to list the status and logs of kubernetes:

**List kubernetes pods on your master node**
```bash
# if you are connected to the node via ssh:
kubectl get pods --namespace=kube-system

# via Ansible on your local computer
ansible <your-master-name-or-ip> -a "kubectl get nodes"
```





Is your OpenStack ssh key added to your local keyring
ssh-add my_openstack_keypair_private_key

Connect to the nodes with ssh:

One way to run commands on the nodes is using Ansible

Check the startup and installation logs of the nodes when deployed with therraform

- Is there some errors whe



Is the ssh key 
