# 🐧 Welcome to Rajjab Ali's Linux Automation Wiki

This wiki documents my hands-on experience as a Linux Administrator, focusing on automation, security, monitoring, and system hardening.  
Whether you're a system engineer, DevOps enthusiast, or IT admin, you'll find useful scripts, guides, and SOPs here.

---

## 📚 Contents

- [🔧 Ansible Playbooks](#-ansible-playbooks)
- [🔐 Linux Hardening Guide](#-linux-hardening-guide)
- [🖥️ Server Build SOP](#️-server-build-sop)
- [📜 Useful Shell Scripts](#-useful-shell-scripts)
- [📊 Monitoring & Log Analysis](#-monitoring--log-analysis)
- [📂 Backup & DR Strategy](#-backup--dr-strategy)
- [📎 Resources & Tools](#-resources--tools)

---

## 🔧 Ansible Playbooks

Automation made simple using Ansible:
- OS patching & package installation
- User/group creation
- Service configuration (NTP, Apache, SSH)
- Compliance enforcement

Example Playbook:

```yaml
- name: Install Apache Web Server
  hosts: webservers
  become: true
  tasks:
    - name: Install httpd
      yum:
        name: httpd
        state: present
