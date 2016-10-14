Here we are listing some of the most useful logging/debug commands that could help you finding issues when trying to deploy with KubeNow.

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
