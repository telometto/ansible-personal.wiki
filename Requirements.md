# Requirements to install Ansible.

Personally, I prefer to install Ansible in a virtual environment (venv), using `pip`. However, the methods below should also work just fine.<br>
To install in a venv:
```
python -m venv /your/preferred/path/ansible
```
To activate the venv:
```
source /path/you/chose/bin/activate
```
Perform installation:
```
pip install --upgrade ansible
```
<br>
<br>

From Ansible's [official documentation](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html):

***

>PIP installation (recommended)

Current user:
```
$ python -m pip install --user ansible
```

Global installation (i.e. all users):
```
sudo python -m pip install ansible
```

***

>RHEL-based e.g. Fedora / CentOS:
```
# dnf install ansible

# Optional step (required if you want to use some of the modules used in this playbook)
# dnf install ansible-collection-community-general
```

***

>Debian-based e.g. Ubuntu:
```
# apt install ansible
```

***

>Arch-based:
```
# pacman -S ansible
```

***

>SUSE-based:
```
# zypper install ansible
```