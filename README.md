# Install Ansible on Ubuntu VM

## Installation Steps:

```
sudo apt update
sudo apt upgrade -y
```
## Install Ansible

```
sudo apt install -y software-properties-common
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install -y ansible

```
## Verify Installation
```
ansible --version
```
