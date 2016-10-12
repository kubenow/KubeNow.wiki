The [dashboard UI](http://kubernetes.io/docs/user-guide/ui/) runs on port 8001 in the master node, and the [Trafik](https://traefik.io/) UI runs on port 8080 of each edge node. For security reasons, we discourage you to open such ports in your cloud provider, to directly access the UIs. 

To securely access the UIs you can set up some ssh tunnel, running an [Ansible](https://www.ansible.com/) playbook:

```bash
ansible-playbook playbooks/ui-tunnels-add.yml
```

If everything goes well, you should be able to access the UIs at:

- **Kubernetes Dashboard**: [http://localhost:8001/ui](http://localhost:8001/ui)
- **Traefik Dashboard for edge node 00**: [http://localhost:9000](http://localhost:9000)
- **Traefik Dashboard for edge node 01**: [http://localhost:9000](http://localhost:9001)
- **Traefik Dashboard for edge node XX**: http://localhost:90XX