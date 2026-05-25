# Ansible Server Automation

Automated server setup using Ansible roles.

## What This Does
Connects to remote EC2 servers and automatically:
- Installs git, nginx, docker
- Creates a devops user
- Starts and enables nginx and docker services
- Runs health checks (memory, disk, CPU cores, uptime)

## Project Structure
ansible-server-automation/
  inventory
  site.yml
  roles/
    automation/
      tasks/
        main.yml

## How to Run
ansible-playbook -i inventory site.yml

## Tools Used
- Ansible
- AWS EC2 (Ubuntu)

## Author
Saksham
