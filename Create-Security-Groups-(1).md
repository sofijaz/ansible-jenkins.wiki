1. Create the Ansible_SG Security Group with the following inbound rules:
Type: SSH
Port range: 22
Source: My IP (You could also do a CIDR range you trust. I advise against allowing all traffic for security reasons)

2. Create the Jenkins_SG Security Group with the following inbound rules:
Type: HTTP
Port range: 8080
Source: My IP
Type: SSH
Port range: 22
Source: My IP
Type: SSH
Port range: 22
Source: Ansible_SG