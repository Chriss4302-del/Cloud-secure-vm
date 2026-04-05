# Hardening Steps

These are the main steps I followed after setting up the VM.

## 1. Updated the system

I updated the system packages to make sure everything was up to date.

## 2. Secured SSH

I used SSH key-based authentication and disabled password login.

## 3. Disabled root login

Root login was disabled to reduce the risk of direct admin access.

## 4. Reviewed firewall settings

I made sure only necessary access was allowed.

## 5. Installed fail2ban

Fail2ban was added to help protect against repeated failed login attempts.

## 6. Checked logs

I reviewed authentication logs to understand login activity.
