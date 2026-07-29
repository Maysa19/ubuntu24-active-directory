## Control 7.1.1
# sudo nano /etc/fail2ban/jail.local
Prepare UFW Baseline Policy

Reason

Establish a default-deny firewall policy while ensuring SSH administrative access is preserved before the firewall is enabled.

Configuration

Default Incoming : Deny

Default Outgoing : Allow

Allow

TCP 22 (SSH Administration)

Validation

sudo ufw status numbered

Expected

Status: inactive

22/tcp ALLOW IN Anywhere

Rollback

sudo ufw reset

Future Ansible

roles/firewall/tasks/main.yml

## Control 7.1.2

Enable Host Firewall (UFW)

Reason

Activate the firewall after confirming that administrative access has been explicitly permitted.

Configuration

sudo ufw enable

Validation

sudo ufw status verbose

Expected

Status: active

Default: deny (incoming)

Default: allow (outgoing)

22/tcp ALLOW IN Anywhere

Rollback

sudo ufw disable

Future Ansible

roles/firewall/tasks/main.yml

## Control 7.2

Configure Fail2Ban

Reason

Automatically block IP addresses that repeatedly fail SSH authentication attempts, providing an additional layer of protection against brute-force attacks.

Configuration

backend = systemd

banaction = ufw

bantime = 1h

findtime = 10m

maxretry = 5

ignoreip = 127.0.0.1/8 ::1

Validation

sudo fail2ban-client status sshd

Expected

Status for the jail: sshd

Rollback

sudo systemctl stop fail2ban
sudo systemctl disable fail2ban
sudo rm -f /etc/fail2ban/jail.local

Future Ansible

roles/fail2ban/tasks/main.yml

## Control 7.3

Configure Linux Auditing (auditd)

Reason

Record security-sensitive events to provide accountability, support forensic investigations, and satisfy audit requirements.

Configuration

Install:
- auditd
- audispd-plugins

Enable and start the audit service.

Validation

sudo systemctl status auditd

Expected

Active: active (running)

Rollback

sudo systemctl stop auditd
sudo systemctl disable auditd

Future Ansible

roles/auditd/tasks/main.yml

Operational Notes

- Audit only high-value security events.
- Forward logs to the central logging/SIEM platform in future phases.
- Avoid excessive audit rules to minimize performance impact.
## Control 7.4

Configure Automatic Security Updates

Reason

Automatically install security patches while maintaining change control over feature and kernel updates.

Configuration

Package

- unattended-upgrades

Policy

Security updates only

Validation

cat /etc/apt/apt.conf.d/20auto-upgrades

grep Allowed-Origins /etc/apt/apt.conf.d/50unattended-upgrades

Expected

Daily package list refresh

Automatic installation of security updates

Rollback

Disable unattended-upgrades

Future Ansible

roles/unattended_upgrades/tasks/main.yml

Operational Notes

Kernel updates remain under scheduled maintenance.
Major version upgrades require explicit approval.
## Control 7.5

Configure Time Synchronization

Reason

Maintain accurate system time for Active Directory authentication, Kerberos, audit integrity, and log correlation.

Configuration

Service

systemd-timesyncd

Validation

timedatectl status

Expected

System clock synchronized: yes

NTP service: active

Rollback

sudo systemctl restart systemd-timesyncd

Future Ansible

roles/timesync/tasks/main.yml

Operational Notes

Kerberos requires clocks to remain closely synchronized with the domain controllers.
Time synchronization is critical for authentication, auditing, TLS validation, and centralized logging.
## Control 7.6

Configure Central Logging

Reason

Provide centralized collection of operating system and security logs for monitoring, forensic investigations, and compliance.

Configuration

systemd-journald

rsyslog

Validation

systemctl status systemd-journald

systemctl status rsyslog

Expected

Both services active

Rollback

sudo systemctl stop rsyslog

Future Ansible

roles/logging/tasks/main.yml

Operational Notes

Forward logs to the enterprise log server or SIEM platform in future deployments.
## Control 7.7

Enterprise Authentication Policy

Reason

Define the standard authentication model for Ubuntu servers integrated with Active Directory.

Policy

Primary Authentication

Active Directory

Emergency Account

Local zhsf account

Root Login

Disabled over SSH

Administrative Access

linux_admins Active Directory group

Future Ansible

roles/authentication_policy/README.md