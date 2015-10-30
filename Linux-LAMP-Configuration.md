OpenSUSE 13.2 x86_64
Accept all defaults

Gnome Desktop
Username: device
Password: {password}

Final review before installation
Under "Firewall and SSH"

Disable firewall
Enable ssh Under "Software"
under server functions select WEB and LAMP server
under development select Python development
TOTAL install should be roughly 3.5 GB

When install is complete, several other commands must be run to ensure connectivity and that services are accessible.
1. 1. iptables -F
1. 2. zypper install phpMyAdmin
1. 3. mysql_secure_installation (to set a password for root)
1. 4. - Setup the mysql service to start and restart on reboot
1. a. systemctl start mysql.service
1. b. systemctl enable mysql.service
1. 5. - Setup the webserver to start and restart on reboot
1. a. systemctl start apache2.service
1. b. systemctl enable apache2.service

Verify by surfing to http://localhost/phpMyAdmin/ when all is done.