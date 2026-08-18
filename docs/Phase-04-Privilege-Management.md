\# Phase 04 — Privilege Management



\## 4.1 Objective



Define and control administrative privileges for Active Directory users on

Ubuntu 24.04 Linux servers.



The objective is to avoid shared administrative accounts and provide

individual accountability while allowing authorized administrators to perform

privileged Linux operations.



\## 4.2 Privilege Management Model



The privilege model separates three functions:



&#x20; 1. Authentication

&#x20; 2. Login authorization

&#x20; s3. Administrative privilege



The security flow is:



```text

Active Directory

&#x20;      |

&#x20;      v

Individual AD User

&#x20;      |

&#x20;      v

AD Group Membership

&#x20;      |

&#x20;      +--------------------+

&#x20;      |                    |

&#x20;      v                    v

Linux Login             Sudo Privilege

Authorization

&#x20;      |

&#x20;      v

SSSD / PAM / SSH





\##4.3 Individual Accountability



Users must use their own Active Directory identities.



Shared administrative Linux accounts should not be used for normal

administrative activities.



Example:



ali.ahmed@zhsfsmz.go.tz



The user's individual identity should appear in system and security logs when

administrative operations are performed.



This provides accountability for administrative actions.





\##4.4 Administrative AD Group



Administrative privileges are assigned through an Active Directory group.



The existing implementation uses:



Linux\_admins



as the Linux administrative group.



Users who are members of the authorized administrative group can be granted

appropriate Linux administrative privileges.



\##4.5 Sudo Configuration



A dedicated sudoers configuration should be used for the authorized AD

administrative group.



Example:



/etc/sudoers.d/linux\_admins



The configuration should grant the required administrative privileges to the

authorized AD group.



After creating or modifying the sudoers configuration, validate it with:



sudo visudo -c



Expected result:



/etc/sudoers: parsed OK



and the relevant file should also parse successfully.



\##4.6 Sudoers File Permissions



The sudoers configuration must have secure ownership and permissions.



Example:



sudo chown root:root /etc/sudoers.d/linux\_admins

sudo chmod 0440 /etc/sudoers.d/linux\_admins



Verify:



ls -l /etc/sudoers.d/linux\_admins



The expected permissions are:



\-r--r----- 1 root root ...



\##4.7 Verify AD Administrative Group



Verify the user's Active Directory group membership:



id ali.ahmed@zhsfsmz.go.tz



The output should contain the authorized administrative group:



linux\_admins@zhsfsmz.go.tz



\##4.8 Verify Sudo Access



After logging in with the authorized AD account, test:



sudo -l



The user should be shown the sudo permissions assigned through the

administrative group.



Test a controlled administrative command:



sudo whoami



Expected result:



root



This confirms that the user's individual AD identity can obtain authorized

administrative privileges without using a shared root or administrator

account.



\##4.9 Non-Administrative Users



Authentication does not automatically mean administrative access.



A user may be:



Authenticated = YES

Linux Login  = YES

Sudo Access  = NO



This is an important security principle.



Only users belonging to the designated administrative group should receive

Linux administrative privileges.



\##4.10 Principle of Least Privilege



Administrative privileges should be assigned only to users who require them.



The intended model is:



AD User

&#x20;  |

&#x20;  +-- Authorized Linux user

&#x20;  |

&#x20;  +-- Administrative AD group?

&#x20;          |

&#x20;          +-- YES --> sudo privileges

&#x20;          |

&#x20;          +-- NO --> normal user privileges



Users should not receive unrestricted administrative access simply because

they can authenticate to the server.



\##4.11 Verification



Verify the following:



&#x20;User can authenticate using an individual AD account

&#x20;User's AD groups can be resolved

&#x20;Administrative AD group is correctly identified

&#x20;Sudo configuration exists

&#x20;Sudoers configuration passes validation

&#x20;Sudoers permissions are restricted

&#x20;Authorized administrators can use sudo

&#x20;Non-administrative users do not receive administrative privileges

&#x20;Administrative actions can be associated with individual users



\##4.12 Security Boundary



This phase controls Linux operating-system privileges.



It does not define Kubernetes permissions.



The future Kubernetes authorization model will be implemented separately:



Active Directory Groups

&#x20;         |

&#x20;         v

Kubernetes RBAC

&#x20;         |

&#x20;    +----+----+

&#x20;    |         |

Administrators Developers



Therefore, Linux sudo privileges and Kubernetes RBAC permissions must not be

treated as the same authorization mechanism.



\##4.13 Outcome



Linux administrative privileges are controlled through Active Directory group

membership and sudo configuration.



Users authenticate using their individual AD identities, while administrative

privileges are granted only to authorized users.



This provides improved accountability and reduces dependence on shared

administrative accounts.







Save the file.





\### Verify Phase 04





Run:





```powershell

Get-Item .\\docs\\Phase-04-Privilege-Management.md



Then:



git status



At this point we should have:



Phase-01-Lab-Environment-Setup.md

Phase-02-Active-Directory-Integration.md

Phase-03-Authorization.md

Phase-04-Privilege-Management.md



plus your existing:



Phase-06-SSH.md

Phase-07-Host\_Firewall.md

