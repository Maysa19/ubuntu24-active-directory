\# Phase 02 — Active Directory Integration



\## 2.1 Objective



Integrate Ubuntu 24.04 Linux servers with the ZHSF Active Directory domain

`zhsfsmz.go.tz` so that users can be authenticated using their individual

Active Directory credentials.



\## 2.2 Active Directory Environment



\- Domain: `zhsfsmz.go.tz`

\- Kerberos Realm: `ZHSFSMZ.GO.TZ`

\- Linux authentication client: SSSD

\- Kerberos client: MIT Kerberos

\- Domain integration tools: realmd / adcli



\## 2.3 Prerequisites



Before joining the server to Active Directory, verify:



\- Correct DNS configuration

\- Correct system hostname

\- Network connectivity to Active Directory

\- Correct system time

\- NTP synchronization



Verify time synchronization:



```bash

timedatectl status

## \2.4 Required Packages

Install the required Active Directory integration packages:

sudo apt update


sudo apt install -y \
    realmd \
    sssd \
    sssd-tools \
    libnss-sss \
    libpam-sss \
    adcli \
    samba-common-bin \
    krb5-user

   ## 2.5 Discover the Active Directory Domain

Verify that the domain can be discovered:

realm discover zhsfsmz.go.tz

Expected environment:

realm-name: ZHSFSMZ.GO.TZ
domain-name: zhsfsmz.go.tz
server-software: active-directory
client-software: sssd

##2.6 Kerberos Verification

Verify Kerberos connectivity:

kinit <AD-USERNAME>@ZHSFSMZ.GO.TZ

Then:

klist

A valid Kerberos ticket should be displayed.

##2.7 Join the Domain

Join the Ubuntu server to Active Directory:

sudo realm join zhsfsmz.go.tz

Verify the result:

realm list

The server should report:

configured: kerberos-member
server-software: active-directory
client-software: sssd

##2.8 Verify AD User Resolution

Test an AD user:

id <AD-USERNAME>@zhsfsmz.go.tz

##2.9 Verify SSSD

Check the SSSD service:

sudo systemctl status sssd --no-pager

Verify the configuration:

sudo sssctl config-check

## 2.10 Phase 02 Verification

The following must be confirmed before proceeding:

 DNS resolution works
 System time is synchronized
 Required AD packages are installed
 Active Directory domain is discoverable
 Kerberos authentication works
 Ubuntu server is joined to the domain
 SSSD is running
 AD users can be resolved
 AD group memberships are returned

 ## 2.11 Outcome

The Ubuntu 24.04 server is successfully integrated with the
zhsfsmz.go.tz Active Directory domain and is ready for the next phase:
controlling which AD users and groups are permitted to access the Linux
server.