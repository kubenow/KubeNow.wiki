Welcome to the KubeNow wiki! 

# Getting Started

## Prerequisites 

### Install provisioning tools
There are 3 tools that you need to install on your local machine, in order to provision Kubernetes with KubeNow:

- [Packer](https://www.packer.io/) to build KubeNow cloud image on the host cloud
- [Terraform](https://www.terraform.io/) to fire-up the virtual infrastructure on the host cloud
- [Ansible](https://www.ansible.com/) to provision the VMs (e.g. install and configure networking, reverse proxy etc.)

### Get KubeNow
To get KubeNow please clone its repository.

```bash
git clone https://github.com/mcapuccini/KubeNow.git
```


