# Azure Secure VM Lab

This project is about setting up and securing a Linux virtual machine in Microsoft Azure.

The goal was to get hands-on experience with basic cloud security, limiting access, and understanding how logging and monitoring works in practice.

## Overview

In this lab, I created a simple Azure VM and focused on making it more secure by restricting access, reviewing logs, and enabling basic monitoring.

I tried to keep the setup realistic but still simple enough to understand each step.

## Setup summary

- Resource group: created in Azure
- Region: chosen from available student regions
- VM: Ubuntu Server
- Size: small instance (B1s)
- Public access: restricted as much as possible
- SSH used for remote access

## Network security

I created a Network Security Group (NSG) and used it to control access to the VM.

- allowed SSH (port 22)
- restricted access as much as possible
- no unnecessary ports were opened

The goal was to reduce exposure and only allow what I actually needed.

## Hardening steps

After creating the VM, I went through some basic hardening:

- updated system packages
- disabled root login
- disabled password authentication
- used SSH keys instead
- installed fail2ban
- reviewed firewall settings

## Monitoring and logging

I looked at authentication logs on the VM to understand login activity.

- checked `/var/log/auth.log`
- looked for failed login attempts
- verified successful logins

This helped me understand how activity is recorded and how logs can be used for basic monitoring.

## Defender for Cloud

I enabled Microsoft Defender for Cloud to see how Azure handles security recommendations.

- confirmed that the VM was monitored
- reviewed recommendations in the portal

## Simple security check

After setting everything up, I did a quick check of the setup:

- SSH access was limited
- no unnecessary services were exposed
- logging was working
- no obvious issues were found

## What I learned

- how to set up and access a VM in Azure
- how to restrict access using NSG rules
- why SSH hardening is important
- how logs can be used to understand system activity
- how Azure tools like Defender for Cloud can help with security

## Next steps

- restrict SSH to my own IP only
- explore more monitoring options
- try to automate the setup using Terraform
