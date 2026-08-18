\# Phase 03 — Linux Authorization



\## 3.1 Objective



Define which Active Directory users and groups are permitted to log in to

the Ubuntu 24.04 Linux servers.



Authentication is provided by Active Directory through SSSD. Authorization

determines which AD groups are permitted to access the Linux operating system.



This phase focuses on Linux server access. Kubernetes RBAC is handled as a

separate authorization layer in a later phase.



\## 3.2 Authorization Model



The authorization flow is:



Active Directory

&#x20;       |

&#x20;       v

&#x20;    AD User

&#x20;       |

&#x20;       v

&#x20;  AD Group Membership

&#x20;       |

&#x20;       v

&#x20;      SSSD

&#x20;       |

&#x20;       v

Linux Login Authorization



Users authenticate using their individual Active Directory identities.

Access is controlled through Active Directory group membership.



\## 3.3 SSSD Authorization Configuration



The SSSD domain configuration uses the `simple` access provider.



Example:



```ini

\[domain/zhsfsmz.go.tz]

id\_provider = ad

auth\_provider = ad

access\_provider = simple

simple\_allow\_groups = Linux\_admins, Domain Admins

