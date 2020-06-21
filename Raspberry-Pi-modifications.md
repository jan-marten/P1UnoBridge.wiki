# Network modifications
Assigned static IP address in DHCP service

# Adding new user
The process of adding a new user with SSH access is a bit strange.
Source: https://raspberrypi.stackexchange.com/questions/68895/ssh-access-denied

* Log in with p1mon user with default password verandermij
* sudo adduser username
* sudo visudo
* > username   ALL=(ALL:ALL) ALL
* sudo nano /etc/ssh/sshd_config
* > AllowUsers root p1mon username
* Reboot the device

# Install other utilities
I like Midnight Commander for easy navigation/editing/etcetera. You can install it using
* sudo apt-get install mc
