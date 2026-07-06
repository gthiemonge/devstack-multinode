# Devstack Multinode Deployment

Automated provisioning and deployment of OpenStack DevStack across multiple VMs on a libvirt hypervisor.

## Prerequisites

- Ansible with the following collections:
  ```
  ansible-galaxy collection install community.libvirt community.crypto ansible.posix
  ```
- SSH access to the hypervisor (defined in `hosts`)

## Usage

### 1. Provision the hypervisor and VMs

```bash
ansible-playbook -i hosts prepare.yaml
```

This playbook targets the hypervisor and:
- Downloads a CentOS Stream 10 cloud image
- Installs libvirt and tooling
- Creates a libvirt storage pool (`images`)
- Generates an SSH keypair for VM access
- Customizes the cloud image (injects SSH key, sets root password)
- Creates VM disk volumes (100G each)
- Creates and starts VMs (64GB RAM, 32 vCPUs, `default` network)
- Waits for VMs to obtain IP addresses
- Generates `inventory.ini` and fetches the SSH private key locally

The number of VMs defaults to 3. Override with:
```bash
ansible-playbook -i hosts prepare.yaml -e vm_count=5
```

### 2. Prepare the VMs

```bash
ansible-playbook -i inventory.ini prepare_vm.yaml
```

This playbook connects to each VM (via the hypervisor as a jump host) and:
- Verifies SSH connectivity
- Expands the root partition and filesystem to 100G
- Sets the hostname
- Creates `cloud-user` with passwordless sudo
- Copies root's SSH authorized keys to `cloud-user`
- Installs development tools (ansible-core, git, gcc, make, golang, vim, bash-completion)

### 3. Deploy DevStack

Edit `templates/local.conf.j2` to configure your DevStack deployment. The template has access to all inventory variables:
- `{{ ansible_host }}` - the current VM's IP
- `{{ groups['devstack'] }}` - all VM names
- `{{ hostvars[host].ansible_host }}` - IP of any VM

Then run:
```bash
ansible-playbook -i inventory.ini devstack_deploy.yaml
```

This playbook connects as `cloud-user` and:
- Clones devstack from opendev.org
- Renders and deploys `local.conf`
- Runs `stack.sh` (output logged to `/opt/stack/stack.sh.log` on each VM)

## File Structure

```
hosts                       # Hypervisor inventory
prepare.yaml                # Playbook: provision hypervisor and VMs
prepare_vm.yaml             # Playbook: configure VMs
devstack_deploy.yaml        # Playbook: deploy DevStack
templates/local.conf.j2     # DevStack local.conf template
inventory.ini               # Generated: VM inventory (created by prepare.yaml)
devstack_key                # Generated: SSH private key (fetched by prepare.yaml)
```
