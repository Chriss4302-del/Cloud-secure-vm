# Useful Commands

These are some of the commands I used during setup.

## Update system

sudo apt update  
sudo apt upgrade -y  

## Edit SSH config

sudo nano /etc/ssh/sshd_config  

## Restart SSH

sudo systemctl restart ssh  

## Install fail2ban

sudo apt install fail2ban -y  

## Check logs

cat /var/log/auth.log  
sudo tail -f /var/log/auth.log  
