\# Phase 05 — PAM (Pluggable Authentication Modules)



\## 5.1 Objective



Configure and verify PAM integration so that Active Directory users

authenticated through SSSD can establish Linux sessions correctly.



PAM provides the authentication and session-management layer between Linux

services such as SSH and the identity/authentication services provided by

SSSD.



\## 5.2 Authentication Flow



The authentication architecture is:



```text

User

&#x20;|

&#x20;| AD username/password

&#x20;v

SSH

&#x20;|

&#x20;v

PAM

&#x20;|

&#x20;v

SSSD

&#x20;|

&#x20;v

Active Directory

&#x20;|

&#x20;v

Authentication Result





\## 5.3 Required PAM Components



The Ubuntu server must have the SSSD PAM integration package installed:



sudo apt install -y libpam-sss



Verify the package:



dpkg -l | grep libpam-sss



\## 5.4 PAM and SSSD Integration



Verify that the PAM configuration contains SSSD integration.



Search the PAM configuration:



grep -R "pam\_sss.so" /etc/pam.d/



The expected configuration should contain references to:



pam\_sss.so



This allows PAM-aware services to use SSSD for Active Directory

authentication.



\## 5.5 Authentication and Authorization Separation



PAM participates in authentication and session processing, while SSSD

provides the identity and authentication integration with Active Directory.



The resulting architecture is:



Active Directory

&#x20;      |

&#x20;      v

&#x20;     SSSD

&#x20;      |

&#x20;      v

&#x20;     PAM

&#x20;      |

&#x20;      v

&#x20;    SSH

&#x20;      |

&#x20;      v

&#x20;Linux Session



Authorization remains controlled by the SSSD access configuration described

in Phase 03.



Administrative privileges remain controlled by sudo and the authorized AD

groups described in Phase 04.



\## 5.6 Home Directory Creation



When an AD user logs into an Ubuntu server for the first time, a local home

directory should be created where the PAM configuration is configured to

support automatic home-directory creation.



Verify the PAM configuration for pam\_mkhomedir:



grep -R "pam\_mkhomedir.so" /etc/pam.d/



If configured, the module creates the user's home directory when the user

establishes the first Linux session.



The expected home-directory location should follow the SSSD configuration.



\## 5.7 Verify PAM Configuration



Check the relevant PAM files:



cat /etc/pam.d/common-auth

cat /etc/pam.d/common-account

cat /etc/pam.d/common-session

cat /etc/pam.d/common-password



Verify that SSSD-related PAM modules are present where required.



\## 5.8 Test AD User Authentication



Use an authorized AD account to establish an SSH session.



Example:



ssh <AD-USER>@<SERVER-IP>



After successful login, verify:



whoami



and:



id



The identity returned should correspond to the individual Active Directory

user.



\## 5.9 Verify Home Directory



After successful login:



pwd



Then:



echo $HOME



Verify that the user's home directory exists:



ls -ld "$HOME"



The home directory should be owned by the authenticated AD user.



\## 5.10 Session Verification



After authentication, verify the active session:



who



or:



w



The session should identify the individual AD user.



This provides an additional audit trail for user activity.



\## 5.11 Security Considerations



PAM configuration must be changed carefully.



Incorrect PAM configuration can prevent users from authenticating to the

server.



Before making PAM changes:



Maintain an existing administrative session.

Validate configuration syntax where possible.

Test with a second session.

Confirm AD authentication before closing the original session.

Avoid locking out the only administrative account.



\## 5.12 Verification Checklist

&#x20;libpam-sss is installed

&#x20;PAM configuration references pam\_sss.so

&#x20;Required PAM authentication modules are enabled

&#x20;Session management is correctly configured

&#x20;pam\_mkhomedir is configured where required

&#x20;AD user can authenticate through SSH

&#x20;whoami returns the individual AD identity

&#x20;id returns AD UID/GID and group membership

&#x20;User home directory is created correctly

&#x20;User session is visible through who or w

&#x20;Existing administrative access remains available.



\## 5.13 Relationship to Previous Phases



Phase 02 establishes the Active Directory integration.



Phase 03 determines which AD users/groups are permitted to access Linux.



Phase 04 determines which authorized users receive administrative

privileges.



Phase 05 ensures that PAM correctly connects the authentication and session

process with SSSD.



The resulting architecture is:



Active Directory

&#x20;      |

&#x20;      v

&#x20;    SSSD

&#x20;      |

&#x20;      +----------+

&#x20;      |          |

&#x20;      v          v

&#x20;     PAM       Authorization

&#x20;      |

&#x20;      v

&#x20;     SSH

&#x20;      |

&#x20;      v

&#x20;Linux Session

&#x20;      |

&#x20;      v

&#x20;    sudo



\## 5.14 Outcome



PAM is integrated with SSSD to support Active Directory authentication and

Linux session management.



Users authenticate using their individual Active Directory identities, while

authorization and administrative privileges remain controlled through the

mechanisms defined in the previous phases.







\### Save it





Then verify the documentation set:





```powershell

Get-ChildItem .\\docs -File | Select-Object Name,Length



You should now have:



Phase-01-Lab-Environment-Setup.md

Phase-02-Active-Directory-Integration.md

Phase-03-Authorization.md

Phase-04-Privilege-Management.md

Phase-05-PAM.md

Phase-06-SSH.md

Phase-07-Host\_Firewall.md



Then:



git status

