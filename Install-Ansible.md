1. Open Putty.
2. Type the public IP of your Ansible Control Node Instance.
3. Expand Connection, then expand SSH, then select Auth.
4. Ensure Allow agent forwarding is checked.
5. Click Browse and select your .ppk private key. Then click Open. \
sudo yum -y install python3-pip /
python3 -m pip install --user ansible /
Run ansible --version to confirm installation.