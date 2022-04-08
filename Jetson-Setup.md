1. Flash SD card
2. Set up with username and password
3. Configure static IP (netplan)
4. Install v4l2 via apt (libcanberra something)
5. Set up udev files (add custom .rules file under /etc/udev)
6. Change default SCP port number to 5804
7. Add in crontab for startup.sh (NO CRLF Windows line endings!!!)

Reboot and check
- static IP using ifconfig
- does the code run?