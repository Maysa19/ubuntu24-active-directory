# Phase 6 - Secure Remote Administration
# etc/ssh/sshd_config.d/99-zhsf-hardening.conf

## Objective

Secure SSH without affecting AD authentication.

---

## Control 6.5.1

Disable Direct Root Login

Reason

Root should never login directly through SSH.

Configuration

PermitRootLogin no

Validation

sudo sshd -T | grep permitrootlogin

Expected

permitrootlogin no

Rollback

Remove PermitRootLogin no

Future Ansible

roles/ssh/tasks/main.yml

## Control 6.5.2

Disable X11 Forwarding

Reason

Server is headless.

Configuration

X11Forwarding no

Validation

sudo sshd -T | grep x11forwarding

Expected

x11forwarding no

Rollback

Remove X11Forwarding no

Future Ansible

roles/ssh/tasks/main.yml

## Control 6.5.3

Disable Empty Password Authentication

Reason

Prevent SSH authentication for accounts configured without a password. This protects the Confidentiality, Integrity, and Availability (CIA) of the server and enforces secure authentication.

Configuration

PermitEmptyPasswords no

Validation

sudo sshd -T | grep permitemptypasswords

Expected

permitemptypasswords no

Rollback

Remove PermitEmptyPasswords no

Future Ansible

roles/ssh/tasks/main.yml

## Control 6.5.4

Limit SSH Authentication Attempts

Reason

Reduce brute-force password attacks by limiting failed authentication attempts to three per connection while allowing legitimate administrators to recover from occasional typing mistakes.

Configuration

MaxAuthTries 3

Validation

sudo sshd -T | grep maxauthtries

Expected

maxauthtries 3

Rollback

Remove MaxAuthTries 3

Future Ansible

roles/ssh/tasks/main.yml

## Control 6.5.5

Configure Login Grace Time

Reason

Reduce the amount of time an unauthenticated SSH connection remains open, minimizing resource exhaustion and improving server security.

Configuration

LoginGraceTime 30

Validation

sudo sshd -T | grep logingracetime

Expected

logingracetime 30

Rollback

Remove LoginGraceTime 30

Future Ansible

roles/ssh/tasks/main.yml

## Control 6.5.6

Configure Idle Session Timeout

Reason

Automatically disconnect unattended SSH sessions to reduce the risk of unauthorized access through abandoned administrator terminals.

Configuration

ClientAliveInterval 300
ClientAliveCountMax 2

Validation

sudo sshd -T | grep -E "clientaliveinterval|clientalivecountmax"

Expected

clientaliveinterval 300
clientalivecountmax 2

Rollback

Remove ClientAliveInterval 300
Remove ClientAliveCountMax 2

Future Ansible

roles/ssh/tasks/main.yml

## Design Decision

Default Ubuntu Configuration

LogLevel INFO

ZHSF Enterprise Standard

LogLevel VERBOSE

Reason

ZHSF servers are part of a government production environment where additional authentication auditing supports incident response, security monitoring, and future SIEM integration.

## Phase 6.6

SSH Validation Checklist

Objective

Verify that SSH remains fully operational after security hardening.

Validation

Emergency account login

Active Directory login

sudo functionality

Root login denied

Effective SSH configuration

SSH service running

SSH configuration syntax valid

SSH logs generated successfully

Result

PASS / FAIL

## Control 6.5.8

Change SSH Listening Port

Reason

Reduce exposure to automated scans and opportunistic attacks by moving the SSH service from the default port (22) to an organization-defined port.

Configuration

Port 49223

Validation

sudo sshd -T | grep "^port"

Expected

port 49223

Rollback

Change the port back to 22 and reload the SSH service.

Future Ansible

roles/ssh/tasks/main.yml