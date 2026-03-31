# Cloud Secure VM

This project is about setting up and securing a virtual machine in the cloud.  
The goal was to get hands-on experience with basic system hardening, network restrictions, and secure remote access.

## What I did

- Created a Linux VM in the cloud
- Set up SSH using key-based authentication
- Disabled password login
- Disabled root login
- Restricted access using firewall rules
- Installed Fail2ban to reduce brute-force attacks
- Checked system logs for failed login attempts

## Network setup

I kept the system as restricted as possible.

- Port 22 (SSH) is only open for my own IP
- All other ports are closed

This reduces unnecessary exposure and makes the system harder to access from outside.

## Logging and security

I reviewed authentication logs to see login attempts and verify that the configuration works as expected.  
Fail2ban was added to automatically block repeated failed login attempts.

## Why I made this

I wanted to understand how a server is secured in practice, not just in theory.  
This project gave me a better understanding of access control, firewall rules, and basic monitoring.

## What I learned

- How to secure SSH access properly
- Why limiting open ports is important
- How logs can be used to detect suspicious activity
- How small configuration changes affect security

## Next steps

- Add more monitoring
- Automate setup steps
- Try deploying the same setup using Terraform
