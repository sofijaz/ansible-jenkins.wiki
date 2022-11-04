1. Create a directory for our project named install-jenkins.
mkdir install-jenkins
2. Change into the new directory.
cd install-jenkins
3. Let’s create our inventory.txt file that will include our Jenkins instance by running vi inventory.txt . Once in the vi text editor press i to enter insert mode and use the following:
(make sure to replace the private IP with your Jenkins instance private IP address) \
target ansible_host=<target private ip>
4. To save press Esc to exit insert mode and :wq save and quit.