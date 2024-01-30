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

# Windows Artifacts
## Recycle Bin
### Deleting files in windows

Files sent to Recycle bin
* DRIVE:\RECYCLED(Win 98)
* DRIVE:\RECYCLER(Win 2k, xp, NT)
* DRIVE:\$RECYCLE.BIN(Win Vista, 7)

Win 2k and forward SID folders exist for each user inside recycle bin
* C:\RECYCLER\S-1-5-21-123123-1231213-987654-1001

Shift + End + Delete and if it was deleted remotely it will not be saved in the recycle bin

### Recycle Bin in Windows XP

File name comvention
* D <original drive letter> <#Index> . <original extension>
* Eg: De7.doc = (E drive, 8th file in the recycle bin)

INFO / INFO2 file keeps original file information
* Original file name & path
* File size
* Date and time of deletion
* Drive letter


INFO2 file format
* Info2 header is 20 bytes
* Records are 800 bytes

![image](https://github.com/Duncanqwe/FOR-230/assets/70866959/d07359df-7f66-48ce-9e35-873adde12a4b)

### Deleting a files in Windows Bista/7/8

Journal.PDF is split into two files 
* $RV5J5C8.PDF contains the data
* $IV5J5C8.PDF contains the metadata (created when file is deleted)

No info2 file
* Separate metadata files for each deleted file
* $I <6 RANDOM CHAR>.<original extension> = metadata
* $R<6 RANDOM CHAR>.<original extension> = file itself

$I File format

![image](https://github.com/Duncanqwe/FOR-230/assets/70866959/ed0fb7ee-1501-44ed-aaf4-8c16f22412dc)

# Forensic Analysis of Cut, Copy, Paste Operations
* File Operations
> * $STANDARD_INFORMATION
> > * for NTFS file system
* Entry Modified Timestamp