Welcome to the KubeNow wiki! This is a place where we aim to help you to provision Kubernetes, the KubeNow's way. If you are new to Kubernetes, and to cloud computing, this is going to take a while to grasp the first time. Luckily, once you get the procedure, it's going to be very quick to spawn your clusters.

# Getting Started

## Step 0: Prerequisites 

### Install provisioning tools
There are 3 tools that you need to install on your local machine, in order to provision Kubernetes with KubeNow:

- [Packer](https://www.packer.io/) to build KubeNow cloud image on the host cloud
- [Terraform](https://www.terraform.io/) to fire-up the virtual infrastructure on the host cloud
- [Ansible](https://www.ansible.com/) to provision the VMs (e.g. install and configure networking, reverse proxy etc.)

### Get KubeNow
To get KubeNow please clone its repository.

```bash
git clone https://github.com/mcapuccini/KubeNow.git
cd KubeNow
```

We assume that all of the commands in this wiki are ran in the KubeNow directory.

## Step 1: Bootstrap Kubernetes on a host cloud
This step depends on the cloud provider that your are going to use. Here you find a tutorial for each of the supported providers:

- [Bootstrap on OpenStack](https://github.com/mcapuccini/KubeNow/wiki/Bootstrap-Kubernetes-on-OpenStack)

## Step 2: Install add-ons

If you completed the previous steps, you should have a core Kubernetes cluster up and running, on your cloud provider. **Your cluster is not ready to be used yet**. You can finish the installation running the [add-ons.yml](https://github.com/mcapuccini/KubeNow/blob/master/playbooks/add-ons.yml) playbook, using [Ansible](https://www.ansible.com/):

```bash
ansible-playbook playbooks/add-ons.yml
```

The [add-ons.yml](https://github.com/mcapuccini/KubeNow/blob/master/playbooks/add-ons.yml) playbook installs:

 - [Weave](https://www.weave.works/) networking
 - [Traefik](https://traefik.io/) HTTP reverse proxy and load balancer
 - [Kubernetes Dashboard](http://kubernetes.io/docs/user-guide/ui/)

If you are just making your first steps with Kubernetes, this deployment is what we recommend. However, if you'd like a lighter Kubernetes installation you can comment out the `dashboard` and the `traefik` roles before running the previous playbook. When you comment out `traefik` the edge nodes will act as regular Kubernetes nodes. 
