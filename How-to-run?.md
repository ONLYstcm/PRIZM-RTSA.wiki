## Run the main script
Once the snapboard has started capturing the spectra. Run the following commands in the cloned folder in the following sequence
- chmod +x *.sh _(this command only needs to be executed once after cloning the repository)_
- ./run.sh

Then enter the IP address of the RaspberryPi connected to the snapboard. (Ensure that a SSH_RSA KEY pair has been established on the RaspberryPi to prevent password request for every _ssh_)

## How to create a SSH_RSA KEY pair
- ssh-keygen
- ssh-copy-id -i ~/.ssh/id_rsa.pub **_remote-host_**
- ssh **_remote-host_** _(optional this is just to test and ensure that a password is not required)_