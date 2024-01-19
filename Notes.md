# Local vs Domain Accounts

## Windows Domains

A windows domain represents both a security and administrative boundaries within a windows network

Computers and users can be added to or removed from a domain

Joining a computer to a domain means that it must abide by certain rules or policies that are enforced throughout the domain

### Domains will consist of:
* DC
* Member server
* Client Computer

DCs provide central source of security and ADM control to a domain

DCs are main targets of attacks

DCs are categorized by what OS they are running

### User Accounts

each account domain or local is assigned a unique security identifier (SID)

Make sure to distinguish between the user and the account

![image](https://github.com/Duncanqwe/FOR-230/assets/70866959/bd40d178-2467-4bf6-8fac-a5ba41bf82b2)

When attackers gain access to a system they want local access

![image](https://github.com/Duncanqwe/FOR-230/assets/70866959/6b5503d4-fa49-4c1b-ad2c-6fdde005068e)

use `whoami /user` to see SID on windows or wmic `wmic useraccount get name,sid`

if you have the user account `wmic useraccount where name="USER" get sid`

You cab also use a more detailed version `wmic useraccount where name='%username%' get domain,name,sid` [(Reference)](https://www.thewindowsclub.com/find-security-identifier-sid-of-any-user)

SIDs for ADM windows accounts will always end in 500

Local accounts persist after a computer joins a domain