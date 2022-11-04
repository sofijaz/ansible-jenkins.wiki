1. Create the EC2 Instance where we install Ansible and host our Ansible Playbook using the following:
AMI: Red Hat Enterprise Linux 8 (HVM), SSD Volume Type
Instance Type: t2.micro
VPC: Default
Tags: Key = Name, Value = Ansible Control Node
Security Group: Ansible_SG
Key Pair: Create new or use existing

2. Create the EC2 Instance where we will install Jenkins using the following:
AMI: Red Hat Enterprise Linux 8 (HVM), SSD Volume Type
Instance Type: t2.micro
VPC: Default
Tags: Key = Name, Value = Jenkins
Security Group: Jenkins_SG
Key Pair: Use the same key as your Ansible Instance