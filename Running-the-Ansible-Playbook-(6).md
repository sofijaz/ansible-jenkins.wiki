1. Before we run the Ansible Playbook, we need to SSH into our Jenkins Instance and accept the finger print. If we don’t do this then we will encounter errors when we try and run our Ansible Playbook. Type yes when prompted. \
ssh ec2-user@jenkins private ip
2. Run pwd to test to ensure you have correctley SSH’ed into the Jenkins Instance. Run exit to return to your Ansible Control Node Instance.
3. To run the Ansible Playbook targeting the Jenkins Instance run the following: \
ansible-playbook install-jenkins.yml -i inventory.txt