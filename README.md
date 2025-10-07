# Automate_user_Creation_On_Linux_Server_Using_Ansible

## Step 1: Install and Configure Ansible
On a control node (e.g., Ubuntu):
sudo apt update
sudo apt install ansible -y

- Verify installation:
ansible --version


## Step 2: Set up Ansible Inventory File

Create or edit your inventory file at /etc/ansible/hosts (or create a custom one like inventory.ini):
[linux_servers]
server1 ansible_host=192.168.1.10 ansible_user=ubuntu
server2 ansible_host=192.168.1.11 ansible_user=ubuntu
Replace IPs and usernames with your actual server details.

- You can test connectivity with:
ansible all -m ping -i inventory.ini


## Step 3: Basic Playbook – Automate User Creation

Create a file named create_users.yml:
---
- name: Automate user creation
  hosts: linux_servers
  become: yes
  tasks:
    - name: Create a new user
      user:
        name: "{{ item.username }}"
        state: present
        shell: /bin/bash
        create_home: yes
      loop:
        - { username: "user1" }
        - { username: "user2" }

- Run it with: ansible-playbook -i inventory.ini create_users.yml

## Step 4: Updated Playbook – Add Groups & SSH Keys

Now enhance the playbook to include group assignments and SSH key setup:
---
- name: Automate user creation
  hosts: linux_servers
  become: yes
  tasks:
    - name: Create a new user with additional settings
      user:
        name: "{{ item.username }}"
        state: present
        shell: /bin/bash
        create_home: yes
        groups: "{{ item.groups }}"
      loop:
        - { username: "user1", groups: "sudo" }
        - { username: "user2", groups: "docker" }

    - name: Add SSH key for the users
      authorized_key:
        user: "{{ item.username }}"
        state: present
        key: "{{ lookup('file', item.ssh_key) }}"
      loop:
        - { username: "user1", ssh_key: "/path/to/user1.pub" }
        - { username: "user2", ssh_key: "/path/to/user2.pub" }

Then run:
ansible-playbook -i inventory.ini create_users.yml

## Result

user1 and user2 accounts are created.

user1 is added to the sudo group.

user2 is added to the docker group.

Their SSH public keys are installed in ~/.ssh/authorized_keys.

## Task 5: Verify User Creation and Test Login
Step 1 — Verify Users on Target Servers

You can check whether the users were created successfully with either of these methods:

Option A — Use Ansible ad-hoc commands

Run this from your control node:
ansible linux_servers -m command -a "id user1" -i inventory.ini
ansible linux_servers -m command -a "id user2" -i inventory.ini

- If the users exist, you’ll see output like:
uid=1001(user1) gid=1001(user1) groups=1001(user1),27(sudo)

## Option B — Check /etc/passwd
ansible linux_servers -m shell -a "grep user1 /etc/passwd" -i inventory.ini

## Step 2 — Check Group Memberships

Confirm each user is in the correct group:
ansible linux_servers -m shell -a "groups user1" -i inventory.ini
ansible linux_servers -m shell -a "groups user2" -i inventory.ini

- Expected results:

user1 → member of sudo

user2 → member of docker

## Step 3 — Verify SSH Key Setup

Run this on the control node:
ansible linux_servers -m shell -a "cat /home/user1/.ssh/authorized_keys" -i inventory.ini
ansible linux_servers -m shell -a "cat /home/user2/.ssh/authorized_keys" -i inventory.ini

Make sure the correct public key lines appear for each user.

## Step 4 — Test SSH Login

From your control node or any system with the corresponding private keys:

ssh -i /path/to/user1_private_key user1@<server_ip>
ssh -i /path/to/user2_private_key user2@<server_ip>

- If login succeeds without a password prompt, the SSH keys are working correctly.

## Summary
Step	Action	Command
1	Verify users exist	ansible -m command -a "id user1"
2	Check groups	ansible -m shell -a "groups user1"
3	Check SSH keys	ansible -m shell -a "cat /home/user1/.ssh/authorized_keys"
4	Test login manually	ssh -i key user@server
5	(Optional) Automate verification	Add validation task to playbook