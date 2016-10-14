Here we are listing some of the most useful logging/debug commands that could help you finding issues when trying to deploy with KubeNow.

### Error from Terraform while provisioning
It you are having problems with Terraform, sometimes the terraform saved state files or cached Terraform modules are out of sync with your infrastructure, destroy your nodes manually in your tenancy and remove all state files and cached modules:
```
.terraform/ # remove this directory
terraform.tfstate # remove this file
terraform.tfstate.backup # remove this file
```

### Problems connecting with SSH to the nodes

_Is your OpenStack ssh key added to your local keyring_
```bash
ssh-add my_openstack_keypair_private_key
```
_Did your nodes boot OK? See below -_'Logs from Bootstrapped nodes on OpenStack'_

### Logs from Bootstrapped nodes on OpenStack

If you are unable to get a status from the nodes with `ansible master -a "kubectl get nodes"` the nodes might not have started all right.

_List the startup and installation logs of a node:_
```bash
# first get a list of node id:s and ip:s
nova list

# then show console output from node of interest
nova console-log <id of node of interest>
```

### Listing the host names and ip numbers
```bash
# The bootstrap step should create an inventory list being used by Ansible,
# this inventory contains host-names and ip numbers
cat inventory
```

### Kubernetes debug

Some frequently used commands to list the status and logs of kubernetes:

_List kubernetes pods on your master node_
```bash
# if you are connected to the node via ssh:
kubectl get pods --all-namespaces

# with Ansible you can execute a command on a node and get the output to your local computer
ansible <your-master-name-or-ip> -a "kubectl get pods --all-namespaces"
```
_Describe status of a specific pod on your master node_
```bash
kubectl describe pod <pod id> --all-namespaces

# with Ansible you can execute a command on a node and get the output to your local computer
ansible <your-master-name-or-ip> -a "kubectl describe pod <pod id> --all-namespaces"
```
_Get the service log for kubernetes_
```bash
sudo journalctl -r -u kubelet

# with Ansible you can execute a command on a node and get the output to your local computer
ansible <your-master-name-or-ip> -a "journalctl -r -u kubelet"
```

For a complete guide of kubectl, [http://kubernetes.io/docs/user-guide/kubectl-cheatsheet/](http://kubernetes.io/docs/user-guide/kubectl-cheatsheet/)
